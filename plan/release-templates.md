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

```markdown
<Who should upgrade and why, in one to three sentences. Lead with the change that matters most.>

**What you need to know.** The [changelog](link) has the details.

- **<Short name of the change.>** <One sentence in the user's terms.>
- **Behaviour changes:** <each one with what to do, or "none">.
- **Rare forms:** <one sentence that sums them up, or leave the line out>.
- **Updated libraries:** <library> D.E.F, <library> D.E.F. <One sentence if a user would notice something.>

<The line on requirements: which versions of the other packages this release needs.>
```

Rules:

- At most eight bullets. If there are more than eight changes worth a bullet, group them.
- No headings below the opening, and no list copied from the CHANGELOG.
- A reader who stops after the opening sentences knows whether to upgrade.
- pyrung keeps its standing note that a simulator is not a substitute for testing, after the opening.

## Example: ClickNick, "Updated libraries"

```markdown
### Updated libraries
- pyrung 0.20.0 to 0.21.0: a Data View reads back its own write before the next scan, and a free run that fails now stops. [Changelog](https://github.com/ssweber/pyrung/blob/main/CHANGELOG.md)
- laddercodec 0.5.1 to 0.6.1: fixes for rare forms. [Changelog](https://github.com/ssweber/laddercodec/blob/main/CHANGELOG.md)
- pyclickplc 0.13.0 to 0.13.1: fixes for rare forms. [Changelog](https://github.com/ssweber/pyclickplc/blob/main/CHANGELOG.md)
```
