# How to contribute

Use or Lose is a personal project shared in the hope that it may be useful to
others. Contributions happen through the GitHub repository, and every change
follows one approve-to-merge workflow.

## Who does what

| Account | Role |
| --- | --- |
| `joshua-guthrie` | The owner, and the **sole approver and merger** of every change. Releases are owner-only. |
| `joshua-guthrie-bot` | The machine account that does the AI work. It is a Write collaborator with **no admin rights** and cannot change repository settings. |

The bot authors branches, pull requests, and comments, but it never pushes
directly to `master` and never merges. Its issue and PR comments are the AI's
channel; the owner replies in the issue, on the PR, or in chat.

## The workflow

Every change moves through the same steps:

1. **Issue** — start with an issue describing the bug or the feature, using one
   of the templates (see [Using the templates](#using-the-templates)).
2. **Branch** — create a branch named `issue/NNN-slug`, where `NNN` is the issue
   number and `slug` is a short description (for example
   `issue/42-fix-carryover-rounding`).
3. **Pull request** — open a pull request from that branch into `master`. The
   bot authors the PR; the owner reviews it.
4. **CI** — the required status checks must pass (see
   [Required status checks](#required-status-checks)).
5. **Approve and merge** — the owner gives the single approving review, then
   squash-merges. GitHub does not allow the bot to approve its own PR, so an
   owner approval is always required.

The bot never pushes directly to `master`, and never merges.

## Required status checks

Branch protection on `master` requires a pull request, one approving review,
and all of these status checks to pass:

- `android (build, test, lint)`
- `tests (ubuntu-latest)`
- `tests (windows-latest)`
- `formatting, linting, typing, and package build`

## Using the templates

- Bug reports: `.github/ISSUE_TEMPLATE/bug_report.md`
- Feature requests: `.github/ISSUE_TEMPLATE/feature_request.md`
- Pull requests: `.github/pull_request_template.md`

Use the bug-report template for defects and the feature-request template for
enhancements, and fill in every section. For pull requests, use the PR template
and complete the tests you ran and the QA report.

## Where the working records live

The implementation process keeps its records in fixed locations:

| Path | Contents |
| --- | --- |
| `android/implementation/briefs/` | Approved implementation briefs |
| `android/qa/reports/` | QA reports and evidence |
| `android/reviews/code/` | Independent code reviews |
| `android/implementation/passdowns/` | Android implementation passdown notes |
| `passdown.md` | The root working passdown (dated sections of work done, work remaining, and handoff notes) |

## Who writes what

- **Customer-facing documentation** — READMEs, manuals, wiki pages, and
  user-facing help copy — is owned by the `planner` agent. The coder does not
  author these; documentation requests route to the planner.
- **Internal working records** — briefs, QA reports, code reviews, and
  passdowns — stay with the coder.

## Releases

Releases are **owner-only**. The Distribution workflow is dispatched by the
owner in the browser, never by the bot — even though the bot's token carries
the `workflow` scope. The bot never creates or publishes a release.
