# Contract design rules

The contracts repository is an agnostic interface home. It contains schemas,
fixtures, and written rules. It contains no executable implementation and does
not depend on a composition tool, runner, provider, family, product, or
consumer.

Each form is written once here. A tool that validates or consumes a form is an
implementation of this contract and may depend on this repository. A form does
not name a specific implementation, family, or consumer. A document does not
carry the path, work folder, environment, machine, or executor of one run in a
checksum.

A repository target may be a composed target with `children`, an executable
target with `commands`, or both. A target must provide at least one of those
two execution descriptions.

`args` declares that a target accepts arguments from its caller. `argsRequired`
declares that those arguments are required, and therefore implies `args: true`.
Runners omit a target with `argsRequired` when they cannot supply its arguments.

The `requires` object describes everything a target needs before execution.
`facts` are machine-fact predicates. `secrets` names secret uses and the
specific command, tool, and network reach that receive each secret. It never
contains a secret value. `needs` names other prerequisites as typed entries.
The four entry kinds are a program name, a repository address with its full
commit, an address the target must reach, or a secret use. Consumers resolve
these declarations before invoking a target and must not infer them from the
target's command text.

The top-level `sources` list names source checkouts that a target consumes. Each
entry has an `id`, a repository address, a repository `role`, and a
`pathVariable`. The lock chooses the immutable commit for the matching pick.
The runner resolves that pick and hands the target a clean checkout at that
commit. It sets the named path variable to the checkout directory. A path
variable never names a bare Git directory and a target must not infer a sibling
directory from its own location.

The target declaration does not choose a commit. The composition lock owns that
identity. A source entry therefore describes the dependency and its handoff
boundary, while the lock supplies the selected revision and the runner supplies
the checkout path.

A verified-bundle proof carries the bundle, lock, manifest, and archive digests
and its declared entrypoints. It does not duplicate the component catalogue.
Consumers that use component folder, repository, or commit identity read those
fields from the extracted root `manifest.json` only after verifying that the
manifest's canonical digest equals the proof's `manifestDigest`. The proof and
the manifest therefore form one identity boundary for every component.
