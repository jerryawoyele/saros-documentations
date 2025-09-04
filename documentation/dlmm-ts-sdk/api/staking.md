# Staking Functions API Reference: @saros-finance/dlmm-sdk

Detailed documentation for all staking-related functions in the Saros DLMM TypeScript SDK.

## Table of Contents

1. [getStakingState](#getstakingstate)
2. [stakePosition](#stakeposition)
3. [unstakePosition](#unstakeposition)
4. [claimStakingRewards](#claimstakingrewards)
5. [Staking Data Structures](#staking-data-structures)

## getStakingState

Gets the current staking state for a user, including staked positions and rewards information.

### Syntax

```javascript
async getStakingState(userPubKey: PublicKey): Promise<StakingState>
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `userPubKey` | `PublicKey` | Public key of the user |

### Returns

`Promise<StakingState>` - Object containing staking state information

### Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const lbPair = await DLMM.create(connection, poolAddress);

// Get staking state
const stakingState = await lbPair.getStakingState(userPublicKey);

console.log('Staked positions:', stakingState.stakedPositions.length);
console.log('Total rewards:', stakingState.totalRewards.toString());
console.log('Reward rate:', stakingState.rewardRate.toString());
```

## stakePosition

Stakes an LP position to earn additional rewards.

### Syntax

```javascript
async stakePosition(userPubKey: PublicKey, positionPubKey: PublicKey): Promise<TransactionInstruction>
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `userPubKey` | `PublicKey` | Public key of the user |
| `positionPubKey` | `PublicKey` | Public key of the LP position to stake |

### Returns

`Promise<TransactionInstruction>` - Prepared instruction for staking position

### Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const lbPair = await DLMM.create(connection, poolAddress);

// Get user positions
const userPositions = await lbPair.getPositionsByUser(userPublicKey);

if (userPositions.length > 0) {
  const position = userPositions[0];
  
  // Create staking instruction
  const stakeIx = await lbPair.stakePosition(userPublicKey, position.publicKey);
  
  // Build and send transaction
  const stakeTx = await lbPair.buildSwapTransaction([stakeIx]);
  stakeTx.sign(wallet);
  const stakeSignature = await connection.sendTransaction(stakeTx);
  await connection.confirmTransaction(stakeSignature, 'confirmed');
  
  console.log('Position staked successfully:', stakeSignature);
}
```

## unstakePosition

Unstakes a previously staked LP position.

### Syntax

```javascript
async unstakePosition(userPubKey: PublicKey, stakedPositionPubKey: PublicKey): Promise<TransactionInstruction>
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `userPubKey` | `PublicKey` | Public key of the user |
| `stakedPositionPubKey` | `PublicKey` | Public key of the staked position |

### Returns

`Promise<TransactionInstruction>` - Prepared instruction for unstaking position

### Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const lbPair = await DLMM.create(connection, poolAddress);

// Get staking state
const stakingState = await lbPair.getStakingState(userPublicKey);

if (stakingState.stakedPositions.length > 0) {
  const stakedPosition = stakingState.stakedPositions[0];
  
  // Create unstaking instruction
  const unstakeIx = await lbPair.unstakePosition(userPublicKey, stakedPosition.positionAddress);
  
  // Build and send transaction
  const unstakeTx = await lbPair.buildSwapTransaction([unstakeIx]);
  unstakeTx.sign(wallet);
  const unstakeSignature = await connection.sendTransaction(unstakeTx);
  await connection.confirmTransaction(unstakeSignature, 'confirmed');
  
  console.log('Position unstaked successfully:', unstakeSignature);
}
```

## claimStakingRewards

Claims accumulated staking rewards.

### Syntax

```javascript
async claimStakingRewards(userPubKey: PublicKey): Promise<TransactionInstruction>
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `userPubKey` | `PublicKey` | Public key of the user |

### Returns

`Promise<TransactionInstruction>` - Prepared instruction for claiming rewards

### Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { PublicKey } from '@solana/web3.js';

// Load DLMM pool
const lbPair = await DLMM.create(connection, poolAddress);

// Claim rewards
const claimRewardsIx = await lbPair.claimStakingRewards(userPublicKey);

// Build and send transaction
const claimTx = await lbPair.buildSwapTransaction([claimRewardsIx]);
claimTx.sign(wallet);
const claimSignature = await connection.sendTransaction(claimTx);
await connection.confirmTransaction(claimSignature, 'confirmed');

console.log('Rewards claimed successfully:', claimSignature);

// Check rewards balance
const stakingState = await lbPair.getStakingState(userPublicKey);
console.log('Current rewards balance:', stakingState.totalRewards.toString());
```

## Staking Data Structures

### StakingState

```typescript
interface StakingState {
  stakedPositions: StakedPosition[];
  totalRewards: bigint;
  rewardRate: bigint;
  startTime: number;
  endTime: number;
}
```

### StakedPosition

```typescript
interface StakedPosition {
  positionAddress: PublicKey;
  stakedAmount: bigint;
  rewardsEarned: bigint;
  stakedTime: number;
}
```

### StakingConfig

```typescript
interface StakingConfig {
  stakingPoolAddress: PublicKey;
  rewardTokenMint: PublicKey;
  rewardRate: bigint;
  startTime: number;
  endTime: number;
}
```

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [Staking Example](../examples/staking-example.md)
