# Frequently Asked Questions: saros-dlmm-sdk-rs

Common questions and answers about the Saros DLMM Rust SDK.

## Table of Contents

1. [General Questions](#general-questions)
2. [Installation and Setup](#installation-and-setup)
3. [Swap Operations](#swap-operations)
4. [Liquidity Management](#liquidity-management)
5. [Position Management](#position-management)
6. [Error Handling](#error-handling)
7. [Performance](#performance)
8. [Security](#security)
9. [Development](#development)
10. [Support and Updates](#support-and-updates)

## General Questions

### What is the Saros DLMM Rust SDK?

The Saros DLMM (Dynamic Liquidity Market Maker) Rust SDK is a library that allows developers to interact with Saros DLMM pools on the Solana blockchain. It provides functions for swapping tokens, managing liquidity positions, and querying pool information.

### What are the benefits of using DLMM over traditional AMMs?

DLMM offers several advantages:

1. **Lower Slippage**: Better pricing for large trades due to bin-based liquidity distribution
2. **Capital Efficiency**: More efficient use of liquidity compared to traditional AMMs
3. **Impermanent Loss Protection**: Curve strategies offer better protection against impermanent loss
4. **Flexible Strategies**: Multiple liquidity provision strategies for different risk profiles

### Which Rust version is required?

The SDK requires Rust 1.56 or higher. You can check your Rust version with:

```bash
rustc --version
```

### Which Solana version is supported?

The SDK is compatible with Solana v1.10 and higher. Check compatibility with your Solana dependencies in `Cargo.toml`.

## Installation and Setup

### How do I install the DLMM Rust SDK?

Add the following to your `Cargo.toml`:

```toml
[dependencies]
saros-dlmm-sdk-rs = "0.1"
solana-sdk = "1.0"
solana-client = "1.0"
```

Then run:

```bash
cargo build
```

### How do I set up a connection to Solana?

```rust
use solana_client::rpc_client::RpcClient;

// For devnet
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());

// For mainnet
let rpc_client = RpcClient::new("https://api.mainnet-beta.solana.com".to_string());
```

### How do I create a wallet for testing?

```rust
use solana_sdk::signature::{Keypair, Signer};

// Create a new keypair
let wallet = Keypair::new();

// Get the public key
let wallet_pubkey = wallet.pubkey();

println!("Wallet address: {}", wallet_pubkey);
```

## Swap Operations

### How do I perform a token swap?

```rust
use saros_dlmm_sdk_rs::{state::LbPair, math::swap_math};

// Load the pool
let lb_pair = LbPair::load(&rpc_client, &pool_address)?;

// Get swap quote
let amount_in = 1000000u64; // 1 token (assuming 6 decimals)
let swap_for_y = true; // Swapping X for Y
let slippage = 0.5; // 0.5% slippage tolerance

let swap_quote = swap_math::get_swap_quote(&lb_pair, amount_in, swap_for_y, slippage)?;

// Create swap instruction
let swap_ix = lb_pair.swap(
    &rpc_client,
    &wallet.pubkey(),
    amount_in,
    swap_quote.min_amount_out,
    swap_for_y,
)?;
```

### How do I handle slippage in swaps?

Slippage is handled by setting a minimum amount out based on the swap quote:

```rust
let swap_quote = swap_math::get_swap_quote(&lb_pair, amount_in, swap_for_y, slippage)?;

// Use min_amount_out to protect against slippage
let min_amount_out = swap_quote.min_amount_out;

let swap_ix = lb_pair.swap(
    &rpc_client,
    &wallet.pubkey(),
    amount_in,
    min_amount_out,
    swap_for_y,
)?;
```

## Liquidity Management

### How do I add liquidity to a pool?

```rust
use saros_dlmm_sdk_rs::{
    manager::liquidity_manager::LiquidityManager,
    strategy::StrategyType,
};

// Create liquidity manager
let liquidity_manager = LiquidityManager::new(lb_pair, wallet.pubkey());

// Add liquidity with spot strategy
let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    1000000u64, // amount_x
    2000000u64, // amount_y
    StrategyType::SpotImbalanced,
)?;
```

### What liquidity strategies are available?

The SDK provides several strategies:

1. `SpotBalanced`: Concentrated liquidity around current price, balanced
2. `SpotImbalanced`: Concentrated liquidity around current price, imbalanced
3. `CurveBalanced`: Curve-based liquidity, balanced
4. `CurveImbalanced`: Curve-based liquidity, imbalanced
5. `BidAskBalanced`: Bid-ask spread liquidity, balanced
6. `BidAskImbalanced`: Bid-ask spread liquidity, imbalanced

### How do I remove liquidity from a pool?

```rust
// Get user positions
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    // Remove all liquidity from position
    let remove_liquidity_ix = liquidity_manager.remove_liquidity(
        &rpc_client,
        &position.position_data.position_bin_data,
    )?;
}
```

## Position Management

### How do I query my positions?

```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

for (index, position) in positions.iter().enumerate() {
    println!("Position {}: {} X, {} Y", 
             index + 1, 
             position.total_x_amount,
             position.total_y_amount);
}
```

### How do I create a new position?

```rust
// Adding liquidity automatically creates a new position if none exists
let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    amount_x,
    amount_y,
    StrategyType::SpotImbalanced,
)?;
```

### How do I close a position?

```rust
// Remove all liquidity to close a position
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    let close_position_ix = liquidity_manager.remove_liquidity(
        &rpc_client,
        &position.position_data.position_bin_data,
    )?;
}
```

## Error Handling

### How do I handle common errors?

```rust
match dlmm_operation() {
    Ok(result) => {
        // Handle success
    },
    Err(err) => {
        if err.to_string().contains("insufficient") {
            eprintln!("Insufficient balance");
        } else if err.to_string().contains("slippage") {
            eprintln!("Slippage tolerance exceeded");
        } else {
            eprintln!("Operation failed: {}", err);
        }
    }
}
```

### What should I do if a transaction fails?

1. Check the error message for specific details
2. Verify wallet balances
3. Ensure sufficient SOL for transaction fees
4. Check if the pool is active
5. Review [Troubleshooting Guide](./troubleshooting.md) for specific solutions

## Performance

### How can I optimize performance?

1. **Cache pool data** when possible
2. **Batch operations** to reduce RPC calls
3. **Use connection pooling** for high-frequency operations
4. **Implement retry logic** for transient failures

```rust
// Example of caching pool data
use std::collections::HashMap;
use std::time::{Duration, Instant};

struct PoolCache {
    pools: HashMap<String, (LbPair, Instant)>,
    ttl: Duration,
}

impl PoolCache {
    fn get_or_load(&mut self, pool_address: &str, rpc_client: &RpcClient) -> Result<&LbPair, Box<dyn std::error::Error>> {
        if let Some((pool, timestamp)) = self.pools.get(pool_address) {
            if Instant::now() - *timestamp < self.ttl {
                return Ok(pool);
            }
        }
        
        let pool = LbPair::load(rpc_client, &Pubkey::from_str(pool_address)?)?;
        self.pools.insert(pool_address.to_string(), (pool, Instant::now()));
        Ok(&self.pools.get(pool_address).unwrap().0)
    }
}
```

## Security

### How do I securely manage private keys?

1. **Never hardcode private keys** in your source code
2. **Use environment variables** for key storage
3. **Consider hardware wallets** for production use
4. **Implement key rotation** for enhanced security

```rust
// Example of using environment variables
use std::env;

fn get_wallet_key() -> Result<Keypair, Box<dyn std::error::Error>> {
    let key_str = env::var("WALLET_PRIVATE_KEY")?;
    let key_bytes: Vec<u8> = serde_json::from_str(&key_str)?;
    let keypair = Keypair::from_bytes(&key_bytes)?;
    Ok(keypair)
}
```

### How do I verify transaction details before signing?

```rust
// Always review transaction details before signing
println!("Transaction details:");
println!("  Instruction count: {}", transaction.message.instructions.len());
println!("  Recent blockhash: {}", transaction.message.recent_blockhash);

// Review each instruction
for (index, instruction) in transaction.message.instructions.iter().enumerate() {
    println!("  Instruction {}: {:?}", index, instruction);
}

// Only sign after verification
transaction.sign(&[&wallet], recent_blockhash);
```

## Development

### How do I test my implementation?

1. **Use devnet** for initial testing
2. **Create unit tests** for critical functions
3. **Use mock data** where possible
4. **Test edge cases** thoroughly

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_swap_quote_calculation() {
        // Create mock pool data
        let lb_pair = create_mock_lb_pair();
        
        // Test swap quote calculation
        let quote = swap_math::get_swap_quote(&lb_pair, 1000000u64, true, 0.5).unwrap();
        
        // Verify results
        assert!(quote.amount_out > 0);
        assert!(quote.price_impact >= 0.0);
    }
}
```

### How do I debug issues?

1. **Enable detailed logging** in your application
2. **Use the Solana Explorer** to check transaction status
3. **Review the [Troubleshooting Guide](./troubleshooting.md)**
4. **Check RPC provider status** if experiencing connectivity issues

## Support and Updates

### How do I get help with issues?

1. **Review the documentation** first
2. **Check existing issues** on the GitHub repository
3. **File a new issue** with detailed information if needed
4. **Join the Saros community** for additional support

### How do I stay updated with SDK changes?

1. **Watch the GitHub repository** for releases
2. **Subscribe to the Saros newsletter** for updates
3. **Join the Discord community** for announcements
4. **Check the CHANGELOG** for breaking changes

### How do I update the SDK?

Update your `Cargo.toml` with the latest version:

```toml
[dependencies]
saros-dlmm-sdk-rs = "0.2" # Updated version
```

Then run:

```bash
cargo update
```

## Related Resources

- [Quick Start Guide](./quick-start.md)
- [Tutorials](./tutorials/)
- [Examples](./examples/)
- [API Reference](./api/)
- [Troubleshooting Guide](./troubleshooting.md)
