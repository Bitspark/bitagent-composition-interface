# Contract rules

All contract documents are JSON objects with a versioned `form` value. Unknown
fields and duplicate object keys are refused. A contract version owns its field
names and meanings. Tools may implement the contract, but the schemas and rules
live only in this repository.

A digest is `sha256:` followed by 64 lower-case hexadecimal digits. It is the
SHA-256 digest of canonical JSON. Canonical JSON sorts object keys by Unicode
UTF-16 code-unit order at every depth. The `dependsOn`, `fulfils`, and
`allowedHosts` arrays are sorted by canonical JSON before hashing. Other arrays
keep their declared order. Lock identity excludes only the optional `digest`
field. Request identity excludes `output.archivePath`,
`execution.workDirectory`, and `execution.environment`, because those describe
where and how one invocation runs. Paths, timestamps, machine identifiers,
executor names, and other environment values that describe one execution never
enter a composition or request digest.

The lock is authoritative for policy. A request may narrow the lock's network
policy and allowlist, but cannot widen it. A lock with no policy means network
`off`.
