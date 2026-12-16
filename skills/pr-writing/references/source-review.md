# One bounded source review

Use this pass after drafting and the ordinary self-review for a complex PR.
Its purpose is to verify the description against source evidence. It does not
publish the description or start another review loop.

## Cost and context

- Use the review model the user already approves for delegated writing or
  review. Set it explicitly; do not inherit an expensive session model or
  silently choose a fallback.
- Start one reviewer in a fresh context. Supply only the draft, this skill,
  repository writing rules, and the relevant evidence already collected:
  diff, surrounding implementation, actual test assertions, and ticket context.
  Supply paths or excerpts, not the implementation conversation.
- Keep the reviewer within that packet. Missing evidence produces a precise
  gap, not repository-wide exploration, browsing, builds, or more agents.
- Allow one review and one integration of supported changes. Do not request
  repeated reviews until a draft earns a pass.

## What the reviewer checks

Check material claims against implementation and assertions, including claims
that sound plausible. A label or test name may summarize behavior loosely.

- Separate the limits for each caller and object type. A shared mechanism
  does not establish shared permissions or eligibility.
- Check flag and mode conditions without repeating them mechanically when
  the paragraph or table already scopes the claim clearly.
- For “only,” “until,” “always,” and similar necessary-condition claims, find
  the condition actually enforced. Distinguish receiving an event from its
  data values changing; compare the before/after values in assertions when
  relevant. An update callback alone does not prove that values must differ.
- Distinguish the artifact and when it exists: a response, audit record,
  notification, or stored row. Adding fields to some records does not show
  that every request produces that record.
- Keep delivered behavior, prerequisites, and proposed follow-up work separate.
  Preserve the user's accepted framing and the actual source or contract change.

Focus on claims that change the reader's understanding of capability, scope,
compatibility, or the project's need. Do not inventory every parameter, helper,
or invalid-input edge case. Distinguish a sufficient condition from a claim
that it is necessary.

## Return and integrate

Return a compact verification table in review notes, not the PR body:

| Material claim | Implementation or assertion evidence | Conclusion or correction |
| --- | --- | --- |

Include material necessary-condition claims even when they appear supported.
Name the actual predicate or triggering action and source location; a test
name alone is not evidence. Flag unresolved ambiguity explicitly. Return one
revised title and description when changes are supported, or retain the draft
when they are not. Keep review history and the verification table out of the
PR text.

The writing agent checks the source-backed findings, integrates supported fixes
once, and returns the final description. The reviewer is not authority for new
facts. Report an unresolved factual gap outside the PR description. Neither
agent publishes unless the user separately authorizes it.
