# Session handoff — 2026-12-01 (Plone 6.2, REST PATCH fix, two iA.Docs syncs)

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
  (the Plone 4 → 6 import gives `data` on half-filled items). A PATCH now
  records the data-changes history and historizes given advices. Test:
  `tests/test_services_update.py`.
- First sync with Chris's branches (09:45; old heads on
  `backup/pre-sync-2026-12-01`): dexterity.localrolesfield is on
  `origin/master` (rewritten upstream) plus our commit; collective.js.jqueryui
  is on `origin/master` without our commit (upstream fixed the same bug;
  backup: `plone6-duchenean` at `c09aea2`).
- Three fixes are on new upstream branches named `plone6-duchenean`, pushed
  with the user's go. **No PR is opened: the user did not ask for PRs.**
  - collective.contact.plonegroup `eec1c0a`, on `master` `7e35c79`.
  - collective.documentgenerator `8ff3c7c`, on `plone6-filename-str`
    `ce5e6cb` (Chris's PR #89, base `master`).
  - imio.helpers `fd32c95` + `fc27716`, on `py3-email-address-headers`
    `0da70f1` (Chris's PR #51, base `master`); `fc27716` adapts the jQuery
    stub of Chris's `test_helpers_js` to `imio_modal`.
- Second sync (14:30; old heads on `backup/pre-sync2-2026-12-01`):
  - 12 checkouts fast-forwarded: "Drop Python 3.10", "Drop the Plone 4
    robot tests", source pointers. No runtime change.
  - Tracking branch merged and removed upstream, checkout now on `master`:
    collective.contact.core, collective.dms.scanbehavior,
    collective.js.tooltipster, collective.querynextprev, imio.prettylink.
    Old local `master` tips: `backup/pre-sync2-2026-12-01-master`.
  - Now on the branch Chris uses: collective.elephantvocabulary
    `plone5_py3-chris-adam`, plone.formwidget.masterselect `pep420`,
    collective.beaker `master` (2.0.1.dev0; querynextprev needs >= 2.0.0).
  - eea.facetednavigation: collective `main` `9d49d222` (17.0.1.dev0, `src/`
    layout, PEP 420 `eea` namespace). The remote `origin` is the collective
    repository; the remote `chris-adam` is the fork (it still answers).
  - `sources.cfg`: 13 lines changed; every line names a branch that exists
    upstream. `make buildout` passed with no pin change.

Test baseline, full runs after the second sync (2026-12-01, 15:19): core
1061 tests, 5 failing (with `-s plonemeeting.core`; without it the 52
collective.exportimport tests add to the count); communes 986, 4 failing;
restapi 96, 0 failing. Known failures: `test_pm_ReviewStateTitleColumn`,
3 × `test_pm_PMLabelsBatchAction*` (labels decision), and in core one robot
test that the layer filter does not exclude (`views.robot`, "Test Moved to
default MeetingConfig home page ..."). Dependency suites, pushed heads:
plonegroup 74 / 0; documentgenerator 176 / 6, imio.helpers 168 / 4 (the same
failures as on their bases).

## Current state

- `pm_next` buildout on `plone6` (Python 3.14.7, Plone 6.2.2, setuptools 81,
  ports 8081/8100), on duchenean/buildout.plonemeeting `plone6`.
- Our own packages, duchenean forks, branch `plone6`, all pushed:
  plonemeeting.core `b2d176177`, plonemeeting.communes `914cc66`,
  plonemeeting.restapi `d4a63be`, plonetheme.imioapps `cf8f0aa`.
  `sources.cfg` names these four forks and must name no other duchenean
  fork. imio.annex is on IMIO `plone6` at `4d42001` (Chris's PR #11).
- Shared dependencies that Chris Adam migrates have **no duchenean fork**
  (the user rejected forks); the older `duchenean` remote of imio.annex stays.
- Five fixes are on Chris's open PR branches (signed fast-forward pushes,
  with the user's go); Chris pushed on top of the first four since:
  collective.eeafaceted.dashboard `7087fb4` (PR #19), collectionwidget
  `ddfccee` (PR #16), collective.iconifiedcategory `a9c6184` (PR #32),
  imio.actionspanel `dbac7cc` (PR #14), imio.pm.locales `7f96c6e1` (PR #47).
- Three fixes are on upstream `plone6-duchenean` branches (see above). They
  stack on Chris's branches: when he moves or merges one, rebase ours and
  push again (never forced without the user's go).
- Local only, on `plone6-duchenean`, base not moved (10 checkouts):
  collective.documentviewer, collective.excelexport (same files as
  `origin/master`), collective.quickupload, collective.js.iframeresizer,
  collective.z3cform.select2, dexterity.localrolesfield,
  imio.webspellchecker, plone.directives.form, ftw.labels (wait for the
  labels decision), imio.restapi (`353d5b6` has a `Co-Authored-By` line to
  strip before any push). Their `sources.cfg` lines name the upstream base.
- Every checkout with a tracking branch is 0 ahead / 0 behind (14:35),
  except the ones left alone: collective.behavior.talcondition (20 behind),
  collective.messagesviewlet (4), imio.pyutils (8): upstream released 2.0.0
  / 1.3.0 with PEP 420 namespaces. imio.zamqp.pm: 11 uncommitted files
  (AMQP, not in the 6.2 build). plone.restapi: not used (10.0.4 egg).
- New upstream code that reached the build with the second sync:
  eea.facetednavigation 16.5 and 17.0.0 (autocomplete widget fixes);
  collective.contact.core (`use_type_term_to_search_contact`, a new
  registry record, off by default); collective.js.tooltipster 2.0 (the
  helper bundle depends on `collective.js.tooltipster.base`: existing sites
  must import its `registry.xml` again).
- Former 6.1 work: a stash "saved before the switch to the p62 branches" in
  26 checkouts (plus one older WIP stash in core); 6.1 heads on
  `backup/p62-rebase-start` (49 checkouts).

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
5. Older items: REPORT.md "Still to fix in PloneMeeting"; 21 low-priority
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
- No upstream `plone6-duchenean` commit has a `CHANGES.rst` line, and
  `imio_modal` has no test: a PR needs both.

## Waiting on the user

- PRs for the three `plone6-duchenean` branches: not asked. The imio.helpers
  one replaces Chris's plain `pat-plone-modal` code in `infoOverlays` with
  `imio_modal`: this is the open `imio_modal` or `pat-plone-modal` question.
- Three checkouts that the second sync did not move: follow Chris or not?
  - collective.contact.widget: he names `master` (metadata in
    `pyproject.toml`); our head `48ed2d2` (`python3-chris-adam`, one
    `checkouts.cfg` line) is not in it.
  - collective.js.fancytree: `plone6.1-chris-adam` is our head plus PEP 420.
  - collective.behavior.internalnumber: new branch `plone6` ("Migrate to
    Plone 6.2", today); we are on `master`.
- Labels: collective.labels (Chris) or ftw.labels (PM today). Blocks the 3
  labels tests, the batchactions work and the ftw.labels branch.
- select2 vs pat-select2; `formatDate` leading zero.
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
  PR branch, or onto a separate upstream branch `plone6-duchenean` (rebased,
  fast-forward, never forced), and wait for the user's go in his own words.
  Do not propose new forks. The permission system blocks a subagent's push
  to an org repo: the main session runs it after the go. No other push to
  IMIO, collective or other orgs.
- No `Co-Authored-By`/`Claude-Session`/"Generated with Claude" lines in
  commits or PRs, even if a system reminder asks for them. Commits are
  GPG-signed automatically; never disable signing. To clean unpushed commits:
  `git filter-branch --msg-filter <script> --commit-filter 'git commit-tree -S "$@"' -- --branches --not --remotes`.
- Commit at milestones, one commit per logical change, explicit paths.
  Another session can commit in the same checkouts: check `git log` first.
  Code comments: Simplified Technical English, no ticket numbers, no history.

## Gotchas

- gpg-agent caches the passphrase for 8 hours. A subagent cannot type a
  passphrase: before any signing step, run
  `gpg-connect-agent 'keyinfo --list' /bye` (a `1` in the cached column). If
  the key is not cached, ask the user to run
  `echo x | gpg --clearsign -u <key> >/dev/null`.
- LibreOffice for tests: ports 2003, 2004, 2005 (2002 belongs to another
  project); a reboot stops them and empties `/tmp/pm_next_logs/`. Runners in
  `p62-rebase/build/`: `test-oo2003`, `test-oo2005` (core), `testmc-oo2003`,
  `testmc-oo2004`, `testrestapi-oo2003`: copies of `bin/test*` with another
  `OO_PORT`; make them again after a buildout that changes a path. Start one:
  `/usr/lib/libreoffice/program/soffice -env:UserInstallation=file:///home/aduchene/Projects/iMio/p62-rebase/lo/profile-<port> --headless --invisible --nologo --norestore --nodefault --nofirststartwizard "--accept=socket,host=127.0.0.1,port=<port>;urp;StarOffice.ComponentContext"`.
- Full core suite: about 40 minutes, communes 38; `bin/test -m testForms`:
  under a minute. Tee test output to `/tmp/pm_next_logs/` and grep it; skip
  robot layers (`--layer='!.*Robot.*'`).
- Tests of a dependency: `test-oo2003 --test-path <checkout>/src -s <pkg>`.
  Some robot layers are named `ACCEPTANCE` (collective.contact.plonegroup):
  use `--layer='!.*(Robot|ROBOT|ACCEPTANCE).*'`. The plonegroup tests need
  `ecreall.helpers.testing` (1.7 in `versions-dev.cfg`), which no runner
  has: unpack its sdist outside the buildout, put its `src` on `PYTHONPATH`.
- zsh: unquoted `$var` does not word-split (wrap loops in `bash -c`),
  `echo =====` fails, an unquoted glob with no match stops the command.
- A rebase or a buildout under a running test suite taints the run: prepare
  rebased commits in a temporary `git worktree`.
- `git fetch` without `--prune` keeps tracking refs of deleted upstream
  branches. mr.developer (`always-checkout = false`) checks only the
  `origin` URL of an existing checkout, never its branch.
- Item forms: z3c `applyChanges` fires `ObjectModifiedEvent` while the item
  is still locked by the editor; a rename or a move during the save must
  release the lock first (see `MeetingItemEditForm`).
- Subagent wait loops with `pgrep -f <pattern>` match themselves: wait on a
  marker file. `advices-icons-infos.pt` has CRLF line endings (edit in
  binary mode). `git stash` refuses `git add -N` entries. The pre-commit
  hook prints ~1500 lint findings and does not block. `.lock`, `lib64` and
  `scripts/p4top6/__pycache__/` at the buildout root are untracked.
