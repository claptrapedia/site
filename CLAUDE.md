# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public website for Claptrapedia (claptrapedia.com), a fan-made Borderlands loot and world database. Borderlands 1 first, later games after. `BRIEF.md` is the product brief: audiences, content model (items, enemies, locations, missions, characters, skills, manufacturers), pages and components. Read it before building any page or component.

## Current state

Pre-scaffold. No framework, package manager, build, lint or test tooling yet. `src/index.html` is a placeholder. Don't invent commands; once a stack is chosen, add them here.

- Node 26.13.1 (`.nvmrc`), use nvm.
- `.env` (gitignored) holds Postgres/Prisma connection strings (`PRISMA_DATABASE_URL`, `DATABASE_URL_POOLED`, `POSTGRES_URL`), so the site is expected to read the catalogue from Postgres, likely via Prisma. Never print their values.
- `.gitignore` already anticipates Next.js and Vercel (`.next/`, `.vercel/`, `next-env.d.ts`).
- Branches: work on `develop`, PRs target `main`.

## Sibling repos (`../`)

Separate git repos that together make up Claptrapedia:

- `../database`: owns the PostgreSQL schema and data via dbmate migrations (`db/migrations`, schema snapshot in `db/schema.sql`). Schema changes belong there, not here. Local DB: `pnpm run rebuild` in that repo, Postgres 17.2 on `127.0.0.1:5432`.
- `../workshop`: local app that turns game extracts, the Borderlands Wiki and LootLemon into reviewed migrations for `../database`, and copies card/enemy images into this repo's `public/img`. Its `SPEC.md` describes the catalogue pipeline.
- `../extractions`: raw game data dumps.

## Images

`public/img/` is generated content written by the workshop, not hand-edited. Layout: `public/img/borderlands/<category>/<kebab-case-name>.webp`, where category is `weapons`, `shields`, `grenade-mods`, `class-mods`, `artifacts`, `manufacturers` or `enemies/<family>/`. Artifacts are `<character>-<element>.webp`. Enemy family folder names come from the source data and aren't fully consistent (e.g. both `bloodwing/` and `bloodwings/` exist), so resolve paths from data rather than deriving them from display names.

## Content rules (from `BRIEF.md`)

- Each game keeps its own entries: an item in two games is two entries.
- Pages lead with the short answer (what it is, where to get it), detail below.
- Everything links both ways (item to drop sources, enemy to its drops).
- Sections can be absent per entity (no card, no drops, no stats); layouts must handle that and show empty states.
- Use in-game names, never internal file names. Rarity tiers: common, uncommon, rare, epic, legendary, pearlescent. Elements: fire (incendiary), shock, corrosive, explosive, strength x1-x4.
