# Universal Observability Engine (UOE)
**Define once. Observe anywhere.**

This is the public homepage, documentation, package-release entry point and community collaboration repository for UOE, an independent initiative for vendor-neutral observability configuration translation and interoperability. The core migration engine is privately maintained.

## Project status
Specification and design stage. No production service, engine download, certified adapter or stable SDK has been released.

## Explore
- [Architecture and project vision](https://uoe.marellasunil.com)
- [Documentation](https://uoe.marellasunil.com/docs/)
- [Packages and release information](https://uoe.marellasunil.com/packages/)
- [Draft specification notes](specification/README.md)
- [Contribute an adapter or library](CONTRIBUTING.md)
- [Public issues and proposals](https://github.com/marellasunil/UOE-docs/issues)

The project aims to use typed, vendor-neutral intermediate representations and extensible adapters, with deterministic translation, semantic compatibility diagnostics and optional AI assistance. The future hosted migration workspace will leverage reviewed libraries and verified mappings.

## Contributors
Develop an independent library in your own repository, submit a public proposal with its URL and synthetic fixtures, and collaborate on the contract. The maintainer reviews submissions before any integration into the private core. Do not send sensitive telemetry, credentials, or proprietary configurations.

## Website development
Static GitHub Pages site. Run `python3 -m http.server 8000` from this repository and open http://localhost:8000. Publish from the `main` branch, repository root. The configured custom domain is `uoe.marellasunil.com`.

The Apache-2.0 license in this public repository applies to its public materials; engine releases and third-party libraries will carry their own applicable license terms.

Founded and maintained by Sunil Marella.
