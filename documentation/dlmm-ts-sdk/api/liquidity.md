# Liquidity Functions API Reference: @saros-finance/dlmm-sdk

Detailed documentation for all liquidity-related functions in the Saros DLMM TypeScript SDK.

## Table of Contents

1. [addLiquidityByStrategy](#addliquiditybystrategy)
2. [removeLiquidity](#removeliquidity)
3. [addLiquidityByWeight](#addliquiditybyweight)
4. [claimSwapFee](#claimswapfee)
5. [Liquidity Data Structures](#liquidity-data-structures)

## addLiquidityByStrategy

Adds liquidity to the pool using a predefined strategy.

### Syntax

```javascript
async addLiquidityByStrategy(walletPubkey, params)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `params` | `AddLiquidityParams` | Liquidity addition parameters |

### Returns

`Promise<Transaction>` - Prepared transaction for adding liquidity

### Example

```javascript
import { StrategyType } from '@saros-finance/dlmm-sdk';

const liquidityParams = {
  amountX: 1000000n,
  amountY: 2000000n,
  strategy: StrategyType.SPOT_IMBALANCED
};

const addLiquidityTx = await dlmmPool.addLiquidityByStrategy(
  wallet.publicKey,
  liquidityParams
);

// Sign and send transaction
// const txHash = await connection.sendTransaction(addLiquidityTx, [wallet]);
```

## removeLiquidity

Removes liquidity from specific bins in the pool.

### Syntax

```javascript
async removeLiquidity(walletPubkey, removeLiquidityParams)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `removeLiquidityParams` | `RemoveLiquidityParam[]` | Parameters for removing liquidity |

### Returns

`Promise<Transaction>` - Prepared transaction for removing liquidity

### Example

```javascript
const removeParams = [{
  binId: 123456,
  liquidity: 500000n,
  xAmount: 250000n,
  yAmount: 500000n
}];

const removeLiquidityTx = await dlmmPool.removeLiquidity(
  wallet.publicKey,
  removeParams
);

// Sign and send transaction
// const txHash = await connection.sendTransaction(removeLiquidityTx, [wallet]);
```

## addLiquidityByWeight

Adds liquidity to the pool based on custom weight distribution.

### Syntax

```javascript
async addLiquidityByWeight(walletPubkey, params)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `params` | `AddLiquidityByWeightParams` | Weight-based liquidity parameters |

### Returns

`Promise<Transaction>` - Prepared transaction for adding liquidity

### Example

```javascript
const weightParams = {
  amountX: 1000000n,
  amountY: 2000000n,
  binIds: [123454, 123455, 123456, 123457, 123458],
  weights: [10, 20, 40, 20, 10] // Percentage weights
};

const addLiquidityTx = await dlmmPool.addLiquidityByWeight(
  wallet.publicKey,
  weightParams
);

// Sign and send transaction
// const txHash = await connection.sendTransaction(addLiquidityTx, [wallet]);
```

## claimSwapFee

Claims accumulated swap fees from a position.

### Syntax

```javascript
async claimSwapFee(walletPubkey, positionPubkey)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `positionPubkey` | `PublicKey` | Public key of the position |

### Returns

`Promise<Transaction>` - Prepared transaction for claiming fees

### Example

```javascript
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);

if (positions.length > 0) {
  const claimFeeTx = await dlmmPool.claimSwapFee(
    wallet.publicKey,
    positions[0].publicKey
  );
  
  // Sign and send transaction
  // const txHash = await connection.sendTransaction(claimFeeTx, [wallet]);
}
```

## Liquidity Data Structures

### AddLiquidityParams

```typescript
interface AddLiquidityParams {
  amountX: bigint;
  amountY: bigint;
  strategy: StrategyType;
}
```

### RemoveLiquidityParam

```typescript
interface RemoveLiquidityParam {
  binId: number;
  liquidity: bigint;
  xAmount: bigint;
  yAmount: bigint;
}
```

### AddLiquidityByWeightParams

```typescript
interface AddLiquidityByWeightParams {
  amountX: bigint;
  amountY: bigint;
  binIds: number[];
  weights: number[];
}
```

### StrategyType

```typescript
enum StrategyType {
  SPOT_BALANCED,
  SPOT_IMBALANCED,
  CURVE_BALANCED,
  CURVE_IMBALANCED,
  BID_ASK_BALANCED,
  BID_ASK_IMBALANCED
}
```

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [Liquidity Management Example](../examples/liquidity-example.md)
