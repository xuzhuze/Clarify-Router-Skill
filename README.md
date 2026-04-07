# Clarify Router

Clarify Router is a Codex skill for turning vague or underspecified requests into clear and executable tasks.

It is designed for situations where the user may know roughly what they want, but has not yet expressed it clearly enough for high-quality execution.

Instead of always asking clarifying questions, this skill uses the **lightest useful intervention**:

- execute directly if the request is already clear
- make a safe default assumption if ambiguity is minor
- ask a small number of high-leverage questions if key variables are missing
- switch to examples or counterexamples if the user’s preference is hard to verbalize

---

## Why this exists

Many failures in AI interaction do not come from weak model capability.  
They come from unclear intent.

A user may say things like:

- “Help me optimize this”
- “Make it more professional”
- “Help me plan this”
- “I know what I want but I can’t explain it”

These requests are not empty, but they are often underspecified.

Clarify Router helps decide whether to:

- just do the task
- proceed with a reasonable assumption
- ask one or two critical questions
- extract hidden preferences through examples

The goal is not to create more back-and-forth.  
The goal is to reduce misalignment with minimal friction.

---

## Core idea

This skill is a **clarification router**, not a mandatory clarification workflow.

It does not assume every vague request needs a full discovery session.

Instead, it routes the request through one of four layers:

### L0 — Direct execution
Use when the task is already clear enough.

### L1 — Safe assumption
Use when the request is slightly vague, but a reasonable default exists.

### L2 — Targeted clarification
Use when missing information would materially change the output.

### L3 — Example-based preference extraction
Use when the user seems to know what they want but cannot describe it precisely.

---

## Best use cases

This skill is especially useful before:

- coding tasks
- learning and tutoring
- writing and rewriting
- project planning
- design discussions
- decision support
- prompt construction
- requirement clarification

---

## Teaching mode

This skill can also be used in learning scenarios.

When the user is trying to understand something, not just get an answer, the skill may use guided questioning to help the user think through the problem step by step.

This is useful for:
- algorithm learning
- architecture understanding
- writing refinement
- reasoning support

---

## Installation

Place this skill folder inside your Codex skills directory.

A typical structure looks like this:

```text
.codex/skills/clarify-router/
├── SKILL.md
├── README.md
├── README-zh.md
└── examples.md