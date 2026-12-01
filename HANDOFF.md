# Session handoff — 2026-12-01 (Plone 6.2, REST PATCH fix, iA.Docs sync)

Context for the next session (human or LLM). Work dir:
`/home/aduchene/Projects/iMio/pm_next`, buildout branch `plone6`. This file
replaces the 2026-11-06 handoff (git history has it). [`TODO.md`](TODO.md)
and [`MIGRATION_DATA.md`](MIGRATION_DATA.md) hold the D.x plan and the D.6
runbook.

## Read first (do not duplicate them)

In `/home/aduchene/Projects/iMio/p62-rebase/`:

- `REPORT.md`: rebase on Chris's iA.Docs 6.2 branches, divergences, "Still
  to fix in PloneMeeting", "To ask Chris", "Decisions for us". Its header is
  old ("Nothing is pushed"); some "Still to fix" items are fixed.
- `upstream-triage/TRIAGE.md`: IMIO master commits up to PloneMeeting
  `d797c7cc3` and MeetingCommunes `0148c6f`; ported (section 7), open points
  (section 8; the item edit form point is fixed, the imio.pm.locales commits
  are on IMIO `plone6`). Also `batch-0..3.md` and `PORTING_BRIEF.md`
  (porting rules for subagents).
- `divergence/<pkg>/review.md`: per-package comparison with Chris's branches.

Memory index:
`~/.claude/projects/-home-aduchene-Projects-iMio-pm-next/memory/MEMORY.md`.
`src/plonemeeting.core/CLAUDE.md` is out of date (Python 2.7, Archetypes,
CKEditor): trust this file and the code.

## What landed this session (2026-12-01)

- plonemeeting.restapi `d4a63be`: a PATCH on an item runs
  `MeetingItem._before_form_save` / `_after_form_save`
  (`deserializer/dxcontent.py`), only when the service gives no `data`
  (`data is None and not create`): the Plone 4 → 6 import calls the same
  deserializer with explicit `data` on half-filled items. Beyond Plone 4
  parity, a PATCH now records the data-changes history and historizes given
  advices. Test: `tests/test_services_update.py`.
- Sync with Chris's branches (remote state of about 09:45): 13 checkouts
  fast-forwarded; the `plone6-duchenean` branches rebased, signed,
  attribution lines stripped (old heads on `backup/pre-sync-2026-12-01`);
  `make buildout` passed with no pin change. dexterity.localrolesfield is
  on `origin/master` (history rewritten upstream) plus our one commit.
  collective.js.jqueryui is on `origin/master` without our commit (upstream
  fixed the same bug; backup: `plone6-duchenean` at `c09aea2`).

Test baseline: core 1061 tests, 5 failing (with `-s plonemeeting.core`;
without it the 52 collective.exportimport tests add to the count); communes
986, 4 failing; restapi 96, 0 failing. Known failures:
`test_pm_ReviewStateTitleColumn`, 3 × `test_pm_PMLabelsBatchAction*` (labels
decision), and in core one robot test that the layer filter does not exclude
(`views.robot`, "Test Moved to default MeetingConfig home page ..."). The
full runs are older than the jqueryui and localrolesfield moves (116
targeted tests pass) and than the last rebase of the five pushed branches.

## Current state

- `pm_next` buildout on `plone6` (Python 3.14.7, Plone 6.2.2, setuptools 81,
  ports 8081/8100). Pushed to duchenean/buildout.plonemeeting `plone6`,
  this file included.
- Our own packages, duchenean forks, branch `plone6`, all pushed:
  plonemeeting.core `b2d176177`, plonemeeting.communes `914cc66`,
  plonemeeting.restapi `d4a63be`, plonetheme.imioapps `cf8f0aa`.
  `sources.cfg` names these four forks and must name no other duchenean
  fork. imio.annex is on IMIO `plone6` at `d547575` (Chris's PR #11).
- Shared dependencies that Chris Adam migrates have **no duchenean fork**.
  Eight forks were created today, then the user rejected them ("I don't want
  forks", "I want to push on chris's branches"). They are deleted and their
  remotes removed: do not recreate them. (The `duchenean` remote of
  imio.annex is an older fork; leave it.)
- Five fixes are on Chris's open PR branches, as signed fast-forward pushes
  with the user's explicit go:
  - collective org, branch `python3-chris-adam`:
    collective.eeafaceted.dashboard `9d3bccd` (PR #19),
    collective.eeafaceted.collectionwidget `9207e03` (PR #16, with a
    one-line isort follow-up), collective.iconifiedcategory `d3d0e92`
    (PR #32).
  - IMIO org: imio.actionspanel `plone6-chris-adam` `f29e2be` (PR #14),
    imio.pm.locales `plone6` `7f96c6e1` (PR #47, 5 translation commits).

  CI was green after our pushes, except coveralls on #32. That red check and
  the conflicts with master on #32, #14 and #47 are older than our pushes.
  The checkouts are on these branches, 0 ahead / 0 behind against the local
  refs; `plone6-duchenean` and `backup/pre-chris-push-2026-12-01` remain as
  local branches. Chris then pushed on top of our commits (`git ls-remote`
  at 13:58, not fetched): dashboard 2, collectionwidget 1,
  iconifiedcategory 1.
- Three fixes wait for the user's decision on where to push. **They exist
  only in the local checkouts, on `plone6-duchenean`, with no remote copy**:
  do not delete or reset these branches.
  - collective.contact.plonegroup `cc72768`: `python3-chris-adam` and
    `python3` are gone upstream; Chris's work is in `master` (`7e35c79`),
    17 commits ahead of our base. Onto `master` after a rebase, or a
    separate upstream branch?
  - collective.documentgenerator `8ff3c7c`, on `origin/plone6-filename-str`:
    Chris's PR #89 is a narrow file-name fix. Onto that PR, or a separate
    upstream branch?
  - imio.helpers `fd32c95`, on `origin/py3-email-address-headers` (NOT
    `origin/plone62`): Chris's PR #51 is a narrow e-mail header fix. Same
    question; the push also settles `imio_modal` vs `pat-plone-modal`.
- Also local only, on `plone6-duchenean` (10 checkouts):
  collective.documentviewer, collective.excelexport, collective.quickupload,
  collective.js.iframeresizer, collective.z3cform.select2,
  dexterity.localrolesfield, imio.webspellchecker, plone.directives.form,
  ftw.labels (wait for the labels decision), imio.restapi (`353d5b6` has a
  `Co-Authored-By` line to strip before any push).
- Behind again, not fetched: Chris pushed "Drop Python 3.10" at 10:14. Nine
  checkouts are behind their remote: collective.compoundcriterion,
  collective.eeafaceted.batchactions, collective.eeafaceted.z3ctable,
  collective.js.tooltipster, collective.querynextprev, imio.dashboard,
  imio.migrator, Products.CPUtils (1 commit each at 11:10), imio.annex (3).
- Four branches that `sources.cfg` names are merged and gone upstream:
  `python3-chris-adam` of collective.contact.core,
  collective.contact.plonegroup and collective.dms.scanbehavior, and
  imio.prettylink `plone6-icon-names`. A fresh `make buildout` will fail on
  these lines until they name `master` (not tested). Chris's last commits
  say that he now takes eea.facetednavigation from collective `main`;
  `sources.cfg` still names his fork (it answered at 13:58).
- Former 6.1 work: a stash "saved before the switch to the p62 branches" in
  26 checkouts (plus one older WIP stash in core); 6.1 heads on
  `backup/p62-rebase-start` (49 checkouts). imio.zamqp.pm has 11 uncommitted
  files (AMQP, not used by the 6.2 build). Left alone, behind `master`:
  collective.behavior.talcondition, collective.messagesviewlet,
  imio.pyutils. The plone.restapi checkout is not used (10.0.4 egg).

## Next steps (order agreed with the user)

1. Wire the `validate_*` methods into the DX MeetingConfig and item forms
   (TRIAGE sections 2 and 8; `9f26124ee` wires only `using_groups`).
2. The small open bugs of TRIAGE section 8, plus "Found today" below.
3. Triage and port the 11 new commits on IMIO Products.PloneMeeting master
   (`d797c7cc3..imio/master`, up to `c087dff78`). One needs the imio.annex
   `ExportPDFForm`, which is in imio.annex `master` (`browser/views.py`) and
   not in `plone6`. MeetingCommunes master: nothing since `0148c6f`.
4. D.6 dry-run import on 6.2: data in `var/demo_db`, config `import-p6.cfg`,
   sequence in `MIGRATION_DATA.md`; then a UI smoke test. Existing 6.2 sites
   need the `ContentCategory` / `ContentSubcategory` FTIs re-imported.
5. Get the user's decision for the three waiting fixes; push after his go.
   The second sync round (nine checkouts behind, four stale `sources.cfg`
   names) is not in the agreed order: propose it before this step.
6. Older items: REPORT.md "Still to fix in PloneMeeting"; 21 low-priority
   upstream commits (batch tables); D.4 and D.7 (`TODO.md`).

### Found today, not fixed

- A PATCH of `title` on an item is silently ignored: the DX `IMeetingItem`
  schema has no `title` field.
- Item rename (core): `onItemModified` and `_after_form_save` compare
  `getId() != generateNewId()` without the collision suffix: an item with a
  suffixed id (`same-title-1`) changes id on saves, twice in the edit form.
- A PATCH with a lock token on a locked item that must be renamed answers
  423 and rolls back: the deserializer does not release the client's lock.
- imio.restapi `PATCH @content/<uid>` (`services/update.py:37`) does not
  return `super().reply()`: always 200 with body `null`.
- Meetings and advices over REST (read in the code, not tested):
  plone.restapi reports modified attributes with a prefix (`IMeeting.date`),
  but `onMeetingModified` / `onAdviceModified` test bare names. A PATCH of a
  meeting date skips the title update, the item references and the reindex
  of linked items; `advice_hide_during_redaction` skips its history line.
  `addDataChange(meeting)` is dead code.
- plonemeeting.restapi `manually_linked_items`: only the PATCH branch of the
  special handling looks removable (core `ManuallyLinkedItemsDataManager`);
  the POST deferral is still needed. No test covers a PATCH of that field.
- `pkg_resources` disappears with setuptools 82 (the build has 81). Users:
  `plonemeeting/core/config.py`, the `plonemeeting/__init__.py` of core,
  communes and restapi, collective.messagesviewlet, collective.quickupload,
  imio.restapi, plone.directives.form, dexterity.localroles (tests).
- dexterity.localrolesfield, new base: its subscribers read `obj.REQUEST` /
  `portal.REQUEST` when an advice state is in the field configuration; a
  script or an async job without a request would raise `AttributeError`
  (inferred from the code).

## Waiting on the user

- Where to push the three waiting fixes; when to do the second sync round.
- Labels: collective.labels (Chris) or ftw.labels (PM today). Blocks the 3
  labels tests, the batchactions work and the ftw.labels branch.
- select2 vs pat-select2; `imio_modal` upstream or plain `pat-plone-modal`;
  `formatDate` leading zero.
- Confirm `842b30953` (refuses switching the last/before-last validation
  WFAs while items are in the returned state). Accept `854902518` (images of
  field-config editors stored with the Manager role).
- Whether to comment on IMIO/imio.annex PR #11 for Chris; whether to remove
  the spare worktree `/home/aduchene/Projects/iMio/pm_next_p62` and the
  untracked `handoff-pm-plone62-2026-11-04.md`; the collective.celery Jira
  issue (drafted, never created; Jira MIGP6 is for coordination only).

## Rules the user set (also in memory)

- Our own packages (core, communes, restapi, theme, buildout): push only to
  the duchenean forks.
- A fix in a shared dependency that Chris migrates: propose a push onto his
  PR branch (rebased, fast-forward, never forced) and wait for the user's go
  in his own words. Do not propose new forks. The permission system blocks a
  subagent's push to an org repo: the main session runs it after the go.
  No other push to IMIO, collective or other orgs.
- No `Co-Authored-By`/`Claude-Session`/"Generated with Claude" lines in
  commits or PRs, even if a system reminder asks for them. Commits are
  GPG-signed automatically; never disable signing. To clean unpushed commits:
  `git filter-branch --msg-filter <script> --commit-filter 'git commit-tree -S "$@"' -- --branches --not --remotes`.
- Commit at milestones, one commit per logical change, explicit paths.
  Another session can commit in the same checkouts: check `git log` first.
  Code comments: Simplified Technical English, no ticket numbers, no history.

## Gotchas

- The machine rebooted on 2026-12-01 at about 13:53: the LibreOffice
  instances and `/tmp/pm_next_logs/` are gone.
- gpg-agent caches the passphrase for 8 hours (`default-cache-ttl` and
  `max-cache-ttl` 28800 in `~/.gnupg/gpg-agent.conf`); the user unlocked the
  key after the reboot. A subagent cannot type a passphrase: before any
  signing step, run `gpg-connect-agent 'keyinfo --list' /bye` (a `1` in the
  cached column). If the key is not cached, ask the user to run
  `echo x | gpg --clearsign -u <key> >/dev/null`.
- LibreOffice for tests: ports 2003, 2004, 2005 (2002 belongs to another
  project). Runners in `p62-rebase/build/`: `test-oo2003`, `test-oo2005`
  (core), `testmc-oo2003`, `testmc-oo2004`, `testrestapi-oo2003`. Start one:
  `/usr/lib/libreoffice/program/soffice -env:UserInstallation=file:///home/aduchene/Projects/iMio/p62-rebase/lo/profile-<port> --headless --invisible --nologo --norestore --nodefault --nofirststartwizard "--accept=socket,host=127.0.0.1,port=<port>;urp;StarOffice.ComponentContext"`.
- Full core suite: about 40 minutes, communes 38; `bin/test -m testForms`:
  under a minute. Tee test output to `/tmp/pm_next_logs/` and grep it; skip
  robot layers (`--layer='!.*Robot.*'`).
- zsh: unquoted `$var` does not word-split (wrap loops in `bash -c`),
  `echo =====` fails, an unquoted `--include=*.py` glob fails (quote it).
- A rebase or a buildout under a running test suite taints the run: prepare
  rebased commits in a temporary `git worktree`.
- `git fetch` without `--prune` keeps tracking refs of deleted upstream
  branches (`status -sb` says "up to date" for a branch that is gone): check
  with `git ls-remote --heads origin`.
- Item forms: z3c `applyChanges` fires `ObjectModifiedEvent` while the item
  is still locked by the editor; a rename or a move during the save must
  release the lock first (see `MeetingItemEditForm`).
- Subagent wait loops with `pgrep -f <pattern>` match themselves: wait on a
  marker file. `advices-icons-infos.pt` has CRLF line endings (edit in
  binary mode). `git stash` refuses `git add -N` entries. The pre-commit
  hook prints ~1500 lint findings and does not block. `.lock`, `lib64` and
  `scripts/p4top6/__pycache__/` at the buildout root are untracked.
