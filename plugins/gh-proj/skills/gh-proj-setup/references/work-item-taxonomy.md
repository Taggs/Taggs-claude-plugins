# Work-item taxonomy — the standard

The vocabulary rules that both `gh-proj-setup` and `gh-proj-session-close` enforce. They exist because
the same idea drifts into three names otherwise — epic/phase/milestone, task/subtask/issue — and
once it has, no filter across the project can be trusted.

Where a project already has a different convention documented in its `CLAUDE.md`, that wins; record
the divergence rather than converting it silently.

**Where a field lives matters as much as what it holds.** If the org defines an issue field
(`gh api orgs/<ORG>/issue-fields`) for Priority, a date or anything else below, that is the field —
it sits on the issue, follows it across every board, and survives a board being rebuilt. A project
field of the same meaning is a duplicate, and duplicates disagree. Check the org before creating
anything, and read values from `gh api repos/O/R/issues/N --jq .issue_field_values`, because a
mirrored field reads back empty through the project CLI whether or not it is set.

**Personal accounts are the one exception.** Issue fields exist only for org-owned repos, and not
on draft items. A board over a personal repo (or drafts) uses project-native `Priority`
(Urgent / High / Medium / Low), `Start date` and `Target date` instead — same names, same options,
so the rules below read identically. Never add `End date`, `Phase`, or a P0–P3 scale.

## 1. Milestone is the only word for a phase

Epics and phases **are** milestones. Never a separate `Phase` board field, never `epic:*` or
`phase:*` labels, never an umbrella issue standing in for one. Those all fragment the same axis.

- A milestone is a **phase with an end**, so it can close. "Launch P2 — Web Store" closes;
  "Improvements" never does and tells you nothing.
- Milestones are per-repo in GitHub. A cross-repo phase becomes a same-named milestone in each
  repo that has work in it.
- An issue can hold **exactly one** milestone. Two competing phase taxonomies over the same issues
  is a conflict to escalate, not to resolve quietly — see *Conflicts* below.
- **Due date required, and it is the authority**: its issues inherit it as their Target date (§7).
  When one is missing, propose it once from the open issues' existing Target dates (the latest; for
  a milestone with only closed issues, the last `closed_at`) and confirm with the user.
- Never leave an open issue inside a closed milestone. Either reopen the milestone or move the
  issue out.

## 2. Issue is the only word for a task

Tasks and subtasks **are** issues and sub-issues. A subtask is a real sub-issue via the sub-issues
API — not a checkbox in the body, which nothing can filter, count or schedule.

## 3. Type — set on creation, always

Types are the org's own (`gh api orgs/<ORG>/issue-types`), and their descriptions are the
definitions:

| Type | Org description | Use it for |
|---|---|---|
| **Task** | A specific piece of work | Chores, refactors, docs, infra, follow-ups — work that is neither a defect nor new functionality |
| **Bug** | An unexpected problem or behavior | A defect: something behaves differently from what was intended |
| **Feature** | A request, idea, or new functionality | Something a user or stakeholder would notice as new or changed capability |

Type says what the work **is**. It does not say whether it was planned, and it does not depend on
sub-issues: any type can have a parent or children, and nothing is "upgraded" when one is added.
Work discovered mid-session is a `Bug` only if it is a defect; otherwise it is a `Task` or `Feature`.

## 4. Labels — exactly one of three

`enhancement`, `bug`, `documentation`, chosen by **what the change is**. They must agree with Type:

| Type | Core label |
|---|---|
| Bug | `bug` |
| Feature | `enhancement` |
| Task | any of the three — `documentation` for docs work, `enhancement` for improvements, `bug` never |

A `bug` label on a non-Bug, or a Bug without the `bug` label, is a contradiction to fix. Type is the
authority; correct the label.

Anything else in the label list belongs to the user. Never auto-add and never auto-remove those —
but *do* flag labels that duplicate a field (`phase:*` against milestones, `priority:*` against
Priority, `status:*` against Status or Relationships) and propose removing them, because a
duplicated field is guaranteed to disagree with itself eventually.

## 5. Priority — set on every issue

`Urgent` / `High` / `Medium` / `Low`. **Medium is the default** whenever the issue text doesn't
justify something else. An unset Priority is worse than a wrong one: it silently drops the issue
out of any priority-ordered view.

## 6. Relationships — in the field, not in the prose

"Blocked on the API key" written in an issue body is invisible to every query. Use the real
fields:

- **blocked-by / blocks** — the issue dependencies API. Works across repos in the same org.
- **parent / child** — the sub-issues API.

Infer a link only from something explicit: the issue says it, a decision record says it, or one
issue plainly cannot start until another ships. Don't invent a dependency graph from theme
similarity — a wrong blocker stops work that could have proceeded.

## 7. Dates — Target never blank, Start set at Ready

- **Target date on every issue, never blank.** No exceptions; it's what makes the board answer
  "what's due". **The default is the milestone's due date**: an issue with no date of its own
  inherits it. An issue may carry its own *earlier* date; a date later than its milestone's is a
  slip, so report it.
- **The milestone's due date is the authority.** Issues inherit it; it is not recomputed from them.
  A milestone with no due date gets one proposed from its issues' dates once, for the user to
  confirm, and from then on it leads.
- **An issue with no milestone gets one**, so it can inherit a date: assign the best-fitting open
  milestone, and ask the user when the fit is unclear. Backlog is not an exemption.
- **Start date is set when Status moves to `Ready`**: the day of the move. It is overwritten with
  the actual date the first time Status moves to **In progress**. Before `Ready`, leave Start blank
  unless the work already started. An item that goes back from `Ready` to `Plan` keeps its Start
  date; it is overwritten the next time the item goes to `Ready`.
- Start must never be after Target.
- **A target date that has already passed is never rewritten silently.** Surface the slip and let
  the owner set the new date. A board that heals its own deadlines is not evidence of anything.

## 8. Status — and the next-steps rule

`Backlog` → `Plan` → `Ready` → `In progress` → `In review` → `Done`.

**Every issue carries a Status.** An item with none is set from evidence, and `Backlog` when there
is none.

| Status | Means |
|---|---|
| `Backlog` | For consideration. The default for new requests and captured features: nobody has agreed to do it yet |
| `Plan` | Planned and approved by the user or Claude, but not picked for the next session. Includes refined issues where a **decision or design** still stands between it and code |
| `Ready` | Picked for the **next session**. Unblocked, not parked, and could be started today |
| `In progress` | Being worked on by the user or Claude. A draft PR counts |
| `In review` | A PR is open for review, or the work needs a human check before it is Done |
| `Done` | Shipped or closed |

**`Ready` is the next session's set, not every ready-to-go issue.** The next session works the
`Ready` items and closes out anything still `In progress`; that is the whole plan. So:

- **Close-out rebuilds `Ready` every time.** Pick the next session's items (about 4.5 h, blockers
  first) from `Plan`, move them to `Ready`, and move every unstarted `Ready` item that was not picked
  again back to `Plan`. The user can then move issues between `Plan` and `Ready` by hand to change
  the set; respect those moves until the next close-out.
- **`docs/next-steps.md` and the board say the same thing.** The memo's session plan is exactly the
  `Ready` items plus the `In progress` ones; an issue in the plan is `Ready` (or further along), and
  a `Ready` issue is in the plan.
- **Only unblocked work goes to `Ready`.** An issue with an open `blocked_by` link or an unanswered
  question stays in `Plan`. Parked work (deferred, gated on something nobody has started, or
  watch-only) is never `Ready`.
- **`Backlog` → `Plan` is an approval.** The user or Claude may approve. Claude approves only work
  that is in scope and already agreed in substance; anything that changes the product, spends money
  or reverses a decision waits for the user.
- **`In review` is optional for low-risk work.** Docs-only changes and small tested fixes may go from
  `In progress` straight to `Done`. Anything that needs a human check goes to `In review`.
- Never walk `In progress`, `In review` or `Done` backwards. Closed issue → `Done`.

## Conflicts — stop and ask

These cannot be resolved by a rule, so collect them and put them to the user with a recommendation:

- One issue that two phase taxonomies both claim.
- A milestone whose name implies a phase that another milestone also covers.
- An issue whose type is genuinely ambiguous (a defect or a change of intended behaviour?).
- A label that might be a user's own taxonomy rather than a field duplicate.
- Any target date that has already passed.

List them all at once with a one-line recommendation each. A conflict list of fifteen items the
user can answer in one pass beats fifteen interruptions.
