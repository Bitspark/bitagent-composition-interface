# bitagent-composition-interface

Composition locks may carry an optional human-readable `title`. A bundle
manifest propagates that title for readers without changing the stable
composition identifier or the lock's machine identity fields.

This repository is the single agnostic home for the versioned contracts used by
composition, bundle verification, repository declarations, and runner
materialization. It contains data only. Schemas, fixtures, and rules live here.
The composition tool, provider runtime, runner, and SQL lab repositories may
implement or consume these forms, but this repository depends on none of them.

**Three of these forms have their home in the package
`@bitspark/repository-interface` now:** `bitspark.repository-targets/v1`,
`bitspark.machine-facts/v1` and `bitspark.machine-fact-values/v1`. What stands
there counts. The schemas, examples and rules for them here are a copy that
stays for whoever uses it, and it doesn't change any more.

Repository targets include caller argument declarations (`args` and
`argsRequired`) and structured pre-execution requirements. The `requires`
object can contain machine facts, secret handoffs (`use`, command index, tool,
and network reach), and typed needs for programs, pinned repositories,
reachable addresses, or secret uses. Secret values never appear in this form. A lock pick may select a consumer target with `runProfile` and a runtime output with `runOutput`; these are separate from the build lifecycle's `buildProfile`. The resulting bundle manifest may carry platform-resolved, shell-free `commands` with an archive-relative `cwd`, plus `requirements` copied from the selected target's declared facts and typed needs. Consumers enforce any post-extraction network boundary themselves. Bundle results record the network policy attached to each build or test step, the target commands covered by that step, and whether the composition tool enforced the policy. The current repository provider sets package-manager offline switches only, so its `enforced` value is `false`.
Every manifest `files` entry also carries a required boolean `executable` field. Consumers can use it to restore or verify execution mode after extraction, independently of ZIP metadata.
Version 2 manifests may also carry an ordered `steps` array. Each step has a consumer-selected `name` and the registered `kind` that performed it. The kind must occur in the manifest's `kinds` identities, so readers can identify the implementation family without loading it. Each runtime output records a producer declaration kind and slot path plus an `origin` identifying either a committed pick, commit, and blob digest or the registered step that made it. Handed build inputs are separate `inputs` entries with `role: "input"`, while produced files in `files` carry `role: "output"`. Installed packages carry address, name, version, integrity, and the files they own. Step evidence records credential use and reached addresses with explicit `unknown` values where the step cannot know. Archive envelopes declare `bundle/` and optional `bundle-inputs/` payload prefixes, and readers reject unaccounted entries.
Manifest components may carry `subdirectory` when a Git pick represents one repository folder. External lock inputs use the `input` file kind and have no component commit identity.
When requested, a bundle may preserve deterministic test-run output as files with the `test-report` manifest kind.

## Forms

- `bitagent.composition.lock/1`
- `bitagent.composition.bundle-request/1`
- `bitagent.composition.bundle/1`
- `bitagent.composition.bundle-result/1`
- `bitagent.composition.audit-report/1`
- `bitagent.composition.sources/1`
- `bitagent.composition.verified-bundle/1`
- `bitspark.repository-role/v1`
- `bitspark.repository-targets/v1`
- `bitspark.machine-facts/v1`
- `bitspark.machine-fact-values/v1`
- `bitspark.bundle-declaration/1`
- `bitspark.bundle-materialized/1`
- `bitspark.bundle-kind-contract/1`
- `bitspark.bundle-archive/1`
- `bitspark.bundle-declaration/2`
- `bitspark.bundle-materialized/2`
- `bitspark.bundle-kind-registration/2`
- `bitspark.bundle-lock/2`
- `bitspark.bundle-manifest/2`
- `bitspark.bundle-archive/2`
- `bitspark.bundle-post-archive-result/2`
- `bitspark.bundle-declaration/2`
- `bitspark.bundle-materialized/2`
- `bitspark.bundle-kind-registration/2`
- `bitspark.bundle-lock/2`
- `bitspark.bundle-manifest/2`

The five original composition forms retain their canonical field meanings and
checksums when they move here. Their schemas are in `forms/`. Consumers prove
their implementations against the fixtures under `fixtures/`.

The recursive declaration is the logical data-pack input. Each pack contains a
versioned `kind`, a set of named fact tuples, and named `slots` whose values are
packs of the same shape grouped into ordered arrays. A registry resolves every
child recursively, then invokes the registered kind's `compose` operation with
a per-kind scoped context. The same operation family can provide `decompose`
for the reverse direction. The materialized pack is recursive and serializable.
Physical handles remain runtime capabilities in the context or operation scope.
See `rules/bundle-declarations.md` for recipe addressing, normalization, and
cycle semantics.

`bitspark.bundle-kind-contract/1` describes the registered kind's logical and
materialized phases. It keeps port cardinality, ordering, identity, expected
child kinds, unknown-port handling, and slot-name normalization in a versioned
data contract without placing runtime contexts or host paths on the wire. Its
optional `materializedSlots` field states whether composition preserves the
child graph or transforms it under the materialized phase contract.

`bitspark.bundle-archive/1` describes the deterministic generic ZIP manifest
used when a materialized bundle is published as an offline archive. It names
the declaration and bundle roots, records the recipe digest and every archive
entry digest, and fixes the v1 policy to stored entries with a deterministic
timestamp. Archive readers must still enforce canonical ordering and the
cross-field checks that JSON Schema cannot express.

## Ownership and use

The interface definition is the schema and fixture data in this repository.
`bitagent-composition` implements validation and planning. The provider runtime
implements the verified-bundle opener boundary. The generic runner supplies
folders and machine facts. SQL lab repositories supply their own role and
targets declarations.

No form here names a specific SQL lab, runner, provider, or product. Repository
role documents necessarily name the interfaces a repository serves or uses.

## Local inspection

The repository intentionally has no build, install, or executable target. A
consumer validates `fixtures/valid/` and rejects the cases described by
`fixtures/expect.json` using the schemas in `forms/`. The composition tool has
the executable contract-fixture target because validation is an implementation
responsibility and this repository remains data-only.

Version 2 schemas are described in `rules/bundle-v2.md`. They are additive and leave the v1 forms callable for existing consumers.
