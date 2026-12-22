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
step names are unique within one manifest.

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
