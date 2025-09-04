# Staking Example: @saros-finance/dlmm-sdk

This example demonstrates how to stake LP tokens, claim rewards, and unstake using the Saros DLMM TypeScript SDK.

## Code Example

```javascript
import { Connection, Keypair, PublicKey } from '@solana/web3.js';
import { DLMM } from '@saros-finance/dlmm-sdk';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';

async function manageDlmmStaking() {
  try {
    // Initialize connection
    const connection = new Connection(RPC_ENDPOINT);
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const lbPair = await DLMM.create(connection, new PublicKey(POOL_ADDRESS));
    
    console.log('Pool loaded successfully');
    
    // Check existing staked positions
    console.log('Checking existing staked positions...');
    const stakingState = await lbPair.getStakingState(wallet.publicKey);
    
    console.log('Existing staked positions:', stakingState.stakedPositions.length);
    
    // Display staked position details
    for (const [index, position] of stakingState.stakedPositions.entries()) {
      console.log(`Staked Position ${index + 1}:`);
      console.log('  Position Address:', position.positionAddress.toString());
      console.log('  Staked Amount:', position.stakedAmount.toString());
      console.log('  Rewards Earned:', position.rewardsEarned.toString());
      console.log('  Staked Time:', new Date(position.stakedTime * 1000).toString());
    }
    
    // Stake LP tokens if we have unstaked positions
    console.log('Checking for unstaked LP positions...');
    const userPositions = await lbPair.getPositionsByUser(wallet.publicKey);
    
    if (userPositions.length > 0) {
      const positionToStake = userPositions[0];
      
      console.log('Staking first LP position...');
      
      const stakeIx = await lbPair.stakePosition(
        wallet.publicKey,
        positionToStake.publicKey
      );
      
      const stakeTx = await lbPair.buildSwapTransaction([stakeIx]);
      stakeTx.sign(wallet);
      const stakeSignature = await connection.sendTransaction(stakeTx);
      await connection.confirmTransaction(stakeSignature, 'confirmed');
      
      console.log('Staking transaction confirmed:', stakeSignature);
    }
    
    // Claim rewards
    console.log('Claiming staking rewards...');
    
    const claimRewardsIx = await lbPair.claimStakingRewards(wallet.publicKey);
    const claimTx = await lbPair.buildSwapTransaction([claimRewardsIx]);
    claimTx.sign(wallet);
    const claimSignature = await connection.sendTransaction(claimTx);
    await connection.confirmTransaction(claimSignature, 'confirmed');
    
    console.log('Rewards claim transaction confirmed:', claimSignature);
    
    // Check rewards balance
    const updatedStakingState = await lbPair.getStakingState(wallet.publicKey);
    console.log('Rewards balance:', updatedStakingState.totalRewards.toString());
    
    // Unstake a position
    const finalStakingState = await lbPair.getStakingState(wallet.publicKey);
    
    if (finalStakingState.stakedPositions.length > 0) {
      const positionToUnstake = finalStakingState.stakedPositions[0];
      
      console.log('Unstaking first position...');
      
      const unstakeIx = await lbPair.unstakePosition(
        wallet.publicKey,
        positionToUnstake.positionAddress
      );
      
      const unstakeTx = await lbPair.buildSwapTransaction([unstakeIx]);
      unstakeTx.sign(wallet);
      const unstakeSignature = await connection.sendTransaction(unstakeTx);
      await connection.confirmTransaction(unstakeSignature, 'confirmed');
      
      console.log('Unstaking transaction confirmed:', unstakeSignature);
    }
    
    console.log('Staking operations completed successfully!');
  } catch (error) {
    console.error('DLMM staking management failed:', error);
  }
}

// Run the example
manageDlmmStaking();
```

## Package.json

```json
{
  "name": "dlmm-staking-example",
  "version": "1.0.0",
  "description": "DLMM staking example using Saros SDK",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "@saros-finance/dlmm-sdk": "^1.0.0",
    "@solana/web3.js": "^1.73.0"
  }
}
```

## How to Run

1. Create a new directory for the project:
   ```bash
   mkdir dlmm-staking-example
   cd dlmm-staking-example
   ```

2. Initialize a new Node.js project:
   ```bash
   npm init -y
   ```

3. Install dependencies:
   ```bash
   npm install @saros-finance/dlmm-sdk @solana/web3.js
   ```

4. Create `index.js` and add the code example above

5. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address

6. Run the example:
   ```bash
   node index.js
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
  Staked Time: Mon Jan 01 2024 00:00:00 GMT+0000 (Coordinated Universal Time)
Checking for unstaked LP positions...
Staking first LP position...
Staking transaction confirmed: TRANSACTION_SIGNATURE_1
Claiming staking rewards...
Rewards claim transaction confirmed: TRANSACTION_SIGNATURE_2
Rewards balance: 50000
Unstaking first position...
Unstaking transaction confirmed: TRANSACTION_SIGNATURE_3
Staking operations completed successfully!
```

## Key Points

1. **Staking State**: The `getStakingState` method provides all staking-related information.
2. **Position Staking**: LP positions can be staked to earn additional rewards.
3. **Reward Claims**: Users can claim accumulated rewards at any time.
4. **Unstaking**: Staked positions can be unstaked to reclaim LP tokens.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [API Reference: Staking Functions](../api/staking.md)
