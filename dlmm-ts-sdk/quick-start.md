# Quick Start Guide: @saros-finance/dlmm-sdk

Get up and running with the Saros DLMM TypeScript SDK in minutes.

## Prerequisites

- Node.js 14 or higher
- A Solana wallet (Phantom, Coin98, etc.)
- Basic knowledge of Solana development

## Installation

```bash
npm install @saros-finance/dlmm-sdk
```

## Setup

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Initialize connection to Solana
const connection = new Connection('https://api.mainnet-beta.solana.com');

// Initialize wallet (for demonstration purposes)
const wallet = Keypair.generate();
```

## Basic Usage

### 1. Fetching DLMM Pool Information

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';

// Load DLMM pool
const dlmmPool = await DLMM.create(connection, new PublicKey('POOL_ADDRESS'));

// Get pool state
const poolState = dlmmPool.pubkey;
console.log('Pool State:', poolState);

// Get active bins
const activeBins = dlmmPool.getActiveBins();
console.log('Active Bins:', activeBins);
```

### 2. Performing a Simple Swap

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const dlmmPool = await DLMM.create(connection, new PublicKey('POOL_ADDRESS'));

// Get swap quote
const swapQuote = dlmmPool.swapQuote(
  amountIn,
  isTokenX,
  slippage
);

// Prepare swap transaction
const swapTx = await dlmmPool.swap(
  wallet.publicKey,
  swapQuote,
  isTokenX
);

// Sign and send transaction
const swapTxHash = await connection.sendTransaction(swapTx, [wallet]);
console.log('Swap transaction hash:', swapTxHash);
```

### 3. Adding Liquidity

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const dlmmPool = await DLMM.create(connection, new PublicKey('POOL_ADDRESS'));

// Prepare liquidity parameters
const liquidityParams = {
  amountX: amountX,
  amountY: amountY,
  strategy: 'spot_imbalanced'
};

// Prepare liquidity transaction
const liquidityTx = await dlmmPool.addLiquidityByStrategy(
  wallet.publicKey,
  liquidityParams
);

// Sign and send transaction
const liquidityTxHash = await connection.sendTransaction(liquidityTx, [wallet]);
console.log('Liquidity transaction hash:', liquidityTxHash);
```

## Next Steps

- Explore [Swap Tutorial](./tutorials/swap.md) for detailed swap operations
- Check out [Liquidity Provision](./tutorials/liquidity.md) for liquidity management

## Need Help?

- Visit our [Troubleshooting Guide](./troubleshooting.md)
- Check our [FAQ](./faq.md)
- Review the [API Reference](./api/) for detailed function documentation
