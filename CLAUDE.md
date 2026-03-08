# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Scope Creator** is a tool to generate professional project scope documents (.md files) from client requirements. We specialize in voice AI, chatbots, automations, CRM integrations, and speak-to-lead agents.

MVP: take client requirements as input, output a polished .md scope document via the `/scope-creator` skill.

## Project Structure

```
scope-creator/
  pricing-of-tech-stack.md   # Running costs for the tech stack (Vapi, n8n, Make, etc.)
  .claude/skills/
    scope-creator/
      SKILL.md               # The scope generator skill
      pricing-reference.md   # Standard pricing patterns and rates
      example_scopes/        # 5 past client scopes as .md files, named by use case
```


## Rules

- No em dashes. Use commas, periods, or parentheses instead.
- All generated scopes must follow the structure defined in `.claude/skills/scope-creator/SKILL.md`
- Pricing defaults live in `.claude/skills/scope-creator/pricing-reference.md`, not in this file
- Currency is always USD unless the client specifies otherwise
