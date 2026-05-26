# Understanding Diataxis — Conceptual Foundation

This file explains the *reasoning* behind the Diataxis framework so that classification decisions are grounded in understanding, not just pattern-matching against signals.

Source of truth: https://diataxis.fr

## The core idea

Diataxis is built on one insight: documentation fails not because it is badly written, but because it is written for the wrong need. A user who wants to get something done does not need an explanation
of how it works. A user who wants to understand does not need steps.

There are four distinct user needs, and therefore four distinct forms of documentation. Each form serves one need. Mixing them in a single page serves none of them well.

This Skill adds a fifth type — **way-finding/landing** — for navigation pages whose job is to route users to the right content, not to provide content themselves.

## The Diataxis compass

When uncertain which documentation type is needed, ask two questions:

**1. Does the content inform action or cognition (knowledge)?**
- Action: practical steps, doing things
- Cognition: theoretical knowledge, understanding

**2. Does it serve acquisition (knowing, study) or application (doing) of skill?**
- Acquisition: learning, study
- Application: working, getting things done

Then apply:

| Content Type | User Activity | Documentation Type |
|--------------|---------------|--------------------|
| Action       | Acquisition   | **Tutorial**       |
| Action       | Application   | **How-to Guide**   |
| Cognition    | Application   | **Reference**      |
| Cognition    | Acquisition   | **Explanation**    |

**Action vs. knowledge**
- Action-oriented pages (tutorial, how-to) are concerned with *doing*
- Knowledge-oriented pages (explanation, reference) are concerned with *knowing*

**Study vs. work**
- Study-oriented pages (tutorial, explanation) serve the user who is learning
- Work-oriented pages (how-to, reference) serve the user who is executing

## What each type actually is

### Tutorial — action + study

A tutorial is a *lesson*. The user is a learner, not a practitioner. The goal is not to get from A to B — it is to build skill and confidence. The destination matters less than the journey.

The Diataxis source uses a driving lesson as the analogy: the purpose of a driving lesson is not to reach a destination, it is to develop the student's ability to drive.

Consequences for classification:
- A tutorial must have a learning goal — what skill or understanding the user gains
- A tutorial must have a stated outcome — what the user will have *made or done* by the end
- Steps in a tutorial are designed to teach through doing, not just to instruct
- Explanation in a tutorial should be minimal — just enough to make the experience coherent ("we use HTTPS here because it's safer"), with deeper explanation deferred to a separate explanation page. Overloading a tutorial with explanation is one of the most common authoring mistakes.

### How-to — action + work

A how-to addresses a competent user who already knows what they want and needs to know how to do it. It is goal-oriented, not learning-oriented.

The Diataxis source uses a recipe as the analogy: a professional chef may follow their own recipe to ensure correctness. The recipe does not teach them to cook — it guides their execution of a specific dish.

Consequences for classification:
- A how-to assumes competence — it does not explain what things are
- A how-to is defined by a specific, achievable goal — "how to build a web application" is too broad; "how to configure TLS on nginx" is a how-to
- A how-to ends when the task is complete, not when the topic is exhausted
- Steps exist to guide work, not to teach

**The tutorial/how-to boundary** is the most commonly blurred. The distinguishing question is: *what is the reader's state?* A learner > tutorial. A practitioner > how-to.
Steps alone do not determine type. A deliberate learning goal and stated outcome mark a tutorial; their absence makes it a how-to, regardless of how the steps are written.

### Explanation — knowledge + study

Explanation serves the user who has stepped away from work and wants to understand.
It is the only type of documentation that makes sense to read away from the product — on a commute, before starting a project, while thinking through an architectural decision.

Explanation can circle around its subject, take perspectives, consider alternatives, and express opinions. It is not neutral. It is not a list of facts. It does not instruct.

Consequences for classification:
- Explanation contains no steps — any steps indicate mix with tutorial or how-to
- Explanation answers "why", "how does this work", or "what is the thinking behind"
- Explanation is the type most likely to be scattered across other page types in migrated repositories — writers feel the urge to explain, and explanation leaks into tutorials, how-tos, and reference pages rather than having its own page

### Reference — knowledge + work

Reference serves the user who is actively working and needs a fact to proceed. It is consulted, not read. The user arrives with a specific question, finds the answer, and leaves.

The Diataxis source: *"One hardly reads reference material; one consults it."*

Reference describes the machinery — what it is, what it does, what its parameters are.
It does not instruct, explain, or guide. It is neutral and austere.

Consequences for classification:
- Reference is structured for scanning: tables, lists, definition lists
- Every entry follows a consistent pattern (same fields, same format)
- If a user would read a section linearly rather than scan it, it is probably not reference — check for explanation or tutorial mix
- Examples in reference are illustrative (showing what something looks like) not instructional (showing what to do with it)

**The reference/explanation boundary**: the test is whether the user is at work or at study. Reference is what they reach for while executing a task. Explanation is what they reach for when they want to think about something. If in doubt: can you imagine consulting it in the middle of a task? Reference. Can you imagine reading it in a
waiting room? Explanation.

### Way-finding/Landing — navigation only

This type is not part of the original Diataxis framework. It exists in this project to handle index pages, section overviews, and role-based entry points whose job is entirely navigational — helping users decide where to go, then getting out of the way.

Way-finding contains no content of its own. Any instructional, conceptual, or reference material found on a landing page is mix — it belongs on a separate typed page, linked from the way-finding page.

## What mix actually means

mix does not mean "covers multiple topics". A how-to can legitimately cover several related steps across multiple subsystems. A reference page can legitimately list dozens of parameters.

mix means **requiring the reader to be in two different modes at the same time**.

A page is mixed when:
- A practitioner following steps is interrupted by conceptual explanation that asks them to stop and understand rather than do
- A user consulting a reference table finds themselves in a walkthrough that asks them to follow along rather than look something up
- A learner in a tutorial is handed an exhaustive reference table that has no pedagogical purpose at that point in their learning

The damage mix causes is not aesthetic — it is functional. Each type of page works because it meets the reader in a specific mode. mix breaks that contract.

## Why migrated repositories are especially prone to mix

Documentation written without a framework tends to follow the writer's mental model, not the reader's need. Writers who understand a system deeply tend to explain as they
instruct, define as they describe, and qualify as they list. The result is pages that are knowledgeable but unclassifiable — they serve the writer's need to be thorough rather than any single reader need.

Migration also collapses structure. Pages that were once part of a hierarchy (overview > concept > procedure > reference) become standalone pages that have absorbed their former neighbors' content.

When classifying migrated content, assume mix is the default, not the exception.
A cleanly typed page in a migrated repository is the surprise, not the norm.

## Reasoning about uncertainty

When a page is hard to classify, use these questions in order:

1. **What is the reader doing on this page?** Following steps, consulting facts, reading to understand, or deciding where to go next? This maps directly to the type.

2. **What is the reader's state?** Learner (new to this) or practitioner (knows what they want)? This resolves the tutorial/how-to boundary.

3. **Would they read it or consult it?** Linear reading > tutorial or explanation. Scanning for a fact > reference or how-to.

4. **Is there a stated learning goal and outcome?** If yes and steps are present > tutorial. If no and steps are present > how-to.

5. **Are there steps at all?** No steps > explanation or reference. Steps + narrative arc + learning goal > tutorial. Steps + specific goal > how-to.

If still uncertain, refer the user to https://diataxis.fr/compass/ — the compass is designed precisely for this situation. Or ask the user: the person who commissioned or wrote the page often knows what it was intended to be, even if it didn't turn out that way.