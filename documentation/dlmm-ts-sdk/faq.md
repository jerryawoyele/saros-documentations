# Frequently Asked Questions: @saros-finance/dlmm-sdk

Common questions and answers about the Saros DLMM TypeScript SDK.

## Table of Contents

1. [General Questions](#general-questions)
2. [Installation and Setup](#installation-and-setup)
3. [Swap Operations](#swap-operations)
4. [Liquidity Provision](#liquidity-provision)
5. [Position Management](#position-management)
6. [Error Handling](#error-handling)
7. [Performance and Optimization](#performance-and-optimization)
8. [Security](#security)
9. [Development and Testing](#development-and-testing)
10. [Support and Updates](#support-and-updates)

## General Questions

### What is the Saros DLMM SDK?

The Saros DLMM (Dynamic Liquidity Market Maker) SDK is a TypeScript library that allows developers to interact with Saros DLMM pools on the Solana blockchain. It provides functions for swapping tokens, adding/removing liquidity, and managing positions.

### How is DLMM different from traditional AMMs?

DLMM uses a bin-based liquidity model where liquidity is distributed across discrete price bins rather than a continuous curve. This approach offers:

- More efficient capital utilization
- Lower slippage for large trades
- Better impermanent loss protection with curve strategies
- More flexible liquidity provision options

### Which Solana networks are supported?

The SDK supports both devnet and mainnet-beta networks. For testing, use devnet with the endpoint `https://api.devnet.solana.com`. For production, use a mainnet endpoint.

## Installation and Setup

### How do I install the DLMM SDK?

Install via npm:

```bash
npm install @saros-finance/dlmm-sdk
```

### What are the dependencies?

The SDK requires:

- `@solana/web3.js` (v1.0 or higher)
- Node.js 14 or higher

Install dependencies:

```bash
npm install @solana/web3.js
```

### How do I set up a connection?

```javascript
import { Connection } from '@solana/web3.js';

const connection = new Connection('https://api.devnet.solana.com');
```

## Swap Operations

### How do I perform a token swap?

1. Load the DLMM pool
2. Get a swap quote
3. Prepare and execute the swap transaction

```javascript
const dlmmPool = await DLMM.create(connection, poolAddress);
const swapQuote = dlmmPool.swapQuote(amountIn, swapForY, slippage);
const swapTx = await dlmmPool.swap(wallet.publicKey, swapQuote, swapForY);
```

### What is slippage tolerance?

Slippage tolerance is the maximum percentage difference you're willing to accept between the quoted price and the actual execution price. For example, 0.5% slippage means the output can be 0.5% less than quoted.

### How do I handle large swaps?

For large swaps:

1. Check the price impact first
2. Consider splitting into multiple smaller swaps
3. Use higher slippage tolerance if needed

```javascript
const swapQuote = dlmmPool.swapQuote(amountIn, swapForY, slippage);
if (swapQuote.priceImpact > 5) {
  console.warn('High price impact, consider splitting trade');
}
```

## Liquidity Provision

### What liquidity strategies are available?

The SDK offers several strategies:

- **SPOT_BALANCED**: Concentrated around current price, balanced tokens
- **SPOT_IMBALANCED**: Concentrated around current price, imbalanced tokens
- **CURVE_BALANCED**: Distributed across curve, balanced tokens
- **CURVE_IMBALANCED**: Distributed across curve, imbalanced tokens
- **BID_ASK_BALANCED**: Distributed on both sides, balanced tokens
- **BID_ASK_IMBALANCED**: Distributed on both sides, imbalanced tokens

### How do I add liquidity?

```javascript
const liquidityParams = {
  amountX: 1000000n,
  amountY: 2000000n,
  strategy: StrategyType.SPOT_IMBALANCED
};

const addLiquidityTx = await dlmmPool.addLiquidityByStrategy(
  wallet.publicKey,
  liquidityParams
);
```

### How do I remove liquidity?

```javascript
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);
const position = positions[0];

const removeLiquidityTx = await dlmmPool.removeLiquidity(
  wallet.publicKey,
  position.positionData.positionBinData
);
```

## Position Management

### How do I check my positions?

```javascript
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);
console.log('Positions:', positions.length);
```

### Can I have multiple positions in the same pool?

Yes, you can create multiple positions in the same pool, each with different parameters or strategies.

### How do I close a position?

To close a position, remove all liquidity from it:

```javascript
const removeLiquidityTx = await dlmmPool.removeLiquidity(
  wallet.publicKey,
  position.positionData.positionBinData // All bins in position
);
```

## Error Handling

### What should I do if a transaction fails?

1. Check the error message for specific details
2. Verify account balances
3. Ensure sufficient SOL for fees
4. Check if the pool is active
5. Try increasing slippage tolerance for swaps

### How do I handle insufficient balance errors?

```javascript
try {
  // DLMM operation
} catch (error) {
  if (error.message.includes('insufficient')) {
    console.error('Check your token balances');
    // Fetch and display actual balances
  }
}
```

## Performance and Optimization

### How can I optimize performance?

1. Cache pool data when possible
2. Batch multiple operations
3. Use appropriate RPC endpoints
4. Implement retry logic for transient failures

### How often should I refresh pool data?

Pool data should be refreshed:

- Before critical operations (swaps, liquidity changes)
- When users return to your application after a period of inactivity
- After executing transactions that might affect the pool

## Security

### Is the SDK secure?

The SDK is designed with security in mind, but you should always:

1. Audit the code before using it in production
2. Keep dependencies up to date
3. Use secure wallet implementations
4. Validate all user inputs

### How are private keys handled?

The SDK never handles private keys directly. It works with public keys and prepared transactions that must be signed by the user's wallet.

## Development and Testing

### How do I test my implementation?

1. Use devnet for testing
2. Start with small amounts
3. Test all error conditions
4. Use the provided examples as a baseline

### Where can I find test pools?

Test pools are available on devnet. Check the Saros documentation for current test pool addresses.

## Support and Updates

### How do I get help?

1. Check this FAQ and other documentation
2. Review the [Troubleshooting Guide](./troubleshooting.md)
3. Look at the [Examples](./examples/)
4. File issues on the SDK repository

### How often is the SDK updated?

The SDK is updated regularly with bug fixes, performance improvements, and new features. Check the changelog for details on each release.

### How do I update to the latest version?

```bash
npm update @saros-finance/dlmm-sdk
```

Always check the release notes before updating to ensure compatibility with your implementation.

## Related Resources

- [Quick Start Guide](./quick-start.md)
- [Tutorials](./tutorials/)
- [API Reference](./api/core.md)
- [Troubleshooting Guide](./troubleshooting.md)
