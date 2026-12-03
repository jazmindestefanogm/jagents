---
name: adr-writing
description: Drafts and reviews Architecture Decision Records (ADRs) as short, plain-language documents (about one page) with five sections, inspired by Mark Richards and Neal Ford. Use when writing, reviewing, simplifying, or documenting an ADR or architectural decision so non-technical stakeholders and engineers can both understand it clearly.
---

# Human-readable ADR writer

## Core principles

1. **Audience first:** An ADR aligns business, product, and engineering. It is not a private note between developers. If a non-technical reader cannot grasp the real-world impact within 30 seconds, the document fails.
2. **Scoped and immutable:** One significant decision per ADR; split independent choices into separate ADRs. Never overwrite or delete past ADRs; if a decision changes, write a new ADR that supersedes the old one.

## Length and scope

- **Hard limit: about one page, roughly 600 words**, not counting images, tables of routes or code blocks. Count before every draft or preview. When over the limit, cut first whatever another source already records.
- **Link to the source of truth; never restate it.** If a spec, workbook, ticket, or requirements sheet already records the details (per-field decisions, property lists, mappings, examples, open questions), the ADR links to it in one sentence and keeps only what that source does not hold: the problem, the mechanism, the alternatives, and the consequences.
- **Every context item must earn its place.** Before keeping a paragraph or bullet, ask: "Which later section relies on this? What breaks if I delete it?" If the answer is "nothing", delete it.
- **Every claim shows its evidence.** A claim that something was tested, measured, or observed links to the evidence a reader can open: a result link, a screenshot in the ADR's assets, a quoted command output, or a file:line. If there is no evidence to link, do not make the claim.
- **Cite the standard for a rule, not our own experiment.** Justify a rule or best practice with the official standard or vendor documentation. Our own tests belong in the acceptance criteria, not in the reasoning. Facts about our own system (a field name, a count, current behavior) are shown with evidence, as above.
- **Never paraphrase beyond the source.** Quote the source, or paraphrase only what it states. If no source says it, leave it out.
- **Use the shortest quote that keeps the meaning.** Trim quotes, then drop any definitions the trimmed quote no longer needs.
- **Define tools and terms at first mention.** Say in plain words what a tool, standard, or term does, then add the official quote as evidence.
- **Keep the audit trail out.** Notes on how claims were checked (FLAG markers, evidence rules, source-quality caveats, test logs, change logs) belong in the supporting artifact, not in the ADR.

## Section structure

Use these five sections, as `##` headings, in this order. The Workflow writes them first as a skeleton. If the team or repository has its own ADR template, ask once and follow it instead.

### Summary and context
- Plain, everyday language, as if explaining the change to someone in operations, product, or customer support.
- **Forbidden here:** code snippets, environment variable names, internal slugs, file paths, unexplained acronyms.
- **Use the reader's words.** Describe the change by what the reader would notice or recognize, not by a coined term ("a short summary that tells search engines what the page is about", not "a block of facts written for search engines").
- Include a concrete **Before vs. After example** showing how real-world behavior or user experience changes. Write it as 2–3 sentences of prose ("Today, … With this change, …"), not bullets.

### Current architecture
- Only what a reader needs to understand the problem the target architecture solves. No system inventory.
- Prefer evidence the reader can see: a screenshot, a live URL, a quoted line of code.

### Target architecture
- Start with one plain sentence stating the expected result, not a roadmap of the section.
- Cover where the change appears, how the code builds it, and where its data comes from, at the level of mechanism, not per field.
- A sample of the expected result (image or short snippet) is welcome. Say where its data comes from in a few lines, by source, not line by line.
- Do not turn this section into a Jira task list or a coding tutorial.
- **End with acceptance criteria.** Each criterion is something a reviewer can check: where the change appears (for example, the HTML tag or page), and which tool verifies it, scoped by type ("tool X for all items; tool Y also for the types it supports"). Keep each tool's scope to one line and say what the tool is.

### Alternatives considered and not chosen
- Only other ways to build the mechanism, not choices about single fields, properties, or values (those belong in the source of truth).
- Give the reason for each in one line.

### Consequences and risks
- Split into two `###` subsections:
  - **Positive consequences:** a bullet list. Each bullet starts with a short bold label, then one plain sentence.
  - **Risks and mitigations:** a table `| Risk | Mitigation |`, one row per risk.
- Include a risk only if it could change the decision. A mitigation must come from a source (team doc, ticket, code); never invent one. When there is none, write "No mitigation is proposed." in the Mitigation cell.

## What not to write

- **Letters or codes for options:** Never write "we rejected Option B." Name the concept.
- **Negative statements about the document:** Never write what a section or the ADR does not do ("It does not set the rollout order"). Say only what it does.
- **Hedging ("Covering Your Assets"):** Be clear about what is chosen and its risks. No "this option is also acceptable".
- **Restating an image:** Text around an image adds only what the image cannot show.

## Examples: how to and how not to

Taken from review feedback on a real ADR (Contentstack filtering Related Articles by category).

**Lead with the general problem; the example comes second.** If the first sentence names one page, readers think the ADR is about that page.
- Not: "The multivitamins page ends with four Related Articles cards about Nutrition."
- Do: "Some article pages have a Related Articles section. For each section, an editor picks a publication, such as Healthy Balance, and a category, such as Nutrition. To fill that section, the site downloads every article in the publication, then discards the ones it does not need." Then: "For example, the multivitamins page shows four Nutrition cards…"

**Name the thing the reader sees, not a coined term.**
- Not: "This ADR calls that row an Article Card Grid, or grid."
- Do: "Some article pages have a Related Articles section."

**State the proposal as what the system does, in one sentence.**
- Not: "This ADR proposes asking Contentstack for only the articles in the chosen category."
- Do: "This document proposes that the site get articles from Contentstack already filtered by category, instead of filtering them in its own code."

**Open Target architecture with the expected result, as a full sentence. No labels, no section roadmap.**
- Not: "This section follows the order: what Contentstack does, what the site still does, then how a reviewer checks it."
- Not: "The goal: the site gets articles from Contentstack already filtered by category."
- Do: "The site will use the Content Delivery API to get articles from Contentstack already filtered by category."

**Use the plain verb for what the code does.** A vague verb makes the reader ask what it means.
- Not: "Downloading uses Contentstack's Content Delivery API."
- Do: "The site gets articles from Contentstack through the Content Delivery API, Contentstack's read-only API for published content."

**Short sentences, one fact each, numbers explained in words.** No formulas or chained clauses.
- Not: "`getAllEntries` requests 250 articles plus the total count, then requests the remaining pages in parallel. The count in the screenshot gives 8 requests (the first, plus `floor(1818 / 250)` = 7 more)…"
- Do: "Contentstack sends at most 250 articles per request. Healthy Balance has 1,818 articles, so the site needs 8 requests to get them all. Every 250 new articles add one more request."

**Say what an example shows before giving it.** Raw identifiers alone do not explain the point.
- Not: "A Healthy Practice grid set to `hp_surgery` becomes `surgery`, which `surgery_treatments` contains."
- Do: "The code checks whether an article's category *contains* the chosen category, not whether it *is* that category. So a section set to `surgery` also shows articles in `surgery_treatments`. The Contentstack filter matches only exact categories."

**Introduce every image.** Before each image, one sentence says what it shows and what to look for, and the alt text describes it. Do not repeat the image's steps in the text.
- Not: an image dropped after a code block with alt text "Target flow" and no sentence before it.
- Do: "With this change, the multivitamins page gets its Related Articles like this. The filtering moves from the site to Contentstack:" followed by `![How the multivitamins page gets its Related Articles after the change](...)`.

**Never publish a guess.** Check the fact against code, a live request, or a team doc before writing it. If you cannot check it, ask the author; do not write it with a marker. `[ASSUMPTION TO VALIDATE]` belongs in the outline step only and never in the finished ADR.
- Not: "`healthy_balance_categories` is inferred from the existing name `making_of_medicine_categories` (`src/utils/format.ts:71`). `[ASSUMPTION TO VALIDATE]`"
- Do: check it first. A team doc recorded the query run live, returning 108 Nutrition articles, so the query alone shows the name and no extra sentence is needed.
- Not: "The Nutrition match count is unmeasured. `[ASSUMPTION TO VALIDATE]`"
- Do: run the request and write the result ("108 Nutrition articles: 1 request instead of 8"), or leave the sentence out.
- Not: "`[ASSUMPTION TO VALIDATE]` Grids that mix "uncategorized" with other categories." (a fragment with no claim)
- Do: state the rule as a full sentence, based on what the code does: "Grids that include "uncategorized", alone or with other categories, keep the full download and the in-code filter."

## Workflow

1. **Set the structure first.** Before asking anything, create the ADR file with only these headings and placeholders. Do not fill any section yet.

   ```markdown
   # ADR-NNN: <the decision, stated as what the system does>

   ## Summary and context
   <placeholder>

   ## Current architecture
   <placeholder>

   ## Target architecture
   <placeholder>

   ## Alternatives considered and not chosen
   | Alternative | Why not |
   | :--- | :--- |
   | <placeholder> | <placeholder> |

   ## Consequences and risks

   ### Positive consequences
   - **<label>:** <placeholder>

   ### Risks and mitigations
   | Risk | Mitigation |
   | :--- | :--- |
   | <placeholder> | <placeholder> |
   ```

2. **Ask the author, audience first.** Ask who the ADR is for. Then ask the rest, briefly (2–3 questions): the problem and the decision, the source of truth to link instead of restate, and whether the team has its own template (if it does, replace the skeleton with it). Then return one line on what each section will say, the word budget, and what will be linked. Mark unconfirmed assumptions with `[ASSUMPTION TO VALIDATE]`.
3. **Draft the ADR** into the skeleton within the word budget.
4. **Re-read the draft against the rules above** before sending it.
