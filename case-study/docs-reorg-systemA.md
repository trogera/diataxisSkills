# Case study: Reorganizing System A with the docs-reorg skill

This case study documents a real documentation reorganization using the
`docs-reorg` skill. It covers what the section looked like before,
how the skill classified the content, what decisions were made, and what the
section looks like after.

## About System A

System A is a legacy deployment path used by many services in a platform engineering
team's documentation site. The documentation is built with MkDocs.

System A was migrated from GitLab to GitHub and the structure was lost during the migration. As a result, System A section was a flat collection of task pages
plus an `index.md` that had grown into a mixed-purpose page — part procedural
walkthrough, part prerequisites list, part navigation hub, part connectivity reference.
It did not conform to Diátaxis and made it difficult for readers to find what they needed.

The how-to pages were not mixed, they were how-to topics.

The goal was to reorganize the section into a clean Diátaxis structure:

```
system-a/
├── index.md              ← wayfinding hub
├── .NAV.md               ← MkDocs navigation
├── explanation/
│   └── overview.md       ← new: conceptual foundation
└── how-to/
    ├── artifactory.md
    ├── cloudformation.md
    ├── ecr.md
    ├── iam.md
    ├── manifest.md
    ├── pagerduty.md
    ├── pipeline.md
    └── utilities.md
```

---

## Before: what the section looked like

### Navigation structure

The section was flat — all pages at the same level, with no type-based organization:

```
- index.md
- Set up Artifactory
- Install DevOps Tools
- Create a Service in PagerDuty
- Configure IAM Roles
- Write a Service Manifest
- Create a CloudFormation Stack
- Set up an ECR Repo
- Create a Pipeline
```

### The index.md problem

The `index.md` was the most mixed page in the section. In a single file it contained:

- A product description ("System A is the legacy deployment path...")
- A connectivity requirements list
- A tools and utilities requirements list
- A numbered procedural walkthrough ("To spin up a new ECS service")
- Navigation links to task pages
- A tip admonition recommending a different deployment path

This made `index.md` simultaneously a wayfinding hub, a how-to guide, a prerequisites
reference, and a conceptual overview. A reader arriving at the section could not quickly
determine what to read — they had to read everything to find what they needed.

### What was missing

The section had no explanation page. There was no dedicated place to answer questions
like "what is System A?", "how does this deployment model work?", or "when should I use
this instead of the alternative?" That conceptual content was scattered across `index.md`
and implicit in the task pages.

---

## The reorganization: how it happened

### Phase 1 — Safe structural start

The first phase focused on restructuring without moving any files. The risk was low:
no paths changed, so no existing links would break.

**What happened in phase 1:**

- `index.md` was rewritten from a procedural page into a wayfinding hub
- `.NAV.md` was reorganized into Diátaxis-style grouped sections
- A new `explanation/overview.md` was created to give the conceptual content a home
- A reference page stub was added for technical components

The MkDocs build succeeded after phase 1. Any pre-existing warnings in the repository
were unrelated to this section.

### Phase 2 — Full file move

After phase 1 was validated, the decision was made to proceed with the full
reorganization: physically moving files into Diátaxis folders.

**Classification of the task pages:**

Before moving any files, the skill classified each remaining page. All eight task pages
were confirmed as **how-to** content:

| Page | Classification | Reasoning |
|---|---|---|
| `pagerduty.md` | How-to | Task-oriented, single outcome, imperative steps, assumes competence |
| `iam.md` | How-to | Specific goal (configure roles), no learning objective, steps to execute |
| `manifest.md` | How-to | Procedural, goal-directed, no teaching preamble |
| `cloudformation.md` | How-to | Single infrastructure task, steps only |
| `ecr.md` | How-to | Scoped to one outcome, imperative steps |
| `pipeline.md` | How-to | Task-oriented CI/CD setup, no conceptual content |
| `utilities.md` | How-to | Installation task, assumes the reader knows what they need |
| `artifactory.md` | How-to | Configuration task, goal-directed |

None of the task pages were tutorials — none had a stated learning goal or a declared
outcome for the reader. They were all guides for practitioners who already knew what
they needed to do.

**What happened in phase 2:**

All eight task pages were moved into `how-to/`. After the move, references were updated in:

- `.NAV.md`
- `index.md`
- `explanation/overview.md` (newly created)
- Cross-references in other sections of the repository that linked to old paths

The MkDocs build succeeded after phase 2.

---

## After: what the section looks like

### Navigation structure

```
- Overview               ← index.md (wayfinding hub)
- Explanation
    - Understanding System A Deployments
- How-To Guides
    - Create a Service in PagerDuty
    - Configure IAM Roles
    - Write a Service Manifest
    - Create a CloudFormation Stack
    - Set up an ECR Repo
    - Create a Pipeline
    - Install DevOps Tools
    - Set up Artifactory
```

### The index.md transformation

The rewritten `index.md` is a pure wayfinding hub. It contains:

- A short orientation paragraph (what System A is, who it's for)
- A "Where to start" section grouping pages by Diátaxis type
- A "Common starting points" section for the most frequent reader needs
- A pointer to the parent deployment overview for readers who are not sure
  which deployment path to use

It contains no steps, no prerequisites lists, no procedural walkthroughs.

### The new explanation page

`explanation/overview.md` is a new page that did not exist before the reorganization.
It gives the conceptual content — previously scattered across `index.md` — a dedicated
home. Readers who want to understand the deployment model before following any procedures
now have a place to go.

---

## What the skill contributed

### Classification accuracy

The skill correctly identified all eight task pages as how-to content. The key signal
in each case was the same: imperative steps, a specific achievable goal, no learning
objective, no stated outcome. None of the pages were tutorials because none of them
were teaching — they were guiding practitioners through known tasks.

### The index.md diagnosis

The skill's most useful output was the classification of `index.md` itself. A page
that mixes wayfinding, procedural steps, prerequisites, and conceptual content
registers signals from multiple types simultaneously — high on wayfinding, medium on
how-to, medium on explanation. That signal distribution is the mixed content flag.
The split plan made it concrete: extract the procedural content into how-to pages,
extract the conceptual content into an explanation page, leave only navigation in
`index.md`.

### The two-phase approach

The skill's guidance to start with a safe structural pass before moving files was
deliberate. Phase 1 produced a working, validated structure without changing any paths.
Phase 2 was only undertaken after explicit confirmation that the higher-risk file moves
were appropriate. This reduced the chance of breaking existing links across the
repository and made the changes easier to review and roll back if needed.

---

## Key observations

**Mixed content is the norm in legacy sections.** The System A `index.md` is typical of
documentation that grew organically — each addition made sense at the time, but the
page accumulated multiple purposes without anyone noticing. The Diátaxis framework
makes the problem visible by giving each mode a name.

**The explanation gap is common.** Many legacy sections have no explanation page. The
conceptual content exists, but it's embedded in index pages, how-to preambles, and
reference introductions. Extracting it into a dedicated explanation page is one of the
highest-value moves in a reorganization because it makes the section usable by readers
who are not yet ready to follow steps.

**Classification is fast when signals are clear.** All eight task pages classified as
how-to without ambiguity. The hardest classification decision was `index.md` itself —
not because the content was subtle, but because mixed pages don't fit neatly into any
single type. The confidence scoring model handles this correctly: a mixed page registers
medium-or-high confidence on multiple types, which is itself the diagnosis.

**The two-phase approach reduces risk in large repos.** In a repository with many
cross-references, moving files is the highest-risk action in a reorganization. Separating
structural changes (rewriting pages, adding new ones) from file moves (changing paths)
makes each phase independently reviewable and reversible.

---

## Prompts used

These are the actual prompts used during the reorganization, in order:

```
Start a reorg for docs/deployment/system-a
```

```
is this file a how-to type? docs/deployment/system-a/how-to/pagerduty.md
```

```
Create Diataxis folders and move files into the folders, according to the classification of the file.
```

Three prompts. The skill handled the analysis, classification, split planning,
file moves, and link updates.

---

## Repository structure after reorganization

```
docs/deployment/system-a/
├── .NAV.md
├── index.md                          ← rewritten as wayfinding hub
├── explanation/
│   └── overview.md                   ← new page
└── how-to/
    ├── artifactory.md                ← moved from root
    ├── cloudformation.md             ← moved from root
    ├── ecr.md                        ← moved from root
    ├── iam.md                        ← moved from root
    ├── manifest.md                   ← moved from root
    ├── pagerduty.md                  ← moved from root
    ├── pipeline.md                   ← moved from root
    └── utilities.md                  ← moved from root
```

The section moved from a flat, mixed-purpose layout to an explicit Diátaxis structure
with working navigation and updated cross-references. The remaining work is refinement
— improving page content — rather than structural rescue.

This report was written by Claude with the following inputs:
- Diff of the section before and after the reorg
- Prompts used during the reorg
- Prompts to write this report

The final report has been edited and polished by the author.