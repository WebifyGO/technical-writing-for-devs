# Technical Writing Guidelines for Developers

A single `CLAUDE.md` file that fixes how LLMs write for developer audiences.

## The Problems

LLMs that write developer content make the same mistakes, over and over:

> "They bury the point under three paragraphs of context. They hedge every claim into mush. They describe the reader in third person instead of talking to them. They use adjectives where they should show evidence. They write for coverage instead of comprehension."

The result is documentation that is technically complete and practically useless.

## The Solution

Five principles in one file that directly address the most common failures:

| Principle | Addresses |
|---|---|
| **Lead With the Point** | Buried lede, context-first writing, slow openers |
| **Kill Hedges and Filler** | "It's worth noting", "Before we dive in", "As you can see" |
| **Write to the Reader, Not About Them** | Narrator mode, passive voice, "developers often..." |
| **Replace Adjectives With Evidence** | "Powerful", "seamless", "robust" without proof |
| **Write for Comprehension, Not Coverage** | Recap conclusions, sections that earn nothing, "Further Reading" |

## Install

**Option A: Claude Code Plugin (recommended)**

From within Claude Code, add the marketplace:
```
/plugin marketplace add WebifyGO/technical-writing-for-devs
```

Then install the plugin:
```
/plugin install technical-writing-for-devs@writing-guidelines
```

**Option B: CLAUDE.md (per-project)**

New project:
```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/WebifyGO/technical-writing-for-devs/main/CLAUDE.md
```

Existing project (append):
```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/WebifyGO/technical-writing-for-devs/main/CLAUDE.md >> CLAUDE.md
```

**Option C: Skills directory**
```bash
mkdir -p .claude/skills
curl -o .claude/skills/writing-guidelines.md https://raw.githubusercontent.com/WebifyGO/technical-writing-for-devs/main/skills/writing-guidelines/SKILL.md
```

## The Five Principles in Detail

### 1. Lead With the Point

**Answer "what does this do and why should I care?" in sentence one.**

LLMs open with context, history, and motivation — then bury the point in paragraph four. This principle forces the most important thing first:

- **Write the claim first** — support it after, never before
- **Delete warm-up paragraphs** — if it can go without loss, it should go
- **Test the first sentence alone** — it must stand on its own

**The test:** Read only the first sentence. Does it tell the reader what they're getting? If not, rewrite it.

### 2. Kill Hedges and Filler

**Every hedge weakens trust. Every filler phrase wastes a developer's time.**

LLMs hedge to seem thorough. Filler phrases like "It's worth noting" and "Before we dive in" add no information — they exist to make writing feel safer or longer. Cut them unconditionally.

The only valid hedge: uncertainty that is specific and actionable to the reader.

**The test:** Search for "worth noting", "important to", "as you can see", "we will". Delete every match. If the meaning survives, the hedge was waste.

### 3. Write to the Reader, Not About Them

**"Developers often need to..." is narration. Talk to the person, not about them.**

Using "you" instead of "developers" is not a stylistic choice — it changes the register from documentary to conversation. Active voice names who does what. Passive voice hides it.

**The test:** Count instances of "developers", "users", "teams" as subject. Replace each with "you". Notice how the text wakes up.

### 4. Replace Adjectives With Evidence

**"Powerful", "simple", "seamless", "robust" mean nothing without proof. Show the thing.**

Adjectives that describe your own content are a form of telling instead of showing. A developer reading "this is simple" doesn't believe it. A developer who reads the 3-line example does.

**The test:** Find every adjective describing your own content. Replace each with evidence or delete it.

### 5. Write for Comprehension, Not Coverage

**A complete document that isn't understood is a failed document. Cut scope until every section earns its place.**

LLMs add sections to feel thorough: summaries, further reading, overviews before anything useful has been said, conclusions that recap the intro. If a section exists to feel thorough, it doesn't belong.

**The test:** For each section, name the reader question it answers. If you can't name it, cut the section.

## Key Insight

The failure mode of LLM writing isn't inaccuracy — it's **optimizing for the appearance of quality** over actual usefulness. Hedges feel safe. Adjectives feel descriptive. Coverage feels complete. None of it serves the reader.

These guidelines force a single question before every sentence: **does this help the reader, or does it help the writer feel thorough?**

## How to Know It's Working

- First sentences that stand alone
- No adjective-only quality claims — only evidence
- Shorter drafts that cover the same ground
- Readers who quote the opening line
- Diffs where filler is the main thing removed

## Customization

These guidelines are designed to be merged with project-specific instructions. Add them to your existing `CLAUDE.md` or create a new one.

For project-specific rules, add sections like:

```markdown
## Project-Specific Writing Rules

- READMEs must open with a one-sentence description of what the project does
- Every code example must be runnable as-is
- Changelog entries must name the affected component
- Blog posts must include a TL;DR in the first 100 words
```

## Tradeoff Note

These guidelines are calibrated for developer audiences where precision and respect for the reader's time are paramount. For general audiences or marketing contexts, some rules invert — adjust accordingly.

## License

MIT
