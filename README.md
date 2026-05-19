# Jake LEE

I build AI control systems for real work.

My current focus is not "more prompts" or "more agents." It is the operating layer around AI work: cards, traces, roles, reviews, permissions, and human supervision.

## Direction

I am building toward a Loom-style control plane for AI execution.

The core idea:

- every meaningful request becomes work, not just chat
- every work item has a card, owner, status, and acceptance criteria
- AI agents operate inside visible roles instead of acting as black-box assistants
- execution leaves a trace: what was planned, what ran, what changed, and what needs review
- the human stays in control through a transcript-first interface, not a dashboard full of noise

## Recent Work

**APEX — AI Applied Proficiency & Execution**

Built an AI proficiency assessment platform around practical execution, not theoretical AI literacy. The platform combined structured competency design, scenario-based evaluation, AI-assisted grading, payment flow, user dashboards, admin operations, and production deployment.

What I took from APEX:

- AI products need evaluation loops, not just generation features
- scoring systems require clear rubrics, auditability, and reviewer confidence
- product operations become fragile when AI work is not connected to roles, logs, and review gates
- the next layer is not another chatbot, but an execution control system

**Loom / Kanban-Based AI Control**

I am now exploring a control-plane model where Claude, Codex, and other agents work as a small governed team. Kanban is not the product itself; it is the visible contract between intent, execution, review, and delivery.

The work is moving toward:

- session-first AI operations
- card-backed execution
- multi-agent role separation
- append-only event logs
- human approval and redirect loops
- mobile supervision for ongoing AI work

## Public Projects

**camp-cli**

A command-line workflow tool for structured AI-assisted work. The useful part is the pattern: local commands, clear task scaffolding, and agent-friendly execution paths.

**genai-book**

A structured generative AI learning system with documentation, examples, and a RAG-oriented companion architecture.

## Principles

- AI should be observable before it is autonomous.
- A task without a card is not operationally real.
- Agent output should be reviewable, replayable, and attributable.
- The interface should help humans supervise decisions, not hide decisions.
- Useful automation is boring, traceable, and recoverable.

## Current Theme

Building the control layer for AI-native work:

`intent -> card -> agent -> run -> artifact -> review -> memory`

