# publicSkills

Skills that UITS Pounce apps load on demand to guide a model, in the
[Agent Skills](https://agentskills.io) layout. The repository is public so an app can read it
from the browser with no key or server.

```text
skills/
└── <skill-name>/
    ├── SKILL.md        frontmatter (name, description), then the instructions
    ├── reference/      files the instructions point to, read when needed
    └── assets/         images and other files used by the output, served through jsDelivr
```

## Skills

| Skill | For |
|---|---|
| [`prototype-design`](skills/prototype-design/SKILL.md) | The templateApp look (UA fonts, colors, marcomm bar and app header, side menu, cards, buttons) for a single-file HTML prototype in Prototype Studio |

The `app-design` skill, for real builds in templateApp, is planned and not written yet.

## How apps read it

[Prototype Studio](https://github.com/UITS-Pounce/prototypeStudio) reads the skills from the
`main` branch when it starts:

1. It lists the files under `skills/` through GitHub's API
   (`GET /repos/UITS-Pounce/publicSkills/git/trees/main?recursive=1`).
2. It reads each `SKILL.md`'s frontmatter from `raw.githubusercontent.com`.
3. It names each skill and its description to the model, which reads a skill's full text, and any
   of its files, with a `read_skill` tool when it needs to.

People using the studio can turn each skill off. A change merged to `main` reaches the studio the
next time it loads. Raw GitHub files can be cached for about five minutes.

## Writing a skill

- Make the folder name and the frontmatter `name` the same, in lowercase with hyphens.
- Write the `description` for the model. Say what the skill covers and when to read it, in one
  or two sentences.
- Keep `SKILL.md` to what's needed on every use, and put long examples in `reference/`.
- Assets are served by jsDelivr at
  `https://cdn.jsdelivr.net/gh/UITS-Pounce/publicSkills@main/<path>`. jsDelivr caches `@main` for
  up to a day; to see a change sooner, pin a commit in the URL.
- Everything here is public. Don't put anything internal in it.

The University of Arizona wordmark and Block A in `skills/prototype-design/assets` are University
of Arizona trademarks, included so prototypes can show the UA header. Follow the
[UA brand guidelines](https://marcom.arizona.edu/brand-guidelines) when using them.
