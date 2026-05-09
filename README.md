# adamant-deploy

Deployment tooling for Adamant Protocol nodes.

Docker images, systemd unit files, configuration templates, monitoring setups, and validator bootstrapping scripts. The operational software that supports the validator and witness nodes specified in [adamant](https://github.com/adamant-protocol/adamant).

## Status

Pre-alpha. Forthcoming alongside the reference implementation.

## What this is

The infrastructure-as-code for running an Adamant node — whether validator (Node Runner), witness (Node Watcher), prover, or service node. Includes:

- Docker images and compose files
- Systemd unit files for non-containerised deployments
- Default configuration templates
- Monitoring and alerting integration (Prometheus, Grafana)
- Validator bootstrapping scripts (key generation, stake registration, etc.)

## Who this is for

Operators of Adamant nodes — the first 75 Node Runners at genesis, witnesses, provers, and service node operators. The reference implementation in [adamant](https://github.com/adamant-protocol/adamant) is the actual node software; this repository is what makes running it operationally feasible.

## Quick start

(Forthcoming. Check back closer to testnet.)

## Hardware requirements

Per the Adamant specification, validators run on residential-fibre commodity hardware:

- Consumer desktop, 4–8 cores
- 16–32 GB RAM
- NVMe SSD, 500 GB minimum
- 1 Gbps symmetric residential fibre

Witnesses run on phone-class hardware. Provers require GPU-class hardware (RTX 4090 or equivalent). Service nodes run on commodity infrastructure.

## License

Apache License 2.0. See `LICENSE`.

## Links

- Protocol: [adamant](https://github.com/adamant-protocol/adamant)
- Specification: [adamant-spec](https://github.com/adamant-protocol/adamant-spec)
- Project homepage: [adamantprotocol.com](https://adamantprotocol.com)
