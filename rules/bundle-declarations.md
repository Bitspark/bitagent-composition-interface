# Recursive bundle declarations

The recursive bundle declaration is the agnostic data contract for a
bundle-producing implementation. A data pack has a versioned `kind`, a set of
named fact tuples, and a map of named ports. Each port contains an ordered list
of child packs with the same logical shape.

```ts
type BundleFact = readonly [name: string, value: JsonValue];

type SlotMap<P> = Readonly<Record<string, readonly P[]>>;

type LogicalPack = {
  kind: string;
  facts: readonly BundleFact[];
  slots: SlotMap<LogicalPack>;
};

type MaterializedPack = {
  kind: string;
  facts: readonly BundleFact[];
  slots: SlotMap<MaterializedPack>;
};
```

The declaration form is defined by `forms/bundle-declaration.schema.json`.
The serializable materialized form is defined by
`forms/bundle-materialized.schema.json`.

## Registry and codec responsibilities

The registry owns dispatch by `kind`, child-first traversal, operation scope,
cycle detection, and recipe reuse. A registered implementation owns the
meaning of its facts and the rules for each named port. The registry must
normalize and validate a declaration before starting side-effectful child
composition.

The phase-specific SPI is:

```ts
type DataPackContract = {
  form: 'bitspark.bundle-kind-contract/1';
  kind: string;
  materializedSlots?: 'preserve' | 'transform';
  logical: PhaseContract;
  materialized: PhaseContract;
};

type PhaseContract = {
  unknownPorts: 'reject' | 'allow';
  ports: Readonly<Record<string, PortContract>>;
  unknownPortRule?: PortContract;
  slotNameNormalization?: 'none' | 'path' | 'string' | 'package' | 'digest' | 'lowercase';
};

type PortContract = {
  min: number;
  max: number | 'many';
  ordering: 'ordered' | 'set' | 'multiset';
  identity?:
    | { kind: 'fact'; name: string; normalize?: 'none' | 'path' | 'string' | 'package' | 'digest' | 'lowercase' }
    | { kind: 'digest' };
  expectedKinds?: readonly string[];
};

type NodeMetadata = {
  operation: 'compose' | 'decompose';
  path: readonly (string | number)[];
  signal: AbortSignal;
};

type DataPackCodec<ComposeContext, DecomposeContext = ComposeContext> = {
  createComposeContext(scope: ContextScope, meta: NodeMetadata): ComposeContext;
  compose(
    pack: {
      kind: string;
      facts: readonly BundleFact[];
      slots: SlotMap<MaterializedPack>;
    },
    context: ComposeContext,
    meta: NodeMetadata,
  ): MaterializedPack | Promise<MaterializedPack>;
  createDecomposeContext(scope: ContextScope, meta: NodeMetadata): DecomposeContext;
  decompose(
    pack: {
      kind: string;
      facts: readonly BundleFact[];
      slots: SlotMap<LogicalPack>;
    },
    context: DecomposeContext,
    meta: NodeMetadata,
  ): LogicalPack | Promise<LogicalPack>;
};
```

The logical and materialized phases may use different port contracts. This
allows a compiler or archive provider to transform a child graph while still
requiring every returned slot to satisfy the materialized contract. The
optional `materializedSlots` declaration makes that choice explicit. `preserve`
requires the recursive child slots to survive composition. `transform` permits
the materialized contract to define a different slot graph. A provider that
must preserve provenance edges can choose `preserve` without imposing it on
every kind.

Contexts are per-kind capabilities. The registry may supply different context
types to parent and child kinds. A context may be nested to a relative scope,
but a runtime handle or host path must not enter facts, declarations, or
materialized packs.

The registry owns one operation scope for each public compose or decompose
operation. The scope carries cancellation, capability acquisition, and cleanup
for resources such as temporary directories, transactions, readers, or process
sessions. Codec context factories may be synchronous plain capability
factories. The registry closes the operation scope after traversal completes or
fails.

## Port schema and canonical form

The generic slot shape permits zero, one, or many children. Each kind declares
the rules for its ports in `forms/bundle-kind-contract.schema.json`:

```ts
type PortOrder = 'ordered' | 'set' | 'multiset';

type IdentityRule =
  | { kind: 'fact'; name: string }
  | { kind: 'digest' };

type SlotRule = {
  min: number;
  max: number | 'many';
  ordering: PortOrder;
  identity?: IdentityRule;
  expectedKinds?: readonly string[];
};
```

Declared optional ports omitted by input normalize to `[]`. The canonical
serializer emits declared ports with empty arrays. Unknown ports are rejected
unless the phase allows them and supplies `unknownPortRule`. Required ports with
no children fail cardinality validation. Slot names may be normalized only when
the phase contract declares a `slotNameNormalization` rule.

Ordered ports preserve child order. Set ports sort by a declared stable
identity and reject duplicate identities. Multiset ports sort canonically while
preserving multiplicity. A set-like port must declare an identity fact or an
explicit digest identity. The registry hashes only the normalized form.

Facts are a set of `[name, value]` statements. Consumers reject duplicate
statement names and canonicalize statement order before calculating a recipe
address. Port names are canonicalized by UTF-16 code-unit order. The recipe
address includes the kind, canonical facts, every port name, and every child
recipe address in its canonical order.

## Materialization and references

`MaterializedPack` is a serializable recursive result. It is suitable for
hashing, persistence, transfer, and offline decomposition. A physical output
directory, open file, reader, or writer is a runtime capability supplied by a
context or operation scope.

External artifacts may carry a serializable reference in facts or use an
explicit versioned reference pack kind:

```ts
{
  kind: 'bitspark.artifact.ref/1',
  facts: [
    ['uri', 's3://bucket/object'],
    ['digest', 'sha256:...']
  ],
  slots: {}
}
```

The base wire model is tree-shaped. Shared subtrees, cross-pack links, and
cycles require an explicit reference kind with its own resolver and identity
rules. They do not appear as opaque host objects in a slot array.

## Edge metadata

The base slot type contains child packs only. Relationship facts are modeled as
an explicit edge or relationship pack when a kind needs mount paths, dependency
scope, priority, aliases, or conditional inclusion. A future version may add a
versioned entry-slot contract if relationship metadata becomes pervasive.

## Addressing and reuse

A kind is versioned and changes when its implementation or output contract
changes. Every output-affecting input belongs in facts or a nested declaration.
The registry may reuse a completed recipe directory and an in-flight build.
Finding the same recipe on the current ancestor path is a cycle and must fail.
The same recipe may appear in separate branches. Failed or incomplete outputs
are not reusable results.

## Generic archive manifest

The optional offline representation uses the versioned
`bitspark.bundle-archive/1` manifest in
`forms/bundle-archive.schema.json`. Its `format` is `zip`, its `root` is
`bundle/`, and its `declaration` descriptor identifies the canonical
`bundle-declaration.json` entry. `files` contains descriptors for the
materialized entries below that root. Each descriptor records its path, byte
length, SHA-256 digest, entry type, executable bit, and a relative link target
for symlinks.

The v1 policy uses stored ZIP entries and deterministic timestamps. Consumers
must additionally check descriptor ordering, duplicate paths, entry-to-
descriptor equality, canonical JSON bytes, and the recipe digest relation to
the declaration. Those cross-field checks are implementation responsibilities
because they cannot be expressed by the shared JSON Schema alone.
