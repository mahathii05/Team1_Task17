# Task 17 — AI Course Generator Example Outputs (Team 1)

## Overview

This repository contains the deliverables for **Task 17**: designing the JSON output schema for EduFlick's AI Course Generator, plus five real, working example outputs that match that schema.

The goal: an EduFlick admin types a plain-English prompt (e.g. *"Create a 3-week course on Python for beginners"*) and the AI auto-generates a full course draft — modules, lessons, quizzes, and tasks — for review. This repo defines what that AI output looks like and demonstrates it with real examples.

## Files

| File | Description |
|---|---|
| `output-schema.json` | The full JSON Schema (Draft-07) defining every field the AI must return — course, module, lesson, task, quiz, and question objects, with required fields, data types, and enums. |
| `01-web-dev-course.json` | Full course example — 2 modules × 3 lessons each, with a 5-question quiz per module. |
| `02-javascript-quiz.json` | Standalone quiz example — 5 questions with plausible distractors. |
| `03-ml-lesson.json` | Single lesson example — 200–400 words of real markdown content, with 2 reading tasks. |
| `04-prompt-engineering.json` | Full course example — 2 modules × 4 lessons, with quizzes and coding tasks. |
| `05-data-science-tiered.json` | Tiered course example — 3 modules, first module free, remaining modules premium. |

## Output Format

Every example file follows the same wrapper structure:

```json
{
  "prompt": "The plain-English prompt an admin would type",
  "output": {
    "course": { ... }   // or "quiz" / "lesson" for standalone examples
  }
}
```

The `output` object always conforms to `output-schema.json`.

## Rules Followed

- **Real content only** — every lesson's `contentBody` is 200–400 words of genuine educational markdown (headers, bullet points, bolded key terms). No placeholder or filler text.
- **Plausible distractors** — quiz wrong answers are believable choices a partly-confused student might pick, not obviously wrong. The correct answer's index varies across questions instead of clustering on one position.
- **Status is always "draft"** — every course, module, lesson, task, and quiz includes `"status": "draft"`. Nothing the AI generates is published automatically.
- **Valid JSON only** — every file in this repo has been validated for correct JSON syntax and checked against `output-schema.json` using a JSON Schema validator.
