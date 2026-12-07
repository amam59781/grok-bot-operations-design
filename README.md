# How I review work before release with Grok Bot

I’m amu, a non-engineer running about 20 stage-based specialist bots on Grok Bot.
A team PM assigns the work.
An independent checker can send it back.

After a pass, I review the draft and approve each release.

## Would this diagram pass?

**Illustrative example.** The diagram must show who approves publication.
Suppose its last arrow goes straight from “Checker passes” to “Publish.”

**Verdict: fail.** The reader cannot tell who approved the release.
The PM returns the diagram for revision.
The revised diagram must show my approval before publication.

[Read the checker’s decision rules](templates/independent-checker.md)
or [see how the PM handles a failed check](templates/team-pm.md).

## How one team works

The worker returns the draft to the PM.
The PM sends the checker the draft and one sentence about its intended use.
The checker returns the verdict to the PM.

![The PM sends the draft to an independent checker. Failed work goes back for revision. After a pass, the PM brings the draft to me for release approval.](docs/team.png)

[Editable diagram source](docs/team.mmd)

## 日本語の要約

私はamuです。
非エンジニアで、Grok Botで約20体のボットを工程別の専門役割に分けて運用しています。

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
