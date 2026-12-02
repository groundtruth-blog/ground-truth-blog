---
layout: post
title: "Your agent guesses where your spec stops"
description: >-
  What spec-driven development changes when an AI agent writes the code, how the Spec Kit
  pipeline works as of v1.4.4, which of its gates earn their time, and where the method
  costs more than it returns.
author: "Teramind Team"
pillar: AI-native dev workflow
image: /assets/img/sdd-cover.png
tags: [spec-driven-development, spec-kit, ai-agents, claude-code, workflow]
faq:
  - q: "What is spec-driven development?"
    a: >-
      A way of working with coding agents where a written specification in the repository is
      the source of truth and the code is derived from it. The spec says what to build and
      why, a plan says how, a task list breaks the plan down, and the agent implements the
      tasks. When the behaviour has to change, you change the spec first.
  - q: "Is spec-driven development just waterfall again?"
    a: >-
      It has the same documents and a different cost. In waterfall a person spent days
      writing a spec that went stale and was rarely read. Here the agent drafts the spec in
      minutes from a short description, a person corrects it, and every later step reads it.
      The loop runs per feature, so one pass covers hours or days of work.
  - q: "What does /speckit-clarify do?"
    a: >-
      It reads the feature spec, finds the underspecified areas and asks up to five targeted
      questions, one at a time. Each question is multiple choice or takes an answer of five
      words or fewer. The answers are written back into the spec before any planning starts.
  - q: "Do I have to write specs for my whole existing codebase first?"
    a: >-
      No. Spec Kit's guide for existing projects says to initialise the repository in place
      with `specify init --here --force --integration <key>`, record the rules that matter
      in a constitution, and run the workflow for the next bounded change. Initialisation
      does not infer specifications for existing behaviour.
  - q: "Should a small bug fix go through the full spec workflow?"
    a: >-
      No. Spec Kit ships bug fixing as a separate process with three steps: assess the cause,
      fix it, and test that the original symptom is gone. The full specification workflow is
      meant for features.
  - q: "Does a spec replace CLAUDE.md, skills and hooks?"
    a: >-
      No. Agent configuration tunes how the agent works. A spec states what it builds and
      why. Teams that use both run the spec workflow inside an agent that still has its own
      rules, subagents and hooks.
---

Most stories about an AI agent "going off the rails" have the same middle. The prompt was four sentences long. The feature needed forty decisions. The agent made the other thirty-six on its own, and it did not say which ones.

Under-specification is the main reason an agent ends up in the wrong place. The model was not being stupid. The human stopped talking, and the model guessed the rest.

Spec-driven development (SDD) is the practice built on that observation. We describe it here through one open-source toolkit, [GitHub's Spec Kit](https://github.com/github/spec-kit), and we checked every mechanical claim against its v1.4.4 release from 23 November 2026. The tool moves quickly, and two of the usual complaints about the method now have an official answer.

This is a reading of the method and of the templates, not a report from our own rollout. Where we quote behaviour, it comes from the command templates in the repository.

## What changes

In a chat-driven workflow the specification is the prompt, and it dies with the session. In SDD the specification is a file in the repository, and the code is derived from it.

<figure>
  <img src="{{ '/assets/img/sdd-where-the-spec-lives.svg' | relative_url }}" alt="Two workflows side by side. Chat-driven: a four-sentence prompt goes to the agent, the agent fills the gaps by guessing and the guesses are not written down, so the code is the only record of what was decided; the prompt dies with the session. Spec-driven: the constitution, spec.md, plan.md and tasks.md live in the repository, the agent reads them, and the code is derived from them; a change in behaviour starts with an edit to spec.md.">
  <figcaption>Where the decisions are written down. On the left, only in the code. On the right, in files that outlive the session.</figcaption>
</figure>

Spec Kit splits that into four artifacts:

| Artifact | Answers | Lives |
|---|---|---|
| Constitution | What the agent may never violate: stack, testing standards, architectural limits | once per project |
| `spec.md` | What to build and why: user scenarios and acceptance criteria, no implementation detail | per feature, under `specs/` |
| `plan.md` | How: technical decisions, checked against the constitution | per feature |
| `tasks.md` | The plan as a dependency-ordered list of executable tasks | per feature |

Engineers who lived through 2010 will recognise the documents and wince. But people did not run from specs, they ran from specs that humans wrote and nobody read afterwards. Here the agent drafts the spec in minutes, and every later step reads it.

## The pipeline as it ships today

<figure>
  <img src="{{ '/assets/img/sdd-pipeline.svg' | relative_url }}" alt="The Spec Kit pipeline in nine steps: constitution (once per project), specify, clarify, plan, checklist, tasks, analyze, implement, converge. Clarify, checklist, analyze and converge are marked as quality gates. Converge loops back to implement while it finds gaps and exits to review when it reports Converged.">
  <figcaption>The full path in Spec Kit v1.4.4. The green steps are gates: they produce questions and findings, not code.</figcaption>
</figure>

The documented full path has nine steps. Each is a command you run in the agent's chat, one at a time, reading the result before the next:

```text
/speckit-constitution   once per project
/speckit-specify        describe what and why
/speckit-clarify        gate: resolve ambiguities
/speckit-plan           choose the stack and the design
/speckit-checklist      gate: review the requirements
/speckit-tasks          break the plan down
/speckit-analyze        gate: check the artifacts against each other
/speckit-implement      the agent writes the code
/speckit-converge       gate: check the code against the spec
```

Three details that older write-ups get wrong, because the tool changed under them:

- **The command syntax depends on the agent.** Earlier articles show `/speckit.specify`. The current docs show `/speckit-specify` for GitHub Copilot's skills mode and point to a per-agent table for the rest. Spec Kit documents integrations for about forty coding agents.
- **There is a shorter path.** For small features the docs drop the three pre-implementation gates: specify, plan, tasks, implement, converge.
- **Converge is new.** Earlier descriptions of the pipeline end at implement. The current one ends with a step that checks what was built.

## The gates are the method

Without the gates this pipeline is waterfall with a faster typist. Read the four gate templates and the design becomes clear: each one is built so that the agent cannot quietly paper over a gap.

**Clarify asks at most five questions.** The template caps the session at five, asks them one at a time, and requires each to be answerable by picking one of two to five options or in five words or fewer. The answers are written back into the spec. A separate limit applies earlier: when the agent drafts the spec, it may leave at most three `[NEEDS CLARIFICATION]` markers. Everything else it must decide and write down, where you can see it.

<figure>
  <img src="{{ '/assets/img/sdd-clarify-question.svg' | relative_url }}" alt="One clarification question in the format the template prescribes. Question: How long should a deleted project stay recoverable? Why it matters: it decides whether delete needs a retention job and an undo path. Recommended: Option B. A table of options: A, not recoverable; B, recoverable for 30 days, then purged; C, recoverable until an administrator purges it; Short, provide a different short answer of five words or fewer. A closing line says you can reply with the option letter, accept the recommendation, or give your own short answer.">
  <figcaption>The shape of one clarify question: a full question, why it matters, a recommendation, a table of options. The format is the template's. The example content is ours, and the tool was not run to produce it.</figcaption>
</figure>

**Checklist reviews the requirements, not the code.** The docs call it "unit tests for your requirements". A reviewer ticks the items, and implement asks before proceeding if any are unticked.

**Analyze is strictly read-only.** It reports conflicts, gaps and ambiguities across the spec, the plan and the tasks. It may not modify a file. Any conflict with the constitution is rated critical automatically, and the template says the fix is to change the spec, plan or tasks, not to reinterpret the principle.

**Converge closes the loop.** It reads the spec, plan and tasks as the only statement of intent, assesses the current code against them, and appends each unmet requirement to `tasks.md` as a new task. That append is its only write. You run implement again, then converge again, until it reports `Converged`.

<figure>
  <img src="{{ '/assets/img/sdd-converge-template.png' | relative_url }}" alt="GitHub view of spec-kit/templates/commands/converge.md, lines 60 to 82. Lines 73 to 82 are highlighted: APPEND-ONLY, NEVER REWRITE. The command's only write is appending a new Phase N: Convergence section to tasks.md. It must not modify spec.md or plan.md, must not rewrite, renumber, reorder or delete any existing task, and must not modify, create or delete any application code.">
  <figcaption>The constraint in the converge template itself. Screenshot of github/spec-kit, main branch, 2026-11-25.</figcaption>
</figure>

In one of our internal engineering AMAs we named the cost that AI moves, without removing, the **verification tax**: code arrives faster, and the time comes back as debugging, integration and verification. These four steps are where SDD collects that tax, on purpose and early. Clarify takes minutes. Finding the same gap at the demo takes a sprint.

This is also the main value of the method. SDD shows you that you do not know what you are building. The agent asks five questions and you cannot answer one of them.

## A spec does not replace agent configuration

A fair question from anyone who has invested in `CLAUDE.md`, skills, subagents and hooks: is this the same thing with a new name?

It is the other half. Agent configuration tunes **how** the agent works. A spec states **what** it builds and why. The implement step runs inside an agent that keeps its own setup. Three practical differences separate the two:

1. **Lifetime.** Behaviour rules go stale when the tool changes. A description of the product does not.
2. **Portability.** A spec is plain Markdown that any supported agent reads. Skills and hooks belong to one tool.
3. **Reviewability.** A spec can go to a product owner, a customer or a grooming session. A skill file has no product content to discuss.

## How big is one spec

Spec Kit does not answer this, and the answer decides whether the method works. A usable rule:

- smaller than an epic, so the whole specify-to-implement loop fits without the agent losing context;
- larger than a story, so it describes a complete behaviour;
- **something you can accept as one working slice and roll back in one move.**

For more than one feature you need a layer Spec Kit does not have: a roadmap above the specs, split into stages, each stage split into specs. With that in place, several specs can go into a queue and the agent can work through them unattended. Note what makes that safe: every spec in the batch has already been through clarify and analyze.

<figure>
  <img src="{{ '/assets/img/sdd-spec-size.svg' | relative_url }}" alt="Top: a roadmap is split into stages and each stage into specs; each spec runs one loop from specify to converge. The roadmap is marked as a homemade layer that no gate checks. Bottom: a scale from story to epic. A story is too small, one step of a behaviour. An epic is too large, the agent loses context. A spec sits between them: a complete behaviour that fits one loop, accepted as one working slice and rolled back in one move.">
  <figcaption>The sizing rule and the roadmap layer. The red box is the part no gate checks.</figcaption>
</figure>

## Where it costs more than it returns

**Small changes.** A three-line fix does not justify nine steps. Spec Kit now agrees. Bug fixing ships as a separate process with three steps: assess the cause, fix, test that the original symptom is gone. Its final verdict is `verified`, `partial` or `failed`.

**Existing codebases.** Brownfield is harder than greenfield, because there is no spec to start from and reconstructing one from code is its own project. The current guide for existing projects takes a different route: do not reconstruct. Initialise in place, capture the rules that matter in the constitution, and use the workflow for the next bounded change.

```bash
specify init --here --force --integration <key>
```

The guide is explicit that initialisation does not rewrite the application or infer specifications for existing behaviour. Commit first: `--force` may replace files at paths the tool manages.

**Errors move upstream.** When the roadmap is wrong, a batch fails consistently. Every spec in it drifts in the same direction, and each of them passes its gates. The price of a mistake moves up the chain. The roadmap layer is homemade, so no gate checks it. Only a person does.

**Someone still has to read.** This is our addition. The old failure was specs that nobody read. An agent can now produce a spec, a plan and a task list faster than a person can review them. If the team approves those files unread, it has automated the old failure. The gates help only when a person answers the questions and reads the findings.

## What it will not fix

The second half of that AMA was the uncomfortable part: AI amplifies the conditions a team already has. A good process gets faster. A broken one gets faster at being broken.

SDD sits inside that rule. It gives a team that can state acceptance criteria a place to put them, and a set of checks that use them. It gives a team that cannot agree on what it is building a fast, visible way to find that out. It will not produce the agreement.

## The cheat sheet

| Situation | Path | Why |
|---|---|---|
| Three-line fix, known cause | no spec, or the bug-fix process | the ritual costs more than the change |
| Small feature, one clear behaviour | shorter path: specify, plan, tasks, implement, converge | converge still checks the result |
| Production feature | full path with clarify, checklist and analyze | every gap found before implement is cheaper |
| Existing codebase | `specify init --here`, a constitution, then the next bounded change | no spec reconstruction needed |
| Several features in a row | a roadmap above the specs, reviewed by a person | no gate checks the roadmap for you |

If you try one thing, run clarify on the next feature before anyone writes code, and count how many of the five questions your team can answer without a meeting.
