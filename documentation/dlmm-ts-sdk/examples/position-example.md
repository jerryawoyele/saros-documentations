# Position Management Example: @saros-finance/dlmm-sdk

This example demonstrates how to manage positions in Saros DLMM pools, including creating, querying, and closing positions.

## Code Example

```javascript
import { DLMM, StrategyType } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';

async function manageDlmmPositions() {
  try {
    // Initialize connection
    const connection = new Connection(RPC_ENDPOINT);
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const poolAddress = new PublicKey(POOL_ADDRESS);
    const dlmmPool = await DLMM.create(connection, poolAddress);
    
    console.log('Pool loaded successfully');
    
    // Get existing positions for the user
    console.log('Fetching user positions...');
    const existingPositions = await dlmmPool.getPositionsByUser(wallet.publicKey);
    
    console.log('Existing positions:', existingPositions.length);
    
    // Display details of existing positions
    existingPositions.forEach((position, index) => {
      console.log(`Position ${index + 1}:`);
      console.log('  Total X Amount:', position.totalXAmount.toString());
      console.log('  Total Y Amount:', position.totalYAmount.toString());
      console.log('  Position Count:', position.positionData.positionBinData.length);
      console.log('  Upper Bin ID:', position.positionData.upperBinId);
      console.log('  Lower Bin ID:', position.positionData.lowerBinId);
    });
    
    // Create a new position if none exist
    if (existingPositions.length === 0) {
      console.log('No existing positions found. Creating a new position...');
      
      const amountX = 500000n; // 0.5 token X
      const amountY = 1000000n; // 1 token Y
      
      const liquidityParams = {
        amountX,
        amountY,
        strategy: StrategyType.SPOT_IMBALANCED
      };
      
      const addLiquidityTx = await dlmmPool.addLiquidityByStrategy(
        wallet.publicKey,
        liquidityParams
      );
      
      console.log('New position creation transaction prepared successfully!');
    }
    
    // Get position information
    console.log('Getting detailed position information...');
    const positionInfo = await dlmmPool.getPositionsByUserAndLbPair(
      wallet.publicKey,
      poolAddress
    );
    
    console.log('Position information retrieved:', positionInfo.length);
    
    // Calculate position value
    if (positionInfo.length > 0) {
      const firstPosition = positionInfo[0];
      
      console.log('First position value calculation:');
      console.log('  X Amount:', firstPosition.totalXAmount.toString());
      console.log('  Y Amount:', firstPosition.totalYAmount.toString());
      
      // Get current price for value calculation
      const currentPrice = dlmmPool.getPriceOfBinByBinId(dlmmPool.activeBinId);
      console.log('  Current Price:', currentPrice.toFixed(8));
      
      // Calculate approximate position value in token Y
      const positionValueInY = firstPosition.totalXAmount * BigInt(Math.floor(currentPrice * 1e6)) / 1000000n + firstPosition.totalYAmount;
      console.log('  Approximate Position Value (Y):', positionValueInY.toString());
    }
    
    // Close a position (remove all liquidity)
    if (existingPositions.length > 0) {
      console.log('Closing first position...');
      
      const firstPosition = existingPositions[0];
      
      // Remove all liquidity from position
      const removeLiquidityTx = await dlmmPool.removeLiquidity(
        wallet.publicKey,
        firstPosition.positionData.positionBinData
      );
      
      console.log('Position closure transaction prepared successfully!');
    }
    
    return {
      poolAddress: dlmmPool.pubkey.toString(),
      existingPositions: existingPositions.length,
      positionInfo: positionInfo.length,
      newPositionCreated: existingPositions.length === 0,
      positionClosed: existingPositions.length > 0
    };
  } catch (error) {
    console.error('DLMM position management failed:', error);
    throw error;
  }
}

// Execute position management
manageDlmmPositions()
  .then(result => {
    console.log('DLMM position operations completed:', result);
  })
  .catch(error => {
    console.error('DLMM position management process failed:', error);
  });
```

## How to Run

1. Install dependencies:
   ```bash
   npm install @saros-finance/dlmm-sdk @solana/web3.js
   ```

2. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address

3. Run the script:
   ```bash
   node dlmm-position-management.js
   ```

## Expected Output

When run successfully, the script will output:

```
Loading DLMM pool...
Pool loaded successfully
Fetching user positions...
Existing positions: 1
Position 1:
  Total X Amount: 500000
  Total Y Amount: 1000000
  Position Count: 2
  Upper Bin ID: 123458
  Lower Bin ID: 123454
Getting detailed position information...
Position information retrieved: 1
First position value calculation:
  X Amount: 500000
  Y Amount: 1000000
  Current Price: 2.00000000
  Approximate Position Value (Y): 2000000
Closing first position...
Position closure transaction prepared successfully!
DLMM position operations completed: {
  poolAddress: 'ACTUAL_POOL_ADDRESS',
  existingPositions: 1,
  positionInfo: 1,
  newPositionCreated: false,
  positionClosed: true
}
```

## Key Points

1. **Position Querying**: Users can query their positions across all pools or specific pools.

2. **Position Details**: Each position contains detailed information about bin distribution and token amounts.

3. **Value Calculation**: Position value can be estimated using current pool prices.

4. **Position Closure**: Positions can be fully closed by removing all liquidity.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [API Reference: Position Functions](../api/position.md)
