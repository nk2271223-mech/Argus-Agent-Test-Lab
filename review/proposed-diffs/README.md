# AUTH-03 / AUTH-05 Proposed Diff Review Package

Status: **PROPOSAL ONLY — NOT APPLIED**

This folder contains review-only unified diffs. They are not implementation commits
and must not be applied without separate written approval.

## Files and source baselines

| Proposal | Diff file | Source baseline | Reported baseline size |
|---|---|---|---:|
| AUTH-03 | `AUTH-03-server-proposed.diff` | `C:\Users\Lenovo\argus-lite-experiment\server.py` | 138 lines |
| AUTH-05 | `AUTH-05-plugin-proposed.diff` | `C:\Users\Lenovo\argus-lite-experiment\executas\argus-lite\argus_lite_plugin.py` | 123 lines |

The source paths and line counts above were supplied by the project contributor.
The diffs were constructed from the source text pasted into the review conversation.
Before applying either patch, reviewers should compare it with the current canonical
repository source and confirm the baseline is identical.

## Intended scope

The proposals are limited to the three MVP scenarios:
1. Normal resource execution.
2. Duplicate request protection.
3. Lost-response recovery using the same idempotency key, with one execution.

AUTH-03 proposes server-side request validation, operation identity collision
checking, request/execution counter behavior, and connection closure for simulated
response loss.

AUTH-05 proposes plugin input validation, optional payload pass-through, timeout
and URL validation, and retention of `urllib.request` transport.

## Explicit exclusions and safety boundaries

- These diffs have **not** been applied to source files.
- No main source files are changed by this review package.
- No CP4-01, CP4-02, CP4-03, or other protected CP4 artifacts are included.
- AUTH-04 remains out of scope.
- No tests were run.
- No runtime services were started.
- No Anna CLI or plugin execution was performed.
- These proposals do not grant implementation or runtime-execution approval.

## Review caveats

The plugin baseline supplied for this review returns plain error strings for
`HTTPError` and `URLError`; it does not contain the structured `transport` metadata
mentioned in an earlier review summary. This proposal leaves the existing error
response format unchanged.

The AUTH-03 operation digest uses deterministic Python JSON serialization for
server-local idempotency collision detection. It is not a cross-language canonical
JSON implementation.

Reviewers should inspect the exact hunks and approve AUTH-03 and AUTH-05 separately.
