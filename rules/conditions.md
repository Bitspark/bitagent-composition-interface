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
