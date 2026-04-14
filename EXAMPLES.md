# Examples

Real-world writing examples demonstrating the five principles. Each example shows what LLMs commonly do wrong and how to fix it.

---

## 1. Lead With the Point

### Example 1: README Opening

**User Request:** "Write a README intro for a CLI tool that converts JSON to CSV"

**❌ What LLMs Do (Context First)**

```markdown
# json-to-csv

In modern data workflows, engineers frequently need to move data between systems.
JSON has become the dominant format for APIs, while CSV remains the standard for
spreadsheets and data analysis tools. This project bridges that gap.

json-to-csv is a command-line tool that helps developers work with their data more
effectively by providing a simple interface for format conversion.
```

**Problems:**
- Three sentences of context before saying what the tool does
- "Bridges that gap" says nothing concrete
- A skimmer learns nothing from the first sentence

**✅ What Should Happen (Point First)**

```markdown
# json-to-csv

Convert JSON files to CSV in one command.

    json-to-csv data.json > output.csv

Handles nested objects, arrays, and missing fields. Works with stdin.
```

**Why it works:** First sentence is the whole pitch. Second sentence is a runnable example. Reader is done in 5 seconds.

---

### Example 2: Blog Post Opening

**User Request:** "Write an intro for a post about using Redis for rate limiting"

**❌ What LLMs Do (Buried Lede)**

```markdown
Rate limiting is an important concept in modern web development. As APIs become
more central to how applications are built and consumed, protecting them from
abuse has become a critical concern. There are many approaches to rate limiting,
each with different tradeoffs. In this post, we'll explore one approach that
uses Redis to implement rate limiting in a Node.js application.
```

**Problems:**
- Four sentences before naming what the post actually shows
- "Important concept in modern web development" is filler
- Reader still doesn't know the technique, the language, or the outcome

**✅ What Should Happen**

```markdown
Here's how to add per-user rate limiting to a Node.js API using Redis in about
50 lines of code — no library required.
```

**Why it works:** One sentence. Technique, language, scope, and benefit all named.

---

## 2. Kill Hedges and Filler

### Example 1: Documentation Note

**User Request:** "Add a note about environment variable behavior"

**❌ What LLMs Do (Hedge Storm)**

```markdown
It's worth noting that environment variables are resolved at startup. It's
important to remember that changes made after the process starts will not be
reflected without a restart. As you can see from the configuration section
above, this is something to keep in mind when deploying.
```

**Problems:**
- "It's worth noting" — filler opener, adds nothing
- "It's important to remember" — tells the reader how to feel, not what to know
- "As you can see" — condescending and meaningless
- "Something to keep in mind" — vague non-instruction

**✅ What Should Happen**

```markdown
Environment variables are resolved at startup. Changing them after the process
starts requires a restart.
```

**Two sentences. Same information. No hedges.**

---

### Example 2: Tutorial Step

**User Request:** "Write instructions for setting up a database connection"

**❌ What LLMs Do (Filler Openers)**

```markdown
Before we dive into the configuration, it's important to understand that
database connections require credentials. At the end of the day, this is a
straightforward process. In this section, we will walk through each step.

First, you'll want to create a `.env` file...
```

**Problems:**
- "Before we dive in" — announces the paragraph before writing it
- "At the end of the day" — meaningless transition
- "In this section, we will walk through" — recaps what a section heading already says
- Content starts in paragraph two

**✅ What Should Happen**

```markdown
Create a `.env` file in the project root:

    DATABASE_URL=postgres://user:password@localhost:5432/mydb

Then load it in your app:
```

**Start at the action. The reader knows what a setup section does.**

---

## 3. Write to the Reader, Not About Them

### Example 1: Conceptual Explanation

**User Request:** "Explain what idempotency means in APIs"

**❌ What LLMs Do (Narrator Mode)**

```markdown
Idempotency is a concept that developers frequently encounter when building APIs.
When teams design endpoints, they often need to consider what happens when a
request is sent multiple times. Engineers working with payment systems, for
example, must ensure that charging a customer twice doesn't happen due to a
network retry.
```

**Problems:**
- "developers frequently encounter" — about developers, not to you
- "teams design", "engineers working" — the reader is being narrated, not addressed
- Zero use of "you"

**✅ What Should Happen**

```markdown
An idempotent API endpoint gives the same result no matter how many times you
call it with the same input. If you send a payment request twice due to a network
retry, an idempotent endpoint charges the customer once.
```

**"You" appears twice. The reader is the actor throughout.**

---

### Example 2: Error Documentation

**User Request:** "Document a common authentication error"

**❌ What LLMs Do (Passive + Third Person)**

```markdown
The 401 error is returned when authentication fails. This is commonly seen when
tokens have expired. Users are expected to refresh their tokens when this error
is encountered. The refresh endpoint is provided for this purpose.
```

**Problems:**
- "is returned", "is encountered", "is provided" — passive everywhere
- "Users are expected" — instruction buried in third person
- No "you" in the entire paragraph

**✅ What Should Happen**

```markdown
You'll get a 401 when your token has expired. Refresh it by calling `/auth/refresh`
with your current token — the response includes a new one.
```

**Active, direct, second person. Half the word count.**

---

## 4. Replace Adjectives With Evidence

### Example 1: Library Introduction

**User Request:** "Write an intro for a validation library"

**❌ What LLMs Do (Adjective-Only Claims)**

```markdown
Vali is a powerful, lightweight validation library for TypeScript. It provides
a clean, intuitive API that makes data validation simple and straightforward.
With its elegant design and robust error handling, Vali is the perfect solution
for any TypeScript project.
```

**Adjectives used:** powerful, lightweight, clean, intuitive, simple, straightforward,
elegant, robust, perfect. **Evidence provided:** zero.

**✅ What Should Happen**

```markdown
Vali validates TypeScript data with zero runtime dependencies and full type inference.

    const User = v.object({
      email: v.string().email(),
      age: v.number().min(18),
    })

    const result = User.parse(input) // throws if invalid, returns typed data if valid
```

**Why it works:** "Zero dependencies" and "full type inference" are verifiable claims.
The example shows simplicity — the reader forms the adjective.

---

### Example 2: Performance Claim

**User Request:** "Write about the performance of a caching layer"

**❌ What LLMs Do (Vague Performance Claims)**

```markdown
The caching layer significantly improves performance by efficiently storing
frequently accessed data. This powerful optimization dramatically reduces latency
and provides a robust, scalable solution for high-traffic applications.
```

**Adjectives/adverbs:** significantly, efficiently, powerful, dramatically, robust,
scalable. **Concrete data:** none.

**✅ What Should Happen**

```markdown
The cache layer reduces p99 latency from 420ms to 18ms on the `/products` endpoint
under 1,000 req/s load. It stores responses in Redis with a 5-minute TTL and
bypasses the database entirely on cache hit.
```

**Numbers, specifics, mechanism. The reader decides if that's "significant".**

---

## 5. Write for Comprehension, Not Coverage

### Example 1: Tutorial Conclusion

**User Request:** "Write a conclusion for a Docker tutorial"

**❌ What LLMs Do (Recap Conclusion)**

```markdown
## Conclusion

In this tutorial, we covered how to install Docker, create a Dockerfile, build
an image, and run a container. We also explored how to use docker-compose for
multi-container applications.

Docker is a powerful tool that can greatly improve your development workflow.
I encourage you to explore the official Docker documentation to learn more.
For further reading, check out the resources below.

## Further Reading
- Docker official documentation
- Docker Compose documentation
- Best practices for writing Dockerfiles
```

**Problems:**
- Conclusion repeats the tutorial structure the reader just finished
- "Powerful tool" — adjective with no evidence
- "Further Reading" section nobody asked for
- Ends with links to docs as a substitute for content

**✅ What Should Happen**

End the tutorial when the task is done. The last step is the conclusion.

```markdown
Your container is running. To stop it: `docker stop <container_id>`.

The `docker ps` command shows all running containers. `docker ps -a` shows stopped ones.
```

**Stop there. The tutorial is over.**

---

### Example 2: Documentation Overview

**User Request:** "Write an overview section for an API reference"

**❌ What LLMs Do (Sections That Earn Nothing)**

```markdown
## Overview

This document provides comprehensive documentation for the Payments API. In this
section, we will give you a high-level overview of the API before diving into
the specific endpoints.

The Payments API allows you to process payments, manage subscriptions, and handle
refunds. The following sections cover each of these areas in detail.

Before proceeding, please read the Authentication section to ensure you have
the correct credentials set up.
```

**Problems:**
- "This document provides comprehensive documentation" — the reader knows what a doc is
- "In this section, we will give you a high-level overview" — recaps the heading
- Last sentence sends the reader somewhere else before giving them anything
- The entire section could be deleted without losing a single fact

**✅ What Should Happen**

Delete the Overview section. Start with Authentication, because that's what the reader needs first.

If a true overview is necessary:

```markdown
The Payments API has three main resources: **Charges**, **Subscriptions**, and **Refunds**.
All requests require an API key in the `Authorization` header.
```

**Two sentences. Everything a reader needs to orient themselves.**

---

## Anti-Patterns Summary

| Principle | Anti-Pattern | Fix |
|---|---|---|
| Lead With the Point | Three paragraphs of context before the purpose | Move the purpose to sentence one |
| Kill Hedges and Filler | "It's worth noting that this may sometimes..." | State the thing directly, or don't state it |
| Write to the Reader | "Developers often struggle with..." | "You'll run into this when..." |
| Replace Adjectives With Evidence | "A powerful, seamless solution" | Show the benchmark, the code, the before/after |
| Comprehension Over Coverage | Conclusion that recaps the article | End when the content ends |

## Key Insight

The "complete" examples aren't obviously wrong — they follow familiar patterns.
The problem is they optimize for the **writer's comfort** over the **reader's time**:

- Hedges make the writer feel less exposed
- Third person feels more authoritative than "you"
- Adjectives fill space where evidence requires work
- Coverage feels responsible even when it obscures

The fixed versions are:

- Faster to read
- Easier to trust
- Harder to misunderstand
- More likely to be quoted, shared, and remembered

**Good developer writing respects that the reader's time is worth more than the writer's comfort.**
