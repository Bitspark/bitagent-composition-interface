# Registered-kind bundle v2

Version 2 keeps the recursive data-pack model while making the kind registry
part of the wire identity. Every declaration and materialized node carries the
v2 form marker, a kind name, a canonical fact set, and named ordered arrays of
child packs.

A consumer registers each kind with a version and implementation digest claim.
The lock records the root recipe digest and the ordered set of kind identities.
The manifest repeats those identities so an archive consumer can verify the
kind set without loading producer implementations. File entries carry an open
string kind field, so extension-owned file kinds remain intact.
The manifest may carry an ordered `steps` array. Each step has a consumer-owned
name and the registered kind that performed it. The kind identity must also be
present in the manifest `kinds` array. Array order is the execution order, and
step names are unique within one manifest. A step may carry evidence with a
credential status of `used`, `not-used`, or `unknown`, and an address status of
`known` or `unknown`; credential values are never represented.

Every runtime file carries an `origin`. A committed origin names its pick,
full commit, and blob digest. A step origin names the registered step and kind
that produced it. The producer field identifies the declaration kind and slot
path that supplied the file. Installed packages are listed with address, name, version,
integrity, and the archive-relative files they own.

Manifest `files` are produced outputs and carry `role: "output"`. Handed build
inputs are carried separately in `inputs`, each with `role: "input"`, and are
published under the archive's `bundle-inputs/` prefix. A path cannot occur in
both sets.

The archive envelope carries an explicit entry policy. Produced payloads use
`bundle/`, handed inputs use `bundle-inputs/` when present, and the declaration,
manifest, and archive metadata entries are the only entries outside those
prefixes. Readers reject any entry that is outside the declared policy.

The registration `digest` is metadata supplied by the producer. The generic
wire contract validates its `sha256:` shape and carries it into identity, but
cannot derive or inspect bytes from an arbitrary runtime implementation. A
consumer that has an independently trusted package or artifact digest must
compare that value before treating the registration as verified. Without that
comparison, the digest remains a producer claim and two different runtime
implementations may carry the same claim.

The schemas are deliberately data-only. They do not describe a runtime context,
filesystem handle, provider object, or executable implementation. The generic
registry owns recursion, canonical identity, cycle checks, deterministic
ordering, cleanup, and archive verification. A registered kind owns the
meaning of its facts and the capability interface it requires.

The lock and manifest schemas cannot express cross-field relations such as the
root digest matching a declaration or the manifest kind set matching the lock.
Consumers must enforce those relations before accepting a bundle.

Runtime refusals preserve a registered kind's own error code and details when
they cross the registry boundary. The registry may add recursive path context,
but it does not replace a kind refusal with a generic materialization code.

A post-archive operation may return a registered materialized pack. The
`bitspark.bundle-post-archive-result/2` form stores that pack beside the
archive, with `archiveDigest` naming the exact archive bytes consumed by the
operation and `resultDigest` carrying the registry materialized-pack identity.
The result is a recursive `bitspark.bundle-materialized/2` value, so the
operation can report a nested result without adding a provider-specific field.
