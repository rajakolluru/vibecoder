---
title: The Mythical Agent-Month
slug: mythical-agent-month
date: 2026-12-14
summary: Fred Brooks warned us in 1975 that adding people to a late project makes it later. AI agents have repealed the "later" part. The rest of Brooks's law is alive and well, and it is writing code in your repo.
keywords: Brooks's law, The Mythical Man-Month, AI agents, vibe coding, conceptual integrity, context debt
---

In 1975, Fred Brooks wrote *The Mythical Man-Month*, and gave our industry the one law that every project manager learns the hard way: "Adding manpower to a late software project makes it later."

His reasoning still holds up fifty years later. New people need time to learn the system before they are useful. The people who already know it have to stop and teach them. And every new person adds communication paths: a team of *n* has *n(n-1)/2* of them, so five people have ten conversations to keep in sync and fifteen people have a hundred and five. Brooks also had the most quoted analogy in software: a baby takes nine months no matter how many women you assign to the job.

## What actually happens on a bleeding project

I have been on enough rescue missions in the last thirty-five years to have watched Brooks's law play out live. A project is late, the client is unhappy, and the answer from above is the obvious one: more developers.

Here's the part that people outside the trenches don't see. The output *does* go up. There are more commits, more pull requests, more tickets moved to done. The dashboard looks great for about a month.

The quality is what suffers. The new developers never got the chance to learn the context, and nobody had time to tell them what everybody else was doing. So you get three symptoms, every single time:

- **Duplication.** Each newcomer writes their own date formatter, their own retry wrapper, their own validation helper, because they had no idea one already existed two packages away.
- **Terminology drift.** One module calls it a `Customer`, the next a `Client`, a third an `Account`, and the database quietly calls it a `Party`. Nobody had time to agree on the words, so the code can't agree either.
- **Pattern incoherence.** Errors are handled three different ways. Some services return nulls, some throw, some wrap everything in a result object. Each choice is defensible. Together they are a mess.

Brooks had a name for what is lost here: **conceptual integrity**. He argued it was the most important consideration in system design, that a system should look as if one mind designed it, even when many hands built it. Throwing people at a late project is the fastest way I know to destroy it.

## Your agents are the ultimate late hires

Now look at how many of us vibe code today. We open three or four agent sessions in parallel to get a feature over the line. Or we work with one agent across dozens of sessions over a few weeks.

Every one of those sessions is a new hire on their first day. And unlike a human, they never get a second day. Whatever they learned about your codebase evaporates when the session ends.

So we get exactly the symptoms of the bleeding project, only faster. The agent in session twelve writes a fourth date formatter because it never saw the three from sessions two, five and nine. One agent names the thing an `Order` and another a `Purchase`. One follows the error-handling pattern you settled on last week; the other invents its own, perfectly reasonable one.

Here is the twist, though. With humans, the communication overhead Brooks described is a cost, but it is also a brake. When people have to talk to each other, they slow down, and some of that talking is precisely where the shared vocabulary gets built. Agents have no such overhead. They don't attend standups. They don't bump into each other at the coffee machine. They just write.

**AI has repealed the "later" part of Brooks's law. Your late project now gets incoherent faster instead.** That's the same thing I have been calling [context debt](/blog/four-chunks-vs-a-million-tokens/): the code grows faster than anyone's understanding of it.

## What helps, for people and agents alike

The good news is that the remedies are the same ones that work for human teams. We just have to apply them deliberately, because an agent will never go looking for them on its own.

1. **Write the onboarding doc, and make every agent read it.** A `CLAUDE.md` or `AGENTS.md` with your conventions, your error-handling pattern and the helpers that already exist. It is the day-one briefing that every new hire deserved and rarely got.
2. **Keep a glossary.** Eric Evans called it the *ubiquitous language* in Domain-Driven Design. If the glossary says `Customer`, the agent should never write `Client`. This one file prevents more drift than any code review.
3. **Have one owner of conceptual integrity.** Brooks proposed the *surgical team*: one chief designer, with everyone else in support. With agents, that surgeon is you. Agents can write the code, but one human has to own the shape of the system.
4. **Partition the work along real seams.** Don't let two agents edit the same module at the same time, any more than you would let two developers rewrite the same class in parallel.
5. **Review for coherence, not just correctness.** Green tests tell you the code works. They don't tell you it's the fifth implementation of the same thing. Before you accept a new helper, ask whether one already exists.

Brooks also wrote, a decade after the book, that there is "no silver bullet" for software productivity. AI agents are the closest thing to one that I have seen in my career. But they're a bullet that fires in whatever direction you happen to be facing. Point them at a coherent system and they will make it bigger and better. Point a crowd of them at a bleeding project with no shared context, and they will do what crowds have always done.

This post comes with its own gotcha: [four agents, four names](/g/four-agents-four-names/). Have you seen this happen on your team, human or otherwise? Tell me in the comments.
