# Staking Tutorial: @saros-finance/dlmm-sdk

This tutorial will guide you through staking LP tokens, claiming rewards, and unstaking using the Saros DLMM TypeScript SDK.

## Prerequisites

Before starting this tutorial, ensure you have:

1. Node.js installed
2. A Solana wallet with some SOL for transaction fees
3. LP tokens to stake
4. Basic knowledge of JavaScript/TypeScript

## Setup

First, install the required dependencies:

```bash
npm install @saros-finance/dlmm-sdk @solana/web3.js
```

## 1. Connection Setup

Initialize a connection to the Solana network:

```javascript
import { Connection, Keypair } from '@solana/web3.js';

// For devnet
const connection = new Connection('https://api.devnet.solana.com');

// For mainnet
// const connection = new Connection('https://api.mainnet-beta.solana.com');

// Initialize wallet (in practice, use a wallet adapter)
const wallet = Keypair.generate();
```

## 2. Loading a DLMM Pool

Load a DLMM pool to access staking functionality:

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';

// Replace with actual pool address
const POOL_ADDRESS = '...';

// Load DLMM pool
const lbPair = await DLMM.create(connection, POOL_ADDRESS);

console.log('Pool loaded successfully');
console.log('Pool address:', lbPair.pubkey.toString());
console.log('Active bin ID:', lbPair.activeBinId);
```

## 3. Checking Staking Status

Check existing staked positions and rewards:

```javascript
// Get staking state
const stakingState = await lbPair.getStakingState(wallet.publicKey);

console.log('Staking state:');
console.log('  Staked positions:', stakingState.stakedPositions.length);
console.log('  Total rewards:', stakingState.totalRewards.toString());
console.log('  Reward rate:', stakingState.rewardRate.toString());

// Display staked position details
for (const [index, position] of stakingState.stakedPositions.entries()) {
  console.log(`Staked Position ${index + 1}:`);
  console.log('  Position Address:', position.positionAddress.toString());
  console.log('  Staked Amount:', position.stakedAmount.toString());
  console.log('  Rewards Earned:', position.rewardsEarned.toString());
  console.log('  Staked Time:', new Date(position.stakedTime * 1000).toString());
}
```

## 4. Staking LP Tokens

Stake LP tokens to earn additional rewards:

```javascript
// Get user positions
const userPositions = await lbPair.getPositionsByUser(wallet.publicKey);

if (userPositions.length > 0) {
  const positionToStake = userPositions[0];
  
  console.log('Staking first LP position...');
  
  // Create staking instruction
  const stakeIx = await lbPair.stakePosition(
    wallet.publicKey,
    positionToStake.publicKey
  );
  
  // Prepare transaction
  const stakeTx = await lbPair.buildSwapTransaction([stakeIx]);
  
  // Sign and send transaction
  stakeTx.sign(wallet);
  const stakeSignature = await connection.sendTransaction(stakeTx);
  
  // Confirm transaction
  await connection.confirmTransaction(stakeSignature, 'confirmed');
  
  console.log('Staking transaction confirmed:', stakeSignature);
}
```

## 5. Claiming Rewards

Claim accumulated staking rewards:

```javascript
console.log('Claiming staking rewards...');

// Create claim rewards instruction
const claimRewardsIx = await lbPair.claimStakingRewards(wallet.publicKey);

// Prepare transaction
const claimTx = await lbPair.buildSwapTransaction([claimRewardsIx]);

// Sign and send transaction
claimTx.sign(wallet);
const claimSignature = await connection.sendTransaction(claimTx);

// Confirm transaction
await connection.confirmTransaction(claimSignature, 'confirmed');

console.log('Rewards claim transaction confirmed:', claimSignature);

// Check rewards balance
const updatedStakingState = await lbPair.getStakingState(wallet.publicKey);
console.log('Updated rewards balance:', updatedStakingState.totalRewards.toString());
```

## 6. Unstaking LP Tokens

Unstake LP tokens to reclaim them:

```javascript
// Get staked positions
const stakingState = await lbPair.getStakingState(wallet.publicKey);

if (stakingState.stakedPositions.length > 0) {
  const positionToUnstake = stakingState.stakedPositions[0];
  
  console.log('Unstaking first position...');
  
  // Create unstaking instruction
  const unstakeIx = await lbPair.unstakePosition(
    wallet.publicKey,
    positionToUnstake.positionAddress
  );
  
  // Prepare transaction
  const unstakeTx = await lbPair.buildSwapTransaction([unstakeIx]);
  
  // Sign and send transaction
  unstakeTx.sign(wallet);
  const unstakeSignature = await connection.sendTransaction(unstakeTx);
  
  // Confirm transaction
  await connection.confirmTransaction(unstakeSignature, 'confirmed');
  
  console.log('Unstaking transaction confirmed:', unstakeSignature);
}
```

## Complete Example

Here's a complete example that demonstrates staking operations:

```javascript
import { Connection, Keypair, PublicKey } from '@solana/web3.js';
import { DLMM } from '@saros-finance/dlmm-sdk';

async function manageDlmmStaking() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const POOL_ADDRESS = '...'; // Replace with actual pool address
    const lbPair = await DLMM.create(connection, POOL_ADDRESS);
    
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

## Key Concepts

### Staking Manager

The DLMM SDK provides staking functionality through the main `DLMM` class, which includes methods for:

- `getStakingState()`: Get current staking status and positions
- `stakePosition()`: Stake an LP position
- `unstakePosition()`: Unstake an LP position
- `claimStakingRewards()`: Claim accumulated rewards

### Staking Strategies

When staking LP tokens, consider:

1. **Duration**: Longer staking periods often yield higher rewards
2. **Rewards**: Different pools may offer different reward rates
3. **Lock-up Periods**: Some staking positions may have lock-up periods
4. **Impermanent Loss**: Staking may provide some protection against impermanent loss

## Best Practices

1. **Always check balances** before staking to ensure sufficient LP tokens
2. **Monitor rewards** regularly to claim them before they expire (if applicable)
3. **Understand the terms** of the staking program before participating
4. **Use devnet for testing** before staking on mainnet
5. **Keep your wallet secure** and never share private keys

## Common Issues and Solutions

### Insufficient Balance

**Problem**: Transaction fails with "insufficient balance" error

**Solution**: Check that you have sufficient LP tokens and SOL for transaction fees

```javascript
// Check LP token balance
const positions = await lbPair.getPositionsByUser(wallet.publicKey);
console.log('Available positions:', positions.length);

// Check SOL balance
const balance = await connection.getBalance(wallet.publicKey);
console.log('SOL balance:', balance / 1e9);
```

### Transaction Timeout

**Problem**: Transaction takes too long to confirm

**Solution**: Increase confirmation commitment level or retry the transaction

```javascript
// Use higher commitment level
await connection.confirmTransaction(signature, 'finalized');

// Or implement retry logic
async function sendWithRetry(tx, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const signature = await connection.sendTransaction(tx);
      await connection.confirmTransaction(signature, 'confirmed');
      return signature;
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      console.log(`Transaction failed, retrying... (${i + 1}/${maxRetries})`);
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}
```

### Staking Program Errors

**Problem**: Staking program returns specific errors

**Solution**: Check error messages and consult the staking program documentation

```javascript
try {
  const stakeIx = await lbPair.stakePosition(wallet.publicKey, positionPubkey);
  // ... send transaction
} catch (error) {
  if (error.message.includes('PositionAlreadyStaked')) {
    console.log('Position is already staked');
  } else if (error.message.includes('InvalidPosition')) {
    console.log('Invalid position for staking');
  } else {
    console.error('Staking failed:', error.message);
  }
}
```

## Related Resources

- [Staking Example](../examples/staking-example.md)
- [API Reference: Staking Functions](../api/staking.md)
- [Developer Experience Analysis](../developer-experience.md)
- [Troubleshooting Guide](../troubleshooting.md)
