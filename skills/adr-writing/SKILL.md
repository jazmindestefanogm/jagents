---
name: adr-writing
description: Drafts and reviews Architecture Decision Records (ADRs) as plain, direct documents with six numbered sections, so business, product, and engineering readers understand the problem, the decision, and the actions it requires. Use when writing, reviewing, simplifying, or documenting an ADR or architectural decision.
---

# Human-readable ADR writer

## Core principles

1. **Audience first:** An ADR aligns business, product, and engineering. It is not a private note between developers. If a non-technical reader cannot grasp the problem and the real-world impact from the Summary within 30 seconds, the document fails.
2. **Why and trade-offs, not how:** The code already shows how the system works. The ADR records why: the constraints that pushed the decision (cost, deadlines, data volume, team skills), what we gain, and what we accept to lose or pay (operational complexity, latency, learning curve).
3. **Direct and actionable:** Say exactly what will change, who does it, and what happens in each case. A reader finishes the ADR knowing what to build, what to configure, and what to check. No vague wording to cover yourself if it fails.
4. **Scoped and immutable:** One significant decision per ADR; split independent choices into separate ADRs. Never overwrite or delete past ADRs to erase history. If a decision stops applying, write a new ADR that supersedes the old one and names it, so the reason for the original choice stays on record.

## Hard to read vs. readable

| Hard to read (technical dump) | Readable |
| :--- | :--- |
| Opens with class diagrams, endpoints, or infrastructure config. | Opens with the business or user problem and how the experience changes. |
| Uses needless jargon ("decoupled asynchronous broker"). | Uses simple words when they are enough ("message queue"). |
| Compares "Alternative 1" against "Alternative 2". | Compares clear concepts ("relational database" vs. "document store"). |
| Lists only the advantages of the chosen option. | States the disadvantages, costs, and risks it accepts, openly. |
| "We may want to consider improving how content is shared." | "SOM and Children's would read UVA Health articles directly and link cards to the original." |

## How to write: plain, direct, actionable

- **One fixed term per concept.** Define it in plain words at first mention and bold it: "In this document, the **home site** publishes an article, and a **display site** shows cards linking to it." Then use only that term.
- **Define tools and terms in one clause.** "Coveo, the site search service, indexes each site's sitemap separately." Experts skip the clause; newcomers are not lost.
- **Bold label, then the point.** Lists of problems, changes, consequences, and dependencies start each bullet with a short bold label, then one or two plain sentences.
- **State each rule with its outcome.** Say what happens, including the edge case: "If the SOM term is missing, SOM leaves the article out, even if an editor hand-picked it."
- **Show what breaks without a rule.** "Without the site condition, a grid that fetches four articles before filtering could be empty when none of those four is shared with SOM."
- **Follow each rule with "For example:"** and a real case, so the reader sees the rule applied.
- **Name who acts.** When an action belongs to a person or team, name them: "The Coveo configuration owner should verify that local results remain available before the copies are retired."
- **Draw the scope line.** When a reader would assume something is included, say it in one sentence: "Previewing another site's unpublished drafts is outside this proposal." "How editors hand-pick articles remains to be decided."
- **Separate prototype from proposal.** Say what the prototype does, what it does not do yet, and what production must do: "The prototype falls back to reading from SOM's environment. The production solution should fail deployment if a required token is missing instead of silently falling back."
- **Explain each code or data snippet.** Before it, say where it comes from (real entry, test data, prototype, or proposed). After it, one sentence on the line that matters.
- **Short paragraphs.** At most 3–4 lines each. Short sentences, one fact each, active voice.

## Scope and evidence

- **No fixed word limit.** Length follows the decision. Every paragraph must earn its place: ask "Which later section relies on this? What breaks if I delete it?" If the answer is "nothing", delete it.
- **Link to the source of truth; never restate it.** If a spec, workbook, ticket, or requirements sheet already records the details (per-field decisions, property lists, mappings, open questions), the ADR links to it in one sentence and keeps only what that source does not hold.
- **Every claim shows its evidence.** A claim that something was tested, measured, or observed links to the evidence a reader can open: a result link, a screenshot in the ADR's assets, a quoted command output, or a file path. If there is no evidence to link, do not make the claim.
- **Data from the author's runs is not content.** Numbers, IDs, logs, and outputs from commands the author ran are evidence for the author, not facts the reader knows. Keep a value only if the decision depends on it. When you keep it, say in plain words what was measured, on what, and what the number means for the decision. Otherwise leave it out.
- **Cite the standard for a rule.** Justify a rule or best practice with the official standard or vendor documentation, linked inline. Facts about our own system (a field name, a count, current behavior) are shown with evidence, as above.
- **Never paraphrase beyond the source.** Quote the source, or paraphrase only what it states. If no source says it, leave it out.
- **Use the shortest quote that keeps the meaning.** Trim quotes, then drop any definitions the trimmed quote no longer needs.
- **Keep the audit trail out.** Notes on how claims were checked (FLAG markers, evidence rules, source-quality caveats, test logs, change logs) belong in the supporting artifact, not in the ADR.

## Section structure

Use these six numbered sections, as `##` headings, in this order. The Workflow writes them first as a skeleton. If the team or repository has its own ADR template, ask once and follow it instead.

### 1. Summary (non-technical)

Plain, everyday language, as if explaining the change to someone in operations, product, or customer support. No code, environment variable names, file paths, unexplained acronyms, or jargon. Use the reader's words: describe the change by what the reader would notice ("a preview box with the article's title, image and summary"), not by a coined term. Three `###` subsections:

- **The problem today:** Open with one sentence on the business or user problem. Then the minimum background to understand it, defining each term in plain words. End with the problems it causes as bold-labeled bullets ("**Outdated copies:** publishing an update only to the owning website leaves the other versions unchanged.").
- **Proposed solution:** Open with "This document proposes …" in one sentence. Then a numbered list of the changes, each with a bold action label ("**Read articles directly from UVA Health**") and what it does. End with one paragraph that maps the solution back to each problem listed above.
- **Concrete example:** One real case the reader can open (a live URL). Show **Current** and **Proposed** behavior, each in 2–3 sentences, each with an optional small flow diagram (at most 4 boxes). Label any identifier with what it is ("content entry ID in Contentstack: `blt…`").

### 2. Context: current architecture

- Only what a reader needs to understand the problem the decision solves. No system inventory.
- **Order by dependency:** start where the flow begins, then move to what depends on it.
- Define the fixed terms the later sections use (see "One fixed term per concept").
- Use a table for reference facts the reader will look up (sites, domains, owners).
- Show the current code that causes the problem with a short snippet, then one sentence on the line that matters.
- **End with the causal chain** from the mechanism to the problem: "So the client returns only entries published to the site's own environment. That is why editors currently publish it to those sites too, creating a copy."

### 3. Decision: target architecture

- **Open with "This document proposes that …"** as one full sentence stating what the system will do. Then say what stays the same and what remains to be decided.
- Link the prototype, if any.
- **Split the work into parts** with `###` headings ("First part: …", "Second part: …"). Say how the parts are grouped. If the grouping is by purpose and not by build order, say so in one sentence.
- **Open each part with why it is needed:** what the current setup does today and what breaks once the decision removes it. Then the change.
- Cover where the change appears, how the code builds it, and where its data comes from, at the level of mechanism, not per field.
- Use bold-labeled bullets for the rules of each part. Each rule states its outcome and edge case.
- A proposed snippet or a flow diagram is welcome when it is faster to read than prose. Introduce it first. A summary table of events and effects is welcome at the end of a part.
- Do not turn this section into a Jira task list or a coding tutorial.

### 4. Options considered and not chosen

- Only other ways to solve the same problem, not choices about single fields or values (those belong in the source of truth).
- **Name each option by what it does**, so the reader never has to look back: "**Keep publishing copies**", "**Home-site feed**", not "Option B". If a linked team doc uses letters, add the letter after the name: "**Keep publishing copies (Option B)**".
- One bullet per option: bold name, what it is in one sentence, why it was not chosen in one or two sentences.

### 5. Consequences and trade-offs

Two `###` subsections:

- **Positive consequences:** bold-labeled bullets, one plain sentence each.
- **Trade-offs and mitigations:** a table `| Risk / trade-off | Mitigation |`, one row per item. Each row starts with a bold label, then a concrete scenario ("**Access:** Each display site needs a read-only token for the home environment. A missing token can leave cards empty or showing an old copy."). Include what the decision costs (complexity, latency, money, lock-in), not only what could go wrong. Never leave the table empty; every real decision gives something up.
- A mitigation must come from a source (team doc, ticket, code, or this ADR's own decision). Never invent one. When there is none, write "No mitigation is proposed."

### 6. Dependencies

- What must be true for the decision to work: another ADR, a ticket, a vendor feature, a config, a migration.
- One bullet each: bold label with the link, then what must ship first and what happens until it does ("**On-request rendering ([UVACMS-1601](…))**: … Until Children's does, clearing its CDN will not refresh its pre-built page.").

## What not to write

- **Letters or codes for options** without a name: never "we rejected Option B" alone.
- **Jargon when a simple word works:** not "decoupled asynchronous broker"; write "message queue".
- **Only the upside:** an ADR that lists advantages and no costs is a sales pitch.
- **Hedging ("Covering Your Assets"):** no "this option is also acceptable", "we may want to consider", "could potentially improve". State what is chosen, what it costs, and who acts.
- **Roadmaps of the document:** never "This section follows the order: …". Scope lines are fine ("X is outside this proposal"); narration about the document is not.
- **Restating an image:** text around an image adds only what the image cannot show.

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

**Use the plain verb for what the code does.** A vague verb makes the reader ask what it means.
- Not: "Downloading uses Contentstack's Content Delivery API."
- Do: "The site gets articles from Contentstack through the Content Delivery API, Contentstack's read-only API for published content."

**Short sentences, one fact each, numbers explained in words.** No formulas or chained clauses.
- Not: "`getAllEntries` requests 250 articles plus the total count, then requests the remaining pages in parallel. The count in the screenshot gives 8 requests (the first, plus `floor(1818 / 250)` = 7 more)…"
- Do: "Contentstack sends at most 250 articles per request. Healthy Balance has 1,818 articles, so the site needs 8 requests to get them all. Every 250 new articles add one more request."

**Say what an example shows before giving it.** Raw identifiers alone do not explain the point.
- Not: "A Healthy Practice grid set to `hp_surgery` becomes `surgery`, which `surgery_treatments` contains."
- Do: "The code checks whether an article's category *contains* the chosen category, not whether it *is* that category. So a section set to `surgery` also shows articles in `surgery_treatments`. The Contentstack filter matches only exact categories."

**Give run data its context, or drop it.** A number copied from a command the author ran means nothing to a reader who did not see the run.
- Not: "The query returned 108 results in 340 ms (`req_7f3a`)."
- Do: "Asking Contentstack for only Nutrition articles returns 108 articles in one request. Today the site needs 8 requests to get all 1,818 articles in the publication."

**Introduce every image.** Before each image, one sentence says what it shows and what to look for, and the alt text describes it. Do not repeat the image's steps in the text.
- Not: an image dropped after a code block with alt text "Target flow" and no sentence before it.
- Do: "With this change, the multivitamins page gets its Related Articles like this. The filtering moves from the site to Contentstack:" followed by `![How the multivitamins page gets its Related Articles after the change](...)`.

**Never publish a guess.** Check the fact against code, a live request, or a team doc before writing it. If you cannot check it, ask the author, or state it as an open risk ("It is not yet confirmed that SOM receives the reference…"). `[ASSUMPTION TO VALIDATE]` belongs in the outline step only and never in the finished ADR.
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

   ## 1. Summary (non-technical)

   ### The problem today
   <placeholder>

   ### Proposed solution
   <placeholder>

   ### Concrete example
   <placeholder>

   ## 2. Context: current architecture
   <placeholder>

   ## 3. Decision: target architecture
   <placeholder>

   ## 4. Options considered and not chosen
   - **<option name>**: <placeholder>

   ## 5. Consequences and trade-offs

   ### Positive consequences
   - **<label>**: <placeholder>

   ### Trade-offs and mitigations
   | Risk / trade-off | Mitigation |
   | :--- | :--- |
   | **<label>**: <placeholder> | <placeholder> |

   ## 6. Dependencies
   - **<label> (<link>)**: <placeholder>
   ```

2. **Ask the author, audience first.** Ask who the ADR is for. Then ask the rest, briefly (2–3 questions): the problem and the decision, the source of truth to link instead of restate, and whether the team has its own template (if it does, replace the skeleton with it). Then return one line on what each section will say and what will be linked. Mark unconfirmed assumptions with `[ASSUMPTION TO VALIDATE]`.
3. **Draft the ADR** into the skeleton.
4. **Hand the draft to a separate reviewer** (the `adr-reviewer` agent) instead of reviewing it yourself. Apply its fixes in the same session.
