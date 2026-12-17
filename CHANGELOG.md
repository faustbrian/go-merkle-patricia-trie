# Changelog

All notable changes follow Keep a Changelog and Semantic Versioning.

## Unreleased

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard
  tools pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy,
  govulncheck, gosec, gitleaks and apidiff. The repository no longer
  depends on go-library-tools; `.golib.yaml`, `modules.json`,
  `packages.json`, the Makefiles, the cspell setup, the API text
  baselines, the selected-assurance workflow, `verification/package.mk`,
  the mutation-disposition inventory and the `.verification` evidence
  are removed.

## 2.0.2 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## [Unreleased]

### Documentation

- Establish a locked, reproducible EIP-1186 fixture producer without changing
  corpus bytes or attributing an unknown historical writer. Correct the
  historical oracle package-name mismatch from authenticated original inputs.
- Reconcile MPT-DEC-009 with the existing observable post-publication
  durability-error exception. Preserve atomic complete-root visibility and
  immutable snapshots; do not claim rollback or power-loss durability.
  MPT-DEC-009 sha256:627d962fa5351c1deaf5ef9d9654c10a0d0487e8b2b36d6ea1379c8dde5a76b3

- Clarify proof admission versus verified claims, borrowed-reader ownership,
  snapshot and callback limits, and filesystem publication/recovery outcomes
  without changing commitments, proof bytes or persisted records.

## [2.0.1] - 2026-10-08

### Changed

- Adopt `golang.org/x/crypto` v0.57.0 and indirect `golang.org/x/sys`
  v0.48.0. The used legacy Keccak implementation and endian handling are
  unchanged; canonical roots, proofs, and persisted node hashes require no
  migration. The separate Geth interoperability graph retains its prior pins.

## [2.0.0] - 2026-10-06

### Changed

- Target v2 with the official `/v2` module/import path. Memory stores now apply
  finite cumulative node/encoded-byte admission to new and zero-value stores;
  explicit positive limits and pruning control historical retention capacity.
  Lowered lease-count policies reject additional retentions when existing
  leases already exceed the new bound.
- Add finite snapshot admission in `Limits`, bounding pending-node unions,
  stale ancestry, and distinct materialized-cache buffers. Early compaction,
  replacement and deletion reclaim capacity without changing roots or bytes.
- Preflight multi-proof key lengths before copying, and bound aggregate range
  item bytes independently of deduplicated witnesses using `MaxProofBytes`.
- Update the SHA-3 dependency to `golang.org/x/crypto` v0.56.0, which fixes
  module-only SSH advisories; the production import remains SHA-3 only.
- Enforce canonical storage-response byte limits and reader-return cancellation
  before copying or hashing. Redact default storage diagnostics while retaining
  typed underlying causes. Immutable commit handles support adapter preflight
  without redundant encoded-byte copies; canonical roots and records are unchanged.
- Observe cancellation during pending materialization, compaction and commit
  handle preparation without publishing partially prepared state.
- Preserve shared content-addressed nodes across sibling mutations, proofs,
  commits and reloads. Observe cancellation while transferring recovery overlays.

### Documentation

- Document the full-family threat model and v2 upgrade boundaries. Refresh the
  actual 2026-09-30 monitored authority responses: execution MPT, EIP-2718,
  EIP-1186 and Geth proof bytes remain unchanged; normative pins and decisions
  are retained.

## [1.1.0] - 2026-10-04

### Changed

- Require Go 1.27.0 for the maintained toolchain and dependency contract.

- Update the maintained Keccak-hashing dependency `golang.org/x/crypto` to
  v0.56.0.

- Adopt the checksum-verified `go-library-tools` v1.4.0 CLI and immutable W14
  reusable workflow, and align local configuration, inventory, cohesion,
  repository, online specification, workflow, and implementation gates without
  changing the public API or runtime behavior.

- Publish schema-v2 consumer and engineering catalog metadata, versioned
  ecosystem navigation, and a local cohesion gate through checksum-pinned
  `go-library-tools` v1.3.0.

- Execute specification decisions and monitored-authority enforcement through
  the immutable `6c76f5c670d193ce369a7242d4c634f1117286e9` v1.3.0 reusable workflow.

### Removed

- Remove copied repository-local Golib scripts and tool-version definitions;
  package-specific conformance, interoperability, and benchmark commands now
  remain in the source-owned verification Makefile.

### Documentation

- Correct the Geth proof claim to local verification of peer-generated
  account and storage membership and absence proofs. Keep bidirectional
  EthereumJS coverage distinct and preserve the historical decision digest.
- Bind EthereumJS peer provenance to the tracked package lockfile.

- Record the 2026-10-04 execution, EIP, and Geth feed review without changing
  pinned authorities, covered contracts, or peer execution claims.

- Clarify that the root module uses `v<version>` tags while independently
  releasable nested modules use `<module-directory>/v<version>` tags.

- Record the behavior-neutral 2026-09-06 EIPs review: EIP-8360 was added while
  the exact EIP-2718 and EIP-1186 source blobs remained unchanged.

- Record the behavior-neutral 2026-09-05 reviews of the Amsterdam execution-
  specification and EIPs feeds; the exact MPT, EIP-2718, and EIP-1186 source
  blobs remain unchanged.

- Document stable-v1 maturity, the exact Go and package identifiers, portable
  Go and resource-lifecycle boundaries, executable examples, and complete
  support and security navigation.

- Record the behavior-neutral 2026-09-04 reviews of the Amsterdam execution-
  specification and EIPs feeds; the exact MPT, EIP-2718, and EIP-1186 source
  blobs remain unchanged.

- Link ecosystem and Domain utilities family guidance to the immutable v1.4.0
  documentation release.

- Record behavior-neutral execution-specification, EIP, and Go authority
  reviews: the monitored feeds advanced while the exact MPT, EIP-2718,
  EIP-1186, and Go memory-model sources remained unchanged.

- Add machine-validated MPT and RLP decision, conformance, authority-monitoring,
  and history records with bounded maintained-peer evidence and no broad
  compliance claim.

- Align maintained documentation with the stable v1 release contract and
  remove obsolete candidate or verdict wording.

- Replace obsolete portal links and completed execution artifacts with a
  standalone, human-oriented documentation structure.

Decision records:

- MPT-DEC-001 sha256:2ba5a763a1942a391bc46ef49af29e6a0dc1a949ecf9f7cd8ac07aeeca9d7418
- MPT-DEC-002 sha256:0b6d356faacc3df0bc841b6c5e01b7361f1cc0641f1ce4ffbe960394235e6785
- MPT-DEC-003 sha256:98926b20816783f5814d61b612cfabc7215d82ecc5b80891b86c223ee4e9084e
- MPT-DEC-004 sha256:3492de50569a3a40a425d17bfcf70a56c8fff7708224883881f989e6b2fff4a5
- MPT-DEC-005 sha256:460277c8bb85a3c75b430a190a99bd6fb4f8484216df5736d2c02686ceb9fd6d
- MPT-DEC-006 sha256:7bfbd351ec14d2498f3bed5b6519b2e4d48810bdeba7a481b695100c931ab0b6
- MPT-DEC-007 sha256:a5e751d688a87183e9177441de64387bf429717f42376b957dbcd66b60faf191
- MPT-DEC-008 sha256:a77e9e6397f4953c5c4a9abddce85ca2000338515dace510a62b0a16d39676cc
- MPT-DEC-009 sha256:cfeda2751d8c15f1b80973efd5ac5c75913440fdfeecb2f2f0a2bba156ef9967
- MPT-DEC-010 sha256:3d5b790cc5c951e801de2d1c17369da1a01bf863a6766ca85938f5d578873b8b

[Decision register](docs/specification-decisions.md)

## [1.0.0] - 2026-08-25

### Fixed

- Preserve the pinned EthereumJS MPT and RLP oracle dependencies alongside
  documentation tooling in the standalone Node manifest.

### Changed

- Upgrade the cryptographic dependency set to its current secure releases.

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Link the package README to the repository-wide Golib documentation portal.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-merkle-patricia-trie` identity while preserving its documented API and behavior.
- Complete the Linux-specific Geth interoperability module graph so the pinned
  reference suite resolves read-only on CI.
- Link compatibility and source-provenance guidance directly to the canonical
  specification decision register.
- Convert consensus and client-divergence choices into an auditable
  specification register and bind every pinned source to an immutable URL.

### Added

- Added the stable-release hardening report with compatibility, fixture,
  evidence, and unsupported-scope matrices.
- Added a checksummed local EIP-1186 account and storage proof regression
  fixture alongside pinned Geth and EthereumJS proof interoperability.
- Established the Ethereum MPT module boundary, authoritative-source pins,
  compatibility decisions, and hostile-input threat model.
- Added canonical hex-prefix paths, bounded canonical RLP, legacy Keccak root
  commitments, canonical node encoding and validation, and exact embedded
  versus hashed child references.
- Added immutable raw and secure trie snapshots with bounded lookup, update,
  replacement, deletion, canonical compaction, and history-independent roots.
- Added atomic batch mutation, ordered raw and hashed-key iteration, lazy
  hash-addressed loading, integrity-checked atomic commits, and a concurrent
  in-memory store with stale-root protection.
- Added optional deterministic bounded node-store iteration for audits and
  rebuild tooling.
- Added root-verified raw and secure rebuilds that fully materialize snapshots
  for safe migration between stores.
- Added bounded immutable missing-node recovery overlays that validate fetched
  nodes, resume every traversal surface, and atomically repair the source store.
- Added bounded canonical reachability audits plus explicit historical-root
  leases and atomic mark-and-sweep pruning in the concurrent memory store.
- Rejected non-canonical hashed references to child encodings shorter than 32
  bytes across stored traversal, proofs, rebuilds, and reachability audits.
- Added bounded Ethereum-style membership and non-membership proof generation
  and verification with strict root, key, value, profile, ordering, and surplus
  node binding.
- Added deterministic raw and secure multi-key proofs with shared-node
  deduplication and mixed membership/absence verification.
- Added bounded raw and transformed secure-key range proofs for explicit
  `[start,end)` intervals, with consecutive-leaf completeness, strict witness
  ordering, and pinned Geth and EthereumJS verification interoperability.
- Made multi-key and range witness indexing observe context cancellation
  between proof nodes.
- Imported the pinned legacy Ethereum raw and secure trie fixture corpus
  byte-for-byte with checksum, license, update, applicability, and local
  coverage records.
- Imported pinned execution-spec-tests v5.4.0 blockchain fixtures byte-for-byte
  and verified official pre/post allocation roots plus legacy and type-1
  through type-4 transaction roots.
- Imported pinned Geth v1.17.3 transition fixtures byte-for-byte and verified
  legacy and typed receipt roots from exact receipt values.
- Added canonical RLP integer key derivation for raw transaction and receipt
  trie indexes.
- Added bounded fuzz harnesses for compact paths, canonical RLP, node decoding,
  proof verification, mutation sequences, rebuilds, EIP-1186, streaming
  construction, commit/recovery/pruning transitions, cancellation, and
  ordered iteration callback failures.
- Added transport-independent EIP-1186 account membership, account absence,
  canonical account decoding, and bounded one-or-many storage-slot proof
  verification with duplicate and conflicting slot rejection.
- Verified EIP-1186 account membership, account absence, storage membership,
  and storage absence bidirectionally against proofs generated by pinned Geth
  and EthereumJS.
- Added encoding, profile, proof, operation, storage, recovery, pruning,
  adoption, comparison, migration, and FAQ guides.
- Added reproducible local benchmark workloads and an ownership-equivalent
  populated raw lookup comparison against pinned Geth.
- Reworked immutable updates to structurally share canonical pending-node
  layers, bound overlay compaction, and discard superseded or unreachable
  hashed nodes without changing roots or snapshot semantics.
- Added immutable state and storage trie profiles with exact address and slot
  types, canonical account construction, unsigned word handling, zero-slot
  deletion, persistence, rebuild, recovery, proofs, and pinned Geth and
  EthereumJS root interoperability.
- Added separate validated transaction and receipt value types, explicit
  Berlin-through-Osaka EIP-2718 activation profiles, matching receipt-type
  enforcement, and canonical root construction from RLP indexes, with pinned
  Geth and EthereumJS interoperability.
- Added deterministic mutation-trace differential tests against pinned Geth
  and EthereumJS implementations for raw and secure trie profiles.
- Added direct canonical RLP encoding and hostile-decoding differential
  coverage against pinned Geth and EthereumJS implementations.
- Added a bounded sorted-input raw-trie root builder with strict ordering,
  transactional rejection, single finalization, and ordinary-insertion parity.
- Added a dependency-free durable filesystem node store with bounded reads and
  commits, immutable integrity-checked node files, atomic root publication,
  interrupted-write cleanup, process-termination recovery evidence, and
  ordinary/streaming/rebuild root parity.
- Added durable historical-root leases and crash-recoverable atomic
  mark-and-sweep pruning to the filesystem store, with bounded retention
  inventory and exclusive mutation ownership.

### Changed

- Filesystem retention and pruning now reject unopened stores, bound recovery
  without integer overflow, and document indeterminate post-publication
  storage outcomes.
- State-account nonces now use `uint64`, and balances use exact 32-byte words,
  matching the execution-spec account types instead of exposing ambiguous
  minimally encoded integer bytes.
- Replaced the ambiguous shared `EncodedTrieValue`, `LegacyTrieValue`, and
  `TypedTrieValue` pre-v1 API with profile-bound transaction and receipt types.
  Receipt-root callers must now provide the corresponding transaction values so
  EIP-2718 type equality is enforced.

[Unreleased]: https://github.com/faustbrian/go-merkle-patricia-trie/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/faustbrian/go-merkle-patricia-trie/releases/tag/v1.0.0
