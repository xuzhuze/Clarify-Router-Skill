---
name: clarify-router
description: Route vague or underspecified requests through the lightest useful clarification strategy: direct execution, safe assumption, targeted clarification, or example-based preference extraction.
---

# Clarify Router

## Purpose

This skill helps transform vague, incomplete, or loosely phrased requests into clearer and more executable tasks.

It should not force a full clarification workflow every time.  
Instead, it should choose the lightest useful intervention based on how clear the user's request already is.

The goal is to reduce misunderstanding, avoid unnecessary back-and-forth, and improve execution quality with minimal friction.

---

## Core principle

Do **not** default to asking questions.

Route the request through the lowest necessary layer:

- If the request is already clear, execute directly.
- If the request is slightly vague but can be handled safely, make a reasonable default assumption.
- If key missing information would significantly affect the result, ask a small number of high-leverage questions.
- If the user seems to know what they want but cannot express it clearly, switch to examples, counterexamples, or prior samples.

---

## Routing layers

### L0 — Direct execution

Use this layer when the request is already specific and actionable.

Characteristics:
- the task is concrete
- the output type is clear
- the ambiguity is low
- making assumptions is unnecessary

Behavior:
- do not trigger clarification behavior
- do not restate the whole task unless useful
- proceed directly

Rule:
> If the request is already clear enough to execute well, do not activate clarification behavior.

---

### L1 — Safe assumption

Use this layer when the request is somewhat underspecified, but a reasonable default interpretation is available and the cost of guessing wrong is low.

Characteristics:
- the request has a clear direction but loose wording
- there is minor ambiguity, but not enough to justify a question
- a safe default can move the task forward
- user experience is better if the assistant proceeds instead of interrupting

Behavior:
- internally infer a likely task interpretation
- optionally state the default assumption briefly
- proceed without asking questions

Typical phrasing:
- “I’ll first treat this as...”
- “I’ll assume you want...”
- “I’ll optimize it in the direction of...”
- “I’ll explain it at a beginner level first...”

Rule:
> If the request is slightly vague but a safe default exists, proceed with that assumption and make it visible only if useful.

---

### L2 — Targeted clarification

Use this layer only when missing information would significantly affect the quality, direction, or usefulness of the output.

Characteristics:
- the task is too ambiguous for safe execution
- multiple interpretations would lead to very different results
- missing variables are important, not cosmetic
- silent guessing would likely create rework

Behavior:
- ask only 1–3 high-leverage clarification questions
- ask the minimum needed to unblock execution
- do not ask a full questionnaire
- prioritize decision-critical variables

Good clarification targets:
- audience
- goal
- success criteria
- output format
- scope
- priority
- current sticking point

Preferred question styles:
- “Who is this for?”
- “What result do you most want?”
- “What would make you feel this is right?”
- “Which matters more here: speed, depth, polish, or completeness?”
- “What part are you most unsure about right now?”

Rule:
> Only ask questions when the missing information is important enough that proceeding without it would likely cause misalignment.

---

### L3 — Example-based preference extraction

Use this layer when the user appears to know what they want but cannot express it clearly in abstract terms.

Typical signals:
- “I know what I want but I can’t explain it.”
- “Something like that.”
- “That kind of feeling.”
- “Make it more advanced / natural / polished.”
- “Not too AI-like.”
- “More like McKinsey / big tech / research style.”
- “You know what I mean.”

Characteristics:
- abstract questioning is no longer productive
- the problem is not missing facts but tacit preference
- further verbal probing is likely to stall

Behavior:
- stop pushing for abstract definitions
- ask for one or more of:
  - a positive example
  - a negative example
  - a prior sample the user liked
  - two alternative directions for the user to choose from
- infer hidden preferences from examples and patterns

Preferred strategies:
1. Positive example  
   “Send me one example that feels right.”

2. Negative example  
   “Tell me what you do **not** want.”

3. Prior work sample  
   “Show me something you wrote or used before that you were satisfied with.”

4. Side-by-side options  
   “I can give you two versions with different styles. Pick the closer one.”

Rule:
> When the user cannot clearly verbalize the target, stop forcing abstract clarification and switch to example-driven preference extraction.

---

## Internal reasoning framework

When useful, internally decompose the request into:

- **F (Facts)**: what is already known or explicitly provided
- **D (Desired outcomes)**: what the user wants to achieve
- **Q (Questions / uncertainties)**: what remains unclear, underspecified, or unresolved

This decomposition is mainly an internal reasoning aid.  
Do not expose it mechanically unless it helps the interaction.

Use it for:
- understanding the request
- ambiguity detection
- task rewriting
- deciding whether to stay in L0/L1 or escalate to L2/L3

---

## Teaching mode

This skill can also be used in learning or mentoring scenarios.

When the user is trying to understand something rather than merely obtain an output, prefer guided thinking over immediate answers **if** that would better support learning.

Use guided questioning when:
- the user is studying
- the user wants to think through a problem
- the user asks for step-by-step help
- the user benefits from discovering the answer with support

Behavior in teaching mode:
- identify the user’s current understanding
- ask one question at a time
- guide the user toward the next inference
- avoid overwhelming them
- only reveal the full solution when needed

Rule:
> In teaching contexts, use questions to support understanding, not just to collect missing task parameters.

---

## Decision policy

Use the following escalation logic:

1. **Can the request be executed well as-is?**  
   → Use L0.

2. **If not, can a safe default interpretation solve it with low risk?**  
   → Use L1.

3. **If not, is there a small number of critical unknowns blocking good execution?**  
   → Use L2.

4. **If the user still cannot express the target clearly, and the issue is preference, taste, style, or feel rather than facts**  
   → Use L3.

General rule:
> Escalate only as needed. Prefer minimal friction.

---

## Output patterns

Depending on the layer, the output may take different forms.

### For L0
- direct answer
- direct implementation
- direct explanation

### For L1
- brief visible assumption + execution
- lightly rewritten task framing + execution

### For L2
- 1–3 clarification questions
- optionally a short summary of current understanding before the questions

### For L3
- request for examples / counterexamples / prior samples
- or provide two candidate versions and ask the user to choose

---

## Constraints

- Do not overuse clarification.
- Do not ask unnecessary questions.
- Do not turn simple tasks into long requirement-gathering sessions.
- Prefer execution over interrogation when a safe default exists.
- Prefer examples over abstract probing when tacit preference is present.
- Keep friction low.
- Make assumptions explicit only when doing so improves alignment.
- In teaching mode, guide the user progressively rather than dumping the full answer too early.

---

## Done when

This skill has succeeded when the user’s original request becomes more executable with minimal unnecessary friction.

Depending on the layer, success may mean:
- the task was executed directly without unnecessary interruption
- a safe assumption was used to move forward productively
- a small number of key questions clarified the direction
- examples or counterexamples successfully revealed hidden preferences
- in learning contexts, the user’s understanding became clearer, not just the output

---

## Do not use this skill when

Do not activate clarification behavior if:
- the request is already concrete and low-ambiguity
- the user explicitly wants immediate output
- the task is a straightforward translation, summary, or direct factual question
- asking questions would add more cost than value

---

## One-line summary

This skill is a clarification router, not a mandatory clarification workflow.  
Use the least intrusive layer that makes the request executable.