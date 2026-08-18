# LLM State-Serialization Workflow

[![Resume Driven](https://img.shields.io/badge/Resume-Optimized-blue.svg)]()
[![State Serialization](https://img.shields.io/badge/State-Serialization-green.svg)]()

## Overview
This repository demonstrates a custom framework for **token-optimized Markdown state-serialization**. It was engineered to guarantee **deterministic, cross-session AI behavior**, solving the common problem of Large Language Models (LLMs) losing context, breaking rules, or forgetting complex architectures across long, multi-session software engineering projects.

By explicitly forcing the LLM to read, update, and rewrite its entire state into a continuous chain of Markdown files, it transforms the AI into a persistent, deeply customized mentor and pair-programmer. This makes complex personal learning workflows highly efficient and effortless.

## How It Works
Instead of relying on the LLM's volatile internal session memory, the AI is instructed via **strict prompt triggers** to serialize its state into a new Markdown file at the end of every session (e.g., generating `part_2.md` from `part_1.md`). 

When you start a new chat session the next day, you simply upload the latest `part_X.md` file. The AI instantly regains 100% context of the project architecture, your learning pace, and the strict teaching rules it must follow.

## Core Features

* **State Serialization:** AI state is serialized into a lightweight `.md` file, preserving architecture rules, component audits, timelines, and progress.
* **Cross-Session Determinism:** Resuming a project in a brand new chat session feels seamless because the AI's behavior and context are hardcoded in the uploaded state file.
* **Automated Workflow Triggers:**
  * `thanks`: Triggers the AI to summarize the day's work, generate deep-dive interview questions, and serialize the state into the next incremented file (e.g., `part_2.md`).
  * `progress`: Forces the AI to evaluate session progress against the master timetable and give pacing feedback.
  * `weekly report`: Generates a high-level summary and completion percentage visualization.
* **Strict Behavioral Prompting:** Forces the AI into a "Patient Guide" persona that explains code line-by-line and strictly avoids writing the entire codebase for the user, maximizing personal learning efficiency and preventing "copy-paste" development.

## Example Use Case
In this repository, you'll find an example `part_1.md` file. This specific file contains the initial serialized state for building a massive **Realtime Fraud Detection Pipeline** over a 15-week timetable. It enforces:
1. Automated AI Workflow Rules
2. Strict AI Teaching Instructions
3. A System Component Verification Checklist
4. A Daily Learning Blueprint (Theory -> Coding -> Interview Q&A)

## Quick Start Setup
1. Fork or download this repository.
2. Open a new chat with your preferred LLM (Claude, ChatGPT, Gemini, etc.).
3. Upload `part_1.md` and prompt the AI with: *"Read this file and acknowledge the rules. Let's begin."*
4. Work through your tasks for the day.
5. When finished, simply type `thanks`. The LLM will automatically generate `part_2.md` with the updated state for your next session. Save this file locally to use next time!
