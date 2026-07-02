---
name: discrete-math-exam-builder
description: Build Chinese discrete mathematics final-review problem sets, chapter-by-chapter practice PDFs, and solution PDFs from a course-specific prompt, reference constraints, terminology rules, and LaTeX/Python generator workflow. Use when working on discrete math exam practice materials, especially tasks involving problem generation, solution writing, chapter progress tracking, or strict reuse of course notes and existing generator modules.
---

# Discrete Math Exam Builder

## Quick Start

For any substantial task, first read:

- `references/conversation-prompt.md` for the current project handoff, delivery rules, and next-step expectations.
- `references/project-reference.md` for chapter scope, terminology, source mapping, generator conventions, and progress.

Treat these files as the authoritative project memory. If they conflict with a new user request, follow the new user request and note the conflict.

## Workflow

1. Confirm the target chapter and exact scope before writing problems.
2. Use the course notes as the boundary for allowed concepts and terminology.
3. Reuse the existing generator workflow described in the references when producing LaTeX/PDF deliverables.
4. Write in Chinese unless the user asks otherwise.
5. Deliver one chapter at a time. After a chapter is complete, provide the problem PDF and solution PDF, then stop for review.

## Problem Standards

- Label each problem as original or adapted from a textbook exercise, using your own wording for adapted items.
- Do not reproduce note examples, theorem proofs, or supplemental exercise originals.
- For proof and synthesis problems, include a non-obvious idea point in the solution notes.
- Keep direct formula substitution problems limited to basic coverage.
- Define any new concept before using notation or abbreviation.

## Validation

Before delivery, check Python syntax for edited generator modules, compile generated LaTeX twice where needed, inspect logs for LaTeX errors, and render-sample PDFs when possible.

## Public Repository Boundary

This skill intentionally includes prompts and compact project references only. Do not add scanned textbooks, course-note images, generated PDFs, or large extracted text files to this public repository unless the user explicitly asks and confirms they have rights to publish them.
