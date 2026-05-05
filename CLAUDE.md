# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a documentation-only repository containing a digital childcare behavior guidance manual (數位幼兒行為輔導手冊) for 毅宇蒙特梭利生醫園托嬰中心, a Montessori infant/toddler care center in Taiwan. There is no application code, build system, or test suite.

## Content Structure

All content lives in `README.md`. The document is written in Traditional Chinese and organized into:

1. **核心原則** (Core Principles) — defines the legal/ethical boundary between appropriate caregiving and prohibited conduct, including a gray-area judgment table and an emotional rescue protocol (Tag-out)
2. **SOP sections** — each behavioral SOP (climbing on tables, biting, hitting/tackling) is expressed as a **Mermaid flowchart** embedded in a fenced code block

Sections use named HTML anchors (`<a id="..."></a>`) to support the Table of Contents at the top.

## Conventions

- Language: Traditional Chinese throughout; preserve existing terminology and tone
- Diagrams: all SOPs are rendered as `mermaid` flowcharts using `graph TD` (top-down) layout; add new SOPs in the same format
- Emoji usage: section headers use emoji (🌻 📚 🛑 ⚖️ 💡) — maintain this style when adding sections
- Markdown tables: used for the gray-area judgment table; keep the `:---` / `:---` / `:---` alignment pattern
- Anchor IDs follow the pattern `sop1`, `sop2`, `sop3` — continue numerically for new SOPs
