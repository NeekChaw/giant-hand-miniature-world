> 🌐 This README is also available in [中文](README.md).

# giant-hand-miniature-world

A Claude Code / Codex skill: given any book, film, memoir, or historical event, it generates an image prompt in the visual style of "a colossal hand writing with a vintage fountain pen on paper, with thumbnail-sized miniature scenes welling up from the nib."

<p align="center">
  <img src="examples/example-le-petit-prince.png" width="420" alt="Example: The Little Prince" />
  <br/>
  <sub>Example: render generated from the input "The Little Prince"</sub>
</p>

## Contents

- [The problem this skill solves](#the-problem-this-skill-solves)
- [Directory structure](#directory-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Copyright note](#copyright-note)
- [Acknowledgements](#acknowledgements)

## The problem this skill solves

The visual motif of "giant hand + miniature scene" is already fairly common in the AI-image community, so templated generation easily produces a "familiar-looking" image. The core of this skill is **not the template itself, but its curation logic** — following a clear set of selection criteria (see [`references/curation-rubric.md`](references/curation-rubric.md)), it picks truly distinctive, non-obvious scene combinations from a work, then assembles them into the final prompt.

## Directory structure

```
giant-hand-miniature-world/
├── README.md                          ← Chinese README (this repo's default)
├── README_EN.md                       ← English README
├── SKILL.md                           ← main workflow file; Claude reads this to learn the full flow
├── references/
│   ├── curation-rubric.md             ← the curation / selection criteria (the real moat of this skill)
│   └── prompt-template.md             ← base prompt template + adjustable-parameter substitution table
└── examples/
    └── example-le-petit-prince.png    ← example render (generated from the original anchor prompt)
```

- `SKILL.md` is the entry point: it defines the trigger conditions (what user input activates this skill) and the two-stage workflow (curation → parameter assembly).
- The two files under `references/` are supporting files that `SKILL.md` actively reads during execution — not optional addenda.
- `examples/` holds reference renders so new users can immediately feel the general style this skill produces.

## Installation

```bash
git clone <this-repo-url> ~/.claude/skills/giant-hand-miniature-world
```

(The exact install directory depends on your Claude Code / Codex version conventions — follow the install habit of similar skills.)

## Usage

```
User: "Make an image for One Hundred Years of Solitude, in that giant-hand-miniature-world style"

Claude (Stage 1, curation):
  Gives 2~3 candidate scene combinations, avoiding the most obvious answers like
  "the Buendía family tree" or "Macondo"; instead digs into concrete, chemistry-rich
  details like "Banana Massacre + yellow butterflies + ice"

User: "Use combination B"

Claude (Stage 2, assembly):
  Outputs 1~2 ready-to-use complete English prompts,
  with parameters like writing tool / lighting / paper texture, ending with --ar 9:16
```

It also supports running only Stage 1 ("just give me a few candidate scene sets first, no full prompt yet"), and triggering on non-"book" inputs (films, biographies, historical events) the same way.

## Copyright note

Public-domain / older works (e.g. The Little Prince, One Hundred Years of Solitude) carry lower risk. For IP **still under copyright protection and already visually fixed by a film/TV adaptation** (Marvel, the Harry Potter films, etc.), the skill reminds you to prioritize imagery based on the original text's descriptions (materials, colors, silhouettes) rather than copying the film's specific art design, to reduce generation-control and copyright risk. This is not an absolute guarantee — users remain responsible for judging whether specific outputs are compliant.

## Acknowledgements

The initial prompt inspiration for the visual motif is partly referenced from the skill-packaging approach of [gc-minimal-zine-poster](https://github.com/LiamGvchi/gc-minimal-zine-poster) (brief → compiled into a fixed-style template → output prompt/image).
