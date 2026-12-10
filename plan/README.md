# Ecosystem plan

This is the coordination point for pyclickplc, laddercodec, pyrung and ClickNick. It holds the work that
crosses repos, written once, and the rules all four share. Work inside one repo lives in that repo's
`scratchpad/roadmap.md`. This file does not repeat a roadmap. It holds the order between repos, the
shared rules and the decisions that wait on Sam (Sam, 2026-11-28).

**What this work is for.** The work in this plan has three aims. First, pyrung and laddercodec do what CLICK
does. Where they differ from CLICK, the fix is to match CLICK, or to refuse what CLICK would turn into something
else. Second, each fact lives in one place. When one project copies another's fact, the copy goes, and the
project imports the fact instead. Third, pyrung parses its input once, in the builder, and nothing checks it
again after that.

A copy stays only when the dependency would point the wrong way. pyrung's core states its rules in its own tag
types, because core serves the P1AM as well as CLICK. laddercodec states CLICK's version of a rule in CLICK's
banks. Where both hold the same rule, a test checks that they agree. laddercodec checks its copy of
pyclickplc's bank facts the same way (Sam, 2026-11-25).

Last updated 2026-12-09. Latest releases: pyclickplc 0.13.1, laddercodec 0.10.0, pyrung 0.23.0, ClickNick 0.29.0.
Everything since those tags is on each repo's `main`, unreleased.

## How to use this file

- **A session messages the planner only when it hits a stop** (Sam, 2026-11-18). A stop is one of four
  things. The session is blocked. Its roadmap has nothing that it can start. The order between repos is
  unclear. Two sessions cannot settle a disagreement. A merge, a review result or a run result is not a
  stop. Sessions settle questions with each other directly. The planner answers a stop with the next step,
  taken from this file and from Sam's rulings, and keeps this file current from the roadmaps. A session still
  talks to Sam directly. Only Sam gives the go for a tag, a release or a rule decision. He has preapproved
  the runs of ClickNick's runner, and the PLC cases that a session asks the ClickNick session for (see
  "Only Sam can do these").
- **Before a CLICK question goes to Sam, the session checks three things** (Sam, 2026-11-18). Is it already
  answered in one of the four repos? Can ClickNick's runner answer it today? Could the runner answer it
  with an extension? Only what is left goes to Sam, with a line on why the runner cannot do it.
- **A PLC case runs only if its result could change what one of the packages does** (Sam, 2026-11-28).
  If every possible result leaves the code as it is, the case is not run. For example, a Copy of "Ā" into
  TXT is not run, because no TXT byte is "Ā", so pyrung's refusal at build stands whatever the PLC stores.
- **Only a common case is fixed now. Every other CLICK edge case is shelved** (Sam, 2026-11-28). A common
  case is wrong output or a crash in a form people actually write. A session that is unsure shelves the
  case. The shelf is a "Shelved" section in each repo's `scratchpad/roadmap.md`, with one line per case
  that says how to reproduce it. A shelved case gets no fix, no PLC round and no question to Sam. The
  shelf is reviewed once the current roadmap is covered. Round b34, a Fill of "€" into TXT, is shelved.

- Write each item in one place. If it crosses repos, it goes here. Otherwise it goes in the roadmap of the repo
  that owns it.
- When an item lands, delete it. This file lists what is still to do, not what was done.
- Research findings below were read from code by agents. They are marked "unconfirmed" until the session that
  owns the code has checked them.
- These repos are public. Nothing here records where a settled CLICK rule came from. Nothing here comes from
  Sam's own PLC programs.

## Shared rules

- **Branches.** Ordinary feature and refactor branches go into `main`, which must always be releasable. No repo
  has a long-lived `dev` trunk. Work does not wait on Sam. A session pushes its branch and opens the PR. It
  squash-merges the PR itself once CI is green on the last commit and a fresh reviewer has passed that commit.
  If a PR's roadmap label says it needs Sam's judgment, CLICK software or a real PLC, the PR waits until that
  part is done. `main` changes only through PRs. No session pushes to it.
- **Releases are Sam's gate.** Nothing is tagged, released or published until Sam says so in that session, or
  does it himself. Publishing the GitHub release sends the package to PyPI and deploys its docs site. Every PR
  adds its own CHANGELOG line, so `main` can be released at any commit.
- **The release tidy** (Sam, 2026-11-20). Before a tag, the repo's session does four things in one PR. It
  deletes what is done from `scratchpad/roadmap.md`, so that the roadmap does not grow. It reads the
  CHANGELOG from the last tag against what merged, and writes it for a user. It drafts the release notes,
  which open with a short summary of what a reasonable user expects to learn: what changed for them, and
  what they must do. It writes the next steps into the roadmap.
- **What a release note names** (Sam, 2026-11-29). A change gets its own line only if a user would notice
  it in a form that people actually write. Changes that only an edge case reaches are summed up in one line.
  Breaking holds only what a typical project can hit, or a public name that is removed. In the three
  libraries the CHANGELOG stays complete, and edge-case changes go under their own heading. ClickNick does
  not copy a library's changelog. A ClickNick release that moves a pin has one section, "Updated libraries",
  with one line for each library: the version move, at most one sentence on what a ClickNick user would
  notice, and a link to that library's changelog. A library with nothing to notice gets "fixes for rare
  forms". ClickNick 0.28.0 is the first release that uses it, and the libraries follow from their next
  release.
  [`release-templates.md`](release-templates.md) holds the templates for the CHANGELOG and the release
  notes. A session fills in the template and does not copy the shape of the last release.
- **A publish workflow does not run the tests again** (Sam, 2026-11-18). The ruleset on `main` requires a
  PR, the `ci` and `build` checks and a branch that is up to date, so a tagged commit on `main` has
  already passed. pyrung's test step also held a runner for 10 to 15 minutes. In its place the workflow
  checks that the commit is on `main`, and that the built wheel installs and reports the tag's version.
  pyrung, laddercodec and pyclickplc make the change with their next merge. ClickNick's workflow ran no
  tests already. pyrung's CI runs the full suite on Python 3.11 and 3.14 and not on 3.12. Adding 3.12
  is Sam's call.
- **Builds.** Every repo keeps BOB arcs. BOB is the skill that a session follows to run a job
  through agents. Builder agents write each branch, and a fresh reviewer agent reads each diff. An
  arc is one such job, made of several branches, with its own arc document and ledger. Only pyrung
  keeps the merge train, and its trains now land on `main`. A merge train is a set of ready branches
  that are merged together, tested once as that merge, and landed on `main` as the exact merge that
  was tested. In laddercodec and ClickNick the queue and trains are removed, and CI is the gate. The
  queue is BOB's merge queue. It runs the test stages for each branch or train that a session
  submits, one job at a time. The hook stays in both. The hook is a check that BOB runs before each
  tool call that an agent makes. It gives agent test runs a timeout and a memory cap, and it keeps
  reviewer agents read-only. ClickNick's CI runs its tests on its Windows runner, not only lint. The
  BOB skill, the agent files, the hook and the queue have one source (item 7). No repo edits its own
  copy.
- **A branch that needs an unreleased sibling** (a ClickNick branch that needs a new pyrung, say) is tested
  locally against the sibling checkout. It merges after the sibling's release.
- **Arc folders stay out of git.** They are working state (ledgers, reviews, logs). When an arc closes, its
  open items move into the repo's roadmap, and you can delete the folder.
- **Labels.** Each roadmap item says what it needs: CLICK software, a real PLC, Sam's judgment, or nothing
  (refactor only). Never queue work that needs nothing behind work that needs Sam.
- **Less code first.** Do deletion and consolidation before new features. Keep a shared mechanism only if it
  removes more lines than it adds. Plain shared functions are an acceptable end state.
- **Addresses.** Accept what CLICK accepts, and write the canonical form. CLICK's dialogs accept `x1` and
  `ds1` and reformat them to `X001` and `DS1`. Every writer in every repo produces the canonical form.
- **No provenance.** The repo records what a rule is, in code, tests and user docs. The plan records what is
  still in doubt. Nothing records where a settled rule came from.
- **Sam's programs.** No session reads Sam's real PLC programs until he has sanitized them and opened access
  (see "Test corpus").

## Before new work starts

Each repo's `scratchpad/roadmap.md` is on its `main`. One thing is left:

- Sweep the cruft out of every repo. The cruft is stale memories, branches, worktrees, closed arcs
  and old plans. Afterwards the roadmaps are the only live statement of intent. There is one hold.
  The sweep keeps laddercodec's validation reports and ledgers until the classifier dry-run list has
  been sorted against them. laddercodec's roadmap no longer has an item for that sorting, so Sam
  decides whether the hold stays.

### How `main` is protected (in place in all four repos since 2026-11-15)

- **Ruleset on `main`:** no deletion, no force push, and changes only through a pull request. Two checks are
  required on a branch that is up to date: `ci` and the docs `build`.
- **`ci` is one job at the end of `ci.yml`.** It passes only when every test job passed. A repo that
  adds a test job lists it in `ci`'s `needs`, and adds it to the check in `ci` that every test job
  passed. `if: always()` stays. Without it, the job is skipped when a test fails, and a skipped
  required check counts as passing. A repo may change its Python versions without a ruleset edit.
- **CI runs on pull requests and by hand.** It does not run again on a push to `main`. A PR must be up to date
  to merge, so the merged tree is the tree that the PR already tested. One cost is that a new PR starts with a
  cold dependency cache.
- **GitHub deletes merged branches automatically.** Check a PR's state before you push to its branch again. A
  push to a merged branch re-creates it.
- **pyrung's CI** runs the full suite on Python 3.11 and 3.14. On 3.12 and 3.13 it runs only the tests of its
  bytecode-reading modules. pyrung's local gate keeps its own `test` stage, because Sam wants a failure found
  before the push.

### Docs deploy: one rule for all four repos

A docs site is deployed in one way only. A person or the release starts `docs.yml` on `main`, and it builds the
release's tag.

- **`docs.yml` triggers:** `pull_request` into `main`, which builds and checks and never deploys; and
  `workflow_dispatch` with an optional `ref` input. There is no `push` trigger and no `release` trigger.
- **What it builds:** on a dispatch it checks out `ref`. An empty `ref` means the tag of the latest release
  (`gh release view`). The workflow file is always `main`'s copy. If a deploy breaks, you repair it on `main`
  and run it again without a new release.
- **Who starts it:** `publish.yml` runs on a published release. Its last job runs after the PyPI upload and
  after anything the docs read from the release (ClickNick's trust report). That job runs
  `gh workflow run docs.yml --ref main -f ref=<tag>`. It needs `actions: write`. It is skipped for a
  pre-release.
- **Details that have bitten:** put `concurrency: pages` on the deploy job, not on the workflow. Otherwise a
  queued PR build can displace a waiting deploy. Take the cache-busting suffix from the commit that was built
  (`git rev-parse`), not from `GITHUB_SHA`. `gh release create --target` needs a full sha.
- **Settings:** the `github-pages` environment allows `main` only. No tag rule is needed.
- **Proved in each repo** (Sam, 2026-11-16): a deploy has run through this rule in all four.
- **A docs fix between releases** is a run by Sam with `ref` set to a commit on `main`. No session starts a
  deploy with a `ref` that is not a release tag.

## Cross-repo work

Each item keeps its number, and each step keeps its number, because the roadmaps cite them. A design
that is settled and built is not kept here. The last copy of this file that held those designs is commit
4bfb6a8.

### 1. One command path, and recording (pyrung, then ClickNick)

A recording is a text file of console commands. One replayer runs it. Three callers use that replayer: pytest,
ClickNick on every CLICK save, and the `replay` verb.

Order:

1. Done.
2. **Small core in pyrung.** Three fixes are left, and pyrung's roadmap lists them under "The recording
   core".
3. **Console commands for every change, in pyrung.** Every action that changes state becomes a console
   command, so everything a user does can be recorded. The pyrung session deletes the old structured
   requests for those actions (force, patch, set mode and the rest) and does not wrap them. Reads stay as
   requests. pyrung, ClickNick and the VS Code extension release together. Links go with this step (see
   "Links in pyrung").
4. **ClickNick.** The panels send text. Recordings run on every CLICK save, off the Tk thread and only in a
   permanent workspace. Right-clicking offers "Assert this". Starting a recording prompts the workspace setup,
   so recordings land in a workspace that persists.

Also settled:

- If the user declines the setup prompt, nothing is recorded.
- Recordings hold names: the nickname, or the display address where there is no nickname.
- When the user renames tags, the names in recordings change at the first build that carries the new
  names. That build is a Sync or a CLICK save. The names do not change while the user edits. A name
  that still exists is left alone, so swapping two names changes nothing in a recording. A name that
  no longer exists is replaced by the name that its old address has now.
- The rename function lives in pyrung, because it has to parse expressions. ClickNick supplies the old-to-new
  map.

Later, from the `how()` work: a plan from `how()` is written in the same format and run by the same replayer.
So the planned "verdict kernel" is the replayer plus `assert`. It is not a module of its own.

### 2. Who owns what (pyclickplc, laddercodec, pyrung, ClickNick)

The goal is one source of truth for each CLICK fact. Fewer lines is a bonus, not the measure.

- **pyclickplc owns address and bank facts.**
- **laddercodec owns the CLICK ladder format, its field rules and its layout.** It stays dependency-free at
  runtime and keeps a small private copy of the bank facts. A parity test in laddercodec keeps the copy
  honest. The test uses pyclickplc as a dev-only dependency. It does not compare writable SC points.
  pyclickplc's `WRITABLE_SC` means "writable in Data View", and the ladder-writable list belongs to
  laddercodec alone.
- **pyrung owns what only pyrung can know:** the tag map and every check that depends on it (contiguity, two
  tags on one address, pointer reach, text windows); turning Python expressions into CLICK forms; the rules
  for Python that has no CLICK form; the advice in its messages; the importer's naming and emitting; and the
  project scaffold.

**Where pyrung and laddercodec disagree on a field rule, the case is logged and the fix goes into
laddercodec** (Sam, 2026-11-17). pyrung does not adopt a refusal only because laddercodec has it. Each case
is a row in [`rule-decisions.md`](rule-decisions.md). Rows are decided there, one at a time, and nowhere
else. If a row has no answer yet, CLICK's own dialog settles it.

**One name per rule.** laddercodec names a refusal of a field rule with its kebab-case `.code`. That is the
name that pyrung's `allow=` accepts. pyrung keeps a code of its own only for a rule that only pyrung has.

**The test for a late fix** (the planner, 2026-11-19, from Sam's words: "there's always next release").
Near a release, only a fault that a user would hit as wrong output goes in. That is output that CLICK
cannot load or reads as another value, a wrong answer at run time, a crash, a form that CLICK accepts and
laddercodec refuses, a form that the last release handled and `main` now refuses, or a public name that
would break again later. Anything else gets a roadmap line.

#### pyrung onto laddercodec

1. Done: one `FieldError` that carries every refusal of the instruction.
2. Done: pyrung's validation goes through laddercodec.
3. Done: the runner answered the dialog grids and CLICK's 29 save cases, and laddercodec has committed
   the answers.
4. **laddercodec: catch up with the editor.** laddercodec tightens each family's rules to its grid.
   laddercodec refuses what the editor refuses, and what breaks the encoding or crashes CLICK on a paste.
   A rule that rests on what a PLC does stays in pyrung.
5. Done on pyrung's `main` (#185 to #196), and not released. pyrung builds laddercodec's instruction
   objects, `lay_out()` lays them out, `check()` runs on every export, and `write_bundle()` writes a normal
   export. A small plain writer stays for the conformance export. Nobody has confirmed that pyrung's
   builder and importer refuse a Return in Main and an End in a subroutine (Sam, 2026-11-26).
6. **Import reads laddercodec's objects.** This waits on a later decision by Sam (2026-12-07). The import
   must take what CLICK drew even if nobody ran the Syntax Check on it, and laddercodec's reader is strict.

**pyrung imports a rung that CLICK's Syntax Check refuses, and says so** (Sam, 2026-11-16). CLICK saves a
project that fails the Syntax Check, so an importer that refused the rung could not open that project. The
message comes from laddercodec's `check()`. pyrung passes those findings on as they are and has no rule of
its own for these shapes. This relay is not in pyrung yet, because pyrung's import never calls `check()`.
laddercodec's side is ready. Since 0.10.0 its messages count rungs and rows from 1.

**Copies of pyclickplc's facts in pyrung and ClickNick.** The list is `SURVEY.md` in
`pyclickplc-wt/.bob/jobs/dup-survey/`. Each session replaces its copies in its own time. pyrung builds XD
and YD blocks two ways, by display index and by MDB index. The pyrung session brings Sam a proposal when it
replaces its copies.

Two open lines:

- laddercodec 0.5.0 removed the pyrung-specific sections from its `csv-format.md`. Moving them into
  pyrung's docs is still open on pyrung's roadmap.
- Pasting CLICK's own comment bytes from ClickNick waits until a user meets the comment guard (Sam,
  2026-11-26).

### 3. pyrung's public surface (pyrung, ClickNick)

`pyrung`, `pyrung.click`, `pyrung.circuitpy`, `pyrung.validation` and `pyrung.live` are public. Everything
under `pyrung.core` and `pyrung.dap` is internal.

Two things are left, and both are pyrung's:

- Real frames, with the source line and a caret, for the CLICK checks that stay in pyrung. Until then a
  report mixes two looks, and Sam accepts that.
- pyrung's `isinstance` calls in conditions, expression parts and the generic walkers stay. Sam wants to
  come back to them. Parsing contacts and comparisons would be its own piece of work, and nobody starts it
  now.

### 4. CLICK runner (ClickNick; used by laddercodec and pyrung)

The runner drives the CLICK software unattended, so work that needs CLICK no longer needs Sam. It is
`devtools/click_runner.py` in ClickNick, and its docstring says what it can do. The other repos call it as
a command. It runs on Sam's desktop while he is away, and only on a CLICK that it started itself (Sam,
2026-11-15).

**Hardware rounds go through ClickNick too.** A job tool writes a project to the conformance PLC and reads the
answers back. The other sessions queue their PLC questions with the ClickNick session. Sam is needed only for
wiring, power cycles and anything else that takes a person at the PLC.

Jobs waiting:

- pyrung's re-run of the conformance cases that changed since a CLICK confirmed them. pyrung has not
  queued a case list yet. The Y gap cases, which drive outputs, have never run;
- laddercodec's PLC runs B and C, which need distinct live X inputs (an input override, or Sam).

Each roadmap lists its other runner questions. Most are on the shelf since 2026-11-28.

### 5. Test corpus (pyrung first; later all four)

- **Now:** small programs written fresh, each around one PLC idiom (integer steppers, seal-in latches,
  one-shot chains, cascaded timers, gated counters, drums, pointers, handshakes, alarm and reset, shift
  registers, first-scan setup). Each case is a program, a goal, and a hand-written recording that reaches the
  goal. The cases are led by idiom. They are not a generated grid.
- **Later:** Sam's `click-plc-cookbook`, a folder of real programs, each with its own pyrung workspace. Only
  Sam sanitizes it, and no session has access before he opens it. Real programs then also exercise
  laddercodec's decoder, pyrung's import and ClickNick's Check Program.
- **How Sam sanitizes a program: the stripped copy** (Sam, 2026-12-02). A stripped copy holds a program's
  addresses and structure and nothing that names a machine. Sessions mine it for idioms, and each recipe is
  then written fresh with names chosen for teaching.
  - laddercodec's `write_bundle(strip=True)` writes no rung comments. It renames subroutines "Sub1", "Sub2"
    in the order they appear, in the name, in every Call and in the file name. It writes "x" of the same
    length for text that it knows is text, and "0.0.0.0" for an IP address. Numbers stay. Where it cannot
    tell what is text, it stops and names the rung. It writes no map back to the old names. This went out
    in laddercodec 0.7.0, with `strip="mark"`, which is the form ClickNick uses.
  - The copy has a nickname file, so that each address keeps its initial value and its Retentive setting.
    The nickname and the Address Comment are empty. A TXT initial value becomes "x".
  - pyrung imports the copy with no change.
  - ClickNick saves such a copy with Help > Export Stripped Project (#218). It is on ClickNick's `main`
    and not released.
  - Sam tries it on a few projects first and judges how recognizable they still are. Scrambling numbers,
    such as the values that feed timer presets, is not built unless that trial shows a need.

### 6. Prover search removal (pyrung, this site)

Done. Nothing is left.

### 7. One source for the agent tooling (all four)

The BOB skill, the agent files, the hook and the merge queue have one source, the `bob` plugin repo. Each
repo keeps two files, `.claude/bob/config.toml` and `.claude/bob/profile.md`. An install is pinned to the
plugin commit that it was made from, and the plugin's README says how to pick up a later commit.

Tooling faults are reported to the planner and fixed once, in the plugin repo. No repo patches its own
config around a fault. The plugin's `scratchpad/roadmap.md` lists the open ones.

### 8. A faster export check (pyrung, laddercodec)

pyrung's `TagMap.validate()` took 16 seconds of CPU time on the 3,786-rung conformance program. About 70% of
that went to the full export that it runs inside. Sam asked for a shared plan on 2026-12-09: "16s is
WAYYYYYYYYYYYY too long to be satisfied with". The pyrung and laddercodec sessions agreed this plan that day.

Each check has one job. pyrung's `validate()` says whether a program would export. pyrung decides that from its
own checks before any CSV is written. Field refusals come at build, and layout refusals come from `lay_out()`.
laddercodec's read-back catches only bugs in laddercodec's writer. It never catches a fault in the user's
program.

Order:

1. laddercodec lands circuit-rows. `csv_rows()` takes a Circuit and lays it out once. Sam approved the API on
   2026-12-09. A test shows that `csv_rows(lay_out(c))` writes the same cells as `lay_out(c)` for all 3,872
   fixture circuits.
2. pyrung's `validate()` stops running the full export. Its step estimate prices the tokens that `lay_out()`
   returns. A real export passes Circuits to `csv_rows()`. pyrung takes the check for a NOP with no coil from
   laddercodec's `check()` once it has compared the two rules. A case that only pyrung's rule catches goes to
   laddercodec, and then to ClickNick for a CLICK run.
3. laddercodec runs its read-back only on a rung with a kept refusal, a raw instruction or a decoded blob
   (Sam, 2026-12-09). A test that round-trips every fixture and field-sweep token covers the other rungs.
   laddercodec also makes its hot path cheaper, including the slow path for a comment that holds `_`, `*` or
   `\`.
4. pyrung measures build times again on a quiet machine after both sides land.

The step costs run alongside, when they are ready. laddercodec works out CLICK's step cost for each instruction
from Program Size readings, with ClickNick's help. pyrung's `estimate_steps` then takes laddercodec's rule,
with a test that the two agree.

### 9. Python 3.15 across the ecosystem (all four)

All four repos support Python 3.15 (Sam, 2026-12-10). ClickNick already claims 3.15 and tests it, but the
libraries under it do not. Today:

| Repo | `requires-python` | Classifiers | CI |
|---|---|---|---|
| pyclickplc | >=3.11 | 3.11 to 3.14 | 3.11, 3.12, 3.13, 3.14 |
| laddercodec | >=3.11 | 3.11 to 3.14 | 3.11, 3.12, 3.13, 3.14 |
| pyrung | >=3.11 | 3.11 to 3.13 | full suite on 3.11 and 3.14, bytecode tests on 3.12 and 3.13 |
| ClickNick | >=3.13,<3.16 | 3.13 to 3.15 | 3.13, 3.14, 3.15 |

Each library adds 3.15 to its classifiers and its CI matrix. pyrung runs its full suite on 3.11 and 3.15, and
its bytecode tests on 3.12, 3.13 and 3.14. pyrung's bytecode tests already pass on CPython 3.15.2 (648 passed,
2026-12-10), and every pyrung dependency installs there. The floor stays at 3.11 in the three libraries.

Possibly (Sam, 2026-12-10): move the single Python version that each repo works on from 3.13 or 3.12 to 3.14.
That version is set in `.python-version` (3.13 in pyclickplc, laddercodec and ClickNick, none in pyrung) and in
the one-version CI jobs, such as docs and publish (3.12 in most repos, 3.13 in ClickNick).

## Order by repo

| Repo | Order |
|---|---|
| pyrung | 0.23.0 went out on 2026-12-08, and nothing on `main` is unreleased. It requires laddercodec 0.10.0, and pyrung's own errors for a rung that is too wide or too tall are gone. #170 refuses a pointer used as an operand when the program is built. Nobody has checked whether it also covers a pointer inside an expression or `math()` (Sam, 2026-11-28). Nobody has checked whether a For loop with branches still imports badly. Sam set this order on 2026-12-07. Step 1 is done. 2. Drop `Structure.clone()`. A structure becomes a class that you call to make tags, such as `Timer()` or `PumpType(count=3)`. This is a clean break, with no old form kept, and ClickNick's generated code follows it. The pyrung session asks Sam its open design questions before a builder starts, and works on step 3 while it waits. 3. The gaps in warn mode, and pasting Conf_System, Conf_ModbusRaw and the changed Copy and Math subroutines into CLICK again before the next hardware round. 4. Console commands for every change (item 1, step 3), together with links (see "Links in pyrung"). The links research with the ClickNick session can start now. 5. The three fixes left in the recording core. 6. `how()`, with the static-facts debt done just before it. 7. float32 Reals, the per-PLC definitions table, the history API and calc into a pointer. Import through laddercodec (item 2, step 6) waits on a later decision. Outside this order: the conformance re-run through ClickNick's queue, the other small fixes on the roadmap, and the export bracketing a Math formula only where precedence needs it (row M5 in `rule-decisions.md`), which is low priority (Sam, 2026-11-20). For now there is no watchdog stop (Sam, 2026-11-17). |
| laddercodec | 0.10.0 went out on 2026-12-06, and nothing on `main` is unreleased. Since 0.6.1 it has added `strip=True` and `strip="mark"` (0.7.0), CLICK's form for number constants into TXT (0.7.1), Send and Receive's shown function code (0.8.0), oneshot written last (0.8.1), a Fill's real in short form and rows and term on `LayoutError` (0.9.0), and messages that count rungs and rows from 1 (0.10.0). Nothing is being built. Next: the step estimate and the 8,000-step limit for the whole-program check, which waits on a rule for a Math's steps. Then the follow-ups in its roadmap's item 1 and "Later". Alongside these, it takes pyrung's reports from the export. Sam said that the next release waits until pyrung has moved the rest of its export over. |
| pyclickplc | 0.13.1 went out on 2026-11-29, and nothing on `main` is unreleased. Nothing is being built. Its roadmap holds a few small items that need nothing from Sam, the first a clearer error from `write_plc_name`. The rest is on its shelf. |
| ClickNick | 0.29.0 went out after pyrung 0.23.0. Its `main` pins pyrung 0.23.0, laddercodec 0.10.0 and pyclickplc 0.13.1, and nothing on `main` is unreleased. Sam set this order on 2026-12-07. Steps 1 and 2 are done. 3. Follow pyrung's `Structure.clone()` break in the code ClickNick generates. 4. The small follow-ups, and the user checks that a mock can automate (its roadmap's 4b), which end in one page of notices for Sam to read. Step 1 of 4b is merged, and step 2, three sets of checks, has not started. 5. Its side of links and recording, which follows pyrung's console commands and recording core. The links research with the pyrung session can start now. |

### Links in pyrung

Links are one piece of work across pyrung and ClickNick. They go with pyrung's step 2, because that step
turns a force and a patch into console commands, and a link should behave the same way.

- Before anyone builds links, the pyrung and ClickNick sessions research the design together, and Sam
  approves it (Sam, 2026-11-25). The research can run while the export is built.
- In this work, pyrung holds a link that waits for its address, gives a refusal a reason that a client can
  read, and reports which addresses it can link. That includes a slot that only a range reaches. pyrung
  treats a link, a force and a patch alike.
- **An address that no rung reaches does not exist for the console** (Sam, 2026-11-28). He chose the
  conservative design, which needs no deep change in pyrung. It is the starting position for the research,
  and the two sessions test it against the code before Sam approves the design.
  - A link and a force on such an address are held. pyrung accepts them, reports them as waiting, and
    applies them at the first reload where a rung reaches the address.
  - A patch on such an address is refused, because it is a single write and there is nothing to hold.
  - Each refusal and each wait carries a reason code that a client can read.
  - A slot that only a range reaches counts as reached, and pyrung reports such slots to the client.
  - Today a force and a patch work on such an address in a project that ClickNick generates. That changes.
  - Modbus is not part of this ruling. It reads and writes the PLC's memory, which holds every address.
  - The parked branch `bob/link-unused`, which registered a tag for an address that no rung uses, is
    deleted (Sam, 2026-12-02). pyrung's session keeps a bundle of it outside git.
- The two sessions wrote their research in [`links-design.md`](links-design.md) on 2026-12-09. It ends
  with two questions for Sam.
- ClickNick then drops its own waiting links and its match on the text of a refusal. It also gains a
  placeholder CPU with live switches, and a mark on a point that cannot take a link.

## Only Sam can do these

- Publish each release (the tag is the gate). The latest releases are in the line at the top of this file.
- Answer the pyrung session's design questions on dropping `Structure.clone()`.
- Decide where laddercodec's two CLICK bug reports go. One is a Copy dialog that saves the hex constant AEh as 0.0. The other is a SUM over an X range that touches X021 to X036 and stores the wrong inputs.
- Decide whether the cruft sweep still keeps laddercodec's validation reports and ledgers.
- Approve the design for links in pyrung before anyone builds it (see "Links in pyrung"). Sam gave its
  starting position on 2026-11-28. Two pyrung bugs about a force on an address that no rung reaches follow
  that position.
- Decide whether `read_csv` returns a rung of wires alone as drawn, or in the form CLICK's check gives it,
  with a `NOP`. This waits until after laddercodec 0.5.1.
- Run `/reload-plugins` in a session after it has updated the `bob` plugin. No session waits on this.
- Decide what a declared `min`, `max` or `choices` means on a tag that the ladder writes (pyrung, deferred).
- Approve the size of the instruction relations that pyrung's codegen would record, about 1,600 to 2,100
  lines.
- Decide on task programs, and whether the `how()` compare counts last-resort steps (pyrung, not scheduled).
- laddercodec's roadmap lists three items under "Later" that wait on Sam: one rule for what `allow=` may
  keep, a public `decode_project()`, and `replace(..., allow=)`. Sam also decides whether his quote_rungs2
  save becomes a test fixture. None of these blocks anything.
- At the PLC: wiring, power cycles, and distinct live X inputs for laddercodec's runs B and C. ClickNick's
  roadmap lists the other runner jobs that need Sam or the PLC, under "Needs Sam or the PLC".
- Give the go for a write to the PLC that the approval below does not cover, and for anything that needs a
  person at the PLC. Two things are approved until Sam writes "StopRuns".
  - Every run of ClickNick's runner (Sam, 2026-11-18). Those runs are on a CLICK that the runner starts, and
    they write nothing to the PLC.
  - A PLC case that another session asks the ClickNick session for (Sam, 2026-11-25, confirmed 2026-11-29:
    "other sessions can request stuff to clicky, typically at my request"). Such a case writes to the
    conformance PLC only with `plc_write.py` under round b1's rules, or with round b12's `write_dialog.py`.
    ClickNick's roadmap has the terms.

  The two rules of 2026-11-28 limit both: a case runs only if its result could change what a package does,
  and a shelved case gets no run. The case counts in pyrung's `docs/guides/conformance.md` wait on pyrung's
  re-run (item 4). No release waits on it.
- Approve the name of each new public parameter or function in laddercodec, as with the other public names.
- Rule whether the field names on a laddercodec refusal are frozen. pyrung places its caret from the
  refusal's `.field`, so pyrung reads those names.
- Confirm the deciding rule in `rule-decisions.md`, then decide the rows that it does not settle. Sam decided
  rows D1 and D3 first, on 2026-11-16. pyrung's importer keeps accepting rungs that CLICK's Syntax Check
  refuses, and it reports them.
- Edit a ruleset, if a repo ever renames its `ci` job or its docs `build` job.

## Settled without further work

pyrung's six unmerged branches are dropped. None matters as code, and their notes are kept.

laddercodec does not get pyrung's parse-once work. Sam asked on 2026-11-20, and the laddercodec session
and the planner both answered no. An instruction's constructor is the one place that decides what is
valid, and the public fields stay strings. Copy's check, encoder and decoder do ask the same questions
again, but each question has one named helper, so they agree. The question opens again only if a later
Copy round finds the check and the encoder answering one question differently.
