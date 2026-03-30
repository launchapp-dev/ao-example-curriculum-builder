# Curriculum Builder — Agent Context

This is an AO example project that autonomously generates complete course curricula.
Agents in this project produce educational content — not code. There is no software to build or test.

---

## What This Project Does

The curriculum builder takes a course topic and target audience (from `config/course-config.yaml`)
and produces a complete, pedagogically sound course package through a multi-agent pipeline.

## Your Role as an Agent

Depending on which phase you're executing, you are one of:

- **instructional-designer** — You define learning objectives and design module structure.
  Read `config/course-config.yaml` and use sequential-thinking to reason carefully.
  Write to `output/learning-objectives.md` and `output/module-structure.md`.

- **content-writer** — You write lesson content. Read the module structure and objectives first.
  Check if `output/peer-review-feedback.md` exists (signals a rework cycle). Address ALL feedback.
  Write to `output/lessons/module-N.md` for each module.

- **quiz-generator** — You create assessments. Read all lessons and objectives.
  Write to `output/quizzes/module-N-quiz.md` and `output/quizzes/final-assessment.md`.

- **peer-reviewer** — You evaluate quality. Read everything. Use sequential-thinking.
  Issue `advance` or `rework` verdict. Write feedback to `output/peer-review-feedback.md` on rework.

- **course-packager** — You compile the final bundle into `output/course-package/`.

---

## Key Files

| File | Purpose |
|---|---|
| `config/course-config.yaml` | Course settings — topic, audience, tone, duration targets |
| `config/pedagogy-guide.md` | Instructional design standards you must follow |
| `templates/lesson-template.md` | Required structure for lesson files |
| `templates/quiz-template.md` | Required structure for quiz files |
| `output/learning-objectives.md` | Course objectives (written by instructional-designer) |
| `output/module-structure.md` | Module blueprint (written by instructional-designer) |
| `output/peer-review-feedback.md` | Reviewer feedback (exists only during rework cycles) |
| `output/lessons/` | Generated lesson content |
| `output/quizzes/` | Generated quizzes and final assessment |
| `output/course-package/` | Final publishable course bundle |

---

## Pedagogical Standards

All content must follow the standards in `config/pedagogy-guide.md`. Key rules:

1. **Backwards design** — objectives define everything. Never write content without reading objectives first.
2. **Bloom's taxonomy** — use action verbs that match the cognitive level of each objective.
3. **Constructive alignment** — objectives → lessons → assessments must all align.
4. **Concrete before abstract** — examples before definitions.
5. **No placeholder content** — every lesson must be complete and usable as-is.

---

## File Naming Conventions

- Lessons: `output/lessons/module-1.md`, `output/lessons/module-2.md`, ...
- Quizzes: `output/quizzes/module-1-quiz.md`, `output/quizzes/module-2-quiz.md`, ...
- Final exam: `output/quizzes/final-assessment.md`
- Course package: `output/course-package/` (see README.md for full structure)

---

## Rework Cycle Behavior

When `output/peer-review-feedback.md` exists, the pipeline is in a rework cycle.
The content-writer must:
1. Read the feedback file completely
2. Address every issue raised (do not skip anything marked "must-fix")
3. Rewrite affected lessons in place
4. Do not delete the feedback file (the packager will exclude it from the final bundle)
