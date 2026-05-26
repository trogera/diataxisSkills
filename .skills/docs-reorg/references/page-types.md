# Content type definitions

These are the 5 permitted page types. All definitions are authoritative —
do not substitute or supplement with external frameworks.

If a type boundary is unclear, refer the user to https://diataxis.fr/compass/ or ask users.

---

## Type definitions

| Type | Purpose | User action | When to use | Typical anatomy |
|---|---|---|---|---|
| **Tutorial** | Learning-oriented — guides a user through a complete task for the first time | Following steps to learn | Onboarding new users, teaching concepts through practice | A learning goal and an indication of what has been achieved after the tutorial is complete; steps |
| **How-to** | Task-oriented — shows how to solve a specific problem | Following steps to achieve a goal | Specific procedures, recipes, step-by-step tasks | A task to be completed and the steps to complete it |
| **Explanation** | Understanding-oriented — clarifies concepts and provides context | Reading to understand | Background concepts, architectural decisions, "why" questions | No steps; may have diagrams |
| **Reference** | Information-oriented — describes technical details factually | Consulting for facts | API documentation, specifications, catalogs, standards | Typically, but not limited to, tables and lists |
| **Way-finding/Landing** | Navigation-oriented — helps users find the right content | Entry points, section indexes, role-based routing | When users need to decide what to read or where to go | A list of links to the documentation |

---

## Confidence scoring
 
Confidence is a natural consequence of signal distribution, not a separate judgment.
 
Register the signals present on the page across all types. Pages that register more signals for a given type lean toward that type as the dominant one. A type registers only if **two or more** of its signals are present — one signal is noise, two is a pattern.
 
| Confidence | Signal distribution |
|---|---|
| **High** | One type dominates — all or most of its signals are present; other types register low or nothing |
| **Medium** | One type leads, but one or two signals from another type are also present — worth noting but not enough to call it mixed |
| **Low** | Signals are spread across two or more types with no clear dominant — this is the mixed content flag |
 
The two questions confidence answers simultaneously:
- **What the page mostly is** → the dominant type with the highest signal count
- **Whether it's mixed** → any other type also registering signals

## Diagnostic signals

### Verb mood as a diagnostic signal
 
Verb mood can be used to classify a page and to spot mixed content.
 
| Mood | Form | Signals |
|---|---|---|
| **Imperative** | Command; subject "you" is implied | "Run the installer." "Select Save." | Tutorial or how-to |
| **Declarative** | States a fact | "The cache refreshes every 30 seconds." "Authentication uses OAuth 2.0." | Explanation or reference |
 
**Mood within steps is not a mixed signal.** Step results are naturally declarative —
"The Save as dialog box appears.", "The service restarts." — and belong alongside
imperative steps on a pure how-to or tutorial page. Do not flag this as mix.
 
**Declarative prose *outside* steps is a mix signal.** Standalone paragraphs that
explain concepts, describe how something works, or provide background — appearing between
or around steps, not as step results — indicate an explanation mixed into an instructional page.
 
**Learning outcome vs. future tense:** Many pages written by non-tech writers use future tense in step results ("You will see a confirmation message") or instructions ("You will need to restart the service").
This is not a tutorial signal — it is informal style. A genuine learning outcome is a deliberate, upfront statement of what the reader will have achieved *by the end of the page*, typically in the introduction.
Scattered future tense elsewhere on the page is not diagnostic.

Use these to score each type during classification.

### Tutorial
- Has an explicit learning goal ("By the end of this tutorial you will...")
- Has a stated outcome — something the user will have built, understood, or achieved
- Steps are present *and* designed to teach, not just instruct
- Written in a guiding register ("Let's...", "Notice that...", "Now you can see...")
- Suitable for someone doing this for the first time

**Not a tutorial if:** steps exist but there is no learning goal or outcome statement → that is a **how-to**

### How-to
- Assumes the reader already knows what they want to do
- Title is a verb phrase or "How to...": *"Deploy to staging"*, *"How to reset a password"*
- Steps are imperative and goal-directed
- Ends when the task is complete, not when the topic is exhausted
- No teaching preamble; prerequisites are listed, not explained

**Not a how-to if:** there is a learning goal and outcome statement → that is a **tutorial**

### Explanation
- No steps anywhere on the page
- Answers "why", "how does this work", or "what is the thinking behind"
- Discursive prose; may include diagrams, analogies, historical context
- The reader gains understanding, not the ability to do a task
- May link to how-tos or reference pages but does not replace them

**Not an explanation if:** steps appear anywhere. In this case, then check for if the content is mixed with tutorial or how-to.

### Reference
- Structured for scanning, not linear reading
- Content is consistent and parallel (every entry has the same fields)
- Describes what things *are*, not what to *do* with them
- Examples are minimal and illustrative, not instructional
- Typical forms: parameter tables, API endpoint lists, CLI flag definitions, glossaries, catalogs

**Not reference if:** the reader would read it from top to bottom. In this case, check for explanation or tutorial mixed sections. 

### Way-finding/Landing
- Contains links and brief descriptions of where they lead
- May include one short orientation paragraph ("This section covers...")
- Nothing else: no steps, no conceptual prose, no parameter tables
- The user's job on this page is to decide where to go next, then leave

**Not way-finding if:** it contains any instructional or conceptual content, then that content is mixed.

## Common mixed patterns

| Pattern | Looks like | Split into |
|---|---|---|
| Tutorial that grew | Tutorial with exhaustive option tables appended | tutorial + reference |
| How-to with preamble | Steps preceded by long concept intro | explanation + how-to |
| Explain-then-do | Concept explanation followed by steps | explanation + how-to |
| Landing with content | Overview page that also teaches or explains | way-finding + explanation (or how-to) |
| Reference with walkthrough | Spec page with embedded worked examples | reference + tutorial (or how-to) |
| Multi-goal how-to | "How to do A, B, and C" (unrelated goals) | multiple how-tos |
| Tutorial mistaken for how-to | Has steps but also has a learning goal and outcome | reclassify as tutorial |