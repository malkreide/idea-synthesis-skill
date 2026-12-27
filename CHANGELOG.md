# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `ROADMAP.md` — staged implementation plan: three gated stages, metrics, risks and repo versioning per stage; linked from both READMEs
- `scheduled-task-prompt.md` — ID-free template of the weekly scheduled run: fixed seed rule per run for the first four runs, standard rule afterwards, hard write guard (run ends at the preview), approval in the run chat, audit line on the registry entry after write-back
- `gate-evaluation-prompt.md` — ID-free template of the one-shot evaluation after the four-week window: promotions, noise and approval latency against comparison groups, three-way recommendation, report as comment on the registry entry
- Section «Scheduled operation» in both READMEs

### Changed
- `SKILL.md` v1.4.1 and the weekly prompt now separate measurement plans from independent solutions, record user proposals with their source, surface duplicates and pair unproven effects with a low evidence score and a test. Approval for new sparks is independent of seed enrichment.
- `SKILL.md` v1.4 — topic hub entries by type (hub, subtopic, tag); optional `Primär-Hub` field guides retrieval and is never written; falls back to `Fokus` where the topic database has no `Typ`; new rule for setting 1–3 topics, narrow use of an AI evaluation hub
- `SKILL.md` v1.2/v1.3 — three-active limit dropped in favour of the Cockpit's Focus limit; maturity level ✅ Umgesetzt added, also in `scheduled-task-prompt.md`; `gate-evaluation-prompt.md` counts it as a promotion
- `ROADMAP.md` — Stage 1 runs on the scheduled task from the start (Thursday 06:10 Europe/Zurich) instead of manual runs; the gate is scored by a one-shot evaluation task the day after the last weekly review of the window; Stage 2 shrinks to regular operation, weekly integration and release

## [1.1.0] - 2026-10-05

First public release. Includes the changes made after the reference run of 2026-10-04.

### Added
- `config.example.yml` — all Notion IDs, area options, constraints and scoring context live in a local, gitignored `config.yml` instead of the skill text
- Candidate target «new entry | into the seed», so evaluation designs and similar refinements enrich the seed instead of creating sparks
- Provenance block with «possible next step» on every new spark, so the weekly review can promote it without chat context
- One finding about the knowledge base itself in the closing report
- Setup section with topic back-fill for Cockpit entries without topic relations

### Changed
- Retrieval budget counts only new entries; already-linked entries are loaded in one SQL batch and treated as known
- Themen-Hub entry via the topic relations of the seed's linked papers and tools before falling back to search
- Operator F reads the People pages; objections derived only from a role are flagged and never create an «Inspiriert von» relation
- Approval split into two widget questions with at most four options each
- Write-back order: new sparks first, then seed enrichment, so the seed can link to the new URLs

## [1.0.0] - 2026-10-04

### Added
- Initial version of the skill: seed intake, budgeted retrieval, six combination operators, Cockpit-native scoring, two write-back modes, success metric (not published)
