# Contributing to the UOE adapter ecosystem

UOE's engine is privately maintained. The public documentation repository is the collaboration channel for adapter specifications, example mappings, synthetic tests and independently developed libraries. The hosted service and downloadable packages are planned; the adapter API is not yet stable.

## How to propose a library
1. Open a public issue in this repository describing the source/target platform, resource type and intended semantics.
2. Agree on the supported subset and proposed contract before investing in implementation.
3. Develop the library in your own repository, including instructions, version, license, tests and a clear compatibility matrix.
4. Share the repository URL, intended version/tag or commit, capability list, and test evidence in the issue. Fork/pull requests to this public repository are also welcome for docs, examples and draft specifications.
5. The UOE maintainer reviews each submission; the contributor's library may be integrated into the private engine only after appropriate licensing permissions, security checks, semantic validation and compatibility review. Submission does not guarantee acceptance or release.

## Submission checklist
- Supported platform and versions; supported resource types.
- Import and/or export direction, data-model semantics and known limitations.
- Deterministic tests and original or appropriately licensed synthetic fixtures.
- Exact, approximate, manual and unsupported mapping behavior.
- Package/dependency manifest, license and security considerations.
- No credentials, real customer telemetry, production dashboards or employer-proprietary content.

## Public contribution areas
- Query/semantic model design and capability mapping.
- Adapter architecture and test fixtures.
- Documentation, benchmarking ideas and reproducible evaluation.
- AI-assisted translation research with deterministic validation.

A contributor may retain their own repository and maintenance responsibility; UOE does not claim ownership of submitted third-party libraries. Integration arrangements will be discussed individually. The public repo license applies to contributions made to this repo.
