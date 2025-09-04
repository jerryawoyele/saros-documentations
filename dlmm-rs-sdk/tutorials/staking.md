# Staking Tutorial: saros-dlmm-sdk-rs

Learn how to stake LP tokens and manage rewards using the Saros DLMM Rust SDK.

## Overview

This tutorial will guide you through staking LP tokens in Saros DLMM pools and managing rewards. You'll learn how to stake tokens, claim rewards, and unstake tokens.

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
println!("Token X: {}", lb_pair.token_x_mint);
println!("Token Y: {}", lb_pair.token_y_mint);
```

### Step 4: Stake LP Tokens

```rust
// To stake LP tokens, you first need to have a position
// This example assumes you already have LP tokens to stake

// Define staking parameters
let stake_amount = 1000000u64; // Amount of LP tokens to stake

// Prepare staking instruction
let stake_ix = saros_dlmm_sdk_rs::instruction::create_stake_instruction(
    &wallet.pubkey(),
    &pool_address,
    stake_amount,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[stake_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Staking transaction confirmed: {}", signature);
```

### Step 5: Claim Rewards

```rust
// Claim accumulated rewards
let claim_ix = saros_dlmm_sdk_rs::instruction::create_claim_reward_instruction(
    &wallet.pubkey(),
    &pool_address,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[claim_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Reward claim transaction confirmed: {}", signature);
```

### Step 6: Unstake LP Tokens

```rust
// Unstake LP tokens
let unstake_amount = 500000u64; // Amount to unstake

let unstake_ix = saros_dlmm_sdk_rs::instruction::create_unstake_instruction(
    &wallet.pubkey(),
    &pool_address,
    unstake_amount,
)?;

// Create and sign transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = solana_sdk::transaction::Transaction::new_with_payer(
    &[unstake_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);

// Send transaction
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
println!("Unstaking transaction confirmed: {}", signature);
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
    instruction,
};
use std::str::FromStr;

fn manage_dlmm_staking() -> Result<(), Box<dyn std::error::Error>> {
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
    
    // Stake LP tokens
    println!("Staking LP tokens...");
    let stake_amount = 1000000u64;
    
    let stake_ix = instruction::create_stake_instruction(
        &wallet.pubkey(),
        &pool_address,
        stake_amount,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut stake_tx = Transaction::new_with_payer(
        &[stake_ix],
        Some(&wallet.pubkey()),
    );
    
    stake_tx.sign(&[&wallet], recent_blockhash);
    let stake_signature = rpc_client.send_and_confirm_transaction(&stake_tx)?;
    println!("Staking transaction confirmed: {}", stake_signature);
    
    // Claim rewards
    println!("Claiming rewards...");
    let claim_ix = instruction::create_claim_reward_instruction(
        &wallet.pubkey(),
        &pool_address,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut claim_tx = Transaction::new_with_payer(
        &[claim_ix],
        Some(&wallet.pubkey()),
    );
    
    claim_tx.sign(&[&wallet], recent_blockhash);
    let claim_signature = rpc_client.send_and_confirm_transaction(&claim_tx)?;
    println!("Reward claim transaction confirmed: {}", claim_signature);
    
    // Unstake LP tokens
    println!("Unstaking LP tokens...");
    let unstake_amount = 500000u64;
    
    let unstake_ix = instruction::create_unstake_instruction(
        &wallet.pubkey(),
        &pool_address,
        unstake_amount,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut unstake_tx = Transaction::new_with_payer(
        &[unstake_ix],
        Some(&wallet.pubkey()),
    );
    
    unstake_tx.sign(&[&wallet], recent_blockhash);
    let unstake_signature = rpc_client.send_and_confirm_transaction(&unstake_tx)?;
    println!("Unstaking transaction confirmed: {}", unstake_signature);
    
    Ok(())
}

fn main() {
    if let Err(err) = manage_dlmm_staking() {
        eprintln!("DLMM staking management failed: {}", err);
    }
}
```

## Understanding Staking Rewards

DLMM staking rewards work as follows:

1. **Reward Distribution**: Rewards are distributed based on the amount of LP tokens staked
2. **Reward Tokens**: Rewards can be in various tokens depending on the pool configuration
3. **Accrual**: Rewards accrue over time while tokens are staked
4. **Claiming**: Rewards must be claimed manually by the user

## Best Practices

1. **Monitor Reward Rates**: Keep track of reward rates to maximize returns
2. **Claim Regularly**: Claim rewards regularly to avoid missing out on compounding
3. **Diversify Staking**: Consider staking in multiple pools to spread risk
4. **Understand Lockup Periods**: Some pools may have lockup periods for staked tokens

## Common Issues and Solutions

### Transaction Fails with "Insufficient Balance"

Ensure you have sufficient LP tokens and SOL for transaction fees:
```rust
let lp_token_account = get_associated_token_address(&wallet.pubkey(), &lp_token_mint);
let lp_balance = rpc_client.get_token_account_balance(&lp_token_account)?;

if lp_balance.ui_amount.unwrap_or(0.0) < (stake_amount as f64 / 10f64.powi(decimals)) {
    return Err("Insufficient LP token balance".into());
}
```

### Reward Claim Fails

Verify that you have rewards to claim:
```rust
let reward_info = get_staker_reward_info(&rpc_client, &wallet.pubkey(), &pool_address)?;
if reward_info.pending_reward == 0 {
    println!("No rewards available to claim");
}
```

## Next Steps

- Learn about [Liquidity Provision](./liquidity.md)
- Review the [API Reference](../api/stake.md) for detailed function documentation
- Explore [Position Management](../api/position.md)
