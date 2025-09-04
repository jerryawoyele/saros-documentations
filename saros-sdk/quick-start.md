# Quick Start Guide: @saros-finance/sdk

Get up and running with the Saros TypeScript SDK in minutes.

## Prerequisites

- Node.js 14 or higher
- A Solana wallet (Phantom, Coin98, etc.)
- Basic knowledge of Solana development

## Installation

```bash
npm install @saros-finance/sdk
```

## Setup

```javascript
import SarosSDK from '@saros-finance/sdk';
import { Connection, PublicKey } from '@solana/web3.js';

// Initialize connection to Solana
const connection = new Connection('https://api.mainnet-beta.solana.com');

// Initialize the SDK
const sarosSDK = SarosSDK;
```

## Basic Usage

### 1. Fetching Pool Information

```javascript
import { getPoolInfo } from '@saros-finance/sdk';

const poolAddress = new PublicKey('YOUR_POOL_ADDRESS');
const poolInfo = await getPoolInfo(connection, poolAddress);
console.log('Pool Info:', poolInfo);
```

### 2. Performing a Simple Swap

```javascript
import { swapSaros } from '@saros-finance/sdk';

const result = await swapSaros(
  connection,
  userTokenSourceAddress,
  userTokenDestinationAddress,
  amountFrom,
  minimumAmountTo,
  hostFeeOwnerAddress,
  poolAddress,
  walletAddress,
  fromCoinMint,
  toCoinMint
);

if (!result.isError) {
  console.log('Swap successful! Transaction hash:', result.mess);
} else {
  console.error('Swap failed:', result.mess);
}
```

### 3. Adding Liquidity

```javascript
import { depositAllTokenTypes } from '@saros-finance/sdk';

const result = await depositAllTokenTypes(
  connection,
  walletAddress,
  userAddress,
  userToken0Address,
  userToken1Address,
  lpTokenAmount,
  poolAddress,
  tokenSwapProgramId,
  token0MintAddress,
  token1MintAddress,
  slippage
);

if (!result.isError) {
  console.log('Liquidity added! Transaction hash:', result.hash);
} else {
  console.error('Failed to add liquidity:', result.mess);
}
```

## Next Steps

- Explore [Swap Tutorial](./tutorials/swap.md) for detailed swap operations
- Check out [Liquidity Provision](./tutorials/liquidity.md) for liquidity management
- Review [Staking Tutorial](./tutorials/staking.md) for staking operations

## Need Help?

- Visit our [Troubleshooting Guide](./troubleshooting.md)
- Check our [FAQ](./faq.md)
- Review the [API Reference](./api/) for detailed function documentation
