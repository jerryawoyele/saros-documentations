# Staking Example: saros-dlmm-sdk-rs

This example demonstrates how to stake LP tokens, claim rewards, and unstake using the Saros DLMM Rust SDK.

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
    manager::staking_manager::StakingManager,
};
use std::str::FromStr;

// Configuration
const RPC_ENDPOINT: &str = "https://api.devnet.solana.com";
const POOL_ADDRESS: &str = "POOL_ADDRESS_HERE";
const STAKING_POOL_ADDRESS: &str = "STAKING_POOL_ADDRESS_HERE";

fn manage_dlmm_staking() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize connection
    let rpc_client = RpcClient::new(RPC_ENDPOINT.to_string());
    
    // Initialize wallet (in practice, use a wallet adapter)
    let wallet = Keypair::new();
    
    // Load DLMM pool
    println!("Loading DLMM pool...");
    let pool_address = Pubkey::from_str(POOL_ADDRESS)?;
    let lb_pair = LbPair::load(&rpc_client, &pool_address)?;
    
    println!("Pool loaded successfully");
    
    // Create staking manager
    let staking_manager = StakingManager::new(
        lb_pair,
        wallet.pubkey(),
    );
    
    // Check existing staked positions
    println!("Checking existing staked positions...");
    let staked_positions = staking_manager.get_user_staked_positions(&rpc_client)?;
    
    println!("Existing staked positions: {}", staked_positions.len());
    
    // Display staked position details
    for (index, position) in staked_positions.iter().enumerate() {
        println!("Staked Position {}:", index + 1);
        println!("  Position Address: {}", position.position_address);
        println!("  Staked Amount: {}", position.staked_amount);
        println!("  Rewards Earned: {}", position.rewards_earned);
        println!("  Staked Time: {}", position.staked_time);
    }
    
    // Stake LP tokens if we have unstaked positions
    println!("Checking for unstaked LP positions...");
    let user_positions = staking_manager.get_user_positions(&rpc_client)?;
    
    if !user_positions.is_empty() {
        let first_position = &user_positions[0];
        
        println!("Staking first LP position...");
        
        let stake_ix = staking_manager.stake_position(
            &rpc_client,
            &first_position.pubkey,
        )?;
        
        let recent_blockhash = rpc_client.get_latest_blockhash()?;
        let mut stake_tx = Transaction::new_with_payer(
            &[stake_ix],
            Some(&wallet.pubkey()),
        );
        
        stake_tx.sign(&[&wallet], recent_blockhash);
        let stake_signature = rpc_client.send_and_confirm_transaction(&stake_tx)?;
        
        println!("Staking transaction confirmed: {}", stake_signature);
    }
    
    // Claim rewards
    println!("Claiming staking rewards...");
    let claim_rewards_ix = staking_manager.claim_rewards(&rpc_client)?;
    
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut claim_rewards_tx = Transaction::new_with_payer(
        &[claim_rewards_ix],
        Some(&wallet.pubkey()),
    );
    
    claim_rewards_tx.sign(&[&wallet], recent_blockhash);
    let claim_rewards_signature = rpc_client.send_and_confirm_transaction(&claim_rewards_tx)?;
    
    println!("Rewards claim transaction confirmed: {}", claim_rewards_signature);
    
    // Check rewards balance
    let rewards_balance = staking_manager.get_user_rewards_balance(&rpc_client)?;
    println!("Rewards balance: {}", rewards_balance);
    
    // Unstake a position
    let staked_positions = staking_manager.get_user_staked_positions(&rpc_client)?;
    
    if !staked_positions.is_empty() {
        let first_staked_position = &staked_positions[0];
        
        println!("Unstaking first position...");
        
        let unstake_ix = staking_manager.unstake_position(
            &rpc_client,
            &first_staked_position.position_address,
        )?;
        
        let recent_blockhash = rpc_client.get_latest_blockhash()?;
        let mut unstake_tx = Transaction::new_with_payer(
            &[unstake_ix],
            Some(&wallet.pubkey()),
        );
        
        unstake_tx.sign(&[&wallet], recent_blockhash);
        let unstake_signature = rpc_client.send_and_confirm_transaction(&unstake_tx)?;
        
        println!("Unstaking transaction confirmed: {}", unstake_signature);
    }
    
    Ok(())
}

fn main() {
    if let Err(err) = manage_dlmm_staking() {
        eprintln!("DLMM staking management failed: {}", err);
    }
}
```

## Cargo.toml

```toml
[package]
name = "dlmm-staking-example"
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
   cargo new dlmm-staking-example
   cd dlmm-staking-example
   ```

2. Add dependencies to `Cargo.toml` as shown above

3. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address
   - `STAKING_POOL_ADDRESS_HERE` with the actual staking pool address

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
Checking existing staked positions...
Existing staked positions: 1
Staked Position 1:
  Position Address: POSITION_ADDRESS
  Staked Amount: 1000000
  Rewards Earned: 50000
  Staked Time: 1640995200
Checking for unstaked LP positions...
Staking first LP position...
Staking transaction confirmed: TRANSACTION_SIGNATURE_1
Claiming staking rewards...
Rewards claim transaction confirmed: TRANSACTION_SIGNATURE_2
Rewards balance: 50000
Unstaking first position...
Unstaking transaction confirmed: TRANSACTION_SIGNATURE_3
```

## Key Points

1. **Staking Manager**: The `StakingManager` provides all staking-related functionality.

2. **Position Staking**: LP positions can be staked to earn additional rewards.

3. **Reward Claims**: Users can claim accumulated rewards at any time.

4. **Unstaking**: Staked positions can be unstaked to reclaim LP tokens.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [API Reference: Staking Functions](../api/staking.md)
