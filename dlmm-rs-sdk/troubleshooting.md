# Troubleshooting Guide: saros-dlmm-sdk-rs

Common issues and solutions when working with the Saros DLMM Rust SDK.

## Table of Contents

1. [Connection Issues](#connection-issues)
2. [Transaction Failures](#transaction-failures)
3. [Insufficient Balance Errors](#insufficient-balance-errors)
4. [Slippage Errors](#slippage-errors)
5. [Pool Loading Issues](#pool-loading-issues)
6. [Position Management Issues](#position-management-issues)
7. [Fee Claiming Problems](#fee-claiming-problems)
8. [Debugging Tips](#debugging-tips)

## Connection Issues

### Problem: Cannot connect to Solana network

**Error Message**: `Error: Failed to fetch` or `Error: connect ECONNREFUSED`

**Solution**:
1. Check your RPC endpoint URL
2. Verify network connectivity
3. Try a different RPC provider

```rust
// Check RPC endpoint
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());

// Test connection
match rpc_client.get_slot() {
    Ok(slot) => println!("Connection successful, current slot: {}", slot),
    Err(err) => eprintln!("Connection failed: {}", err),
}
```

### Problem: Slow RPC responses

**Solution**:
1. Use a premium RPC provider
2. Implement retry logic
3. Add timeouts

```rust
// Implement retry logic
fn with_retry<F, T>(mut f: F, max_retries: usize) -> Result<T, Box<dyn std::error::Error>>
where
    F: FnMut() -> Result<T, Box<dyn std::error::Error>>,
{
    for i in 0..max_retries {
        match f() {
            Ok(result) => return Ok(result),
            Err(err) => {
                if i == max_retries - 1 {
                    return Err(err);
                }
                std::thread::sleep(std::time::Duration::from_millis(1000 * (i + 1) as u64));
            }
        }
    }
    unreachable!()
}

// Usage
let lb_pair = with_retry(|| LbPair::load(&rpc_client, &pool_address), 3)?;
```

## Transaction Failures

### Problem: Transaction fails with "Transaction expired"

**Solution**:
1. Increase transaction expiration time
2. Ensure wallet is connected
3. Check for sufficient SOL for fees

```rust
// Set longer transaction expiration
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = Transaction::new_with_payer(
    &[instruction],
    Some(&wallet.pubkey()),
);

// Increase expiration time
transaction.message.recent_blockhash = recent_blockhash;
```

### Problem: Transaction fails with "Account not found"

**Solution**:
1. Ensure token accounts exist
2. Create associated token accounts if needed

```rust
// Check if token account exists
use spl_associated_token_account::{get_associated_token_address, instruction::create_associated_token_account};

let token_x_account = get_associated_token_address(&wallet.pubkey(), &token_x_mint);

// Check if account exists
match rpc_client.get_account(&token_x_account) {
    Ok(_) => println!("Token account exists"),
    Err(_) => {
        // Create associated token account
        let create_account_ix = create_associated_token_account(
            &wallet.pubkey(),
            &wallet.pubkey(),
            &token_x_mint,
        );
        
        // Send transaction to create account
    }
}
```

## Insufficient Balance Errors

### Problem: "Insufficient token balance" error

**Solution**:
1. Check token account balances
2. Ensure sufficient SOL for transaction fees
3. Verify token decimals

```rust
// Check token balances
let token_x_account = get_associated_token_address(&wallet.pubkey(), &token_x_mint);
let token_y_account = get_associated_token_address(&wallet.pubkey(), &token_y_mint);

match rpc_client.get_token_account_balance(&token_x_account) {
    Ok(balance) => println!("Token X balance: {:?}", balance.ui_amount),
    Err(err) => eprintln!("Failed to get Token X balance: {}", err),
}

match rpc_client.get_token_account_balance(&token_y_account) {
    Ok(balance) => println!("Token Y balance: {:?}", balance.ui_amount),
    Err(err) => eprintln!("Failed to get Token Y balance: {}", err),
}

// Check SOL balance
match rpc_client.get_balance(&wallet.pubkey()) {
    Ok(balance) => println!("SOL balance: {:.9} SOL", balance as f64 / 1e9),
    Err(err) => eprintln!("Failed to get SOL balance: {}", err),
}
```

### Problem: Incorrect token amounts

**Solution**:
1. Account for token decimals
2. Use appropriate data types

```rust
// Correctly handle token decimals
let token_x_decimals = 6; // Example: 6 decimals
let amount_x = 1u64 * 10u64.pow(token_x_decimals); // 1 token with correct decimals

// Or use a helper function
fn to_token_amount(amount: f64, decimals: u32) -> u64 {
    (amount * 10f64.powi(decimals as i32)) as u64
}

let amount_x = to_token_amount(1.5, 6); // 1.5 tokens with 6 decimals
```

## Slippage Errors

### Problem: Swap fails due to slippage

**Solution**:
1. Increase slippage tolerance
2. Check pool liquidity
3. Split large trades

```rust
// Check pool liquidity before large swaps
let swap_quote = swap_math::get_swap_quote(&lb_pair, amount_in, swap_for_y, slippage)?;

println!("Price impact: {:.2}%", swap_quote.price_impact);

if swap_quote.price_impact > 5.0 {
    println!("High price impact, consider splitting the trade");
}

// Use appropriate slippage tolerance
let slippage = if swap_quote.price_impact > 1.0 { 
    swap_quote.price_impact * 2.0 
} else { 
    0.5 
};
```

## Pool Loading Issues

### Problem: Cannot load pool data

**Error Message**: `Error: Pool not found` or `Error: Invalid pool address`

**Solution**:
1. Verify pool address
2. Check if pool exists on the network
3. Ensure correct network (devnet vs mainnet)

```rust
// Validate pool address
use solana_sdk::pubkey::Pubkey;
use std::str::FromStr;

match Pubkey::from_str("POOL_ADDRESS") {
    Ok(pubkey) => {
        // Address is valid
        println!("Pool address is valid: {}", pubkey);
    },
    Err(err) => {
        eprintln!("Invalid pool address: {}", err);
        return Err(err.into());
    }
}

// Check if account exists
match rpc_client.get_account(&pool_pubkey) {
    Ok(account) => {
        if account.lamports > 0 {
            println!("Pool account exists");
        } else {
            eprintln!("Pool account has zero balance");
        }
    },
    Err(err) => {
        eprintln!("Pool account does not exist: {}", err);
    }
}
```

## Position Management Issues

### Problem: Cannot find user positions

**Solution**:
1. Verify wallet address
2. Check if positions exist
3. Ensure correct pool address

```rust
// Debug position fetching
println!("Wallet public key: {}", wallet.pubkey());

let positions = liquidity_manager.get_user_positions(&rpc_client)?;
println!("Positions found: {}", positions.len());

if positions.is_empty() {
    println!("No positions found for this wallet in this pool");
}
```

### Problem: Cannot remove liquidity

**Solution**:
1. Verify position ownership
2. Check liquidity amounts
3. Ensure position is active

```rust
// Validate position before removing liquidity
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    println!("Position liquidity: X={}, Y={}", position.total_x_amount, position.total_y_amount);
    
    if position.total_x_amount > 0 || position.total_y_amount > 0 {
        // Safe to remove liquidity
        let remove_liquidity_ix = liquidity_manager.remove_liquidity(
            &rpc_client,
            &position.position_data.position_bin_data,
        )?;
        
        // Send transaction
    } else {
        println!("No liquidity to remove");
    }
}
```

## Fee Claiming Problems

### Problem: Fee claiming fails

**Solution**:
1. Verify position ownership
2. Check if fees are available
3. Ensure sufficient SOL for transaction

```rust
// Check if fees are available before claiming
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

for (index, position) in positions.iter().enumerate() {
    // Note: Actual fee checking would depend on SDK implementation
    println!("Position {} fees: X={}, Y={}", 
             index + 1, 
             if position.total_x_amount > 0 { "Available" } else { "None" },
             if position.total_y_amount > 0 { "Available" } else { "None" });
}
```

## Debugging Tips

### 1. Enable Detailed Logging

```rust
// Add logging to track execution
println!("Starting DLMM operation...");

match dlmm_operation() {
    Ok(result) => {
        println!("Operation successful: {:?}", result);
    },
    Err(err) => {
        eprintln!("Operation failed: {}", err);
        // Print backtrace if available
        #[cfg(backtrace)]
        eprintln!("Backtrace: {:?}", err.backtrace());
    }
}
```

### 2. Check SDK Version

```bash
cargo tree | grep saros-dlmm-sdk-rs
```

Ensure you're using the latest version compatible with your implementation.

### 3. Use Solana Explorer

Check transaction status on [Solana Explorer](https://explorer.solana.com/) to get more details about failed transactions.

### 4. Test with Minimal Examples

Isolate issues by creating minimal reproduction cases:

```rust
// Minimal swap example for testing
use solana_client::rpc_client::RpcClient;
use solana_sdk::{pubkey::Pubkey, signature::Keypair};
use saros_dlmm_sdk_rs::{state::LbPair, math::swap_math};
use std::str::FromStr;

fn test_swap() -> Result<(), Box<dyn std::error::Error>> {
    let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());
    let pool_address = Pubkey::from_str("POOL_ADDRESS")?;
    
    match LbPair::load(&rpc_client, &pool_address) {
        Ok(lb_pair) => {
            println!("Pool loaded successfully");
            
            let swap_quote = swap_math::get_swap_quote(&lb_pair, 1000000u64, true, 0.5)?;
            println!("Swap quote generated");
            
            // If we get here, the basic functionality works
            println!("Basic DLMM functionality working correctly");
            Ok(())
        },
        Err(err) => {
            eprintln!("Test failed: {}", err);
            Err(err)
        }
    }
}
```

## Getting Help

If you're still experiencing issues:

1. Check the [FAQ](./faq.md) for common questions
2. Review the [API Reference](./api/core.md) for detailed function documentation
3. Look at the [Examples](./examples/) for working code
4. File an issue on the SDK repository if you believe you've found a bug

## Related Resources

- [Developer Experience Analysis](./developer-experience.md)
- [API Reference](./api/core.md)
- [Examples](./examples/)
- [Tutorials](./tutorials/)
