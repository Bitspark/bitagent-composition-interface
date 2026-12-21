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
