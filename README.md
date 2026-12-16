<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
  <img src="docs/logo-light.svg" alt="rebuild-site-design" width="430">
</picture>

<br>

**Rebuild any website's design, and prove it matches.**

Claude measures the original, writes its own code, then compares the two block by block.

Works on landing pages, multi-page sites, and full apps with nested menus and dialogs.

[Quick start](#quick-start) | [What it rebuilds](#what-it-rebuilds) | [How it works](#how-it-works) | [Results](#results) | [FAQ](#faq)

![Agent skill](https://img.shields.io/badge/agent-skill-4a63e7)
![Runs in Claude](https://img.shields.io/badge/runs%20in-Claude%20%7C%20Claude%20Code-ff7a59)
![Output](https://img.shields.io/badge/output-one%20HTML%20file-2f9e78)
![Build step](https://img.shields.io/badge/build%20step-none-121826)

[![Download the skill](https://img.shields.io/badge/Download%20the%20skill-4a63e7?style=for-the-badge)](https://github.com/peymannaderi10/rebuild-site-skill/raw/main/rebuild-site-design.skill)
[![Read SKILL.md](https://img.shields.io/badge/Read%20SKILL.md-121826?style=for-the-badge)](SKILL.md)

⭐ *Find it useful? Star the repo so others can find it too.*

<img src="docs/how-it-works.gif" alt="Animation: the original page is measured, the rebuild is put together from those measurements, and both are compared on desktop and phone sizes" width="820">

<sub>Measure the original, rebuild it, then check both at desktop and phone sizes.</sub>

</div>

## Quick start

**Claude app**

1. [Download `rebuild-site-design.skill`](https://github.com/peymannaderi10/rebuild-site-skill/raw/main/rebuild-site-design.skill).
2. In Claude, open **Plugins → Add → Upload plugin** and pick the file. If your sidebar says **Customize**, go to **Customize → Skills → +** and upload it there.
3. Open the site you want in Chrome with the Claude extension, and say:

```
Rebuild this site's design
```

If the upload only accepts ZIP files, rename `.skill` to `.zip`. It is the same format.

**Claude Code**

```bash
git clone https://github.com/peymannaderi10/rebuild-site-skill.git ~/.claude/skills/rebuild-site-design
```

Then:

```
/rebuild-site-design https://example.com
```

**What it needs**

- A real browser Claude can control, such as Claude in Chrome. A plain page fetch misses animation and anything that loads late.
- Code execution turned on, so Claude can run the comparison.

## What you get

- **One HTML file** that opens in any browser, with no build step.
- **A source zip** in plain HTML, CSS and JS, with a short README for swapping the brand, pictures and forms.
- **A plain report**: what matches and at which sizes, what is a placeholder, what is off and by how much, and what could not be checked.

## What it rebuilds

| You point it at | What it measures | What comes back |
|---|---|---|
| **Landing page** | Every section at 13 screen sizes, fonts, colours, spacing | A responsive page rebuilt for each size, not just shrunk |
| **Multi-page site** | Every page at 8 screen sizes | All pages linked together in one file |
| **App or dashboard** | Every route, tab, menu, dialog, drawer and mobile sheet | A working app: navigation, forms, filters, undo, themes |
| **Animation** | Intro, loops, scroll effects, hover, drag and page changes | The same movement, with a calm version for reduced motion |
| **Phone and tablet** | What stacks, hides, scrolls or turns into a bottom sheet | Layouts tested by touch, including rotation |

The brand, text, icons and data are always replaced with placeholders.

## How it works

1. **Map.** List every page, tab, menu, dialog and state before measuring anything, and agree how much to rebuild.
2. **Record.** Save the size and position of each block, at every screen size, plus the motion and its timing. Each recording is checked to be the right page.
3. **Build.** Write new code from those measurements, with your placeholder brand and free stock media.
4. **Compare.** Run a script that lines up both versions and prints every difference in pixels. Fix, then run it again.
5. **Test.** Click, type, drag and tap through everything, on desktop and on a phone-sized screen.

The rule behind all of it: Claude can't say it matches until the numbers and the screenshots agree.

## Results

One full test run, on a 25-page dashboard with nested menus, drawers and dialogs:

| Check | Result |
|---|---|
| Pages rebuilt | 25 |
| Screen sizes compared | 8, from 320px to 1920px wide |
| Blocks compared | 1,074 |
| Within tolerance | 1,055 (98%) |
| Sideways scrolling | None |
| Click, form, drag and touch checks | 154 of 154 passed |

Tolerance is 3px for position and width, and 10px for height. The 19 misses were all height: different text wrapping, or a list with fewer rows. Seven of the 200 page-and-size combinations could not be recorded and are not counted.

This is one run on one app. Your result depends on the site.

## FAQ

<details>
<summary><b>Does it copy the site's code?</b></summary>
<br>
No. It takes measurements such as sizes, colours and timings, then writes new code. The logo, text, icons and photos of people are not copied.
</details>

<details>
<summary><b>Can I publish what it makes?</b></summary>
<br>
That depends on the site. A close copy of someone else's design can still be a problem, even with new code. If the original is a paid template, buy the licence or change the design. The skill looks for licence notices and tells you when it finds one, but the decision is yours.
</details>

<details>
<summary><b>How long does it take?</b></summary>
<br>
The 25-page test took about an hour. A single landing page has far less to record and compare.
</details>

<details>
<summary><b>Do the forms and sign-in work?</b></summary>
<br>
They behave like the real thing but send nothing. Connecting them to your own service is up to you, and the README in the source zip shows where.
</details>

<details>
<summary><b>Will it match pixel for pixel?</b></summary>
<br>
Layout gets very close. Photos, icons and text are different on purpose, so those areas won't be identical. The report lists every gap it found.
</details>

<details>
<summary><b>What can't it check?</b></summary>
<br>
It doesn't test on a real iPhone or in Safari. Open the result there yourself before you ship it.
</details>

## What's in this repo

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The whole skill: steps, scripts and checklists. Read it or edit it. |
| [`rebuild-site-design.skill`](rebuild-site-design.skill) | The same skill, packaged for upload to Claude |
| [`docs/`](docs) | Pictures for this page |

## Use it fairly

Use it to learn how a design works, rebuild your own site, or prototype quickly. Don't use it to pass a page off as someone else's, or to collect sign-ins or payments under another name.

## Ideas and bugs

Found a site it struggles with? [Open an issue](https://github.com/peymannaderi10/rebuild-site-skill/issues) with the link and what went wrong.
