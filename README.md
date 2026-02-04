# BVB Writer - Book Voice Builder

This repo converts brand and voice discovery outputs into a controlled, repeatable
book-writing workflow.

## Core Principles
- /source is read-only truth
- Voice is explicit and testable
- Drafts are disposable
- QA is diagnostic, not generative

## Model Roles
- Claude: structure, repo scaffolding, prompt design
- GPT-5.2 (or similar): chapter drafting and voice adherence
- Goose: file orchestration and enforcement

## Workflow
1. Populate /source
2. Initialize Goose with prompts/goose-contract.md
3. Draft chapters into /drafts
4. Run voice QA
5. Promote approved chapters to /final

## Repo Layout
- /source: canonical inputs (voice, constitution, outline, transcript)
- /prompts: Goose runtime prompts
- /briefs: optional per-chapter control
- /drafts: disposable outputs
- /final: locked, approved chapters
- /vault: stories, sidebars, extras
- /skills: declarative capabilities Goose may reference
- /bin: optional automation
