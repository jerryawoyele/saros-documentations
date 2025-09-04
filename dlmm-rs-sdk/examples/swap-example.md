# Basic Swap Example: saros-dlmm-sdk-rs

This example demonstrates how to perform a basic token swap using the Saros DLMM Rust SDK.

## Code Example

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

// Configuration
const RPC_ENDPOINT: &str = "https://api.devnet.solana.com";
const POOL_ADDRESS: &str = "POOL_ADDRESS_HERE";

fn perform_basic_dlmm_swap() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize connection
    let rpc_client = RpcClient::new(RPC_ENDPOINT.to_string());
    
    // Initialize wallet (in practice, use a wallet adapter)
    let wallet = Keypair::new();
    
    // Load DLMM pool
    println!("Loading DLMM pool...");
    let pool_address = Pubkey::from_str(POOL_ADDRESS)?;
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
    if let Err(err) = perform_basic_dlmm_swap() {
        eprintln!("DLMM swap failed: {}", err);
    }
}
```

## Cargo.toml

```toml
[package]
name = "dlmm-swap-example"
version = "0.1.0"
edition = "2021"

[dependencies]
saros-dlmm-sdk-rs = "0.1"
solana-sdk = "1.0"
solana-client = "1.0"
```

## How to Run

1. Create a new Rust project:
   ```bash
   cargo new dlmm-swap-example
   cd dlmm-swap-example
   ```

2. Add dependencies to `Cargo.toml` as shown above

3. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address

4. Replace the example code in `src/main.rs` with the code above

5. Run the example:
   ```bash
   cargo run
   ```

## Expected Output

When run successfully, the example will output:

```
Loading DLMM pool...
Pool loaded successfully
Pool address: ACTUAL_POOL_ADDRESS
Token X: TOKEN_X_MINT
Token Y: TOKEN_Y_MINT
Active bin ID: 123456
Getting swap quote...
Swap Quote:
  Amount In: 1000000
  Amount Out: 995000
  Minimum Amount Out: 990025
  Price Impact: 0.1234%
Preparing swap transaction...
Swap transaction confirmed: TRANSACTION_SIGNATURE
```

## Key Points

1. **u64 Usage**: DLMM SDK uses u64 for token amounts in Rust.

2. **Slippage Tolerance**: The example uses 0.5% slippage tolerance to protect against price changes.

3. **Price Impact**: DLMM provides price impact information to help users understand the cost of their trades.

4. **Transaction Preparation**: The example shows how to prepare and send transactions.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [API Reference: Swap Functions](../api/swap.md)
