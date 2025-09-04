# Stake Functions API Reference: @saros-finance/sdk

Detailed documentation for all stake-related functions in the Saros SDK.

## Table of Contents

1. [stakeLpTokens](#stakelptokens)
2. [unstakeLpTokens](#unstakelptokens)
3. [claimRewards](#claimrewards)
4. [getUserStakeInfo](#getuserstakeinfo)
5. [getStakePoolInfo](#getstakepoolinfo)

## stakeLpTokens

Stakes LP tokens in a farm to earn rewards.

### Syntax

```javascript
stakeLpTokens(connection, walletAddress, userLpTokenAccount, lpTokenAmount, farmAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `walletAddress` | `string` | User's wallet address |
| `userLpTokenAccount` | `PublicKey` | User's LP token account |
| `lpTokenAmount` | `number` | Amount of LP tokens to stake |
| `farmAddress` | `PublicKey` | Address of the farm |

### Returns

`Promise<StakeResult>` - Stake result containing transaction hash or error message

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { stakeLpTokens } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const walletAddress = 'USER_WALLET_ADDRESS';
const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
const lpTokenAmount = 1000000; // 1 LP token
const farmAddress = new PublicKey('FARM_ADDRESS');

const stakeResult = await stakeLpTokens(
  connection,
  walletAddress,
  userLpTokenAccount,
  lpTokenAmount,
  farmAddress
);

if (!stakeResult.isError) {
  console.log('LP tokens staked successfully! Transaction hash:', stakeResult.hash);
} else {
  console.error('Failed to stake LP tokens:', stakeResult.mess);
}
```

## unstakeLpTokens

Unstakes LP tokens from a farm.

### Syntax

```javascript
unstakeLpTokens(connection, walletAddress, userLpTokenAccount, lpTokenAmount, farmAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `walletAddress` | `string` | User's wallet address |
| `userLpTokenAccount` | `PublicKey` | User's LP token account (to receive tokens) |
| `lpTokenAmount` | `number` | Amount of LP tokens to unstake |
| `farmAddress` | `PublicKey` | Address of the farm |

### Returns

`Promise<UnstakeResult>` - Unstake result containing transaction hash or error message

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { unstakeLpTokens } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const walletAddress = 'USER_WALLET_ADDRESS';
const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
const lpTokenAmount = 500000; // 0.5 LP token
const farmAddress = new PublicKey('FARM_ADDRESS');

const unstakeResult = await unstakeLpTokens(
  connection,
  walletAddress,
  userLpTokenAccount,
  lpTokenAmount,
  farmAddress
);

if (!unstakeResult.isError) {
  console.log('LP tokens unstaked successfully! Transaction hash:', unstakeResult.hash);
} else {
  console.error('Failed to unstake LP tokens:', unstakeResult.mess);
}
```

## claimRewards

Claims rewards from a farm.

### Syntax

```javascript
claimRewards(connection, walletAddress, userRewardTokenAccount, farmAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `walletAddress` | `string` | User's wallet address |
| `userRewardTokenAccount` | `PublicKey` | User's reward token account |
| `farmAddress` | `PublicKey` | Address of the farm |

### Returns

`Promise<ClaimResult>` - Claim result containing transaction hash or error message

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { claimRewards } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const walletAddress = 'USER_WALLET_ADDRESS';
const userRewardTokenAccount = new PublicKey('USER_REWARD_TOKEN_ACCOUNT');
const farmAddress = new PublicKey('FARM_ADDRESS');

const claimResult = await claimRewards(
  connection,
  walletAddress,
  userRewardTokenAccount,
  farmAddress
);

if (!claimResult.isError) {
  console.log('Rewards claimed successfully! Transaction hash:', claimResult.hash);
} else {
  console.error('Failed to claim rewards:', claimResult.mess);
}
```

## getUserStakeInfo

Fetches information about a user's stake in a specific farm.

### Syntax

```javascript
getUserStakeInfo(connection, userAddress, farmAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `userAddress` | `string` | User's address |
| `farmAddress` | `PublicKey` | Address of the farm |

### Returns

`Promise<UserStakeInfo | null>` - User stake information or null if not found

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { getUserStakeInfo } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const userAddress = 'USER_ADDRESS';
const farmAddress = new PublicKey('FARM_ADDRESS');

const userStakeInfo = await getUserStakeInfo(connection, userAddress, farmAddress);
console.log('User stake info:', userStakeInfo);
```

## getStakePoolInfo

Fetches information about a specific stake pool.

### Syntax

```javascript
getStakePoolInfo(connection, poolAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `poolAddress` | `PublicKey` | Address of the stake pool |

### Returns

`Promise<StakePoolInfo | null>` - Stake pool information or null if not found

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { getStakePoolInfo } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const poolAddress = new PublicKey('STAKE_POOL_ADDRESS');

const stakePoolInfo = await getStakePoolInfo(connection, poolAddress);
console.log('Stake pool info:', stakePoolInfo);
```

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [Staking Operations Example](../examples/staking-example.md)
