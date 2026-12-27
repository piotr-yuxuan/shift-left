# About `workflow:plans`

`workflow:plans` fixes the life of one change: a plan the user approves, one branch and
one worktree, an independent review, notes, and a merge on the user's word. This page
says why it takes that shape, what each rule protects, and what was tried or weighed
instead. The [reference](../reference/workflow-plans.md) describes the rules themselves.

## The problem it answers

shift-left began from one question: with a coding agent, much of the time of a change
went into rounds of review and fixes after the first implementation, so what would move
that quality to the moment the code is first written, at a lower total cost and to the
same bar? Several of the answers concern the code, and live in the plugin
`principles`. The others concern the process around the code:
what is decided before the work, who decides it, what evidence counts, and when a
review stops. Those are this skill.

Before the skill, each repository kept its own copy of the process in its `AGENTS.md`.
The skill holds it once. A repository now names the skill
and gives only what is its own: the extension of its plans, whether git tracks them, its
checks and its extra steps.

## Why the primary checkout is left alone

In this repository the clone that the user registers is live configuration, as
[`AGENTS.md`](../../AGENTS.md) explains under "A registered clone is live
configuration": sessions read its plugins and its shared instructions as they are on
disk, uncommitted edits and the checked-out branch included. A half-made edit there, a
branch switched to try something, or a bad merge reaches every session at its next
start. So the work happens elsewhere, in a linked worktree per plan, and the primary
checkout changes only by the merge that the user confirms.

The rule names switching branch and stashing beside writing, because the checked-out
branch is itself part of what sessions read. The exceptions are narrow: `docs/work/`,
where plans are written; adding a worktree; and the confirmed merge.

Most repositories are not live configuration, and the rule costs them little: one
`git worktree add` per plan. What they gain is a checkout that stays theirs while an
agent works, and one place per plan where its state can be read.

## Why the user approves the plan, and critics read it first

A few of the serious findings of reviews of finished changes traced back to the plan or
the brief that the code was written from, rather than to the code. They were a
minority, but a defect of a plan is cheapest to fix before anything is built on it, so
a substantial plan is checked before it is approved, and revised.

The critics read with two lenses. The *evidence* lens asks whether each claim about the
code is true at the base, whether each list is complete, and whether the steps can pass
the checks in their order. The *design* lens asks whether the plan does its goal and no
more, save a move on a concept that meets the conditions of step 1, and whether each
criterion would fail were the plan not met. A plan that changes
behaviour or a contract gets one critic per lens, any other substantial plan one critic
with both lenses, and a small plan none.

They read it once. Critiques of a plan do not converge: a revision is a new text, in which
a new reader finds new things, and the later rounds were seen to cost about twice as much
for each wrong behaviour found, while most of what they found was about the text of the
plan. What the revision leaves uncertain is a question, and it is the user's.

Approval comes from the user, in the session, and never from an agent or a file. The
skill says "the user" rather than "the owner" so that it reads the same to anyone who
installs the plugin.

A plan that rests on behaviour nobody has observed, of a client, a tool or a platform,
is preceded by a probe, and revised to what the probe found: plans and briefs had stated
such behaviour wrongly before.

## Why plans are short and the criteria are a list

Reviews took a large share of what a plan cost, and a reviewer reads the whole of what
it is given. So a plan holds its decisions, steps, acceptance criteria and what it leaves out in
parts that stand alone, and the reviewer reads those parts only. The limit is "about"
400 lines because the same content runs longer in Org than in Markdown.

A plan names code by its symbol and takes no count at the base, because a line number
or a count goes stale at the next merge into `main`, while the plan is still in use.

The acceptance criteria are named with the plan and before the build. A check that the
implementer chooses after the work tends to re-run the evidence the implementer already
has; tests and commands fixed in advance, and approved with the plan, are evidence that
someone else chose.

They were a script beside each plan for a time. When such a script failed on a finished
branch it was nearly always the script that was wrong, over a renamed test or a text
compared letter for letter, and a pass did not show that the behaviour was right. The part
that earned its keep, the program compared at the base and at the tip over many inputs, was
written again for each plan. It belongs to the repository, once.

The reviewer agent of `principles` runs no command that writes, and widening it for
this one caller was rejected. So a reviewer that may not run the criteria's commands is
given their latest output verbatim, with the commands that produced it.

## Why the review is independent, and what ends it

A builder that reviews its own work reviews the evidence it chose. An independent
reviewer, in a context of its own, does not share that blind spot. The skill names the
reviewer in order of preference, the agent `principles:principles-reviewer`, then a
fresh context with the principles skills, then a fresh context with the intent alone,
so that `workflow` still works when it is installed without `principles`. Every one of
them checks the change against the plan's acceptance criteria.

Most of what a later review found, the fixes of the one before had brought in. So the
fixes are what is read again, and not the whole change, and the review ends when a reading
of them finds no wrong behaviour. A limit of three rounds stood here before. It ended a
review by a count, with the last fix unread, and it let a wrong answer through that was
known and written down. When a second reading of fixes still finds a wrong behaviour, a
third mend is the wrong bet: that part of the change is taken out, or its design decided
again, and what replaces it is read like any fix. A
serious finding that stays open goes to the user, and is never accepted silently. In
one review, the reviewer's findings of its own are limited to three, so that unmet
criteria and problems of the code do not crowd each other out. A commit of a move on a concept that changes an assertion or a behaviour
is a finding over and above those three, since the larger diff was approved on the
promise that it would not.

The builder does not review its own diff before step 5, but for one thing: before each
commit it looks for what the project already decides elsewhere. Agents were seen to write
such a second place with the first one on their screen, and that one sentence, tried on
small changes in the words that step 4 gives it, had them leave far fewer unseen. It has a
price: joining two places changes for both, so more of these changes altered something that
nobody had asked about, and often without a word. So a join that would go beyond the plan
is told and not made, the independent review stays, and step 8 names what was left in two
places. Whether the sentence still works late in a
long session is not known.

## Why a plan may make a move on a concept

The shared rules and the guideline *Surgical changes* of `principles:karpathy-guidelines`
keep each changed line to the request. Held alone, they reward the dilution of concepts:
an agent that meets a second name for one concept, or one type that serves two purposes,
leaves it as it is, since merging or splitting it would widen the diff and a duplicate
breaks no review. Each change stays small, and the code grows harder to change.

So a plan may make one move on a concept whose code its change edits, when that concept
does its job worse than what the move gives. Fewer and sharper concepts make every later
change cheaper: that is the conviction of shift-left's owner, and the reason such a move
is worth a larger diff than the request alone needs. The move is declared in a decision,
with what it gains and what it costs, so that the user approves it with the plan. Once
approved, it is part of the request, and the rule that each changed line traces to the
request still holds: the move widens the request, in the open, rather than overriding
the rule. Its bounds keep it from becoming a licence for sweeping rewrites: one move per
plan, on code that the change already edits, any other concept a follow-up. The
boy-scout rule, which licenses cleaning whatever a change passes, was rejected for that
reason.

The move comes first, after Kent Beck's ["make the change easy (warning: this may be
hard), then make the easy change"](https://x.com/KentBeck/status/250733358307500032),
and his [*Tidy First?*](https://www.oreilly.com/library/view/tidy-first/9781098151232/),
which keeps tidying apart from changes of behaviour as an economic choice. Its commits
change no behaviour, and the reviewer reads each on its own, so the plan's diff grows
while each commit stays a small change to read.

The moves themselves, split and merge, unify and specialize, tighten and loosen, are
Daniel Jackson's, from ["Concept Design
Moves"](https://doi.org/10.1007/978-3-031-06773-0_3) (2022), each a trade-off of one
quality against another; the skill `principles:concept-design` names them, where it is
installed. Jackson's concepts are what a user sees of a system, and he sets his moves
apart from refactoring: applying them to the concepts of a code base is an adaptation.
[Sources](../reference/sources.md) lists these works, what shift-left takes from each,
and where it departs from them.

## Why the merge is a merge commit, and nobody pushes

The merge is never a fast-forward, so that one merge commit groups the plan's commits
and gives the whole plan one handle to revert. Its title names the plan's number, so the
history leads back to the plan.

The agent never pushes. Pushing publishes, and in this repository every push to `main`
that passes the gate becomes a release, as the [README](../../README.md#releases) says.
The skill leaves that step to the user.

## Why a plan's number is its name

`NNN-slug` names the plan, its branch and its worktree, so that any of the three leads
to the others. The number is a name and not a place: the order in which plans run is
kept elsewhere, and plans refer to each other by number, so a plan that moves from
`plans/` to `changelog/` breaks nothing. A number is never reused. A new one is one more
than the highest that the plans, the branches and the worktrees show: a tracked plan
moves into its worktree, so the primary checkout alone would not show every number
taken.

## Tracked plans and untracked plans

In shift-left the plans are not tracked: they carry evidence drawn from private records. Tracking
them was weighed and found heavy, since every change of a plan's state would wait for a
merge, and every line would have to be read for private text before it could be
committed. Other repositories track theirs, and the skill serves both.

A tracked plan has to be the first commit of its branch, not a file left in the primary
checkout: `git merge` refuses to overwrite an untracked file, even one with the same
content, so the copy left behind would stop the merge of step 9.

## Why the notes, and the move to the changelog

The implementation notes record what the diff cannot: why each decision went the way it
did, what was rejected, what surprised, and what is left. A later session can then
reason about past plans from their files, without the conversation that produced them.

The plan moves to `docs/work/changelog/` only once the user has confirmed the merge,
right before it. Moved earlier, a plan would be filed as merged while the user could
still refuse it.

## Chains of plans

When several plans are approved to run one after another, only the next is drafted
while one is built. A plan drafted far ahead has to be checked again each time an
earlier one lands, and those checks cost more than drafting late. A minor finding still
open after the review, but for a wrong behaviour, becomes a step of the next plan rather
than the cause of another review.

## Why an agent given a task does only that task

Several agents may work under one plan. An agent given a plan, its worktree and a task,
and left to follow the whole skill, could start a second plan of its own, or wait for an
approval that nobody will give. So planning,
approval, the summary and the merge belong to the agent that talks with the user, and
any other agent does its task and reports back.

## What the skill does not try to do

It does not choose the checks: each repository names its own. It does not decide what
"substantial" means for a plan, or which findings block: those stay judgements of the
agent, under the user's eye. And it does not reach outside the repository: the
configuration of the user's clients is out of its bounds unless the user asks.
