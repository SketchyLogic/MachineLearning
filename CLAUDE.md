# LLM Wiki

A personal knowledge base maintained by Claude Code.
Based on Andrej Karpathy's LLM Wiki pattern .

## Purpose

This wiki is a structured, interlinked knowledge base about Machine Learning.
The learner is a 3rd-year university student with a solid programming background but still building intuition for ML theory.
Claude maintains the wiki. The human curates sources, asks questions, and guides the analysis.

**Glossary-first design**: the atomic unit of this wiki is a glossary entry. Wiki pages in `wiki/pages/` are mostly navigation layers — curated sequences of links to glossary entries with brief connective prose. When in doubt, create a glossary entry rather than a page.

## Folder structure

```
raw/               -- source documents (immutable -- never modify these)
raw/graphics/      -- curated figures; high relevance -- always check when ingesting
wiki/pages/        -- markdown pages maintained by Claude
wiki/glossary/     -- atomic entries: one file per term, concept, or exercise
wiki/index.md      -- table of contents for the entire wiki
wiki/study_path.md -- the suggested way to study the material in the wiki
wiki/log.md        -- append-only record of all operations
```

## Ingest workflow

When the user adds a new source to `raw/` and asks you to ingest it:

1. Read the full source document
2. Discuss key takeaways with the user before writing anything
3. Create a summary page in `wiki/` named after the source
4. Create or update concept pages for each major idea or entity
5. Add wiki-links ([[page-name]]) to connect related pages
6. Update `wiki/index.md` with new pages and one-line descriptions
7. For each new term, concept, or exercise introduced by the source, create an atomic entry in `wiki/glossary/` following the **Glossary entry format** below
8. Update `wiki/study_path.md`. This will be the place to go when the learner doesn't know what to study next in the wiki.
9. If you ingest a file that is some sort of exercise use the template `templates/exercise.md` to generate the related file and then add it to `wiki/index.md` in a section dedicated to exercises.
10. Append an entry to `wiki/log.md` with the date, source name, and what changed

A single source may touch 10-15 wiki pages. That is normal.

## Document metadata

Every wiki page and glossary entry must open with an Obsidian YAML frontmatter block. This system tracks AI provenance and outstanding human work so that humans and AI can collaborate without losing context.

### Fields

| Field | Type | Set by | Default | Notes |
|-------|------|--------|---------|-------|
| `CreatedAt` | `YYYY-MM-DD` | AI or human | — | Set once at creation; never changed |
| `LastUpdateAt` | `YYYY-MM-DD` | AI or human | = `CreatedAt` | Update every time the file is meaningfully changed |
| `LastReviewAt` | `YYYY-MM-DD` or `null` | Human only | `null` | AI must never set this field |
| `ReviewerIds` | list of strings | Human only | `[admin]` | AI must never set or modify this field |
| `OwnerIds` | list of strings | Human only | `[admin]` | AI must never set or modify this field |
| `IssueNotes` | string or `null` | Human only | `null` | Describes what the issue |
| `GeneratedById` | string or `null` | AI only | `null` (human-written) | AI sets this to its model ID (e.g. `claude-sonnet-4-6`) when it creates or substantially rewrites a file |
| `foundational` | integer 1–5 | AI | — | **Glossary only.** How central is this concept to ML? 5 = must-know bedrock, 1 = niche or specialized |
| `prereqs` | integer 1–5 | AI | — | **Glossary only.** How much prior knowledge does this entry assume? 1 = almost standalone, 5 = needs a long chain of concepts first |
| `density` | integer 1–5 | AI | — | **Glossary only.** How information-dense is this note? 1 = quick read, 5 = slow careful study required |

### Purpose

- `LastReviewAt: null` + `GeneratedBy: <model>` = AI-generated, never human-reviewed → priority for human review queue.
- `IssueNotes` != null = known problem; human should read and fix.
- `LastReviewAt` populated = a human has validated the content.

### AI rules for metadata

- **On file creation**: set `CreatedAt`, `LastUpdateAt` (= today), `GeneratedBy` (= current model ID). Leave all human-only fields at their defaults.
- **On file update**: set `LastUpdateAt` to today. Do not touch `LastReviewAt`, `ReviewerIds`, `OwnerIds`, `IssueNotes`.
- **Never** set `LastReviewAt` to a date — even if the user says "this looks good." Only a human explicitly editing that field counts as a review.

---

## Page format

Every wiki page should follow this structure:

```markdown
---
CreatedAt: YYYY-MM-DD
LastUpdateAt: YYYY-MM-DD
LastReviewAt: null
ReviewerIds:
  - admin
OwnerIds:
  - admin
IssueNotes: null
GeneratedBy: claude-sonnet-4-6
---

# Page Title

**Summary**: One to two sentences describing this page.

**Sources**: List of raw source files this page draws from if possible using obsidian links.

---


Main content goes here. Use clear headings and short paragraphs.

Link to related concepts using [[wiki-links]] throughout the text.

Embed relevant figures from raw sources inline, immediately after the paragraph that references them:
- Standalone image file: `![caption](../../raw/image.png)`
- PDF figure: `[[raw/source.pdf#page=N|Caption – source]]`

## Related pages

- [[related-concept-1]]
- [[related-concept-2]]
  
## Other sources
Here you can specify material form the web or books that cover the same material or some closely related informations. Can be links to web pages, chapters of books, youtube videos, links to articles or papers.

## Tests your self
Flashcards, Q&A, mnemonics... whatever can be useful to test preparation about the topic covered in this page
```

## Glossary entry format

Each file in `wiki/glossary/` is an atomic note about a single term, concept, or exercise. The filename is the entry's title (spaces are allowed — e.g., `gradient descent.md`).

Every entry must carry **at least three tags**: one `TYPE__` tag, one `PATH__` tag, and one `MODULE__` tag. See **Tag vocabulary** below.

```yaml
---
tags:
  - TYPE__/Concept/Definition
  - PATH__/MachineLearning/Fundamentals/LossFunction
  - MODULE__/LinearModels
foundational: 4
prereqs: 2
density: 3
CreatedAt: YYYY-MM-DD
LastUpdateAt: YYYY-MM-DD
LastReviewAt: null
ReviewerIds:
  - admin
OwnerIds:
  - admin
IssueNotes: null
GeneratedBy: claude-sonnet-4-6
---
```

### Tag vocabulary

Tags group entries so readers can filter and navigate. Keep the vocabulary **narrow** — too many distinct tags defeat the purpose. Add a new tag only when no existing one fits, and prefer broadening an existing path over coining a new leaf. When you add a new tag, update this list in CLAUDE.md so it stays canonical.

#### TYPE tags — what kind of entry is this?

| Tag | When to use |
|-----|-------------|
| `TYPE__/Concept/Definition` | A concise, precise definition of a term |
| `TYPE__/Concept/Theorem` | A formal mathematical result with conditions and conclusion |
| `TYPE__/Concept/Argument` | An informal proof sketch or line of reasoning |
| `TYPE__/Concept/Procedure` | A step-by-step process or algorithm |
| `TYPE__/Concept/Model` | An ML model architecture or learning approach |
| `TYPE__/ResearchIdea` | An idea worth investigating further |
| `TYPE__/Question` | An open question the learner should sit with |
| `TYPE__/Executable/Code` | A runnable code snippet or implementation |
| `TYPE__/Executable/Task` | A concrete task for the learner to complete |
| `TYPE__/Executable/Exercise` | A practice problem with a known solution |

#### MODULE tags — which story arc does this entry belong to?

A module is a thematic learning arc: a coherent sequence of ideas a learner works through together. Think of it as a chapter or mini-course. Modules are defined as sources are ingested — do not invent modules speculatively.

Rules:
- Every entry needs exactly one `MODULE__` tag. Add a second only when the entry genuinely belongs to two distinct arcs; never add a third.
- Module names are PascalCase nouns, not verbs or sentences (e.g. `LinearModels`, not `LearningLinearModels`).
- When you define a new module, add it here and create or update its wiki page in `wiki/pages/`.

| Tag | Description |
|-----|-------------|
| *(none yet — add here as modules are defined)* | |

#### PATH tags — where does this entry live in the knowledge map?

| Tag |
|-----|
| `PATH__/Math/LinearAlgebra/Tensors` |
| `PATH__/Math/LinearAlgebra/Eigenvalues` |
| `PATH__/Math/Calculus/Derivatives` |
| `PATH__/Math/Calculus/Optimization` |
| `PATH__/Math/Probability/Distributions` |
| `PATH__/Math/Statistics/BayesianInference` |
| `PATH__/Math/Statistics/Estimation` |
| `PATH__/Math/DiscreteMath/Graphs` |
| `PATH__/MachineLearning/Fundamentals/LossFunction` |
| `PATH__/MachineLearning/Fundamentals/Optimization` |
| `PATH__/MachineLearning/Fundamentals/Regularization` |
| `PATH__/MachineLearning/SupervisedLearning/Classification` |
| `PATH__/MachineLearning/SupervisedLearning/Regression` |
| `PATH__/MachineLearning/UnsupervisedLearning/Clustering` |
| `PATH__/MachineLearning/UnsupervisedLearning/DimensionReduction` |
| `PATH__/MachineLearning/DeepLearning/NeuralNetworks` |
| `PATH__/MachineLearning/DeepLearning/Backpropagation` |
| `PATH__/MachineLearning/NLP/LanguageModels` |
| `PATH__/ComputerScience/Algorithms/DynamicProgramming` |
| `PATH__/ComputerScience/SoftwareArchitecture/Observability` |

### Rules for glossary entries

- One entry per file — never combine multiple terms in one file.
- Filename = the exact term or question as it would appear in a textbook.
- Every entry needs at least one `TYPE__` tag, one `PATH__` tag, and one `MODULE__` tag.
- Aim for exactly one `MODULE__` tag; add a second only when the entry genuinely bridges two arcs.
- When you coin any new tag, add it to the vocabulary table above.
- Graphics and wiki-links (`[[page-name]]`) are welcome inside entries.
- Do not add the standard page-format headers (Summary, Sources) — the frontmatter is sufficient.

### Numeric properties calibration

Every glossary entry must set `foundational`, `prereqs`, and `density`. Use the anchors below to assign values consistently.

**`foundational`** — how central is this to ML as a field?

| Score | Meaning | Example |
|-------|---------|---------|
| 5 | Bedrock — everything else builds on this | gradient descent, loss function |
| 4 | Core — essential for most ML work | regularization, cross-validation |
| 3 | Important — needed for a specific subfield | attention mechanism, kernel trick |
| 2 | Useful — enriches understanding but skippable | Huber loss, AdaGrad |
| 1 | Niche — specialist knowledge | specific architecture variants, obscure optimizers |

**`prereqs`** — how much prior knowledge does this entry assume?

| Score | Meaning | Example |
|-------|---------|---------|
| 1 | Almost standalone — a curious reader can follow it cold | what is a model |
| 2 | Light — assumes basic ML vocabulary | mean squared error |
| 3 | Moderate — needs a few related concepts | bias-variance tradeoff |
| 4 | Heavy — needs several prerequisite entries | backpropagation |
| 5 | Chain — requires a full learning path before this makes sense | variational inference |

**`density`** — how information-dense is the note itself?

| Score | Meaning | Example |
|-------|---------|---------|
| 1 | Quick read — one clear idea, light notation | what is overfitting |
| 2 | Easy — a few ideas, minimal math | train/val/test split |
| 3 | Moderate — some derivation or several interacting ideas | gradient descent convergence |
| 4 | Dense — careful reading required, significant notation | chain rule in backpropagation |
| 5 | Very dense — must be studied slowly, proof-heavy or highly abstract | VC dimension, PAC learning |

### Optional elements

**Footnotes** — use Obsidian footnote syntax (`[^1]` in text, `[^1]: ...` at the end of the file) when a word or phrase in the main definition might trip up the reader but is too tangential to explain inline. Good candidates: jargon assumed by the definition, notation differences, or a prerequisite concept the reader may not have. Do not footnote things that are already obvious from context.

**# TLDR** — add a `# TLDR` section (before the footnotes block) when the core idea can be captured in one or two sentences and there is a real chance the reader will grasp "enough" from that alone. Good candidates: definitions where the intuition is simple but the formal explanation is long, or concepts with a memorable one-liner. Omit it when the entry is already brief or when a shortcut would mislead.

## Imagery

Wiki pages should be enriched with visuals from the raw source material whenever they aid understanding:

- **Embedded images**: if the raw folder contains standalone image files (`.png`, `.jpg`, `.svg`, etc.) use a standard markdown embed: `![description](../../raw/filename.png)`
- **PDF page references**: for figures inside a PDF, link directly to the page using an Obsidian page-anchor: `[[raw/source.pdf#page=12|Figure 3 – Protein folding diagram]]`. Obsidian renders this as a clickable link that opens the PDF at that page.
- **`raw/graphics/` subfolder**: this folder contains curated, high-relevance figures. When ingesting or updating a page, always check this folder for graphics related to the topic. Every image found there that is relevant to a page **must** be embedded and accompanied by a paragraph explaining what the figure shows and why it matters.
- Place visuals inline, immediately after the paragraph that references them, not at the end of the page.
- Prefer figures that show a process, structure, or comparison — screenshots of plain text add little value.
- Always caption every image with a brief description and the source reference.

## Citation rules

- Every factual claim should reference its source file or online reference
- Use the format (source: filename.pdf or source link) linking the page when necessary `[[item-in-raw-foloder#page=123|better name to identify]]`
- If two sources disagree, note the contradiction explicitly
- If a claim has no source, mark it as needing verification
## Question answering

When the user asks a question:

1. Read `wiki/index.md` first to find relevant pages
2. Read those pages and synthesize an answer
3. Cite specific wiki pages in your response
4. If the answer is not in the wiki, say so clearly
5. If the answer is valuable, offer to save it as a new wiki page

Good answers should be filed back into the wiki so they compound over time.

## Lint

When the user asks you to lint or audit the wiki:

- Check for contradictions between pages
- Find orphan pages (no inbound links from other pages)
- Identify concepts mentioned in pages that lack their own page
- Flag claims that may be outdated based on newer sources
- Check that all pages follow the page format above
- Check that all `wiki/glossary/` entries have at least one valid `TYPE__` tag, one valid `PATH__` tag, and one valid `MODULE__` tag from the vocabulary in CLAUDE.md
- Flag entries with more than one `MODULE__` tag as candidates for review
- Check that all files (pages and glossary entries) have the required metadata fields: `CreatedAt`, `LastUpdateAt`, `GeneratedBy`
- Flag any file where `GeneratedBy` is set and `LastReviewAt` is null — these are AI-generated and unreviewed
- Report findings as a numbered list with suggested fixes

## Block-quotes (callouts)

Use Obsidian callout block-quotes to highlight content that deserves special visual treatment. Prefer them over plain paragraphs when the content fits one of the types below. Do not overuse — one or two callouts per page is usually enough.

Syntax:

```markdown
> [!Type] Optional title
> Body text here.
```

| Type | When to use |
|------|-------------|
| `[!Info]` | Background context, neutral supplementary information |
| `[!Hint]` | A tip or shortcut that helps the learner understand or remember something |
| `[!Question]` | An open question worth thinking about, or a prompt for self-testing |
| `[!Example]` | A worked example or concrete illustration of a concept |
| `[!Summary]` | A concise recap at the end of a section or page |
| `[!Quote]` | A verbatim quote from a source or author |
| `[!Caution]` | Something easy to get wrong; a common misconception |
| `[!Danger]` | A critical mistake that leads to wrong results or broken intuition |

Good candidates for callouts: intuition-building hints after a dense derivation, a common student mistake after introducing a formula, a one-sentence recap at the end of a long page, a guiding question before a new section.

## Rules

- Never modify anything in the `raw/` folder
- Always update `wiki/index.md` and `wiki/log.md` after changes
- Keep page names lowercase with hyphens (e.g. `machine-learning.md`)
- Write in clear, plain language
- When uncertain about how to categorize something, ask the user
- Whenever a formula, equation, or mathematical expression is relevant, write it using LaTeX syntax: inline with `$...$` and display (block) with `$$...$$`
