# Stacking STX with Arkadiko Vaults

## Overview

Arkadiko offers a unique feature: you can stack your STX collateral while it's locked in a vault. This means you earn BTC rewards from Stacking while simultaneously borrowing USDA against your STX.

## How Stacking Works in Arkadiko

### Traditional Stacking vs Arkadiko Stacking

| Feature | Traditional Stacking | Arkadiko Stacking |
|---------|---------------------|-------------------|
| Lock Period | 1 cycle (2 weeks) | Flexible |
| Minimum STX | ~90,000 STX | No minimum |
| BTC Rewards | Yes | Yes (via pool) |
| Borrow Against | No | Yes (USDA) |
| Liquidity | Locked | Partial (USDA) |

### Stacking Flow

1. **Create Vault**: Deposit STX into an Arkadiko vault
2. **Enable Stacking**: Opt-in to stacking for your vault
3. **Earn Rewards**: Receive BTC stacking rewards each cycle
4. **Maintain Vault**: Keep collateralization ratio above minimum

### Stacking Contract Interaction

```clarity
;; Stack collateral from a vault
(contract-call? .arkadiko-stacker-v1-1 initiate-stacking
  (list .pox-pools-1-cycle-v2)
  u1 ;; vault-id
  u1000000 ;; lock-amount
)
```

## Risk Considerations

### Liquidation During Stacking

If STX price drops while your collateral is stacked:
- Your vault may become under-collateralized
- Liquidation cannot sell stacked STX immediately
- Protocol uses the stacking reserve to handle this edge case

### Reward Distribution

BTC rewards are distributed proportionally:
- Rewards accrue each stacking cycle
- Claim rewards through the Arkadiko interface
- Rewards are separate from your vault position

## Best Practices

1. **Conservative Ratios**: Maintain >300% collateral ratio when stacking
2. **Monitor Prices**: Watch STX/USD price for liquidation risk
3. **Cycle Timing**: Understand stacking cycle timing for withdrawals
4. **Diversify**: Don't stack all collateral — keep some liquid

## Contract Addresses (Mainnet)

| Contract | Address |
|----------|---------|
| Freddie (Vault Manager) | SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.arkadiko-freddie-v1-1 |
| Stacker | SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.arkadiko-stacker-v1-1 |
| Oracle | SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.arkadiko-oracle-v1-1 |
| USDA Token | SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.usda-token |
| DIKO Token | SP2C2YFP12AJZB1MADC7GJEDCFQTMKA8934Z1HHS5.arkadiko-token |
