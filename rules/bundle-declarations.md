# Recursive bundle declarations

The recursive bundle declaration is the agnostic contract for a
bundle-producing implementation. A declaration has a versioned `kind`, a set
of named fact tuples, and a map of named `slots`. Each slot contains another
declaration with the same shape.

The registry owns dispatch by `kind`. A registered implementation owns the
meaning and validation of its declaration facts. The generic registry
materializes every slot first and invokes the implementation with the facts and
the resulting slot handles.

The implementation SPI is:

```ts
type BundleFact = readonly [name: string, value: JsonValue];

type Bundle = {
  path: string;
  facts: readonly BundleFact[];
};

type BundleMaterialization = {
  path?: string;
  facts: readonly BundleFact[];
};

type BundleContext = {
  output: {
    mkdir(relativePath?: string): Promise<void>;
    writeFile(relativePath: string, bytes: Uint8Array): Promise<void>;
    readFile(relativePath: string): Promise<Uint8Array>;
    setExecutable(relativePath: string, executable: boolean): Promise<void>;
    copy(bundle: Bundle, relativePath?: string): Promise<void>;
    newContext(relativePath?: string): BundleContext['output'];
  };
};

type BundleMaterializer = {
  materialize(
    facts: readonly BundleFact[],
    slots: Readonly<Record<string, Bundle>>,
    context: BundleContext,
  ): BundleMaterialization | Promise<BundleMaterialization>;
};
```

The registry fills the returned bundle path with its session-local recipe
directory. A materializer may omit `BundleMaterialization.path` because it
writes through the scoped output capability. Returned materialization facts
describe the produced directory and are available to the parent through its
slot bundle.
Neither returned field participates in the recipe address. The materializer
uses the registry-owned context as its only side-effect boundary. Its output
capability is scoped to the current bundle and can create a child scope with
`newContext`. Capabilities that affect output must be represented by
declaration facts or slots so the recipe address remains complete.

Facts are a set of `[name, value]` statements. Consumers must reject duplicate
statement names and canonicalize statement order before calculating a recipe
address.
Slot names are non-empty strings, are part of the declaration, and must be
canonicalized by UTF-16 name order. The path of a materialized directory is
session-local and never participates in a recipe address. A materializer that
uses a slot name in a filesystem path applies its own path-safety rules.

A recipe address includes the declaration kind, canonical facts, and each slot
name with the child recipe address. A kind is versioned and must change when
its implementation or output contract changes. Every output-affecting input
belongs in facts or in a nested slot declaration.

The registry may reuse a completed recipe directory and an in-flight build.
Finding the same recipe on the current ancestor path is a cycle and must fail.
The same recipe may appear in separate branches. Failed or incomplete outputs
are not reusable results.
