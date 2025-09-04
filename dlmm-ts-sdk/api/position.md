# Position Functions API Reference: @saros-finance/dlmm-sdk

Detailed documentation for all position-related functions in the Saros DLMM TypeScript SDK.

## Table of Contents

1. [getPosition](#getposition)
2. [getPositionsByUser](#getpositionsbyuser)
3. [getPositionsByUserAndLbPair](#getpositionsbyuserandlbpair)
4. [createPosition](#createposition)
5. [closePosition](#closeposition)
6. [Position Data Structures](#position-data-structures)

## getPosition

Gets a specific position by its public key.

### Syntax

```javascript
async getPosition(positionPubkey)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `positionPubkey` | `PublicKey` | Public key of the position account |

### Returns

`Promise<PositionInfo | null>` - Position information or null if not found

### Example

```javascript
import { PublicKey } from '@solana/web3.js';

const positionPubkey = new PublicKey('POSITION_PUBLIC_KEY');
const positionInfo = await dlmmPool.getPosition(positionPubkey);

if (positionInfo) {
  console.log('Position found:', positionInfo);
} else {
  console.log('Position not found');
}
```

## getPositionsByUser

Gets all positions owned by a specific user.

### Syntax

```javascript
async getPositionsByUser(walletPubkey)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |

### Returns

`Promise<PositionInfo[]>` - Array of position information

### Example

```javascript
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);
console.log('User positions:', positions.length);

positions.forEach((position, index) => {
  console.log(`Position ${index + 1}:`);
  console.log('  Total X Amount:', position.totalXAmount.toString());
  console.log('  Total Y Amount:', position.totalYAmount.toString());
  console.log('  Bin Count:', position.positionData.positionBinData.length);
});
```

## getPositionsByUserAndLbPair

Gets all positions owned by a user in a specific liquidity pool.

### Syntax

```javascript
async getPositionsByUserAndLbPair(walletPubkey, lbPairPubkey)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `lbPairPubkey` | `PublicKey` | Liquidity pool public key |

### Returns

`Promise<PositionInfo[]>` - Array of position information

### Example

```javascript
const positions = await dlmmPool.getPositionsByUserAndLbPair(
  wallet.publicKey,
  dlmmPool.pubkey
);

console.log('Positions in this pool:', positions.length);
```

## createPosition

Prepares a transaction to create a new position.

### Syntax

```javascript
async createPosition(walletPubkey, params)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `params` | `CreatePositionParams` | Position creation parameters |

### Returns

`Promise<Transaction>` - Prepared transaction for creating a position

### Example

```javascript
const createParams = {
  amountX: 1000000n,
  amountY: 2000000n,
  strategy: StrategyType.SPOT_IMBALANCED
};

const createTx = await dlmmPool.createPosition(wallet.publicKey, createParams);

// Sign and send transaction
// const createTxHash = await connection.sendTransaction(createTx, [wallet]);
```

## closePosition

Prepares a transaction to close a position by removing all liquidity.

### Syntax

```javascript
async closePosition(walletPubkey, positionPubkey)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `positionPubkey` | `PublicKey` | Public key of the position to close |

### Returns

`Promise<Transaction>` - Prepared transaction for closing a position

### Example

```javascript
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);

if (positions.length > 0) {
  const closeTx = await dlmmPool.closePosition(
    wallet.publicKey,
    positions[0].publicKey
  );
  
  // Sign and send transaction
  // const closeTxHash = await connection.sendTransaction(closeTx, [wallet]);
}
```

## Position Data Structures

### PositionInfo

```typescript
interface PositionInfo {
  publicKey: PublicKey;
  owner: PublicKey;
  lbPair: PublicKey;
  totalXAmount: bigint;
  totalYAmount: bigint;
  positionData: {
    upperBinId: number;
    lowerBinId: number;
    positionBinData: PositionBinData[];
  };
}
```

### PositionBinData

```typescript
interface PositionBinData {
  binId: number;
  liquidity: bigint;
  xAmount: bigint;
  yAmount: bigint;
}
```

### CreatePositionParams

```typescript
interface CreatePositionParams {
  amountX: bigint;
  amountY: bigint;
  strategy: StrategyType;
}
```

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [Position Management Example](../examples/position-example.md)
