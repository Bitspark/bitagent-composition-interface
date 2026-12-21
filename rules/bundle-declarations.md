# Recursive bundle declarations

The recursive bundle declaration is the agnostic data contract for a
bundle-producing implementation. A data pack has a versioned `kind`, a set of
named fact tuples, and a map of named `slots`. Each slot contains another data
pack with the same shape.

The registry owns dispatch by `kind`. A registered implementation owns the
meaning and validation of its facts. The generic registry composes every slot
first and invokes the implementation with the data pack and the resulting slot
handles. Decomposition uses the same data-pack shape in the reverse direction.

The implementation SPI is:

```ts
type BundleFact = readonly [name: string, value: JsonValue];

type DataPack = {
  kind: string;
  facts: readonly BundleFact[];
  slots: Readonly<Record<string, DataPack>>;
};

type DataPackContext<T> = {
  context(): T;
  newContext(segment: string): DataPackContext<T>;
};

type DataPackKind<ComposeCapabilities, DecomposeCapabilities = ComposeCapabilities> = {
  compose(
    pack: DataPack,
    context: DataPackContext<ComposeCapabilities>,
  ): DataPack | Promise<DataPack>;
  decompose?(
    pack: DataPack,
    context: DataPackContext<DecomposeCapabilities>,
  ): DataPack | Promise<DataPack>;
};
```

`DataPack` is the same logical shape in both directions. Composition receives
a pack and returns a pack. Decomposition receives a materialized pack and
returns a pack that describes its recovered structure. Physical storage is a
registry-owned runtime detail. It is reached through the scoped capability in
the context and is never part of recipe identity.

`DataPackContext<T>` is the generic scope mechanism. The registry creates a
context for each registered kind, so parent and child kinds may use different
capability types. `newContext` preserves the capability type inside one kind's
scope while changing its relative scope. `T` must expose only scoped operations
and must not leak an unscoped host handle.

For filesystem-backed composition, a kind may supply this capability type:

```ts
type MaterializedPackHandle = {
  readonly kind: string;
  readonly facts: readonly BundleFact[];
};

type PackFileOperations = {
  mkdir(path?: string): Promise<void>;
  writeFile(path: string, bytes: Uint8Array): Promise<void>;
  readFile(path: string): Promise<Uint8Array>;
  list(path?: string): Promise<readonly PackEntry[]>;
  copy(pack: MaterializedPackHandle, path?: string): Promise<void>;
};
```

The handle identifies an already composed child. Its physical location remains
inside registry-owned state and is unavailable to the kind as a host path.

Other kinds may supply Git, archive, process, network, package, or database
capabilities through the same generic context mechanism. Capabilities that
affect output must be represented by facts or slots so the recipe address
remains complete.

Facts are a set of `[name, value]` statements. Consumers must reject duplicate
statement names and canonicalize statement order before calculating a recipe
address.
Slot names are non-empty strings, are part of the declaration, and must be
canonicalized by UTF-16 name order. Physical placement is session-local and
never participates in a recipe address. A kind that uses a slot name in a
capability path applies its own path-safety rules.

A recipe address includes the declaration kind, canonical facts, and each slot
name with the child recipe address. A kind is versioned and must change when
its implementation or output contract changes. Every output-affecting input
belongs in facts or in a nested slot declaration.

The registry may reuse a completed recipe directory and an in-flight build.
Finding the same recipe on the current ancestor path is a cycle and must fail.
The same recipe may appear in separate branches. Failed or incomplete outputs
are not reusable results.
