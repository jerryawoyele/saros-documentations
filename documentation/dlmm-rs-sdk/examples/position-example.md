# Position Management Example: saros-dlmm-sdk-rs

This example demonstrates how to manage positions in Saros DLMM pools, including creating, querying, and closing positions with the Rust SDK.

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

fn manage_dlmm_positions() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize connection
    let rpc_client = RpcClient::new(RPC_ENDPOINT.to_string());
    
    // Initialize wallet (in practice, use a wallet adapter)
    let wallet = Keypair::new();
    
    // Load DLMM pool
    println!("Loading DLMM pool...");
    let pool_address = Pubkey::from_str(POOL_ADDRESS)?;
    let lb_pair = LbPair::load(&rpc_client, &pool_address)?;
    
    println!("Pool loaded successfully");
    
    // Create liquidity manager
    let liquidity_manager = LiquidityManager::new(
        lb_pair,
        wallet.pubkey(),
    );
    
    // Get existing positions for the user
    println!("Fetching user positions...");
    let existing_positions = liquidity_manager.get_user_positions(&rpc_client)?;
    
    println!("Existing positions: {}", existing_positions.len());
    
    // Display details of existing positions
    for (index, position) in existing_positions.iter().enumerate() {
        println!("Position {}:", index + 1);
        println!("  Total X Amount: {}", position.total_x_amount);
        println!("  Total Y Amount: {}", position.total_y_amount);
        println!("  Position Count: {}", position.position_data.position_bin_data.len());
        println!("  Upper Bin ID: {}", position.position_data.upper_bin_id);
        println!("  Lower Bin ID: {}", position.position_data.lower_bin_id);
    }
    
    // Create a new position if none exist
    if existing_positions.is_empty() {
        println!("No existing positions found. Creating a new position...");
        
        let amount_x = 500000u64; // 0.5 token X
        let amount_y = 1000000u64; // 1 token Y
        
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
        println!("New position creation transaction confirmed: {}", add_liquidity_signature);
    }
    
    // Get position information
    println!("Getting detailed position information...");
    let position_info = liquidity_manager.get_user_positions(&rpc_client)?;
    
    println!("Position information retrieved: {}", position_info.len());
    
    // Calculate position value
    if !position_info.is_empty() {
        let first_position = &position_info[0];
        
        println!("First position value calculation:");
        println!("  X Amount: {}", first_position.total_x_amount);
        println!("  Y Amount: {}", first_position.total_y_amount);
        
        // Get current price for value calculation
        let current_price = liquidity_manager.get_price_of_bin_by_bin_id(lb_pair.active_bin_id);
        println!("  Current Price: {:.8}", current_price);
        
        // Calculate approximate position value in token Y
        let position_value_in_y = (first_position.total_x_amount as f64 * current_price + first_position.total_y_amount as f64) as u64;
        println!("  Approximate Position Value (Y): {}", position_value_in_y);
    }
    
    // Close a position (remove all liquidity)
    if !existing_positions.is_empty() {
        println!("Closing first position...");
        
        let first_position = &existing_positions[0];
        
        // Remove all liquidity from position
        let remove_liquidity_ix = liquidity_manager.remove_liquidity(
            &rpc_client,
            &first_position.position_data.position_bin_data,
        )?;
        
        let recent_blockhash = rpc_client.get_latest_blockhash()?;
        let mut remove_liquidity_tx = Transaction::new_with_payer(
            &[remove_liquidity_ix],
            Some(&wallet.pubkey()),
        );
        
        remove_liquidity_tx.sign(&[&wallet], recent_blockhash);
        let remove_liquidity_signature = rpc_client.send_and_confirm_transaction(&remove_liquidity_tx)?;
        println!("Position closure transaction confirmed: {}", remove_liquidity_signature);
    }
    
    Ok(())
}

fn main() {
    if let Err(err) = manage_dlmm_positions() {
        eprintln!("DLMM position management failed: {}", err);
    }
}
```

## Cargo.toml

```toml
[package]
name = "dlmm-position-example"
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
   cargo new dlmm-position-example
   cd dlmm-position-example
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
Fetching user positions...
Existing positions: 1
Position 1:
  Total X Amount: 500000
  Total Y Amount: 1000000
  Position Count: 2
  Upper Bin ID: 123458
  Lower Bin ID: 123454
Getting detailed position information...
Position information retrieved: 1
First position value calculation:
  X Amount: 500000
  Y Amount: 1000000
  Current Price: 2.00000000
  Approximate Position Value (Y): 2000000
Closing first position...
Position closure transaction confirmed: TRANSACTION_SIGNATURE
```

## Key Points

1. **Position Querying**: Users can query their positions across all pools or specific pools.

2. **Position Details**: Each position contains detailed information about bin distribution and token amounts.

3. **Value Calculation**: Position value can be estimated using current pool prices.

4. **Position Closure**: Positions can be fully closed by removing all liquidity.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [API Reference: Position Functions](../api/position.md)
