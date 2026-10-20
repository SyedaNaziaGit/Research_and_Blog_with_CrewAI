# Research & Blog with CrewAI

A multi-agent content pipeline built with [CrewAI](https://docs.crewai.com/). Give it a topic and three specialised agents collaborate: one researches and writes a detailed report, one turns it into a simple, engaging blog post, and one reviews the result and gives feedback.

## Overview

Writing a good blog post usually takes three different skills: researching, explaining, and editing. This project splits those jobs between three agents that run one after another, each building on the previous agent's output.

**Input:** a topic (for example, "Quantum computing")
**Output:** a ~2000-word report, a ~500-word beginner-friendly blog post, and a critic's verdict on the blog

## How it works

```mermaid
flowchart LR
    A[Topic input] --> B[Report Generator]
    B -->|~2000-word report| C[Blog Writer]
    C -->|~500-word blog| D[Blog Critic]
    D --> E[Verdict and improvement feedback]
```

The crew runs with a **sequential process**, so each task receives the outputs of the tasks before it. Verbose logging and crew memory are enabled.

## Agents and tasks

| Step | Agent | Task | Output |
|------|-------|------|--------|
| 1 | `expert_report_generator_on_to` | Research the topic and produce a structured report with the latest facts and future trends | A ~2000-word report |
| 2 | `expert_blog_writer_on_topic` | Turn the report into a well-structured blog that even a 5-year-old can understand | A ~500-word blog with a creative, fun heading |
| 3 | `expert_critic_on_blogs_created` | Review the blog; praise it if it's good, otherwise explain what to improve | A verdict with reasons |

## Tech stack

- **Python** (3.10 to 3.13)
- **CrewAI** (`crewai[google-genai,tools]`, v1.15.16 or later, below 2.0)
- **JSON-first configuration** (`crew.jsonc` and `agents/*.jsonc`)
- **uv** for dependency management

## Project structure

```
Research_and_Blog_with_CrewAI/
├── agents/          # Agent definitions (JSONC), one file per agent
├── knowledge/       # Knowledge files available to the agents
├── skills/          # Agent skills
├── crew.jsonc       # Crew definition: agents, tasks, process, settings
├── pyproject.toml   # Project metadata and dependencies
├── uv.lock          # Locked dependency versions
└── README.md
```

## Getting started

### Prerequisites

- Python 3.10 or higher (below 3.14)
- [uv](https://docs.astral.sh/uv/) package manager
- An API key for the LLM provider your agents use (this project installs the Google GenAI extra)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/SyedaNaziaGit/Research_and_Blog_with_CrewAI.git
cd Research_and_Blog_with_CrewAI

# 2. Install uv (if you don't have it)
pip install uv

# 3. Install dependencies
crewai install
```

### Configuration

Create a `.env` file in the project root and add your API key:

```env
GEMINI_API_KEY=your_api_key_here
```

> Never commit your `.env` file. It is already excluded if listed in `.gitignore`.

### Run the crew

```bash
crewai run
```

CrewAI will prompt you for the `{topic}` placeholder, then run the three agents in order and print each result.

## Example

```
Topic: Renewable energy storage

→ Report Generator: produces a structured ~2000-word report
→ Blog Writer:      writes a simple ~500-word blog from that report
→ Blog Critic:      returns "its great blog" or a review with reasons for improvement
```

## Customisation

- **Change the topic or defaults:** set values under `inputs` in `crew.jsonc`, or enter them when prompted.
- **Adjust length and tone:** edit the `description` and `expected_output` of each task in `crew.jsonc`.
- **Add or edit agents:** create an `agents/<name>.jsonc` file and add its name to the `agents` list.
- **Add guardrails:** CrewAI task guardrails are included as commented examples in `crew.jsonc`; enable them to validate outputs and retry on failure.
- **Switch to hierarchical:** set `process` to `"hierarchical"` and provide a `manager_llm`.

## Security note

Tool references in the form `custom:<name>` run local Python from `tools/<name>.py` when the crew loads. Only run crew projects from sources you trust.


---
