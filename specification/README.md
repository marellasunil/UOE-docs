# Public specification design notes (draft)

UOE proposes a set of versioned, typed, vendor-neutral resource representations rather than a universal string converter. A source adapter parses a native artifact into a resource-specific intermediate representation. A target adapter compiles the representation into its native syntax or configuration.

The initial proposed scope is a narrow, verified subset of metric queries, starting with common aggregation, filtering and grouping semantics. Specific platform adapters will be identified after their capabilities and translation requirements have been evaluated. A metric-query IR needs to represent operation order, metric identity, dimensions, filters, aggregation, time windows, units, provenance and capability constraints. Other resource types—dashboards, alerts, SLOs and telemetry pipelines—will be considered after the foundation is tested.

Proposed diagnostics: exact, approximate, manual intervention required, unsupported. Syntactic validity does not establish semantic equivalence. An adapter contract must surface unsupported features and preserve provenance where possible.

These are non-normative public design notes. There is no stable SDK or integration contract yet. Open an issue in the public docs repository to contribute a proposal.
