# Liquidity Provision Tutorial: saros-dlmm-sdk-rs

Learn how to add and manage liquidity in Saros DLMM pools using the Rust SDK.

## Overview

This tutorial will guide you through providing liquidity to Saros DLMM pools using the Rust SDK. You'll learn how to add liquidity using different strategies, manage positions, and understand the concepts of bin-based liquidity provision.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- Rust development environment set up
- Solana CLI tools installed
- Understanding of DLMM concepts

## Step-by-Step Guide

### Step 1: Set Up Dependencies

Add the necessary dependencies to your `Cargo.toml`:

```toml
[dependencies]
saros-dlmm-sdk-rs = "0.1"
solana-sdk = "1.0"
solana-client = "1.0"
```

### Step 2: Initialize Connection and Wallet

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{
    pubkey::Pubkey,
    signature::{Keypair, Signer},
};
use saros_dlmm_sdk_rs::{
    state::LbPair,
    manager::liquidity_manager::LiquidityManager,
};
use std::str::FromStr;

// Initialize connection
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet
let wallet = Keypair::new();
```

### Step 3: Load DLMM Pool

```rust
// Define pool address
let pool_address = Pubkey::from_str("POOL_ADDRESS").unwrap();

// Load DLMM pool
let lb_pair = LbPair::load(&rpc_client, &pool_address)?;

println!("Pool loaded: {}", lb_pair.pubkey);
println!("Active bin ID: {}", lb_pair.active_bin_id);
println!("Bins count: {}", lb_pair.bins.len());
```

### Step 4: Add Liquidity with Spot Strategy

```rust
// Define liquidity parameters
let amount_x = 1000000u64; // Amount of token X
let amount_y = 2000000u64; // Amount of token Y

// Create liquidity manager
let liquidity_manager = LiquidityManager::new(
    lb_pair,
    wallet.pubkey(),
);

// Add liquidity using spot strategy
let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    amount_x,
    amount_y,
    saros_dlmm_sdk_rs::strategy::StrategyType::SpotImbalanced,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[add_liquidity_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Liquidity addition transaction confirmed: {}", signature);
```

### Step 5: Add Liquidity with Curve Strategy

```rust
// Add liquidity using curve strategy for better impermanent loss protection
let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    amount_x,
    amount_y,
    saros_dlmm_sdk_rs::strategy::StrategyType::CurveImbalanced,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[add_liquidity_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Curve liquidity addition transaction confirmed: {}", signature);
```

### Step 6: Remove Liquidity

```rust
// To remove liquidity, you need to specify the position
// First, get user positions
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0]; // Get first position
    
    // Remove liquidity from position
    let remove_liquidity_ix = liquidity_manager.remove_liquidity(
        &rpc_client,
        &position.position_bin_data,
    )?;
    
    // Create and sign transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
        &[remove_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    
    // Send transaction
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
    println!("Liquidity removal transaction confirmed: {}", signature);
}
```

## Complete Example

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{
    pubkey::Pubkey,
    signature::{Keypair, Signer},
    transaction::Transaction,
};
use saros_dlmm_sdk_rs::{
    state::LbPair,
    manager::liquidity_manager::LiquidityManager,
    strategy::StrategyType,
};
use std::str::FromStr;

fn manage_dlmm_liquidity() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize connection
    let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());
    
    // Initialize wallet
    let wallet = Keypair::new();
    
    // Load DLMM pool
    println!("Loading DLMM pool...");
    let pool_address = Pubkey::from_str("POOL_ADDRESS")?;
    let lb_pair = LbPair::load(&rpc_client, &pool_address)?;
    
    println!("Pool loaded successfully");
    println!("Pool address: {}", lb_pair.pubkey);
    println!("Active bin ID: {}", lb_pair.active_bin_id);
    println!("Total bins: {}", lb_pair.bins.len());
    
    // Create liquidity manager
    let liquidity_manager = LiquidityManager::new(
        lb_pair,
        wallet.pubkey(),
    );
    
    // Define liquidity parameters
    let amount_x = 1000000u64; // 1 token X
    let amount_y = 2000000u64; // 2 tokens Y
    
    // Add liquidity using spot strategy
    println!("Adding liquidity with spot strategy...");
    let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
        &rpc_client,
        amount_x,
        amount_y,
        StrategyType::SpotImbalanced,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut add_liquidity_tx = Transaction::new_with_payer(
        &[add_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    add_liquidity_tx.sign(&[&wallet], recent_blockhash);
    let add_liquidity_signature = rpc_client.send_and_confirm_transaction(&add_liquidity_tx)?;
    println!("Spot liquidity addition confirmed: {}", add_liquidity_signature);
    
    // Add liquidity using curve strategy
    println!("Adding liquidity with curve strategy...");
    let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
        &rpc_client,
        amount_x,
        amount_y,
        StrategyType::CurveImbalanced,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut add_liquidity_tx = Transaction::new_with_payer(
        &[add_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    add_liquidity_tx.sign(&[&wallet], recent_blockhash);
    let add_liquidity_signature = rpc_client.send_and_confirm_transaction(&add_liquidity_tx)?;
    println!("Curve liquidity addition confirmed: {}", add_liquidity_signature);
    
    // Get user positions
    println!("Fetching user positions...");
    let positions = liquidity_manager.get_user_positions(&rpc_client)?;
    
    println!("User positions found: {}", positions.len());
    
    if !positions.is_empty() {
        let first_position = &positions[0];
        println!("First position details:");
        println!("  Total X Amount: {}", first_position.total_x_amount);
        println!("  Total Y Amount: {}", first_position.total_y_amount);
        println!("  Position Count: {}", first_position.position_data.position_bin_data.len());
        
        // Remove liquidity from first position (partial removal)
        println!("Removing partial liquidity from first position...");
        
        // For demonstration, we'll remove from just the first bin
        if !first_position.position_data.position_bin_data.is_empty() {
            let first_bin_data = &first_position.position_data.position_bin_data[0];
            let remove_bin_data = vec![first_bin_data.clone()]; // Simplified for example
            
            let remove_liquidity_ix = liquidity_manager.remove_liquidity(
                &rpc_client,
                &remove_bin_data,
            )?;
            
            let recent_blockhash = rpc_client.get_latest_blockhash()?;
            let mut remove_liquidity_tx = Transaction::new_with_payer(
                &[remove_liquidity_ix],
                Some(&wallet.pubkey()),
            );
            
            remove_liquidity_tx.sign(&[&wallet], recent_blockhash);
            let remove_liquidity_signature = rpc_client.send_and_confirm_transaction(&remove_liquidity_tx)?;
            println!("Remove liquidity transaction confirmed: {}", remove_liquidity_signature);
        }
    }
    
    Ok(())
}

fn main() {
    if let Err(err) = manage_dlmm_liquidity() {
        eprintln!("DLMM liquidity management failed: {}", err);
    }
}
```

## Understanding DLMM Liquidity Strategies

DLMM offers several liquidity provision strategies:

1. **Spot Strategy**: Concentrates liquidity around the current active bin
2. **Curve Strategy**: Distributes liquidity across a curve for better impermanent loss protection
3. **Bid-Ask Strategy**: Places liquidity on both sides of the current price
4. **Imbalanced Strategies**: Allow providing liquidity with only one token

## Best Practices

1. **Choose the right strategy** based on your risk tolerance and market outlook
2. **Monitor your positions** regularly to adjust as market conditions change
3. **Understand fee distribution** and how it affects your returns
4. **Use devnet for testing** before providing liquidity on mainnet

## Common Issues and Solutions

### Insufficient Token Balance

Ensure you have sufficient balances of both tokens before adding liquidity:
```rust
let token_x_account = get_associated_token_address(&wallet.pubkey(), &token_x_mint);
let token_y_account = get_associated_token_address(&wallet.pubkey(), &token_y_mint);

let token_x_balance = rpc_client.get_token_account_balance(&token_x_account)?;
let token_y_balance = rpc_client.get_token_account_balance(&token_y_account)?;

if token_x_balance.ui_amount.unwrap_or(0.0) < (amount_x as f64 / 10f64.powi(token_x_decimals)) ||
   token_y_balance.ui_amount.unwrap_or(0.0) < (amount_y as f64 / 10f64.powi(token_y_decimals)) {
    return Err("Insufficient token balances".into());
}
```

### Position Not Found

When removing liquidity, ensure the position exists:
```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;
if positions.is_empty() {
    return Err("No positions found for this user".into());
}
```

### Transaction Size Limits

Large liquidity operations may exceed transaction size limits:
1. Split operations into multiple transactions
2. Use smaller amounts
3. Consider using the SDK's batch operations

## Next Steps

- Learn about [Swap Operations](./swap.md)
- Review the [API Reference](../api/liquidity.md) for detailed function documentation
- Explore [Position Management](../api/position.md)
