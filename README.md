# BoxLite RFCs

A request for comments (RFC) records a proposed change to BoxLite, the alternatives
and the reasons for choosing a design. Submit all formal designs here, from local
decisions to changes across the runtime and SDKs.

Browse [accepted RFCs](text/), [open proposals](https://github.com/boxlite-ai/rfcs/pulls)
or [start with the template](0000-template.md).

## When to write an RFC

Write an RFC when contributors need to agree on a design before implementing it.
A typo fix, mechanical formatting change or implementation of an accepted design
can go straight to the relevant repository.

Search existing proposals, including closed PRs, before starting. If the problem
is still unclear, discuss it in an issue first. Report vulnerabilities through
[BoxLite's private reporting process](https://github.com/boxlite-ai/boxlite/blob/main/SECURITY.md).

## Choose a type

| Type | Use for | Example |
| --- | --- | --- |
| Lightweight | A decision confined to one component | Retry transient image pull failures within the existing timeout |
| Major | Architecture, public contracts, security boundaries, cross-component behavior or governance | Define how the runtime and SDKs restore a snapshot |

Both types use the same template, numbering and approval rules. Authors choose
the type. A maintainer can request a change if review reveals a wider impact.

Start both types with a one-sentence summary. Cover the problem, scope,
prior work, design and validation.

For a **Lightweight** RFC, one example can
explain the behavior, mechanism and drawbacks together. Address security and
compatibility whenever affected.

For a **Major** RFC, explain usage, internals, drawbacks, security and migration
separately. List unresolved questions, even if the answer is “None”.
Future possibilities are optional for both types.

## Submit an RFC

Open one PR per new design. From a clone of your fork, choose a short,
lowercase name with words separated by hyphens.

```sh
git switch -c image-pull-retries
cp 0000-template.md text/0000-image-pull-retries.md
```

Fill in the template and remove unused optional sections. Leave the number
as `0000` for the first commit.

```sh
git add text/0000-image-pull-retries.md
git commit -m "Propose retries for image pulls"
git push -u origin image-pull-retries
```

Open a PR from your branch against `main` in `boxlite-ai/rfcs`. Use the PR
number **in this repository** as the RFC number, padded to at least four digits.
Gaps are expected because other PRs and issues share the sequence.

For example, if GitHub assigns PR #42, rename the file yourself.

```sh
git mv text/0000-image-pull-retries.md text/0042-image-pull-retries.md
```

Change the heading to `## RFC 0042 — Image pull retries` and set the RFC PR
link to `https://github.com/boxlite-ai/rfcs/pull/42`. Include both edits in
a second commit on the same branch.

```sh
git add text/0042-image-pull-retries.md
git commit -m "Assign RFC 0042 and link its proposal"
git push
```

Set the PR title to `RFC 0042: Image pull retries`. If `text/.gitkeep` still
exists, remove it when merging the first RFC.

## Review and decide

```text
Proposal → discussion and revisions → decision
                                      ├─ Accept   → merge → track implementation
                                      ├─ Postpone → close → reopen when ready
                                      └─ Reject   → close with reasons
```

Keep the discussion on the PR and summarize decisions made elsewhere.
Reviewers check that the example matches the design, the alternatives explain
the choice and the validation covers the risks. For major changes, also check
how existing users, stored data and security boundaries are affected.

Both types require approval from one maintainer other than the author.
Once approved, the RFC can merge as soon as all blocking concerns are
resolved. There is no waiting period.

Record the decision and reasoning on the PR. Close rejected or postponed
proposals without merging.
For postponement, explain what would justify reopening the proposal.

## Implement or revise a design

Acceptance records agreement on the design without setting a delivery date.

Use a tracking issue in the implementation repository for milestones,
owners and implementation PRs. Link the issue and accepted RFC to each other.
Implementation PRs should reference the RFC and follow their repository's
contribution requirements.

Clarify an existing decision in a regular PR that keeps its RFC number.
For a material change, propose a new RFC and link the old one
under **Supersedes**. In the same PR, add a **Superseded by** link to the old
document so both links take effect on acceptance.

## License

Contributions are licensed under the [Apache License 2.0](LICENSE).
