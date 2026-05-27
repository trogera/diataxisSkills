# diataxis-skills

A repository with skills for Diataxis documentation - [Diátaxis](https://diataxis.fr).

Built for technical writers working with large, migrated, or inherited docs-as-code documentation repositories.

## What's in this repo

```
diataxisskills/
├── .skills/
│   ├── README.md                        ← how to use and extend the skills folder
│   └── skill-name/
│       ├── README.md                    ← skill documentation
│       ├── SKILL.md                     ← workflow instructions
│       └── references/
│           ├── page-types.md            ← type definitions, signals, mixed patterns
│           └── reasoning.md            ← conceptual foundation
└── case-study/
    └── skill-case-study-id.md                        ← before-and-after walkthrough
```

---

## The skills

### Docs-reorg

The `docs-reorg` skill has instructions to:

1. Read a documentation page and score it against 4+1 content types - 4 Diataxis doc types and a way-finding topic
2. Produce a classification table with confidence levels and reasoning
3. Flag mixed-content pages and produce a lean split plan
4. Generate the navigation structure for a Diátaxis-organized MkDocs section

## The case studies

The [`case-study/report.md`](case-study/report.md) documents a real documentation
reorganization using the skill. It covers:

- What the section looked like before (flat structure, mixed `index.md`)
- How the skill classified each page
- What the section looks like after (clean Diátaxis structure, new explanation page)
- The prompts

Important: use anonymized content.

---

## How to use a skill

### 1. Copy the skill into your repository

Add the `.skills/` folder to the root of your repository:

```
your-repo/
└── .skills/
    └── skill-name/
        ├── SKILL.md
        └── references/
            ├── page-types.md
            └── reasoning.md
```

### 2. Follow the instructions on the SKILL that you choose

To use a skill, refer to the specific skill's README and follow the instructions provided in the `SKILL.md` file. Ensure that you understand the structure and purpose of each file to effectively implement and extend the skills as needed.

The LLM reads the skill automatically — you do not need to reference the skill files directly.

## References

- Diátaxis framework: https://diataxis.fr
- Diátaxis compass (for boundary decisions): https://diataxis.fr/compass/

---

## Author

Created by [Ane Troger](https://www.linkedin.com/in/trogera/).

Feedback, issues, and contributions welcome — open an issue or connect on LinkedIn.
