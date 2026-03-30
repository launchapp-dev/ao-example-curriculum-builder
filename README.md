# Curriculum Builder

Autonomous curriculum generation pipeline — define learning objectives, design module structure, write lesson content, generate quizzes, run pedagogical peer review, and package a publishing-ready course.

---

## What It Does

The Curriculum Builder is an AO-powered education production system. Give it a course topic and target audience, and it generates a complete, pedagogically sound course package — no human authoring required.

The pipeline applies instructional design best practices (Bloom's taxonomy, backwards design, constructive alignment) and enforces quality through a peer review gate with a rework loop. The result is a structured course bundle ready for upload to any LMS or self-study use.

**Example output for "Data Analysis with Python":**
- 5 lesson modules (~1,500 words each)
- Per-module quizzes (6 questions each) + a 18-question final assessment
- Course metadata, table of contents, instructor guide, learner guide

---

## Workflow Diagram

```
┌──────────────────────┐
│   define-objectives  │  (instructional-designer / opus)
│  Bloom's taxonomy    │
│  learning objectives │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   design-modules     │  (instructional-designer / opus)
│  Module structure,   │
│  sequencing rationale│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐  ◄──────────────────────────────────┐
│    write-lessons     │  (content-writer / sonnet)           │
│  Lesson content,     │  Addresses peer-review-feedback.md   │
│  exercises per module│  if this is a rework cycle           │
└──────────┬───────────┘                                      │
           │                                                   │
           ▼                                                   │
┌──────────────────────┐                               [rework]│
│  generate-quizzes    │  (quiz-generator / haiku)            │
│  Per-module quizzes  │                                      │
│  + final assessment  │                                      │
└──────────┬───────────┘                                      │
           │                                                   │
           ▼                                                   │
┌──────────────────────┐                                      │
│     peer-review      │  (peer-reviewer / sonnet)            │
│  Pedagogical quality │──────────────────────────────────────┘
│  check (max 3x rework│
└──────────┬───────────┘
           │ [advance]
           ▼
┌──────────────────────┐
│   validate-output    │  (command phase — bash validation)
│  Checks all required │
│  files are present   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   package-course     │  (course-packager / haiku)
│  ToC, metadata,      │
│  instructor guide,   │
│  learner guide       │
└──────────────────────┘
```

---

## Quick Start

```bash
cd examples/curriculum-builder

# Edit the course config to specify your topic and audience
nano config/course-config.yaml

# Start the AO daemon and run the workflow
ao daemon start
ao queue enqueue \
  --title "Data Analysis with Python" \
  --description "Beginner course for business analysts moving from Excel to Python" \
  --workflow-ref generate-curriculum

# Watch progress
ao daemon stream --pretty
```

The completed course package will be in `output/course-package/`.

---

## Agents

| Agent | Model | Role |
|---|---|---|
| **instructional-designer** | `claude-opus-4-6` | Defines learning objectives using Bloom's taxonomy; designs module structure and sequencing rationale |
| **content-writer** | `claude-sonnet-4-6` | Writes lesson content with examples, real-world scenarios, and hands-on exercises per module |
| **quiz-generator** | `claude-haiku-4-5` | Generates per-module quizzes and a comprehensive final assessment with answer keys |
| **peer-reviewer** | `claude-sonnet-4-6` | Evaluates pedagogical quality, alignment, and coherence; issues advance/rework verdict |
| **course-packager** | `claude-haiku-4-5` | Assembles final course bundle with table of contents, metadata, and instructor/learner guides |

---

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 5 specialized agents with distinct pedagogical roles |
| **Phase routing / rework loop** | Peer review sends content writer back to revise on failure (max 3 attempts) |
| **Decision contracts** | `peer-review` phase uses `verdict` + `reasoning` output contract |
| **Command phase** | `validate-output` runs a bash script to verify all files are present |
| **Multi-model routing** | Opus for design (complex reasoning), Sonnet for writing/review, Haiku for generation/packaging |
| **Sequential-thinking MCP** | Instructional designer and peer reviewer use structured reasoning |
| **Filesystem MCP** | All content is read and written through the filesystem MCP server |
| **Post-success merge** | Workflow auto-creates a PR and merges on success |

---

## Directory Structure

```
curriculum-builder/
├── .ao/workflows/
│   ├── agents.yaml          # 5 agent profiles
│   ├── phases.yaml          # 6 phases including decision + command
│   ├── workflows.yaml       # generate-curriculum workflow
│   └── mcp-servers.yaml     # filesystem + sequential-thinking
├── config/
│   ├── course-config.yaml   # ← Edit this to set your course topic
│   └── pedagogy-guide.md    # Instructional design standards
├── templates/
│   ├── lesson-template.md   # Template agents use for lesson files
│   └── quiz-template.md     # Template agents use for quiz files
└── output/                  # Generated content lives here
    ├── learning-objectives.md
    ├── module-structure.md
    ├── peer-review-feedback.md  (created on rework)
    ├── lessons/
    │   ├── module-1.md
    │   └── ...
    ├── quizzes/
    │   ├── module-1-quiz.md
    │   ├── ...
    │   └── final-assessment.md
    └── course-package/      ← Final publishable bundle
        ├── 00-table-of-contents.md
        ├── course-metadata.yaml
        ├── learner-guide.md
        ├── instructor-guide.md
        ├── lessons/
        └── assessments/
```

---

## Configuration

Edit `config/course-config.yaml` to customize:

```yaml
course_topic: "Introduction to Data Analysis with Python"
target_audience: "Business analysts who want to learn Python"
difficulty_level: beginner   # beginner | intermediate | advanced
total_estimated_hours: 8
tone: professional-yet-approachable
```

---

## Requirements

| Requirement | Details |
|---|---|
| AO daemon | `ao daemon start` from this directory |
| Node.js | Required by MCP servers (npx) |
| `@modelcontextprotocol/server-filesystem` | Auto-installed via npx |
| `@modelcontextprotocol/server-sequential-thinking` | Auto-installed via npx |
| API keys | Claude API key (via AO config) |

No external APIs beyond Claude are required. This example is fully self-contained.
