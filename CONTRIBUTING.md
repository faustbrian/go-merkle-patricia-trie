# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected package's docs.
2. Run the narrow standalone baseline for the affected package.
3. Identify owned dependencies and reverse dependants of the affected package.
4. Preserve unrelated work and generated/corpus provenance.

The repository keeps package-specific verification inputs under source-owned
paths. `scripts/check.sh` runs the repository checks; tool versions are pinned
in `tools/go.mod`.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable entries in the
[specification decision register](docs/specification-decisions.md), and complete
the Specification Decisions section of the pull request template. An unresolved
interpretation or stale source pin is release-blocking; peer behavior cannot
silently select policy.

Mutation testing is optional and developer-local, not a PR prerequisite.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Use Go 1.27.2 for development and ordinary CI; the public minimum remains
Go 1.27.0. A standalone checkout supports ordinary tests and a focused active
fuzz smoke without sibling repositories or goal ledgers:

```bash
GOWORK=off go test ./...
GOWORK=off go test . -run '^$' -fuzz '^FuzzProofVerificationRejectsHostileInput$' -fuzztime=2s
```

Select the native fuzz target affected by your change. Ordinary tests exercise
deterministic fuzz seeds and corpus. The module declares no services or test
tags; filesystem tests use temporary local directories.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.
CI also runs the pinned Geth interoperability harness and a 10,000-iteration
fuzz smoke for each declared fuzz target.

Encoding, commitment and proof changes need the pinned Ethereum fixtures and
peer comparisons; storage changes need directly affected retention, recovery
and publication assertions. The EthereumJS comparison requires Node.js/npm and
the pinned EthereumJS packages; the Geth comparison uses the owned
`go.interop.mod` harness with the `interoperability` tag, not a sibling
checkout:

```bash
npm ci --ignore-scripts --no-audit --no-fund
GOWORK=off go test -tags=interoperability -run '^TestEthereumJS' -count=1 ./...
GOWORK=off go test -modfile=go.interop.mod -tags=interoperability -run '^TestGeth' -count=1 ./_interop
```

See [benchmark reproduction](docs/benchmarks.md) for selected performance
work. Report unavailable or failing checks without claiming release
readiness. CI/configuration-only changes do not require a library release.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
