# Release templates

These are the templates for the CHANGELOG and the release notes of pyclickplc, laddercodec, pyrung and
ClickNick (Sam, 2026-11-29). A session fills in the template. It does not copy the shape of the last
release, because a copied shape grows with every release and loses parts.

The rule for what gets a line is in [`README.md`](README.md) under "What a release note names". In short:
a change gets its own line only if a user would notice it in a form that people actually write.

## Restraint

Release notes carry Sam's name, and a long or padded note reads badly on him. Shorter is better.

- Say each thing once, in the fewest plain words. A release with one fix has notes of two sentences.
- Leave out how the change was made, how it was tested and what was found on the way.
- Leave out praise and emphasis: no "major", "powerful", "exciting" or "now even better", and no emoji.
- Do not list edge cases. One line sums them up, and the CHANGELOG holds them.
- If a line would not change what a reader does or expects, cut it.

## The two texts

- **The CHANGELOG is the record.** It is complete. Every change that a release ships has a line there.
- **The release notes are the message.** They are short. They say who should upgrade, what that person will
  notice and what that person must do. They link the CHANGELOG and do not repeat it.

## CHANGELOG: one version

```markdown
## vX.Y.Z (YYYY-MM-DD)

<Who should upgrade and why, in one or two sentences.>

### What's new
- <What the user can now do.>

### Behaviour changes
- <What changed, on one line.>
  <What to do, on the next line.>

### Fixes
- <What now works, in the user's terms.>

### Rare forms
- <A change that only an edge case reaches.>

### Updated libraries
- <library> A.B.C to D.E.F: <at most one sentence on what a user of this package would notice>. [Changelog](link)
```

Rules:

- The headings are these five, in this order. Leave out a heading that has no item. Do not add a heading.
- An item is one line. A behaviour change has a second line that says what to do.
- "Behaviour changes" holds only what a typical project can hit, or a public name that is removed. A
  tightening that only an edge case reaches goes under "Rare forms".
- An item says what happens now. It names the old behaviour only when the user must act on the difference.
- Say "as a CLICK does" where that is the change.
- Leave out a fix to anything that no release shipped.
- "Updated libraries" is for a package that pins another of the four. ClickNick has it in every release
  that moves a pin. A library with nothing to notice gets "fixes for rare forms". Do not copy items from
  the library's changelog into any other heading.

## Release notes

The model is the notes that Sam wrote by hand for ClickNick 0.23.0 and pyrung 0.15.0. They are about
1,000 characters each. ttkbootstrap's notes have the same restraint.

```markdown
<One sentence on what the user can now do. For a patch, size the release: "A small patch release with one
fix. No API changes.">

- **<The outcome, as a short sentence.>** <One or two sentences in the user's terms.>
- **<The outcome.>** <One or two sentences.>

**<Behaviour change, named>:** <what changed, and what to do.>

Updated libraries: <library> D.E.F, <library> D.E.F. See the [changelog](link) for details.

<How to update, in one line.>
```

Rules:

- **Length.** A patch release has at most 1,000 characters. Any other release has at most 2,500. A
  screenshot does not count. If the text is over, cut changes and do not shorten words.
- **The opening is one sentence.** A reader who stops there knows whether to upgrade.
- **Match the release.** Most releases need no story. A release with one or two fixes is two or three
  sentences and no bullets. A release that changes how people work deserves a story: a short paragraph for
  each of its two or three main changes, with a screenshot where it helps, as in ClickNick 0.20.0. No
  release needs a wall of text. Which kind a release is, is Sam's call when he reads the draft.
- **At most six bullets.** Each starts with the outcome in bold, written from the user's side: "Choose
  which checks to run", "Scrollbar thumbs drag again". It does not start with the name of a component.
- **A behaviour change gets its own line** with what to do. Leave the line out when there is none, and for a
  patch say "No API changes" in the opening.
- **No headings**, and no list copied from the CHANGELOG. Rare forms get no bullet. They are in the
  CHANGELOG, which the notes link.
- pyrung keeps its standing note that a simulator is not a substitute for testing, after the opening. It
  does not count toward the length.

### The model: ClickNick 0.23.0

```markdown
Connect to CLICK projects with less setup and choose the program checks that matter for your PLC.

- **A separate Access driver normally isn't needed on Windows x64.** ClickNick can use the Jet database
  engine already built into Windows. If connecting fails, use **Help > About ClickNick > Test Connection**.
- **Choose which checks to run.** ClickNick remembers your preferences and saves workspace-specific choices
  with the project.
- **Get better results for analog inputs.** Check Program recognizes the channel assignments saved in your
  CLICK project, so values sampled from those inputs are no longer treated as constant just because they
  start at zero.
- **Find maintenance tools under Tools > Repairs.** Database verification also accepts ordinary X-address
  nicknames.

See [connection help](https://pyrung.com/clicknick/help/#database-connection) for details.

Update with `uv tool upgrade clicknick`, or install this version with `uv tool install clicknick==0.23.0`.
```

## Example: ClickNick, "Updated libraries"

```markdown
### Updated libraries
- pyrung 0.20.0 to 0.21.0: a Data View reads back its own write before the next scan, and a free run that fails now stops. [Changelog](https://github.com/ssweber/pyrung/blob/main/CHANGELOG.md)
- laddercodec 0.5.1 to 0.6.1: fixes for rare forms. [Changelog](https://github.com/ssweber/laddercodec/blob/main/CHANGELOG.md)
- pyclickplc 0.13.0 to 0.13.1: fixes for rare forms. [Changelog](https://github.com/ssweber/pyclickplc/blob/main/CHANGELOG.md)
```
