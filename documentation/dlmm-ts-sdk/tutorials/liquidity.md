# Liquidity Provision Tutorial: @saros-finance/dlmm-sdk

Learn how to add and manage liquidity in Saros DLMM pools.

## Overview

This tutorial will guide you through providing liquidity to Saros DLMM pools. You'll learn how to add liquidity using different strategies, manage positions, and understand the concepts of bin-based liquidity provision.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- A Solana wallet with sufficient token balances
- Node.js environment set up
- Understanding of DLMM concepts

## Step-by-Step Guide

### Step 1: Set Up Connection and Import Dependencies

```javascript
import { DLMM, StrategyType } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Initialize connection
const connection = new Connection('https://api.devnet.solana.com');

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet adapter
const wallet = Keypair.generate();
```

### Step 2: Load DLMM Pool

```javascript
// Define pool address
const poolAddress = new PublicKey('POOL_ADDRESS');

// Load DLMM pool
const dlmmPool = await DLMM.create(connection, poolAddress);

console.log('Pool loaded:', dlmmPool.pubkey.toString());
console.log('Active bin:', dlmmPool.activeBinId);
console.log('Bins:', dlmmPool.bins.length);
```

### Step 3: Add Liquidity with Spot Strategy

```javascript
// Define liquidity parameters
const amountX = 1000000n; // Amount of token X (bigint)
const amountY = 2000000n; // Amount of token Y (bigint)

// Add liquidity using spot strategy
const liquidityParams = {
  amountX,
  amountY,
  strategy: StrategyType.SPOT_IMBALANCED
};

// Prepare liquidity transaction
const liquidityTx = await dlmmPool.addLiquidityByStrategy(
  wallet.publicKey,
  liquidityParams
);

// In a real application, you would use a wallet adapter to sign and send
// For demonstration, we'll just return the transaction
console.log('Liquidity transaction prepared successfully!');
```

### Step 4: Add Liquidity with Curve Strategy

```javascript
// Add liquidity using curve strategy for better impermanent loss protection
const curveLiquidityParams = {
  amountX,
  amountY,
  strategy: StrategyType.CURVE_IMBALANCED
};

const curveLiquidityTx = await dlmmPool.addLiquidityByStrategy(
  wallet.publicKey,
  curveLiquidityParams
);

console.log('Curve liquidity transaction prepared successfully!');
```

### Step 5: Remove Liquidity

```javascript
// To remove liquidity, you need to specify the position
// First, get user positions
const userPositions = await dlmmPool.getPositionsByUser(wallet.publicKey);

if (userPositions.length > 0) {
  const position = userPositions[0]; // Get first position
  
  // Remove liquidity from position
  const removeLiquidityTx = await dlmmPool.removeLiquidity(
    wallet.publicKey,
    position.positionData.positionBinData
  );
  
  console.log('Remove liquidity transaction prepared successfully!');
}
```

## Complete Example

```javascript
import { DLMM, StrategyType } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

async function manageDlmmLiquidity() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Define pool address
    const poolAddress = new PublicKey('POOL_ADDRESS');
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const dlmmPool = await DLMM.create(connection, poolAddress);
    
    console.log('Pool loaded:', dlmmPool.pubkey.toString());
    console.log('Active bin ID:', dlmmPool.activeBinId);
    console.log('Total bins:', dlmmPool.bins.length);
    
    // Define liquidity parameters
    const amountX = 1000000n; // 1 token X
    const amountY = 2000000n; // 2 tokens Y
    
    // Add liquidity using spot strategy
    console.log('Adding liquidity with spot strategy...');
    const liquidityParams = {
      amountX,
      amountY,
      strategy: StrategyType.SPOT_IMBALANCED
    };
    
    const liquidityTx = await dlmmPool.addLiquidityByStrategy(
      wallet.publicKey,
      liquidityParams
    );
    
    console.log('Liquidity added successfully!');
    
    // Get user positions
    console.log('Fetching user positions...');
    const userPositions = await dlmmPool.getPositionsByUser(wallet.publicKey);
    
    console.log('User positions:', userPositions.length);
    
    if (userPositions.length > 0) {
      console.log('First position:', {
        totalXAmount: userPositions[0].totalXAmount.toString(),
        totalYAmount: userPositions[0].totalYAmount.toString(),
        positionCount: userPositions[0].positionData.positionBinData.length
      });
    }
    
    return {
      poolAddress: dlmmPool.pubkey.toString(),
      userPositions: userPositions.length,
      liquidityTransaction: liquidityTx
    };
  } catch (error) {
    console.error('DLMM liquidity management failed:', error);
    throw error;
  }
}

// Execute liquidity management
manageDlmmLiquidity()
  .then(result => {
    console.log('DLMM liquidity operations completed:', result);
  })
  .catch(error => {
    console.error('DLMM liquidity management process failed:', error);
  });
```

## Understanding DLMM Liquidity Strategies

DLMM offers several liquidity provision strategies:

1. **Spot Strategy**: Concentrates liquidity around the current active bin
2. **Curve Strategy**: Distributes liquidity across a curve for better impermanent loss protection
3. **Bid-Ask Strategy**: Places liquidity on both sides of the current price
4. **Imbalanced Strategies**: Allow providing liquidity with only one token

## Best Practices

1. **Choose the right strategy** based on your risk tolerance and market outlook
2. **Monitor your positions** regularly to adjust as market conditions change
3. **Understand fee distribution** and how it affects your returns
4. **Use devnet for testing** before providing liquidity on mainnet

## Common Issues and Solutions

### Insufficient Token Balance

Ensure you have sufficient balances of both tokens before adding liquidity:
```javascript
const tokenXBalance = await connection.getTokenAccountBalance(tokenXAccount);
const tokenYBalance = await connection.getTokenAccountBalance(tokenYAccount);

if (tokenXBalance.value.amount < amountX || tokenYBalance.value.amount < amountY) {
  throw new Error('Insufficient token balances');
}
```

### Position Not Found

When removing liquidity, ensure the position exists:
```javascript
const userPositions = await dlmmPool.getPositionsByUser(wallet.publicKey);
if (userPositions.length === 0) {
  throw new Error('No positions found for this user');
}
```

### Transaction Size Limits

Large liquidity operations may exceed transaction size limits:
1. Split operations into multiple transactions
2. Use smaller amounts
3. Consider using the SDK's batch operations

## Next Steps

- Learn about [Swap Operations](./swap.md)
- Review the [API Reference](../api/liquidity.md) for detailed function documentation
- Explore [Position Management](../api/position.md)
