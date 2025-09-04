# Liquidity Management Example: saros-dlmm-sdk-rs

This example demonstrates how to add and manage liquidity in Saros DLMM pools using different strategies with the Rust SDK.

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
    manager::liquidity_manager::LiquidityManager,
    strategy::StrategyType,
};
use std::str::FromStr;

// Configuration
const RPC_ENDPOINT: &str = "https://api.devnet.solana.com";
const POOL_ADDRESS: &str = "POOL_ADDRESS_HERE";

fn manage_dlmm_liquidity() -> Result<(), Box<dyn std::error::Error>> {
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
    println!("Active bin ID: {}", lb_pair.active_bin_id);
    println!("Total bins: {}", lb_pair.bins.len());
    
    // Create liquidity manager
    let liquidity_manager = LiquidityManager::new(
        lb_pair,
        wallet.pubkey(),
    );
    
    // Define liquidity parameters
    let amount_x = 1000000u64; // 1 token X (assuming 6 decimals)
    let amount_y = 2000000u64; // 2 tokens Y (assuming 6 decimals)
    
    // Add liquidity using spot strategy
    println!("Adding liquidity with spot strategy...");
    let spot_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
        &rpc_client,
        amount_x,
        amount_y,
        StrategyType::SpotImbalanced,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut spot_liquidity_tx = Transaction::new_with_payer(
        &[spot_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    spot_liquidity_tx.sign(&[&wallet], recent_blockhash);
    let spot_liquidity_signature = rpc_client.send_and_confirm_transaction(&spot_liquidity_tx)?;
    println!("Spot liquidity transaction confirmed: {}", spot_liquidity_signature);
    
    // Add liquidity using curve strategy
    println!("Adding liquidity with curve strategy...");
    let curve_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
        &rpc_client,
        amount_x,
        amount_y,
        StrategyType::CurveImbalanced,
    )?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut curve_liquidity_tx = Transaction::new_with_payer(
        &[curve_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    curve_liquidity_tx.sign(&[&wallet], recent_blockhash);
    let curve_liquidity_signature = rpc_client.send_and_confirm_transaction(&curve_liquidity_tx)?;
    println!("Curve liquidity transaction confirmed: {}", curve_liquidity_signature);
    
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

## Cargo.toml

```toml
[package]
name = "dlmm-liquidity-example"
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
   cargo new dlmm-liquidity-example
   cd dlmm-liquidity-example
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
Active bin ID: 123456
Total bins: 45
Adding liquidity with spot strategy...
Spot liquidity transaction confirmed: TRANSACTION_SIGNATURE_1
Adding liquidity with curve strategy...
Curve liquidity transaction confirmed: TRANSACTION_SIGNATURE_2
Fetching user positions...
User positions found: 2
First position details:
  Total X Amount: 1000000
  Total Y Amount: 2000000
  Position Count: 3
Removing partial liquidity from first position...
Remove liquidity transaction confirmed: TRANSACTION_SIGNATURE_3
```

## Key Points

1. **Strategy Types**: DLMM supports different liquidity provision strategies (Spot, Curve, etc.) for different risk profiles.

2. **u64 Usage**: All token amounts are handled as u64 for precision in Rust.

3. **Position Management**: Users can have multiple positions and manage them individually.

4. **Partial Removal**: Liquidity can be removed partially from specific bins.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [API Reference: Liquidity Functions](../api/liquidity.md)
