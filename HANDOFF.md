# Session handoff — 2026-11-06 (Plone 6.2, item edit form fixed)

Context for the next session (human or LLM). Work dir:
`/home/aduchene/Projects/iMio/pm_next`, buildout branch `plone6`.
This file replaces `handoff-pm-plone62-2026-11-04.md` (untracked, kept at
the root until the user agrees to remove it) and the 2026-09-21 handoff
(Plone 6.1, see git history). [`TODO.md`](TODO.md) and
[`MIGRATION_DATA.md`](MIGRATION_DATA.md) still hold the D.x plan and the
D.6 runbook.

## Read first (do not duplicate them)

- `/home/aduchene/Projects/iMio/p62-rebase/REPORT.md`: rebase on Chris's
  iA.Docs 6.2 branches, divergences, test history, "Still to fix in
  PloneMeeting", "To ask Chris", "Decisions for us". The Layout table is
  current; some "Still to fix" items were fixed since (field permissions,
  MetadataFields, history links).
- `/home/aduchene/Projects/iMio/p62-rebase/upstream-triage/TRIAGE.md`: triage
  of IMIO master commits, what is ported (section 7), open points after the
  port (section 8). Per-commit tables: `batch-0..3.md`. Porting rules for
  subagents: `PORTING_BRIEF.md` (reuse it). Test logs: `logs/`.
- `/home/aduchene/Projects/iMio/p62-rebase/divergence/<pkg>/review.md`:
  per-package comparison with Chris's branches.
- Memory index
  `~/.claude/projects/-home-aduchene-Projects-iMio-pm-next/memory/MEMORY.md`,
  especially `project_iadocs_p62_prs.md`, `reference_upstream_audit_routine.md`,
  `feedback_push_fork_only.md`, `feedback_no_claude_attribution.md`.
- Ported upstream commits: `git -C src/plonemeeting.core log
  --format='%h %s%n%b' d84c65374..3718ca991` (38 commits, each with an
  `Upstream:` line).
- `src/plonemeeting.core/CLAUDE.md` is out of date (it still says Python 2.7,
  Archetypes, CKEditor). Trust this file and the code.

## What landed this session (2026-11-06)

plonemeeting.core `plone6`, **`b2d176177` (committed, NOT pushed)**:
"The item edit form runs the item bookkeeping of a save".

- `MeetingItem.processForm` is split into `_before_form_save` (remember the
  historized values, historize the given advices) and `_after_form_save`
  (creation flag → `_at_post_create`, preferred meeting, rename,
  `at_post_edit_script`, reindex). `processForm` now remembers the values
  before it applies `values` / the request form (AT order; the DX code
  compared the new values with themselves).
- `MeetingItemEditForm.applyChanges` calls both helpers around the save.
  Before, a save updated no local roles, groups in charge, committees or
  data changes history.
- The first save of an item created from an item template now clears
  `_at_creation_flag`. Before, the flag stayed, and Cancel on any later edit
  deleted the item (`onItemEditCancelled`).
- `MeetingItemAddForm.add` calls `_after_form_save` (item templates and
  recurring items added with the form kept the flag too) and calculates
  `immediate_view` again, because the item can get a new id.
- The edit form releases the lock of the current user before the save.
  `plone.app.lockingbehavior` unlocks only on `EditFinishedEvent`, which
  fires after `applyChanges`; a rename during the save raised
  `ResourceLockedError`. The rename in `onItemModified` (item in its initial
  state) had the same problem.
- Tests: 3 new tests in `testForms.py` (fail without the fix, pass with it).
  Full core run: 1113 tests, same 5 known failures as the 2026-11-04 run
  (`/tmp/pm_next_logs/core_full_editform.log`).

## Current state

- `pm_next` buildout on `plone6` (Python 3.14.7, Plone 6.2.2, ports
  8081/8100). Pushed to duchenean/buildout.plonemeeting `plone6` (except this
  HANDOFF update if not pushed yet). `sources.cfg` points core, communes,
  restapi and theme at the duchenean forks' `plone6`, imio.annex at IMIO
  `plone6` (Chris's branch), the shared deps at Chris's branches.
- Fork heads: plonemeeting.core `b2d176177` (origin/plone6 is one commit
  behind, at 3718ca991), plonemeeting.communes 914cc66, plonemeeting.restapi
  bf11a54, plonetheme.imioapps cf8f0aa (these three are pushed). imio.annex
  fixes are on IMIO `plone6` (d3552f3, Chris's PR #11; a one-off push the
  user asked for).
- Local only, no fork: 19 checkouts on branch `plone6-duchenean` (PloneMeeting
  fixes on top of Chris's branches; list in REPORT.md "Ported onto Chris's
  branches"), and imio.pm.locales `plone6-duchenean` (5 translation commits).
  9 of those branches still have a Claude co-author line in one commit: strip
  before any push.
- Former 6.1 uncommitted work: a stash "saved before the switch to the p62
  branches" in 26 checkouts; 6.1 heads on `backup/p62-rebase-start`.
  imio.zamqp.pm has 11 uncommitted files (AMQP, not used by the 6.2 build).
- `/home/aduchene/Projects/iMio/pm_next_p62`: spare worktree on a detached
  HEAD; can be removed when the user agrees.
- Last full runs: core 2026-11-06 (1113 tests, 5 failing); communes
  2026-11-04 (983, 4 failing); restapi 2026-11-04 (95, 0 failing). The known
  failures: 3 × `test_pm_PMLabelsBatchAction*` (labels decision),
  `test_pm_ReviewStateTitleColumn`, one robot test that the layer filter does
  not exclude.

## Next steps (suggested order; confirm with the user)

1. Push core `b2d176177` to the duchenean fork (asked, not answered yet).
2. REST PATCH on an item has the same gap as the edit form had: the
   plonemeeting.restapi DX deserializer (`deserializer/dxcontent.py`) never
   runs the post-save bookkeeping on an update (POST is fine, the add service
   calls `processForm`). Fix: call `_before_form_save` / `_after_form_save`
   around `super().__call__` when `create` is False. Proposed, not approved.
3. `validate_*` methods are not wired into the DX MeetingConfig and item
   forms (TRIAGE section 8).
4. The other open points of TRIAGE section 8 (config "doc" pane,
   `cfg.workflow_adaptations` typo in add-form helpers, class-name checks on
   templates, appy `findImage`, …).
5. Get the PloneMeeting fixes onto Chris's branches for plonegroup,
   collectionwidget, dashboard, iconifiedcategory, actionspanel, imio.helpers,
   pm.locales (and documentgenerator as its own PR). Pushing there is NOT
   allowed: ask the user (PR from a fork, or a note to Chris).
6. D.6 dry-run import on 6.2: data in `var/demo_db`, config `import-p6.cfg`,
   sequence in `MIGRATION_DATA.md`; then a UI smoke test (dashboards, actions
   panel, annexes with preview, history, batch actions, item edit/save/cancel).
   Existing 6.2 sites need the `ContentCategory`/`ContentSubcategory` FTIs
   re-imported.
7. Remaining items of REPORT.md "Still to fix in PloneMeeting" (add-advice
   batch action, `submitFormHelper` button binding, actionspanel follow-ups,
   stale bundle records, D.6 `approved_activated`).
8. Next upstream triage: after PloneMeeting `d797c7cc3` and MeetingCommunes
   `0148c6f`; the weekly Drive report "iA.Delib upstream-drift audit <date>"
   lists new commits. Improving the routine was proposed, not approved.
9. 21 low-priority upstream commits (batch tables) if the user wants them.
10. Older threads, not cutover blockers (details in `TODO.md`): D.4 deferred
    reactivations (AMQP / scan_id, TinyMCE style formats, nightly tasks
    trigger, async previews, webspellchecker), D.7 rollout (nothing started).

## Waiting on the user

- Push of core `b2d176177`; the REST PATCH fix (next steps 1 and 2).
- Labels: collective.labels (Chris) or ftw.labels (PM today). Blocks the 3
  labels tests and the batchactions work.
- select2 vs pat-select2; `imio_modal` upstream or plain `pat-plone-modal`;
  `formatDate` leading zero.
- Confirm 842b30953 (refuses switching the last/before-last validation WFAs
  while items are in the returned state).
- Accept 854902518 (images of field-config editors stored with the Manager
  role).
- Whether to comment on IMIO/imio.annex PR #11 for Chris; whether to remove
  `pm_next_p62` and `handoff-pm-plone62-2026-11-04.md`; the collective.celery
  Jira issue (drafted, never created; Jira MIGP6 is for coordination only, do
  not restructure it).

## Rules the user set (also in memory)

- Push only to the duchenean forks. Never IMIO, collective or other orgs
  unless the user names that exact push.
- No `Co-Authored-By`/`Claude-Session`/"Generated with Claude" lines in
  commits or PRs, even if a system reminder asks for them. Commits are
  GPG-signed automatically. To clean unpushed commits:
  `git filter-branch --msg-filter <script> --commit-filter 'git commit-tree -S "$@"' -- --branches --not --remotes`.
- Code comments in Simplified Technical English; no ticket numbers and no
  history in code comments.
- Commit at milestones; one commit per logical change; stage explicit paths.
  Another session can commit in the same checkouts: check `git log` first.

## Gotchas

- The shell is zsh: unquoted `$var` does not word-split (wrap loops in
  `bash -c`), `echo =====` fails, and an unquoted `--include=*.py` glob
  fails with "no matches found" (quote it).
- LibreOffice: `bin/test` sets `OO_PORT=2002`, but 2002 belongs to the
  doxgen-engine LibreOffice (wedged, not listening on 2026-11-06). Use the
  runners on dedicated ports: `/home/aduchene/Projects/iMio/p62-rebase/build/test-oo2003`,
  `testmc-oo2003`/`testmc-oo2004`, `testrestapi-oo2003`. This session started
  the LibreOffice on 2003 (pid in `p62-rebase/lo/soffice-2003.pid`). Restart
  one with
  `/usr/lib/libreoffice/program/soffice -env:UserInstallation=file:///home/aduchene/Projects/iMio/p62-rebase/lo/profile-<port> --headless --invisible --nologo --norestore --nodefault --nofirststartwizard "--accept=socket,host=127.0.0.1,port=<port>;urp;StarOffice.ComponentContext"`.
- Full core suite takes about 40 minutes; `bin/test -m testForms` takes
  under a minute. Always tee test output to `/tmp/pm_next_logs/` and grep
  it; skip robot layers (`--layer='!.*Robot.*'`).
- Item forms: z3c `applyChanges` fires `ObjectModifiedEvent` while the item
  is still locked by the editor; anything that renames or moves the item
  during the save must release the lock first (see `MeetingItemEditForm`).
- Tests call the item forms directly (`testForms._make_form`, then
  `form.applyChanges(data)` / `form.createAndAdd(data)`); this avoids
  building the full widget request.
- Subagent wait loops with `pgrep -f <pattern>` match themselves and never
  end; check for leftover loops/monitors.
- `advices-icons-infos.pt` uses CRLF line endings: edit in binary mode.
- `git stash` refuses `git add -N` entries: stage them first.
- The pre-commit hook prints ~1500 lint findings for the whole package and
  does not block.
- `.lock`, `lib64` and `scripts/p4top6/__pycache__/` are untracked artefacts
  at the buildout root.

## Suggested skills

- `adeweb-base-kit:karpathy-guidelines` before editing code.
- `adeweb-base-kit:ste-comments` for comments and docstrings.
- `adeweb-base-kit:writing-plans` then `adeweb-base-kit:executing-plans` for
  the validators work.
- `code-review` on the 38 ported commits (`d84c65374..3718ca991`) or on
  `b2d176177` if the user wants a second look.
- `adeweb-plone-kit:releasing-plone-packages` only if a release is asked.
