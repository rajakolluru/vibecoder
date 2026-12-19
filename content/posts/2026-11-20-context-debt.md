---
title: "Context Debt: Why Unguided AI Writes Abstractions Humans Can't Read"
slug: context-debt
aliases: four-chunks-vs-a-million-tokens
comments_term: blog/four-chunks-vs-a-million-tokens/
date: 2026-11-20
image: /assets/posts/chenile-complexity.jpg
image_size: 1376x722
summary: Context debt is the widening gap between the code in your repo and what your engineers understand. Why AI-generated code piles up abstractions humans cannot read, and a starter rulebook to stop it.
updated: 2026-12-19
keywords: context debt, what is context debt, context debt vs technical debt, AI-generated code, abstraction, cognitive load, vibe coding, Chenile
---

![A tangle of glowing, nested cubes labeled "Unguided AI: 1,000,000 tokens" on the left; four clean, separate blocks labeled "Human-first: 4 chunks" on the right, divided by a Chenile Architecture panel.](/assets/posts/chenile-complexity.jpg)

You might be a vibe coder if your AI turned a 25-line discount rule into a `DiscountStrategyFactoryProvider` and you approved it because the tests were green.

An LLM doesn't sigh when it traces a call across eleven files, four dependency-injection containers and three layers of generic factory wrappers.

You do.

I've been writing software since 1991, through client-server, J2EE, SOA, cloud and now AI. In thirty-five years I have never seen a productivity multiplier like today's AI coding tools. Features that used to take a sprint now take an afternoon.

But over the past few months I've watched a quiet, expensive problem creep into AI-assisted codebases: **the code works, the tests pass, and two weeks later nobody wants to touch it.**

I call this **context debt**: the widening gap between the code in our repositories and what our engineers actually understand. It comes down to four chunks versus a million tokens.

The problem isn't bad syntax. It's a mismatch between what abstraction costs a machine and what it costs a human.

## Four chunks

Cognitive psychologist Nelson Cowan's research puts human working memory at roughly **four chunks** at a time. Every hop (interface, abstract base class, strategy factory, implementation) spends one of them. By the fourth file, you've forgotten why you opened the first.

That's why humans reason best *locally*: read a module top to bottom and know what it does, without reconstructing the story from a dozen open tabs.

A model with a huge context window has no four-chunk ceiling. It isn't flawless either (long contexts trip up models too), but here is the asymmetry that matters: **writing a layer costs the model nothing, and reading it costs you every single time.** The author never feels the pain, so nothing pushes back.

Abstraction was invented as a coping mechanism for human brains. Left unguided, AI turns it against us, producing layers it authors effortlessly and we simply can't hold in our heads.

## From technical debt to context debt

The data is starting to show what happens when unguided AI writes at full speed.

GitClear's *Maintainability Gap* report (June 2026) analyzed 623 million code changes from 2023 to 2026. Output rose about 25%. Duplicated code blocks rose **81%**, and code reuse fell by roughly **70%**. Instead of consolidating logic, unguided AI stacks fresh layers and re-creates helpers it never noticed were already there.

Reading is getting harder too. A new study, aptly titled *Feeling Easier, Working Harder*, measured real-time cognitive load while developers worked through Java code with and without AI help. With AI, objective workload went up **11.2%**, yet participants didn't perceive any extra effort. It was a small study of twenty students, so treat it as a signal rather than a verdict. But it's a signal every code reviewer will recognize.

AI hasn't removed engineering effort. It has moved it from *writing* code to *deciphering* it. That is context debt: it compounds like technical debt, but it lives in people's heads rather than in the code.

## Why classic advice backfires

Put "follow SOLID and keep it DRY" in a system prompt and an LLM will take you literally. Dangerously literally.

That 25-line rule becomes four interfaces, a factory builder and three single-use helper classes, because statistically that's what "enterprise code" looks like in its training data. John Ousterhout warned about exactly this in *A Philosophy of Software Design*: **shallow modules**, thin wrappers that multiply file counts without hiding any real complexity, raise cognitive load instead of lowering it.

Slowing down AI adoption isn't the answer. The gains are too real. Instead, the senior engineer's job is shifting from writing syntax to **authoring constraints** that force the AI to write for human brains.

## How we do it in Chenile

At [Ajapro Software](https://ajapros.com/?utm_source=vibecoder&utm_medium=blog&utm_campaign=four-chunks), we built the open-source [Chenile framework](https://chenile.org) around one conviction: *separate what a service does from how it is governed.* Business logic lives in plain Java. Authentication, multi-tenancy, retries, i18n and logging live outside it, in a governed interception pipeline.

When we brought Claude and Codex into our daily work, we knew an unguided agent would ignore that discipline and start inventing its own wrappers. So we codified our house rules and our code generator, JGen, into an open-source skill repository: [ajapros/chenile-claude-plugins](https://github.com/ajapros/chenile-claude-plugins).

- **Scaffold from blueprints, don't improvise.** The AI uses JGen templates for project structure instead of inventing boilerplate on the fly.
- **No single-use helper classes.** If only one class calls a method, it stays in that class, where a human can read it in place.
- **Honest module boundaries.** Each service is an `-api` module (the contract) and a `-service` module (a plain POJO implementation). Nothing in between.
- **Ask before adding layers.** The skills tell the AI to stop and ask the engineer before introducing a new layer of abstraction.

Sharp readers will notice that the `-api` module is a single-implementation interface, which is exactly what rule 3 below bans. The difference is that it's a published contract that other services and clients compile against. An interface that marks a real boundary earns its keep. One that wraps a class nobody else will ever see is just another hop.

## A starter rulebook for your own repos

You don't need to be writing Java microservices with Chenile to stop AI over-abstraction. Drop these rules into your `CLAUDE.md`, `.cursorrules` or `AGENTS.md`:

```markdown
# Human-First Architectural Guardrails

Optimize for human reading speed and local reasoning, not cleverness.

1. Rule of Three (WET over DRY): Never create a shared helper, base class,
   or generic abstraction for fewer than three concrete, existing use cases.
2. No Single-Use Helpers: Do not create a helper class or utility file for a
   method with only one caller. Keep it in the calling class.
3. No Premature Interfaces: Do not create a single-implementation interface
   or factory unless it marks a real boundary: a published API, a module
   seam, or a test seam I asked for.
4. Deep Modules over Shallow Wrappers: Keep cohesive logic visible in one
   place. Do not fragment a 40-line function into six micro-functions.
5. Max Nesting Depth of 2: Never nest conditionals or loops more than two
   levels deep. Use early returns to keep the happy path flat.
6. Max Indirection of 2 Hops: A reader must be able to trace a request from
   its entry point to the business logic by opening at most three files.
7. Ask Before Abstracting: Before introducing a new design pattern or layer,
   stop and explain why a plain function or switch statement won't do.
```

## Comprehension is the real bottleneck

When generating code is practically free, **human comprehension is the scarce resource.**

The teams that win with AI won't be the ones that generate the most lines per afternoon. They'll be the ones disciplined enough to constrain the machine, so every abstraction they ship is flat, intentional and readable by a human six months from now.

That opening line is also this week's gotcha, [strategy-factory-provider](/g/strategy-factory-provider/). Which of these rules would have saved you last sprint? Tell me in the comments.

*Chenile is built and supported by [Ajapro Software](https://ajapros.com/?utm_source=vibecoder&utm_medium=blog&utm_campaign=four-chunks). If your team wants help putting guardrails like these around its AI tooling, we'd love to talk.*

## Frequently asked questions

### What is context debt?

Context debt is the widening gap between the code in a repository and what the engineers who own it actually understand. It builds up when code is produced faster than people can read and absorb it, which is exactly what unguided AI coding tools do.

### How is context debt different from technical debt?

Technical debt lives in the code: shortcuts you know you took and can refactor later. Context debt lives in people's heads: the code may be perfectly clean, but nobody on the team can explain how it fits together. You pay it down by understanding, not by refactoring.

### Why does AI-generated code create context debt?

Writing an extra layer of abstraction costs a model nothing, while reading it costs a human one of roughly four chunks of working memory, every time. Unguided, the model keeps adding interfaces, factories and helpers that nobody asked for, and the team's understanding falls behind.

### How do you reduce context debt?

Constrain the AI to write for human readers: no single-use helpers, no premature interfaces, shallow nesting and at most two hops from entry point to business logic, and make it ask before adding a new layer. The starter rulebook above is a good place to begin.

*I write about this every fortnight in my LinkedIn newsletter, [Context Debt](/newsletter/).*

## References & further reading

- **GitClear research:** [The Maintainability Gap: AI Code Quality in 2026](https://gitclear.com/the_ai_code_quality_maintainability_gap). An analysis of 623 million code changes from 2023 to 2026, showing an 81% rise in duplicated code blocks and a roughly 70% drop in code reuse.
- **Cognitive load in AI-assisted code reading:** [Feeling Easier, Working Harder: Cognitive Load in AI-Assisted Code Comprehension](https://arxiv.org/abs/2611.12019). A controlled study of 20 novice developers in which AI assistance raised objective cognitive workload by 11.2%, while perceived workload stayed the same.
- **Governance and technical debt:** [Generative AI and Technical Debt in Software Development: Productivity Gains versus Code Quality and Security Risk](https://cspub-ijcisim.org/index.php/ijcisim/article/view/5434). Finds that AI-assisted code without good governance carries higher technical-debt and vulnerability density, and that governance maturity reduces both.
- **Working memory and software design:** [Code Quality in Agentic Software Engineering](https://gist.github.com/peterroelants/69029d4100a99e22dbb7df60a14c286b). An evidence-led report connecting Nelson Cowan's ~4-chunk working-memory limit to local reasoning in codebases.
- **Deep vs. shallow modules:** John Ousterhout, [Modular Design (CS 190 lecture notes)](https://web.stanford.edu/~ouster/cgi-bin/cs190-spring16/lecture.php?topic=modularDesign) and *A Philosophy of Software Design*.
- **Cognitive load in architecture:** Artem Zakirullin, [Cognitive Load Is What Matters](https://minds.md/zakirullin/cognitive).
- **Constraining AI systems:** [Flow State: Humans Enabling AI Systems to Program Themselves](https://arxiv.org/abs/2504.03771). Describes Pocketflow, a framework built on a deliberately minimal set of core abstractions for human-AI co-design.
- **Chenile framework and agent skills:** the [Chenile official site](https://chenile.org) and the open-source [Chenile Claude & Codex plugins repository](https://github.com/ajapros/chenile-claude-plugins).
