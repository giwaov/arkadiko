# Clarity Vault Design Patterns

## Introduction

This document describes the smart contract design patterns used in Arkadiko's vault system, implemented in the Clarity programming language on the Stacks blockchain.

## Core Patterns

### 1. Trait-Based Polymorphism

Arkadiko uses Clarity traits to define standard interfaces for tokens and reserve types:

```clarity
(define-trait ft-trait
  (
    (transfer (uint principal principal (optional (buff 34))) (response bool uint))
    (get-balance (principal) (response uint uint))
    (get-total-supply () (response uint uint))
  )
)
```

This allows the protocol to support multiple collateral types through a single vault interface.

### 2. Access Control with Contract Principals

```clarity
(define-data-var contract-owner principal tx-sender)

(define-read-only (get-contract-owner)
  (ok (var-get contract-owner))
)

(define-public (set-contract-owner (owner principal))
  (begin
    (asserts! (is-eq tx-sender (var-get contract-owner)) (err u401))
    (ok (var-set contract-owner owner))
  )
)
```

### 3. Data Map for Vault Storage

```clarity
(define-map vaults
  { id: uint }
  {
    owner: principal,
    collateral: uint,
    collateral-type: (string-ascii 12),
    collateral-token: (string-ascii 12),
    stacked-tokens: uint,
    revoked-stacking: bool,
    debt: uint,
    created-at-block-height: uint,
    updated-at-block-height: uint,
    stability-fee-accrued: uint,
    stability-fee-last-accrued: uint,
    is-liquidated: bool,
    auction-ended: bool,
    leftover-collateral: uint
  }
)
```

### 4. Oracle Price Feed Integration

```clarity
(define-read-only (get-stx-price)
  (let (
    (price-data (unwrap-panic (contract-call? .arkadiko-oracle-v1-1 get-price "STX")))
  )
    (get last-price price-data)
  )
)
```

### 5. Governor Pattern for Upgradability

The DAO governance pattern allows protocol upgrades through community voting:

1. Proposal is submitted with new contract references
2. DIKO holders vote on the proposal
3. If approved, the DAO contract updates the contract references
4. All future calls route through the new contracts

## Security Considerations

- **Reentrancy**: Clarity prevents reentrancy by design (no dynamic dispatch)
- **Integer Overflow**: Clarity uses safe arithmetic (panics on overflow)
- **Access Control**: Every public function should verify caller authorization
- **Oracle Manipulation**: Use time-weighted average prices and multiple data sources

## Testing Vault Contracts

```bash
# Run Clarinet tests
clarinet test

# Check contract analysis
clarinet check

# Deploy to testnet
clarinet deploy --testnet
```

## Further Reading

- [Clarity Language Reference](https://docs.stacks.co/clarity)
- [Arkadiko Smart Contracts](https://github.com/arkadiko-dao/arkadiko/tree/master/clarity/contracts)
