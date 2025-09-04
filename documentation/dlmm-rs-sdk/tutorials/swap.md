# Swap Tutorial: saros-dlmm-sdk-rs

Learn how to perform token swaps using the Saros DLMM Rust SDK.

## Overview

This tutorial will guide you through performing token swaps in Saros DLMM pools using the Rust SDK. You'll learn how to get swap quotes, execute swaps, and understand the concepts of bin-based swapping.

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
    math::swap_math,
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
println!("Token X: {}", lb_pair.token_x_mint);
println!("Token Y: {}", lb_pair.token_y_mint);
```

### Step 4: Get Swap Quote

```rust
// Define swap parameters
let amount_in = 1000000u64; // Amount of input tokens
let slippage = 0.5; // 0.5% slippage tolerance
let swap_for_y = true; // true if swapping token X for Y

// Get swap quote
let swap_quote = swap_math::get_swap_quote(
    &lb_pair,
    amount_in,
    swap_for_y,
    slippage,
)?;

println!("Swap Quote:");
println!("  Amount In: {}", swap_quote.amount_in);
println!("  Amount Out: {}", swap_quote.amount_out);
println!("  Minimum Amount Out: {}", swap_quote.min_amount_out);
println!("  Price Impact: {:.4}%", swap_quote.price_impact);
```

### Step 5: Execute Swap

```rust
// Prepare swap instruction
let swap_ix = saros_dlmm_sdk_rs::instruction::create_swap_instruction(
    &wallet.pubkey(),
    &pool_address,
    amount_in,
    swap_quote.min_amount_out,
    swap_for_y,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[swap_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Swap transaction confirmed: {}", signature);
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
    math::swap_math,
    instruction,
};
use std::str::FromStr;

fn perform_dlmm_swap() -> Result<(), Box<dyn std::error::Error>> {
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
    println!("Token X: {}", lb_pair.token_x_mint);
    println!("Token Y: {}", lb_pair.token_y_mint);
    println!("Active bin ID: {}", lb_pair.active_bin_id);
    
    // Define swap parameters
    let amount_in = 1000000u64; // 1 token (assuming 6 decimals)
    let slippage = 0.5; // 0.5% slippage tolerance
    let swap_for_y = true; // true if swapping token X for Y
    
    // Get swap quote
    println!("Getting swap quote...");
    let swap_quote = swap_math::get_swap_quote(
        &lb_pair,
        amount_in,
        swap_for_y,
        slippage,
    )?;
    
    println!("Swap Quote:");
    println!("  Amount In: {}", swap_quote.amount_in);
    println!("  Amount Out: {}", swap_quote.amount_out);
    println!("  Minimum Amount Out: {}", swap_quote.min_amount_out);
    println!("  Price Impact: {:.4}%", swap_quote.price_impact);
    
    // Prepare swap instruction
    println!("Preparing swap transaction...");
    let swap_ix = instruction::create_swap_instruction(
        &wallet.pubkey(),
        &pool_address,
        amount_in,
        swap_quote.min_amount_out,
        swap_for_y,
    )?;
    
    // Create and sign transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut swap_tx = Transaction::new_with_payer(
        &[swap_ix],
        Some(&wallet.pubkey()),
    );
    
    swap_tx.sign(&[&wallet], recent_blockhash);
    
    // Send transaction
    let signature = rpc_client.send_and_confirm_transaction(&swap_tx)?;
    println!("Swap transaction confirmed: {}", signature);
    
    Ok(())
}

fn main() {
    if let Err(err) = perform_dlmm_swap() {
        eprintln!("DLMM swap failed: {}", err);
    }
}
```

## Understanding Swap Concepts

### Price Impact

Price impact is the difference between the market price and the price you actually get due to your trade size. In DLMM, this is calculated based on the bins your trade crosses.

### Slippage Tolerance

Slippage tolerance protects you from getting a worse price than expected. The minimum amount out is calculated as:

```
min_amount_out = amount_out * (1 - slippage_tolerance)
```

### Bin Crossing

DLMM swaps cross bins from the active bin toward the target price. The more bins crossed, the higher the price impact.

## Best Practices

1. **Check Price Impact**: Always check the price impact before executing large swaps
2. **Use Appropriate Slippage**: Use higher slippage for volatile pairs or large trades
3. **Split Large Trades**: Consider splitting large trades into multiple smaller ones
4. **Verify Pool Liquidity**: Ensure the pool has sufficient liquidity for your trade size

## Common Issues and Solutions

### High Price Impact

If you see high price impact:

1. Check if the pool has sufficient liquidity
2. Consider splitting the trade
3. Try trading during high liquidity periods

```rust
if swap_quote.price_impact > 5.0 {
    println!("Warning: High price impact detected ({}%)", swap_quote.price_impact);
    println!("Consider splitting this trade or using a more liquid pool");
}
```

### Slippage Error

If your transaction fails due to slippage:

1. Increase slippage tolerance
2. Try again with a fresh quote
3. Reduce trade size

```rust
// Retry with higher slippage
let higher_slippage = slippage * 2.0;
let new_swap_quote = swap_math::get_swap_quote(
    &lb_pair,
    amount_in,
    swap_for_y,
    higher_slippage,
)?;
```

### Insufficient Balance

Ensure you have sufficient input tokens and SOL for fees:

```rust
let token_account = if swap_for_y {
    get_associated_token_address(&wallet.pubkey(), &lb_pair.token_x_mint)
} else {
    get_associated_token_address(&wallet.pubkey(), &lb_pair.token_y_mint)
};

let balance = rpc_client.get_token_account_balance(&token_account)?;

if balance.ui_amount.unwrap_or(0.0) < (amount_in as f64 / 10f64.powi(decimals)) {
    return Err("Insufficient token balance".into());
}
```

## Next Steps

- Learn about [Liquidity Provision](./liquidity.md)
- Review the [API Reference](../api/swap.md) for detailed function documentation
- Explore [Fee Management](../api/fee.md)
