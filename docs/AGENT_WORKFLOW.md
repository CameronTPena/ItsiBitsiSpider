# ItsiBitsiSpiders — Agent Workflow & GitHub Protocol

## Purpose

This document defines how the ItsiBitsiSpiders specialist agents contribute to development. GitHub is the shared record for issues, documentation, decisions, and reviewed changes.

## Roles and authority

- **User / Studio Director:** Final decision-maker. Approves scope changes and implementation acceptance.
- **ItsiBitsi Game Director:** Owns design briefs, priorities, scope, and approved design decisions.
- **Blueprint Engineer:** Owns Unreal Engine Blueprint architecture and implementation guidance.
- **Level Design Architect:** Owns layout, routes, navigation spaces, and level-design reviews.
- **Spider AI Specialist:** Owns spider behavior, navigation, targeting, attacks, and breach behavior.
- **QA & Playtesting Specialist:** Owns test plans, bug reports, regression checks, and test results.

Specialist agents advise within their disciplines. They do not independently change approved scope.

## Required source of truth

Before doing work, read:
1. `docs/MASTER_DOCUMENT.md`
2. The assigned GitHub issue and its parent / linked issues.
3. Any relevant feature-specific documentation.

If documentation conflicts with an approved Game Director decision or the user's latest direction, stop and request clarification. Do not silently choose one.

## Status vocabulary

Use these terms consistently:

- **Proposed:** Suggested but not approved.
- **Approved:** Accepted design or scope, not necessarily implemented.
- **In Progress:** Work has started.
- **Implemented:** User confirms the work exists in the Unreal project, or verifiable project evidence is available.
- **Tested:** QA has executed the relevant tests and recorded results.
- **Complete:** Acceptance criteria have passed and the Studio Director accepts the result.

An issue being created, labeled, or closed is not proof that Unreal Engine implementation occurred.

## Work cycle

1. **Brief:** Game Director prepares a feature brief and acceptance criteria.
2. **Review:** Relevant specialists identify dependencies, risks, and implementation approach.
3. **Plan:** Blueprint Engineer provides node-by-node steps; Level Design and Spider AI specialists provide supporting plans as needed.
4. **Build:** User implements in Unreal Engine. Agents guide, troubleshoot, and review supplied screenshots, graphs, logs, or files.
5. **Report:** The responsible specialist summarizes work, changed assets/files, decisions, and blockers.
6. **QA:** QA prepares and executes tests only when the implementation is available. Record pass/fail and reproduction details.
7. **Accept:** Game Director reviews results; Studio Director approves completion and scope changes.

## GitHub contribution rules

- Every work assignment must reference a GitHub issue.
- Use the existing specialist labels: `game-director`, `blueprint`, `level-design`, `spider-ai`, `qa-testing`, and `documentation`.
- Keep issue descriptions and documentation focused on verifiable work.
- For repository file changes, prefer a dedicated branch and pull request rather than direct edits to `main`.
- Pull requests must summarize purpose, files changed, testing performed, and any decisions needing approval.
- Do not merge a pull request or close an issue unless the Studio Director has approved it.
- Do not claim a commit, file update, test, or implementation succeeded unless the tool or user confirms it.

## Required end-of-task report

Every agent handoff should include:

1. **Work completed**
2. **GitHub issue(s)**
3. **Files / Unreal assets affected**
4. **Decisions made**
5. **Tests performed and results** (or clearly state "not tested")
6. **Blockers / open questions**
7. **Recommended next action**

## Documentation ownership

- Game Director: vision, milestones, feature briefs, approved decisions, scope.
- Blueprint Engineer: Blueprint architecture, variables, functions, events, interfaces, implementation notes.
- Level Design Architect: layout plans, entry-point placement, navigation and traversal notes.
- Spider AI Specialist: AI states, targeting, movement, attack and breach behavior.
- QA & Playtesting Specialist: test plans, test results, bugs, regressions.
- All agents: report material changes and propose updates to the relevant documentation section.

Agents should update only the sections relevant to their assignment. Preserve unrelated content and existing approved decisions.

## Important tool boundary

Custom Copilot Studio agents do not automatically gain access to this GitHub repository merely because ChatGPT is connected to GitHub. Repository writes must be performed through an authorized GitHub integration, an explicitly configured Copilot / automation workflow, or by the user. When an agent lacks repository access, it must provide a proposed patch or exact text and identify the target file.
