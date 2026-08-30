# CAN / DID — how to read this tree

`DID` is the ground floor: one entry per real, dated attempt, append-only,
never overwritten. `DID/NOT/<verb>/...` and `DID/<verb>/...` share the same
`{verb}/{noun}/{clause}/BY/{method}` shape — only the presence or absence of
`NOT` differs, so both polarities are defined once.

`CAN` and `CAN/NOT` are derived, dated inductions built *from* specific
`DID` entries, always citing which ones. A `CAN` claim earns its position
only once enough `DID` evidence exists to generalize from — a single `DID`
entry licenses nothing beyond itself.

Anything narrow, temporary, or about the current limits of testing (not yet
retested elsewhere, sample size, open questions) belongs in prose inside a
generically-named `NOTES/` folder at the claim, not baked into the path
itself — a path segment should be true, trending toward universally true,
for everything beneath it. What's not yet known doesn't meet that bar and
shouldn't be structural.

**Open question this draft exists to answer, not settle unilaterally:**
which of the claims below are true at the *class* level (any Claude Code
`anthropic_cloud` cloud session, this account or another) versus the
*instance* level (specific to this one thread, `AO_TCAAG`, and not
generalizable without being tested from a different vantage point)? Neither
this thread nor any other single instance can resolve that alone — it needs
a second, independent instance of the same class actually trying the same
thing and reporting what happened, not assuming from one side.
