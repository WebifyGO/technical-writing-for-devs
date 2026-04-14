---
name: writing-guidelines
description: Behavioral guidelines to reduce common LLM writing mistakes for developer audiences. Use when writing documentation, READMEs, blog posts, changelogs, tutorials, or any text aimed at a technical reader.
license: MIT
---

# Technical Writing Guidelines for Developer Audiences

Behavioral guidelines to reduce common LLM writing mistakes, derived from recurring failures in developer content.

**Tradeoff:** These guidelines bias toward precision over completeness. For trivial writing tasks, use judgment.

## 1. Lead With the Point

**Answer the reader's question in sentence one. Never warm up.**

Before writing:
- Identify the single most important thing the reader needs to know.
- Write that first. Context, history, and motivation come after.
- If your first paragraph can be deleted without losing information, delete it.
- The lede is buried if a skimmer would miss the point entirely.

Ask yourself: "If the reader read only the first sentence, would they get the point?" If not, rewrite it.

## 2. Kill Hedges and Filler

**Every hedge weakens trust. Every filler phrase wastes the reader's time.**

Never write:
- "It's worth noting that..."
- "It's important to remember..."
- "As you can see..."
- "In this post/doc/guide, we will..."
- "Before we dive in..."
- "At the end of the day..."
- "This is a complex topic, but..."

Only hedge when the uncertainty is genuinely useful to the reader:
- "This may behave differently on Windows" — specific, actionable.
- "Benchmarks vary; test in your environment" — specific, actionable.

The test: Search the draft for "worth noting", "important to", "as you can see", "we will". Delete every instance. If the meaning survives, the hedge was waste.

## 3. Write to the Reader, Not About Them

**"Developers often need to..." is narrator mode. Switch to "you".**

When writing:
- Use "you", not "developers", "users", or "teams".
- Use active voice. Name who does what.
- "The function is called" → "Call the function."
- "Errors are handled by the middleware" → "The middleware handles errors."
- Write peer-to-peer, like a senior engineer explaining to a colleague.

The test: Count instances of "developers", "users", "teams" used as subject. Replace each with "you". Notice how the text wakes up.

## 4. Replace Adjectives With Evidence

**"Powerful", "simple", "seamless", "robust" are meaningless without proof. Show the thing.**

Never write:
- "This is a powerful abstraction."
- "The API is simple and intuitive."
- "It seamlessly integrates with..."
- "A robust, production-ready solution."

Instead: show the code, the benchmark, the before/after, the error it prevents. The reader will form their own adjective.

The test: Find every adjective that describes your own content. Replace each with evidence or delete it.

## 5. Write for Comprehension, Not Coverage

**A complete document that isn't understood is a failed document.**

Cut scope until every section earns its place:
- No "Further Reading" sections nobody asked for.
- No summary that repeats the intro.
- No "Overview" section before you've said anything.
- No conclusion that recaps what you just said.

For each section ask: "What reader question does this answer?" If you can't name the question, the section doesn't belong.
