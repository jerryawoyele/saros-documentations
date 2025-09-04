# Quick Start Guide: saros-dlmm-sdk-rs

Get up and running with the Saros DLMM Rust SDK in minutes.

## Prerequisites

- Rust 1.60 or higher
- Solana CLI tools
- Basic knowledge of Rust and Solana development

## Installation

Add the following to your `Cargo.toml`:

```toml
[dependencies]
saros-dlmm-sdk-rs = "0.1"
solana-sdk = "1.0"
solana-client = "1.0"
```

## Setup

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{pubkey::Pubkey, signature::Keypair};
use saros_dlmm_sdk_rs::{state::LbPair, manager::liquidity_manager::LiquidityManager};
use std::str::FromStr;

// Initialize connection to Solana
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());

// Initialize wallet (for demonstration purposes)
let wallet = Keypair::new();
```

## Basic Usage

### 1. Loading a DLMM Pool

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::pubkey::Pubkey;
use saros_dlmm_sdk_rs::state::LbPair;
use std::str::FromStr;

// Initialize connection
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());

// Load DLMM pool
let pool_address = Pubkey::from_str("POOL_ADDRESS_HERE").unwrap();
let lb_pair = LbPair::load(&rpc_client, &pool_address)?;

println!("Pool loaded successfully");
println!("Pool address: {}", lb_pair.pubkey);
println!("Active bin ID: {}", lb_pair.active_bin_id);
println!("Total bins: {}", lb_pair.bins.len());
```

### 2. Performing a Simple Swap

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{pubkey::Pubkey, signature::Keypair, transaction::Transaction};
use saros_dlmm_sdk_rs::{state::LbPair, math::swap_math};
use std::str::FromStr;

// Initialize connection
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());
let wallet = Keypair::new();

// Load DLMM pool
let pool_address = Pubkey::from_str("POOL_ADDRESS_HERE").unwrap();
let lb_pair = LbPair::load(&rpc_client, &pool_address)?;

// Get swap quote
let amount_in = 1000000u64; // 1 token (assuming 6 decimals)
let swap_for_y = true; // Swapping X for Y
let slippage = 0.5; // 0.5% slippage tolerance

let swap_quote = swap_math::get_swap_quote(&lb_pair, amount_in, swap_for_y, slippage)?;

println!("Amount In: {}", swap_quote.amount_in);
println!("Amount Out: {}", swap_quote.amount_out);
println!("Min Amount Out: {}", swap_quote.min_amount_out);
println!("Price Impact: {:.4}%", swap_quote.price_impact);

// Prepare swap transaction
let swap_ix = lb_pair.swap(
    &rpc_client,
    &wallet.pubkey(),
    amount_in,
    swap_quote.min_amount_out,
    swap_for_y,
)?;

let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut swap_tx = Transaction::new_with_payer(
    &[swap_ix],
    Some(&wallet.pubkey()),
);

swap_tx.sign(&[&wallet], recent_blockhash);
let swap_signature = rpc_client.send_and_confirm_transaction(&swap_tx)?;

println!("Swap transaction confirmed: {}", swap_signature);
```

### 3. Adding Liquidity

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::{pubkey::Pubkey, signature::Keypair, transaction::Transaction};
use saros_dlmm_sdk_rs::{state::LbPair, manager::liquidity_manager::LiquidityManager, strategy::StrategyType};
use std::str::FromStr;

// Initialize connection
let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());
let wallet = Keypair::new();

// Load DLMM pool
let pool_address = Pubkey::from_str("POOL_ADDRESS_HERE").unwrap();
let lb_pair = LbPair::load(&rpc_client, &pool_address)?;

// Create liquidity manager
let liquidity_manager = LiquidityManager::new(lb_pair, wallet.pubkey());

// Add liquidity using spot strategy
let amount_x = 1000000u64; // 1 token X
let amount_y = 2000000u64; // 2 tokens Y

let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    amount_x,
    amount_y,
    StrategyType::SpotImbalanced,
)?;

let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut liquidity_tx = Transaction::new_with_payer(
    &[add_liquidity_ix],
    Some(&wallet.pubkey()),
);

liquidity_tx.sign(&[&wallet], recent_blockhash);
let liquidity_signature = rpc_client.send_and_confirm_transaction(&liquidity_tx)?;

println!("Liquidity transaction confirmed: {}", liquidity_signature);
```

## Next Steps

- Explore [Swap Tutorial](./tutorials/swap.md) for detailed swap operations
- Check out [Liquidity Provision](./tutorials/liquidity.md) for liquidity management
- Review [Staking Tutorial](./tutorials/staking.md) for staking operations

## Need Help?

- Visit our [Troubleshooting Guide](./troubleshooting.md)
- Check our [FAQ](./faq.md)
- Review the [API Reference](./api/) for detailed function documentation
