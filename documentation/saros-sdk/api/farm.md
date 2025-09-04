# Farm Functions API Reference: @saros-finance/sdk

Detailed documentation for all farm-related functions in the Saros SDK.

## Table of Contents

1. [getFarmInfo](#getfarminfo)
2. [getFarmPoolIdInfo](#getfarmpoolidinfo)
3. [getFarmPools](#getfarmpools)
4. [getFarmPoolsByLpMint](#getfarmpoolsbylpmint)
5. [getFarmPoolsByOwner](#getfarmpoolsbyowner)
6. [getFarmPoolsByRewardMint](#getfarmpoolsbyrewardmint)
7. [getFarmPoolsByUser](#getfarmpoolsbyuser)

## getFarmInfo

Fetches information about a specific farm.

### Syntax

```javascript
getFarmInfo(connection, farmAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `farmAddress` | `PublicKey` | Address of the farm |

### Returns

`Promise<FarmInfo | null>` - Farm information or null if not found

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { getFarmInfo } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const farmAddress = new PublicKey('FARM_ADDRESS');

const farmInfo = await getFarmInfo(connection, farmAddress);
console.log(farmInfo);
```

## getFarmPoolIdInfo

Fetches information about a specific farm pool by its ID.

### Syntax

```javascript
getFarmPoolIdInfo(connection, poolId)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `poolId` | `string` | ID of the farm pool |

### Returns

`Promise<FarmPoolInfo | null>` - Farm pool information or null if not found

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPoolIdInfo } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const poolId = 'POOL_ID';

const farmPoolInfo = await getFarmPoolIdInfo(connection, poolId);
console.log(farmPoolInfo);
```

## getFarmPools

Fetches all available farm pools.

### Syntax

```javascript
getFarmPools(connection)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |

### Returns

`Promise<FarmPoolInfo[]>` - Array of farm pool information

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPools } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');

const farmPools = await getFarmPools(connection);
console.log('Available farm pools:', farmPools);
```

## getFarmPoolsByLpMint

Fetches farm pools that use a specific LP token mint.

### Syntax

```javascript
getFarmPoolsByLpMint(connection, lpMintAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `lpMintAddress` | `string` | LP token mint address |

### Returns

`Promise<FarmPoolInfo[]>` - Array of farm pool information

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPoolsByLpMint } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const lpMintAddress = 'LP_TOKEN_MINT_ADDRESS';

const farmPools = await getFarmPoolsByLpMint(connection, lpMintAddress);
console.log('Farm pools using this LP token:', farmPools);
```

## getFarmPoolsByOwner

Fetches farm pools owned by a specific address.

### Syntax

```javascript
getFarmPoolsByOwner(connection, ownerAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `ownerAddress` | `string` | Owner address |

### Returns

`Promise<FarmPoolInfo[]>` - Array of farm pool information

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPoolsByOwner } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const ownerAddress = 'OWNER_ADDRESS';

const farmPools = await getFarmPoolsByOwner(connection, ownerAddress);
console.log('Farm pools owned by this address:', farmPools);
```

## getFarmPoolsByRewardMint

Fetches farm pools that reward a specific token.

### Syntax

```javascript
getFarmPoolsByRewardMint(connection, rewardMintAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `rewardMintAddress` | `string` | Reward token mint address |

### Returns

`Promise<FarmPoolInfo[]>` - Array of farm pool information

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPoolsByRewardMint } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const rewardMintAddress = 'REWARD_TOKEN_MINT_ADDRESS';

const farmPools = await getFarmPoolsByRewardMint(connection, rewardMintAddress);
console.log('Farm pools rewarding this token:', farmPools);
```

## getFarmPoolsByUser

Fetches farm pools that a specific user has staked in.

### Syntax

```javascript
getFarmPoolsByUser(connection, userAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `userAddress` | `string` | User address |

### Returns

`Promise<FarmPoolInfo[]>` - Array of farm pool information

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getFarmPoolsByUser } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const userAddress = 'USER_ADDRESS';

const farmPools = await getFarmPoolsByUser(connection, userAddress);
console.log('Farm pools this user has staked in:', farmPools);
```

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [Staking Operations Example](../examples/staking-example.md)
