# Curriculum Builder — Example Plan

## Overview
An autonomous curriculum generation pipeline that takes a course topic and target audience, designs learning objectives, structures modules, creates lesson content with exercises, generates assessment quizzes, runs pedagogical peer review, and packages everything into a publishable course. Demonstrates AO as an education production system — no coding involved.

## Agents

| Agent | Model | Role |
|---|---|---|
| **instructional-designer** | `claude-opus-4-6` | Defines learning objectives, designs module structure, establishes pedagogical framework |
| **content-writer** | `claude-sonnet-4-6` | Creates detailed lesson content, explanations, examples, and exercises for each module |
| **quiz-generator** | `claude-haiku-4-5` | Generates assessment quizzes, practice problems, and answer keys aligned to learning objectives |
| **peer-reviewer** | `claude-sonnet-4-6` | Reviews curriculum for pedagogical quality, completeness, and coherence; verdicts: advance/rework |
| **course-packager** | `claude-haiku-4-5` | Compiles final course package with table of contents, metadata, and publishing-ready structure |

**Models used:** 3 different models (haiku, sonnet, opus) — variety across the pipeline.

## Phase Pipeline

```
define-objectives → design-modules → write-lessons → generate-quizzes → peer-review → package-course
                                         ↑                                    |
                                         └────────────────────────────────────┘  (rework loop on review failure)
```

### Phases

1. **define-objectives** (agent: instructional-designer)
   - Input: course topic and target audience from task description
   - Use sequential-thinking to analyze the subject domain
   - Define 5-8 course-level learning objectives (Bloom's taxonomy aligned)
   - Identify prerequisites and target competency level
   - Output: `output/learning-objectives.md`

2. **design-modules** (agent: instructional-designer)
   - Read learning objectives
   - Design 4-6 modules with logical progression
   - Each module has: title, description, specific learning outcomes, estimated duration
   - Map learning objectives to specific modules
   - Define sequencing rationale (why this order)
   - Output: `output/module-structure.md`

3. **write-lessons** (agent: content-writer)
   - Read module structure and learning objectives
   - Read config/course-config.yaml for tone, depth, and formatting preferences
   - Write detailed lesson content for each module:
     - Key concepts with clear explanations
     - Real-world examples and analogies
     - Hands-on exercises (2-3 per module)
     - Summary and key takeaways
   - If peer-review-feedback.md exists, address all feedback
   - Output: `output/lessons/module-N.md` (one per module)

4. **generate-quizzes** (agent: quiz-generator)
   - Read lessons and learning objectives
   - Generate per-module quizzes:
     - 5-8 questions per module (mix of multiple choice, short answer, scenario-based)
     - Questions mapped to specific learning objectives
     - Answer key with explanations
   - Generate a comprehensive final assessment
   - Output: `output/quizzes/module-N-quiz.md`, `output/quizzes/final-assessment.md`

5. **peer-review** (agent: peer-reviewer) — DECISION CONTRACT
   - Read all content against learning objectives and module structure
   - Evaluate:
     - Pedagogical soundness: Do lessons teach what objectives promise?
     - Bloom's alignment: Are assessments at the right cognitive level?
     - Completeness: Are there gaps in coverage?
     - Coherence: Does content flow logically between modules?
     - Engagement: Are examples relatable? Are exercises practical?
   - Verdict: `advance` (ready to package) or `rework` (with specific feedback in `output/peer-review-feedback.md`)
   - Max 3 rework attempts before advancing

6. **package-course** (agent: course-packager)
   - Compile all materials into a structured course package
   - Generate: table of contents, course metadata, instructor guide outline
   - Output: `output/course-package/` directory with all final files

## Workflow Routing

```yaml
# generate-curriculum workflow
phases:
  - define-objectives
  - design-modules
  - write-lessons
  - generate-quizzes
  - peer-review:
      on_verdict:
        rework:
          target: write-lessons    # content writer revises using reviewer feedback
        advance:
          target: package-course
      max_rework_attempts: 3
  - package-course
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write all curriculum files |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for instructional design and pedagogical review |

## Supporting Files

- `config/course-config.yaml` — Course settings (target audience, difficulty level, tone, duration targets)
- `config/pedagogy-guide.md` — Pedagogical standards and instructional design principles
- `templates/lesson-template.md` — Markdown template for lesson files
- `templates/quiz-template.md` — Markdown template for quiz files
- `output/` — Directory where all generated content lives

## AO Features Demonstrated

1. **Multi-agent pipeline** — 5 agents with distinct pedagogical roles
2. **Phase routing / rework loop** — Peer review sends back to lesson writing on failure
3. **Decision contracts** — Reviewer uses structured verdict (advance/rework)
4. **Output contracts** — Structured curriculum output mapped to learning objectives
5. **Sequential-thinking MCP** — Used for instructional design and pedagogical review
6. **Multi-model routing** — opus for design (complex reasoning), sonnet for content/review, haiku for quizzes/packaging
7. **Filesystem MCP** — All content read/write through MCP server

## Schedule

```yaml
# On-demand — no scheduled generation (courses are created per-request)
```

## README Outline

1. One-line description
2. What it does (paragraph)
3. Workflow diagram (ASCII)
4. Quick start instructions
5. Agents table
6. AO features demonstrated
7. Directory structure
8. Configuration
9. Sample output
10. Requirements
