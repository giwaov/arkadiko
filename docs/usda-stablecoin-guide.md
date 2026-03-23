# USDA Stablecoin Integration Guide

## Overview

USDA is the first decentralized stablecoin on the Stacks blockchain, built by Arkadiko Protocol. It is soft-pegged to the US Dollar and backed by STX collateral locked in smart contract vaults.

## How USDA Works

### Minting USDA

1. **Deposit Collateral**: Lock STX tokens into an Arkadiko vault
2. **Set Collateral Ratio**: Maintain a minimum collateralization ratio (typically 200%)
3. **Mint USDA**: Borrow USDA against your locked STX collateral
4. **Use USDA**: Trade, provide liquidity, or use in DeFi protocols

### Vault Management

```clarity
;; Example: Creating a vault
(contract-call? .arkadiko-freddie-v1-1 collateralize-and-mint
  u1000000 ;; STX amount (in micro-STX)
  u500000  ;; USDA to mint (in micro-USDA)
  "STX-A"  ;; vault type
  .arkadiko-stx-reserve-v1-1
  .arkadiko-token
  .usda-token
  .arkadiko-collateral-types-v1-1)
```

### Liquidation

If your vault's collateral ratio falls below the minimum threshold:

- **Partial Liquidation**: A portion of collateral is sold to restore the ratio
- **Full Liquidation**: If ratio drops too low, entire vault is liquidated
- **Auction**: Liquidated collateral is sold through Arkadiko's auction mechanism

## DIKO Governance Token

DIKO is the governance token of Arkadiko Protocol:

- Vote on protocol parameters
- Earn staking rewards
- Participate in governance proposals

## Integration Examples

### Reading Vault Data

```javascript
import { callReadOnlyFunction, cvToJSON } from '@stacks/transactions';

async function getVaultById(vaultId) {
  const result = await callReadOnlyFunction({
    contractAddress: 'SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5',
    contractName: 'arkadiko-freddie-v1-1',
    functionName: 'get-vault-by-id',
    functionArgs: [uintCV(vaultId)],
    network: 'mainnet',
  });
  return cvToJSON(result);
}
```

### Swapping on Arkadiko DEX

```javascript
async function swapSTXForUSDA(amount) {
  const txOptions = {
    contractAddress: 'SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5',
    contractName: 'arkadiko-swap-v2-1',
    functionName: 'swap-x-for-y',
    functionArgs: [
      contractPrincipalCV('SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5', 'wrapped-stx-token'),
      contractPrincipalCV('SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5', 'usda-token'),
      uintCV(amount),
      uintCV(0),
    ],
    network: 'mainnet',
  };
  return makeContractCall(txOptions);
}
```

## Resources

- [Arkadiko Documentation](https://docs.arkadiko.finance/)
- [USDA Token Contract](https://explorer.stacks.co/txid/SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.usda-token)
- [Arkadiko GitHub](https://github.com/arkadiko-dao/arkadiko)
