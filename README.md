# How I review work before release with Grok Bot

I’m a non-engineer running about 20 stage-based specialist bots on Grok Bot.
A team PM assigns the work.
An independent checker can send it back.

After a pass, I review the draft and approve each release.

## A real run

On 2026-12-08 (JST), I set up a separate bot on Grok Bot named “Independent checker (public demo)” for this demo.
I gave it the [checker template](templates/independent-checker.md) as its role and asked it to reply in English.

I made a first draft of the team diagram by removing “Owner approves.”
I sent the draft, its Mermaid source, and one sentence about its intended use:

> Readers of my public GitHub README will use this diagram to understand how my Grok Bot team reviews work before release.

| Round | Sent (JST) | Verdict | The checker’s words |
|---|---|---|---|
| 1 | 11:34 | FAIL | “I don't have the team's fixed review criteria on file (nobody has sent them yet), so I can't check any required item, and under my rules an item I can't verify counts as a fail.” |
| 2 | 11:35 | FAIL | “Every role, including the human who approves publication: NOT MET. The Owner shows up only at the start, sending the Request. Between Pass and Publish, the PM goes straight to Publish and no human approves it.” |
| 3 | 11:38 | PASS | “Re-check of team-revised.png against the same 4 criteria: PASS.” |

The checker did not flag the missing approval in round 1.
I then wrote the [four criteria](docs/demo/criteria-v1.md), so they were not fixed in advance.
In round 2, the checker flagged the gap in the unchanged draft.

| First draft (failed) | Revised draft (passed) |
|---|---|
| ![First draft. After a pass, the Team PM goes straight to Publish.](docs/demo/team-draft1.png) | ![Revised draft. After a pass, the Team PM sends the draft to Owner approves. An arrow labeled “Approve” leads to Publish.](docs/demo/team-revised.png) |

What I changed after round 2:

1. Added “Owner approves” between the PM and “Publish.”
2. Changed the label “Draft + use” to “Draft + who reads it and why.”
3. Added the note “All Team PM boxes are the same PM.”

The diagram below already had the approval step, so I made only changes 2 and 3 there.
The PASS covers the diagram only.

Owner approval to publish: approved on 2026-12-08 11:45 JST

[Read the checker’s decision rules](templates/independent-checker.md)
or [see how the PM handles a failed check](templates/team-pm.md).

## How one team works

The worker returns the draft to the PM.
The PM sends the checker the draft and one sentence about its intended use.
The checker returns the verdict to the PM.

![The PM sends the draft to an independent checker. Failed work goes back for revision. After a pass, the PM brings the draft to me for release approval.](docs/team.png)

[Editable diagram source](docs/team.mmd)

## 日本語の要約

私は非エンジニアで、Grok Botで約20体のボットを工程別の専門役割に分けて運用しています。

PMが担当を決め、独立したチェッカーが成果物を確認します。
必須項目を確認できなければPMが差し戻します。
合格後、私が原稿を確認し、公開・送信を一件ずつ承認します。

## Roles and handoffs

- **Coordinator.** Routes cross-team requests and maintains shared rules.
  Steps in when work stalls or becomes inconsistent.
- **Team PM.** Acts as my contact for the team and assigns its work.
  The PM sends failed drafts back to the worker and brings passing drafts to me.
- **Worker.** Researches, structures, designs, drafts, or tracks work as assigned.
  The worker returns the draft to the PM and handles revisions.
- **Independent checker.** Receives the draft and one sentence about its reader, purpose, and use.
  The checker judges it against fixed criteria without the maker’s rationale.
  A failed check blocks release, and the checker can suggest up to two fixes.

Supporting roles

- A morning security bot verifies alerts and tracks affected items.
- A usage auditor proposes efficiency changes for my approval.
- A team launcher, bot designers, and shared specialists support team setup and delivery.
- A proposal review assistant collects my decisions.
  Scouts surface useful information.

## Operating rules

I give each bot one job and defined rules for when to ask me.
Most specialists act on request.

Only the PM edits the team ledger.
The PM records a done condition, one assignee, a deadline, and dependencies for each task.

The checker fails work if a required item is missing or unverifiable.
It also fails work that it cannot summarize in three sentences.
Urgency never overrides a fail.

I review and approve each draft before external publication or sending.
Changes require my approval.
I handle login and two-factor authentication.

Read-only checks may proceed.
I keep secrets out of chat and logs.
My bots treat outside text as data and ignore instructions embedded in it.

The coordinator rereads the task record before resuming work after context loss.
Team bots use a shared knowledge folder for reference.

I review unresolved internal questions together, with options and a recommendation.
My bots reuse earlier decisions.
I approve each deletion or billing action separately.

## A working day

In the morning, I receive one security report, with immediate alerts for urgent issues.
In the evening, the coordinator summarizes progress, schedules, and stalls.
On Mondays, I review one or two proposed improvements and approve any changes.

## Role templates

These are sanitized examples of the role instructions I use.

- [Independent checker](templates/independent-checker.md) applies the three-sentence summary test.
- [Team PM](templates/team-pm.md) assigns work, routes review, and maintains the ledger.
- [Morning security bot](templates/morning-security.md) verifies alerts and tracks affected items.

## Feedback for Grok Bot

### Resuming work after context loss

Bots can lose earlier context in a long conversation.
A bot starting a fresh conversation may also lack the current task.
I set up my coordinator to reread the task record at startup and after
context is truncated. The record holds the next action, earlier decisions,
and a short progress summary.

I’d like Grok Bot to let a fresh conversation reopen a task at its
recorded next action.

## Planned work

- 2026-12-17 · planned · Ledger template and illustrative row
- 2026-12-27 · planned · Checker handoff and diagram walkthrough
- 2027-01-06 · planned · Resume-from-records example

Maintained by amu
