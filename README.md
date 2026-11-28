# Agent Compute Market

Allow autonomous buyers to discover providers, compare signed quotations, procure compute and receive execution receipts.

## Hackathon
- Event: [ETHGlobal Agentic Markets](https://ethglobal.com/events/agenticmarkets)
- Advertised deadline: 2026-12-10 (confirm official timezone and rules).
- Status: preparatory scaffold; no submission functionality implemented.

## Product integration
BTCNotar / Oloid. External product integrations are planned API boundaries, not bundled proprietary source.

## Proposed stack
Rust, TypeScript, Solidity, PostgreSQL. Versions and sponsor requirements remain to be confirmed.

## Target demonstration
Demonstrate one request, competing quotes, authorized test settlement and a receipt; a signed receipt is not independent proof of execution.

## Repository structure
- `docs/`: architecture, roadmap and competition compliance.
- `modules/`: planned domain module boundaries.
- `integrations/`: external adapter contracts and integration notes.
- `tests/`: acceptance test plan.
- `demo/`: demonstration instructions and fixture plan.

No executable application exists yet. See [roadmap](docs/ROADMAP.md) and [competition notes](docs/HACKATHON.md).

## Author
Nerofea — nerofea.official@gmail.com

## License
See the existing LICENSE file if present. Third-party and network-specific terms must be reviewed separately.
