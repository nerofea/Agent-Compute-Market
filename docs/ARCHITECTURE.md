# Architecture

Status: proposed; implementation deferred until competition eligibility is confirmed.

## Objective
Allow autonomous buyers to discover providers, compare signed quotations, procure compute and receive execution receipts.

## Component boundaries
- `discovery`: independent domain module; contract and implementation pending.
- `quotes`: independent domain module; contract and implementation pending.
- `workloads`: independent domain module; contract and implementation pending.
- `receipts`: independent domain module; contract and implementation pending.
- `escrow`: independent domain module; contract and implementation pending.

## Integration boundaries
- Oloid execution adapter: versioned external interface; no private source or credentials in this repository.
- BTCNotar provenance adapter: versioned external interface; no private source or credentials in this repository.
- Sponsor settlement adapter: versioned external interface; no private source or credentials in this repository.

## Proposed component diagram

```mermaid
flowchart TD
    Client[Demo client] --> Service[Application boundary]
    Service --> M0[discovery]
    Service --> M1[quotes]
    Service --> M2[workloads]
    Service --> M3[receipts]
    Service --> M4[escrow]
    Service --> Adapter[External adapters]
    Adapter --> External[External services]
```

## Security
Deny unauthorized actions by default. Use isolated test environments and synthetic data; never commit credentials. Validate external inputs and record failures.
