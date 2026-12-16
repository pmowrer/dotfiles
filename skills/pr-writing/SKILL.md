---
name: pr-writing
description: Write, rewrite, or review pull request titles and descriptions so a peer reviewer understands the change before opening the diff. Use whenever the user asks to draft, groom, tighten, update, or check a PR description or title, to prepare the body for `gh pr create` or `gh pr edit`, or to bring a stale description up to date, even if they only say "write up the PR" or "the description is bad". Do not use for commit messages or review comments, and do not publish unless the user separately asks.
---

# PR writing

A reviewer who knows the system, but was not part of this work, should finish
the description knowing three things before opening the diff: what work the PR
represents, why the project needs it, and where to look hard. The description
orients the reviewer. The diff and the review thread carry the detail. Apply the
active agent instruction file's writing rules. This skill adds PR-specific
guidance.

## The failures to avoid

Agent drafts describe a change from the implementer's side, and they fail in
two opposite ways.

The compressed draft makes accurate-sounding statements about migrations,
invariants, and checks, in terms coined during the work. The reviewer still has
to read the code to learn what the PR is.

The exhaustive draft says everything the implementer knows: every column,
trigger, grant, and check, every test the change got, and every risk anyone
thought of. The point is in there, but buried. The author's edits to these
drafts are almost all cuts.

Write the way a teammate explains a change at a whiteboard. Say what exists
today and what is wrong with it, then what this PR changes and why the project
needs it, then what a reviewer could misjudge. Use plain words, the system's
real names, real examples, and numbers that come with a yardstick. Stop when the
reviewer has what they need to read the diff well.

## Gather the evidence

Read the diff against the intended base, the commits, the linked ticket and its
parent epic, the repository's PR template and PR guidance, and related PRs. Read
enough surrounding code to support each claim and distinguish existing behavior
from what this PR introduces. For a flag or configuration change, check the
behavior in the implementation and version it configures; a design plan alone
does not establish shipped behavior. Treat an existing PR body as a source of
links and still-valid facts, not as a shape to preserve. When feedback rejects
its focus, rebuild the description rather than line-editing it.

Before drafting work within a larger initiative, make a brief evidence outline:

- The user or caller capability the initiative needs, using the parent context
  as well as the immediate ticket.
- The assumption the system makes today and what the initiative needs instead.
- The part of that transition this PR implements.
- Any separate work that depends on this PR, with its current or planned status.

Ground each point in the supplied evidence; leave unsupported points out. Use
this outline to shape the introduction before describing the local mechanism.
An example from the immediate ticket illustrates the project goal; it may not
explain the whole architectural transition. When this PR enables later work,
name that connection so the reviewer understands its purpose while keeping
this PR's delivered scope clear. The outline does not dictate section headings.

For a stacked PR, describe only this PR's delta. GitHub already shows the stack
order, base, and dependencies, so don't restate them. A prior PR may appear when
it supplies context the reader needs, for example "#123 added X, including Y.
This PR removes Y."

If the evidence undermines the PR's premise, tell the user directly and
recommend what to do. Examples: the change is a no-op, it duplicates other work,
or it does not do what the ticket asks. Don't write that doubt into the
description.

## Size the description to the change

Size the description by what the reviewer needs to understand, not the number
of changed lines. A small, self-explanatory change needs a short paragraph and
no headings: what changes, and why if that isn't obvious.

A flag-only diff can enable substantial behavior. Explain what becomes possible,
for which users or callers, and why the project enables it here. Naming the flag
and its new value does not explain its effect. Use another short paragraph when
the behavior needs one.

A substantive change gets sections chosen for its content, typically in this
order:

1. Background, when the reader lacks context
2. Summary
3. Why
4. One or two explanatory sections named for what they explain
5. Risks
6. JIRA ticket
7. Notes

Most PRs need only some of these. Use the repository template's headings when
they exist, and drop a template section that would only hold filler. Never add
a section because an earlier PR had one; each section exists because this
change needs it.

## What each section does

**Background** establishes the broader situation that makes the change
necessary. If the reviewer needs project context, explain the capability or
workflow and what its users need to do before its credentials, records, or
feature flags. Then explain the relevant relationships and the current
limitation. For example, introduce how users choose a document version before
you explain how an export worker retrieves it. Use a short introductory
paragraph or a Background section as needed.

When object types have different operations, explain the distinction before
the first operation that depends on it, including in the Summary. Say what
defines the type, what stays fixed, and what the caller can change. A familiar
label alone does not explain why an operation needs its own path.

For work within a broader migration, name the initiative and explain its
transition before narrowing to the local mechanism or failure. Preserve the
connection to separate dependent work from the evidence outline; making a
capability possible does not mean this PR delivers the whole capability.

**Summary** tells the reviewer what the PR changes. Identify the independent
major changes before writing it. Lead with the behavior or capability, such as
"Run expired service account token cleanup every minute instead of once per
hour." Give other major changes their own plain sentence or short bullet;
don't pack them into the opening sentence to meet a sentence count.

Describe an intended capability in terms of what users or callers can now do,
including material changes in which data they can see. A lookup or source change
alone may not explain that effect. Put the capability here even when a Risk also
discusses it. If this PR supplies a lower-level building block, name its callers
and what they can do; keep the later user workflow separate. Name the permission
boundary when the change reveals data about other users.

A switch in the source the code reads, the service it calls, or the messages it
consumes changes how the system works. Name that switch here, with the real
source names where they help the reviewer, even when its implementation is a
view or table. State any flag or caller restriction that limits the change.
A Risk can explain a consequence of the switch; it cannot be the only place
that tells the reader the switch happens.

Leave incidental columns, joins, error codes, file paths, measurements, and
verification to the diff or an explanatory section. Open with the change or
the background it needs, not a bare dependency such as "Builds on #123 by…".
For a large diff, "most of the diff is new integration tests" can orient the
reader. Don't count lines or list files.

**Why** leads with the user or caller goal that makes the work necessary.
Explain the scenario that fails or cannot happen today, or how the change
advances the larger initiative. Put the main need before a special case,
built-in object, or implementation detail. Ground it in one real case from the code,
tests, or ticket, such as a specific action, request, or record the change
affects. A category on its own, such as "some users lose access", draws "Like
what?". A Why that restates the implementation is a Summary. If the design
isn't the obvious one, name the obvious approach and say why it loses, such as
on load, cost, or safety. A short paragraph is usually enough. If the evidence
supports no reason, ask the user rather than inventing one.

**Explanatory sections** explain the one or two ideas a reviewer needs to judge
the design, headed by what they explain, for example "How the cache is notified"
or "Schema changes". They are not a changelog of every function, trigger,
constraint, or check the diff touches; the diff already shows those. Prefer
real artifacts:

- Schema changes go in a `diff` block of the affected tables, with a short
  `# comment` saying what each new or changed field means. Let the block carry
  the schema. After it, add at most one plain sentence on what it enforces;
  don't restate its keys, constraints, or triggers in prose.
- Allowed and rejected combinations go in a matrix table. Make caller or
  object types a row or column when they change the outcome. Keep the
  important rejected cases in the matrix, not only in prose below it.
  When a whole category is unsupported, say "None" or "Not supported";
  naming one excluded subtype leaves the rest of the category unspecified.
  An unchanged exclusion belongs in that matrix when it limits the new
  capability, even if this PR does not change that type's behavior.
- When callers need to learn new or changed API operations, show their
  contract in a compact table: the actual operation name, what callers use it
  for, and important limits. For protected operations, map permissions to
  actions and preserve implications between permissions. Name caller options
  that change the operation's scope and state their defaults.
  This includes library and data-model methods as
  well as HTTP or GraphQL APIs. For permission or assignment changes through
  existing operations, the allowed/rejected matrix explains the contract;
  add an operation table only if callers also need to learn a new calling
  interface. Add routes only for operations that have them. Identify the
  layer the PR changes so a library method does not imply a network API or UI
  feature. Leave exhaustive parameters and schemas to the API reference.
  Include companion operations callers must invoke to use a listed operation
  safely, such as reading and locking an object before a write. Internal helper
  changes alone do not justify an operation inventory.
  When several interfaces share a model, state their caller scopes separately.
  Describe ownership in relation to the caller; saying an object is owned does
  not establish which caller may operate on it. Storage support for a relationship does not establish that every API can
  write it.
- Use a small diagram when relationships or request flow are the main thing
  to understand. Choose the artifact that answers the reviewer's question.
- An example uses real rows or values taken from the code, fixtures, or tests.
  Never invent a presentation format or values the system can't produce.

Keep tables readable: one item per row, with the real names.

Explain an implementation choice only when a reviewer will see it in the diff
and wonder why, such as a simpler design that was rejected or a function
rewritten in another language for plan reuse. Don't narrate what the code does.

When the mechanism is the point, as in a performance or correctness fix, explain
it at the depth of a teammate who hasn't read this code: what the work has to
do, what made it slow or wrong, and what changed. Describe each object by what
it is ("a combined list of active and archived workspaces"), not by its
identifier. Say what the engine does in plain words ("it scans the whole list
once per row") rather than in its own terms ("nested loop", "can't flatten the
UNION member"). Round counts are enough. Name the section for the reader's
question, such as "What made the view slow", not for the code.

**Risks** collects more noise than any other section. Keep a risk only if a
reviewer who missed it would misjudge the PR: they would assume it ships
something it doesn't, miss a consumer that will break or log errors, or miss a
real performance, limit, or security concern. Give each risk you keep its
concrete effect and a yardstick, such as a relative change, a comparison with a
timeout or limit, or the largest real case. Make each risk self-contained:
name the affected behavior and the concrete concern, so the reader does not
have to infer its connection to the Summary. Leave out:

- Test coverage. "A mistake here would grant access; the tests cover A, B, and
  C" is a test list, not a risk.
- Protections carried over unchanged from earlier work. They are status quo. A
  security change this PR introduces is a different matter: say who can reach
  it and why that is safe, for example which roles can run a new privileged
  path.
- Numbers that show no problem, such as sub-millisecond lookups far under any
  limit, or a cost that appears only under a setting nobody uses.
- Routine migration mechanics such as locks, ordering, and rollback. If
  something makes them unusual, give it one sentence with a yardstick.
- Design descriptions or unimplemented alternatives with no established
  limitation or harmful outcome.

One to three risks is typical, and none is fine.

**JIRA ticket** links the ticket.

**Notes** holds what the reviewer needs that fits nowhere above: a schema diff
or one-line change bullets when the diff is hard to read (migrations
especially), known limitations, and follow-ups. It isn't for implementation
housekeeping: how grants or owners carry over, ordering between a migration and
later setup steps, objects left in place, or coordination with other PRs such
as renumbering a migration. Raise coordination problems with the user directly.

**Test plan** is usually left out. Include a check only if a reviewer would
repeat it by hand, or if it establishes something the rest of the description
doesn't already claim. Passing-test counts, hook runs, lists of covered cases,
and restatements of the Summary's or Why's claims don't belong.

## Write plainly

- Use plain, terse full sentences or clean bullets, not fragments joined by
  semicolons or commas. A little informality is fine. Terse means words the
  reader parses once, not fewer sentences: two plain sentences beat one
  compressed one.
- Say who does what, with the real actor as the subject: "Clients choose the
  response language with the `Accept-Language` header", not "the
  language a request names in `Accept-Language`". Don't hang a clause off a noun
  without "that" or "which", don't stack "of" phrases, and don't give objects
  people's verbs ("a request names", "every request acts in").
- Say what a structure holds and what that changes, not its shape: "the proxy
  keeps the latest saved version of each document", not
  "one cache entry per document at its latest version".
- Plain doesn't mean broader. When you simplify a claim, keep the limits on who
  or what it covers, such as which credential, which kind of account, or which
  flag state: "with self-service exports enabled, signed-in users can export
  search results; API keys cannot start exports", not "clients can export".
  Before extending an example with "the same rule applies" to another actor
  or object type, check that type's limits independently. A shared code path
  does not establish the same permissions.
- Use the system's real names consistently. Introduce each term or identifier
  before relying on it. Don't coin labels while drafting ("resolver", "cache
  roles", "target-aware source"). A word inside an identifier isn't a term the
  reader knows: call a role named `billing_writer` by that name, not "the
  writer". Don't put plain words in code format, where they look like
  identifiers. A version or PR number is not an explanation: say what relevant
  behavior it supplies, or cut it.
- Describe what changes. Don't reassure that existing behavior stays unless a
  reviewer has a concrete reason to think it changed. Keep unchanged behavior
  when it defines a boundary of the new capability, such as excluded callers
  or requests without the new input. A refactor or performance change keeps its
  results by definition, so don't say it does or report the
  parity checks. Don't present an obvious design choice as a feature or a
  risk.
- Give every number a baseline and, where one applies, the limit it is measured
  against. Prefer relative change when absolute values are hard to judge.
- Every number and table row should show a difference the reader cares about.
  Cut a row that barely differs from its neighbor, and leave out how the numbers
  were measured unless the method changes how to read them. If the numbers
  raise an obvious question, such as one environment not improving, answer it
  in a few plain sentences.
- Describe the final change against the base branch. Leave out draft history,
  intermediate revisions, and approaches the reviewer never saw.
- Don't mention a capability as if it exists or ships when it doesn't.
- Link inline on the words that name the artifact. Prefer durable issues,
  documents, and PRs over chat links.

## Cut before reviewing

Drafts come out long, and the author's edits are mostly cuts. After drafting,
reread the draft and delete:

- Inventories of columns, functions, grants, paths, and line counts that add
  no explanation beyond the diff. Keep major source or contract changes and
  the artifacts that explain behavior. An API table can show the callable
  surface; a boundary table can clarify allowed and rejected combinations.
  Cut prose that repeats the table rather than cutting the table for brevity.
- Risks, notes, and test-plan items that fail the tests above.
- Sentences that repeat an earlier section without adding needed context.
  When several API rows share a caller requirement, state it once beside the
  table; keep different requirements in their rows.
- Background the reviewer already has.

Then read what remains. The Summary, Why, and explanatory sections should still
tell the reviewer what the work is, why the project needs it, and how the design
holds together. Stop cutting when removing anything more would leave a reviewer
question unanswered.

## Review before presenting

Reread the draft as the reviewer would. The author's corrections usually arrive
as a reviewer's question about one sentence, so ask these questions of every
sentence. Make it more precise, split it when it carries several ideas, or
delete it when the reviewer gains nothing. Preserve the limits on who or what
it describes when you split or shorten it.

- What does this term mean? Has it been introduced, and is it the system's real
  name?
- Like what? Which ones? Replace a vague claim with the concrete case.
- Compared with what? A number needs a baseline or yardstick.
- Isn't this already true today? Keep it only if it explains a boundary the
  reviewer could otherwise misunderstand.
- Is that supported yet? Is it accurate on the base branch? Check the code.
- So what? If the reviewer gains nothing, delete it.
- Can you read it aloud once without backing up? If not, split it and put the
  actor first.
- Could a teammate who hasn't read this code follow it? If not, describe the
  thing in plain words instead of its identifiers and internals.
- Does the content answer its heading?

Then check the whole draft:

- After the introductory context and Summary, can a reviewer explain the
  change and why the project needs it?
- If the reviewer needs project context, does the introduction establish the workflow
  and user goal before the mechanism it changes?
- When object types permit different changes, does the text before the first
  restricted operation explain what stays fixed and what its caller may change?
  A label such as "built-in" or "default" does not supply that explanation.
- For work within a named migration or initiative, does the introduction name
  it and explain the old assumption, what the project needs instead, and which
  part this PR changes?
- Does the Summary cover each major change, or is one disclosed only in Risks
  or Notes? Check against the changes you identified before drafting.
- Do shared changes affect existing callers as well as the new path? Name
  caller-visible changes in ordering, defaults, or scope even when the PR's
  main use case is new.
- Does every section earn its place?
- Is anything below the explanatory sections there because the implementer
  knows it, rather than because the reviewer needs it?

### Independent source review

For a complex PR, use one independent source-review pass when delegation is
permitted and a cost-conscious review model is already approved. Complexity
comes from the claims: differing caller or object permissions, interacting
flags and events, or a migration across implementation layers. A large diff
alone does not require another agent.

Follow the [bounded source-review protocol](references/source-review.md).
Use a fresh context and the collected evidence, then integrate supported fixes
once. Keep review notes outside the PR description. If your assignment already
is a source review, perform it directly; do not delegate again. If delegation
or an approved model is unavailable, perform those checks yourself and state
that the independent check did not run outside the PR text.

## Title

Name the concrete behavior or capability, briefly, in the repository's title
convention, such as conventional commits. Prefer plain words over a long
identifier, and don't compress a mechanism into the title ("serve the language
a request names in Accept-Language"). If the PR already has a title that does this, keep it. Use the terms
the description uses, not jargon from drafting. Keep rationale, validation, and
ticket references out of the title unless the repository requires them.

## Deliver

Return the title and the full body. Drafting or revising produces prose only:
don't publish, edit the PR, post comments, or create tickets unless the user
separately asks. List any facts you couldn't verify, and ask the user for
missing ones, such as production numbers, instead of guessing.

## Examples

Before drafting a substantive description, read
[references/examples.md](references/examples.md). It holds annotated
descriptions the author wrote or approved, and before-and-after rewrites,
including what the author cut from an agent draft. Take the reasoning behind
each element. Don't copy a heading or section into a PR whose content doesn't
call for it.

For a small flag or configuration change, read
[example 10](references/examples.md#10-a-one-line-flag-change-that-enables-a-capability)
for explaining enabled behavior without recapping deployment history.
