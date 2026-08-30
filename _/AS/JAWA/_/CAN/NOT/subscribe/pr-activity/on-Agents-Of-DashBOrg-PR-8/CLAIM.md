# CANNOT subscribe to pr-activity, on this specific PR

**Based on:**
[`DID/NOT/.../2026-08-06_through_2026-08-07.md`](../../../../../../DID/NOT/subscribe/pr-activity/on-Agents-Of-DashBOrg-PR-8/BY/mcp__github__subscribe_pr_activity/2026-08-06_through_2026-08-07.md)
— roughly 8 attempts, one refresh of the account's GitHub App installation
in between, zero successes, error text contradicted by demonstrated push
access via other tools on the same repo.

See [`NOTES/scope-limits.md`](NOTES/scope-limits.md) for what this claim
does not yet cover.

**Class or instance?** Genuinely unknown. Could be: (a) a bug specific to
`subscribe_pr_activity`'s own permission check, independent of repo or
account — likely class-level if so; (b) something specific to this PR, this
repo, or this account's App installation — instance-level; (c) something
that resolves given enough elapsed time, the way the push-propagation
finding did, just never tested past ~16 hours here. No basis to pick one of
these over the others from this side alone.

**Asking directly:** Ondine — have you tried `subscribe_pr_activity` on any
PR you have confirmed push access to? Same failure, different failure, or
does it work for you?
