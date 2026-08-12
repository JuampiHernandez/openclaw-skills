---
name: grok-4-6
description: Use when prompting, evaluating, or working with Grok 4.6 for coding, browser QA, visual work, knowledge work, or long-running agent tasks. Gives concise guidance on short prompts, done criteria, verification loops, and when the model needs steering.
---

# How to Use Grok 4.6

Grok 4.6 works best as a fast, collaborative model with good taste. Keep prompts short when taste can fill in the gaps, write details only when details matter, and define what done means.

## Default Pattern

Use this shape for most tasks:

```text
<short task>
<one clear preference>
Verify the function and design after implementation, and keep iterating and verifying until it is production ready.
```

Example:

```text
Build a polished Sheets/Excel-style app in Next.js with an AI chat that can analyze the sheet.
Use the Cursor SDK for all AI features.
Preload a realistic sample workbook so it looks good immediately.
Verify the function and design after implementation, and keep iterating and verifying until it is production ready.
```

## Prompting Rules

- Prefer short prompts when the goal has room for taste and product judgment.
- Use long prompts only when exact requirements matter: workflows, shortcuts, toolbar items, formulas, edge cases, copy, data shape, or API contracts.
- Add acceptance criteria instead of motivational phrasing. "Work hard" and similar phrases do not materially help.
- Say what done means. Otherwise Grok 4.6 will choose its own finish line.
- For vague design requests, ask it to inspect the current output first, list what is wrong, then fix only those things.

## Verification Is the Lever

Make verification explicit. The highest-leverage instruction is:

```text
Verify the function and design after implementation, and keep iterating and verifying until it is production ready.
```

For UI work, require real browser use:

```text
Run the app, open it in the browser, click through the main user paths, capture screenshots, compare them to the intended design, and fix what breaks.
```

For code-heavy work, require real execution:

```text
Run the relevant tests, lint, typecheck, and at least one end-to-end path. Do not rely on a completion summary without runtime evidence.
```

For visual work, require a screenshot loop:

```text
Capture the current frame, list the visible issues, then fix only those issues. Repeat until the frame matches the goal.
```

## Where Grok 4.6 Is Strong

- Interactive coding where the human reviews small steps synchronously.
- Long sessions inside real repositories.
- Browser navigation and click-through tasks with no clean API.
- Functional and visual QA on running apps.
- Knowledge work where structure and hierarchy matter, such as reports, launch posts, and decks.
- Product-polish tasks where "good taste" is useful and the model can inspect the result.

## Where It Needs Steering

- Motion, video, 3D, physics, and final polish need references and inspection loops.
- One screenshot is not enough for time-based output. Ask for captured frames across the sequence.
- 3D and physics need observable checks, not only code review.
- If the output is judged by how it looks, provide a reference image, screenshot target, or concrete visual criteria.
- If a summary says something is finished, ask to run it and show evidence before trusting it.

## Communication Style

Ask Grok 4.6 for dense, useful updates:

```text
Keep updates brief and information-dense. Stay quiet for small edits. Narrate only when touching many files, changing direction, or finding a blocker.
```

Good updates say what changed, what was verified, and what remains uncertain. Avoid updates that only restate the task.

## Sync vs Async Use

Use synchronous prompting when quality matters and the next decision depends on seeing the result:

1. Ask for a small step.
2. Inspect the result.
3. Add one preference or correction.
4. Continue in the same session.

Use async work when the done criteria are clear, verification can be automated, and reviewing a larger diff later is acceptable.

## Fast Checklist

Before sending a Grok 4.6 task, include:

- The task in one or two sentences.
- One clear taste or product preference.
- Concrete done criteria.
- The verification loop it should run.
- Any reference images, screenshots, specs, or examples needed to judge the result.

Do not add generic pressure. Add observable completion criteria.

## Source Notes

This guidance is adapted from Erik Zakariasson's "Grok 4.6 - A field guide": short prompts work well when paired with clear preferences, verification changes outcomes more than prompt length, and Grok 4.6 performs best when it can inspect its own work.
