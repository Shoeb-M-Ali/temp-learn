# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **content-only workspace** — there is no code, no build system, no dependencies, and no test suite. The repository holds Markdown documents produced through AI-assisted content generation sessions, covering two primary subject areas:

1. **LLM Prompting Techniques** — educational newsletter content on Structured Prompting and Chain-of-Thought (CoT) methods for technical audiences.
2. **SAP Business AI Sales Enablement** — strategic content for positioning SAP Business AI to enterprise customers with complex SAP landscapes (ECC, S/4HANA, BTP).

There are also ad-hoc research outputs such as weather reports and session summaries.

## File Overview

| File | Purpose |
|------|---------|
| `Newsletter.md` | Core newsletter: "Precision Prompting: Elevating LLM Outputs with Structured and Chain-of-Thought Techniques" |
| `10bullets.md` | 10-point expert sales framework for positioning SAP Business AI |
| `SAP_Business_AI_Executive_Email.md` | Executive summary and ready-to-send email template for SAP Business AI go-to-market |
| `GEMINI.md` | Project analysis file created by Gemini; describes directory purpose and contents |
| `summary.md` | Brief session summary of the SAP Business AI content session |
| `Cincinnati_OH_Weather_Report.md` | Weather report for Cincinnati, OH — February 14, 2026 |
| `Edison_NJ_Weather_Report.md` | Weather report for Edison, NJ — February 14, 2026 |

## Content Conventions

- All files are written in Markdown.
- Structured documents use a consistent heading hierarchy: `#` for title, `##` for major sections, `###` for sub-sections.
- Tabular data uses standard Markdown tables.
- Sales and strategy content uses bold key terms and bulleted lists for scannability.
- Prompt examples in `Newsletter.md` use fenced code blocks with labeled components: `[Persona]`, `[Context]`, `[Constraints]`, `[Output Format]`, `[Chain-of-Thought]`.

## Key Concepts in This Repo

**Structured Prompting (from `Newsletter.md`):** A prompting method that segments instructions into four labeled components — Persona, Context, Constraints, and Output Format — to produce precise and reliable LLM outputs.

**Chain-of-Thought (CoT):** A complementary technique that instructs the LLM to reason step-by-step before producing a final answer, reducing hallucination and improving depth of analysis.

**SAP Business AI positioning (from `10bullets.md` and `SAP_Business_AI_Executive_Email.md`):** The core sales message is that SAP Business AI layers intelligence on top of existing SAP investments (ECC/S/4HANA via BTP) rather than replacing them. Key selling themes: business outcome KPIs, pilot-first adoption, embedded vs. standalone AI distinction, and enterprise-grade security and compliance.
