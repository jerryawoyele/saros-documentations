# Staking Tutorial: @saros-finance/sdk

Learn how to stake LP tokens and earn rewards using the Saros SDK.

## Overview

This tutorial will guide you through staking LP tokens in Saros farms to earn rewards. You'll learn how to stake tokens, claim rewards, and unstake your tokens.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- A Solana wallet with LP tokens
- Node.js environment set up
- Understanding of basic staking concepts

## Step-by-Step Guide

### Step 1: Set Up Connection and Import Dependencies

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { 
  stakeLpTokens, 
  unstakeLpTokens, 
  claimRewards 
} from '@saros-finance/sdk';

// Initialize connection
const connection = new Connection('https://api.devnet.solana.com');

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet adapter
const wallet = Keypair.generate();
```

### Step 2: Define Farm and Token Information

```javascript
// Define farm address
const farmAddress = new PublicKey('FARM_ADDRESS');

// Define LP token mint address
const lpTokenMintAddress = new PublicKey('LP_TOKEN_MINT_ADDRESS');

// Define user LP token account
const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');

// Define user reward token account
const userRewardTokenAccount = new PublicKey('USER_REWARD_TOKEN_ACCOUNT');
```

### Step 3: Stake LP Tokens

```javascript
// Define amount of LP tokens to stake
const lpTokenAmount = 1000000; // Amount in smallest unit

// Stake LP tokens in the farm
const stakeResult = await stakeLpTokens(
  connection,
  wallet.publicKey.toString(), // Wallet address
  userLpTokenAccount, // User's LP token account
  lpTokenAmount, // Amount of LP tokens to stake
  farmAddress // Farm address
);

if (stakeResult.isError) {
  console.error('Failed to stake LP tokens:', stakeResult.mess);
  throw new Error(stakeResult.mess);
}

console.log('LP tokens staked successfully! Transaction hash:', stakeResult.hash);
```

### Step 4: Claim Rewards

```javascript
// Claim rewards from the farm
const claimResult = await claimRewards(
  connection,
  wallet.publicKey.toString(), // Wallet address
  userRewardTokenAccount, // User's reward token account
  farmAddress // Farm address
);

if (claimResult.isError) {
  console.error('Failed to claim rewards:', claimResult.mess);
  throw new Error(claimResult.mess);
}

console.log('Rewards claimed successfully! Transaction hash:', claimResult.hash);
```

### Step 5: Unstake LP Tokens

```javascript
// Define amount of LP tokens to unstake
const lpTokenAmountToUnstake = 500000; // Amount in smallest unit

// Unstake LP tokens from the farm
const unstakeResult = await unstakeLpTokens(
  connection,
  wallet.publicKey.toString(), // Wallet address
  userLpTokenAccount, // User's LP token account (to receive tokens)
  lpTokenAmountToUnstake, // Amount of LP tokens to unstake
  farmAddress // Farm address
);

if (unstakeResult.isError) {
  console.error('Failed to unstake LP tokens:', unstakeResult.mess);
  throw new Error(unstakeResult.mess);
}

console.log('LP tokens unstaked successfully! Transaction hash:', unstakeResult.hash);
```

## Complete Example

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { 
  stakeLpTokens, 
  unstakeLpTokens, 
  claimRewards 
} from '@saros-finance/sdk';

async function manageStaking() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Define farm and token information
    const farmAddress = new PublicKey('FARM_ADDRESS');
    const lpTokenMintAddress = new PublicKey('LP_TOKEN_MINT_ADDRESS');
    const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
    const userRewardTokenAccount = new PublicKey('USER_REWARD_TOKEN_ACCOUNT');
    
    // Stake LP tokens
    const lpTokenAmount = 1000000;
    
    console.log('Staking LP tokens...');
    const stakeResult = await stakeLpTokens(
      connection,
      wallet.publicKey.toString(),
      userLpTokenAccount,
      lpTokenAmount,
      farmAddress
    );
    
    if (stakeResult.isError) {
      throw new Error(stakeResult.mess);
    }
    
    console.log('LP tokens staked successfully! Transaction hash:', stakeResult.hash);
    
    // Wait for a moment before claiming rewards
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Claim rewards
    console.log('Claiming rewards...');
    const claimResult = await claimRewards(
      connection,
      wallet.publicKey.toString(),
      userRewardTokenAccount,
      farmAddress
    );
    
    if (claimResult.isError) {
      throw new Error(claimResult.mess);
    }
    
    console.log('Rewards claimed successfully! Transaction hash:', claimResult.hash);
    
    // Wait for a moment before unstaking
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Unstake LP tokens
    const lpTokenAmountToUnstake = 500000;
    
    console.log('Unstaking LP tokens...');
    const unstakeResult = await unstakeLpTokens(
      connection,
      wallet.publicKey.toString(),
      userLpTokenAccount,
      lpTokenAmountToUnstake,
      farmAddress
    );
    
    if (unstakeResult.isError) {
      throw new Error(unstakeResult.mess);
    }
    
    console.log('LP tokens unstaked successfully! Transaction hash:', unstakeResult.hash);
    
    return {
      stakeTx: stakeResult.hash,
      claimTx: claimResult.hash,
      unstakeTx: unstakeResult.hash
    };
  } catch (error) {
    console.error('Staking management failed:', error);
    throw error;
  }
}

// Execute staking management
manageStaking().then(result => {
  console.log('Staking operations completed:', result);
}).catch(error => {
  console.error('Staking management process failed:', error);
});
```

## Understanding Staking Rewards

When you stake LP tokens in a Saros farm, you earn rewards in the form of additional tokens. The reward rate depends on the total amount of tokens staked in the farm and the reward distribution schedule.

## Best Practices

1. **Monitor reward rates** to maximize your earnings.
2. **Understand the lockup period** if applicable to the farm.
3. **Keep track of your staked balances** and claimed rewards.
4. **Regularly claim rewards** to avoid missing out on earnings.
5. **Diversify your staking** across multiple farms to reduce risk.

## Common Issues and Solutions

### Insufficient LP Token Balance

Ensure you have sufficient LP token balance in your account before staking.

### Farm Not Active

Check if the farm is currently active and distributing rewards.

### Reward Token Account Not Found

Make sure you have created an associated token account for the reward tokens before claiming rewards.

## Next Steps

- Learn about [Swap Operations](./swap.md)
- Explore [Liquidity Provision](./liquidity.md)
- Review the [API Reference](../api/) for detailed function documentation
