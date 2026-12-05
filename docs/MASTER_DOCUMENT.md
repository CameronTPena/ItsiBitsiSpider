# ItsiBitsiSpiders — Studio Master Document

_Last updated: 2026-12-01_

## 1. Game Vision

ItsiBitsiSpiders is a third-person Unreal Engine 5 house-defense game. The player protects a house from spiders attempting to enter through vulnerable entry points. Development priority is to prove one playable defensive gameplay loop before expanding the game's systems or scope.

## 2. Confirmed Project Status

The following are confirmed in the project notes:

- [x] `BP_Player` exists.
- [x] House blockout exists.
- [x] Front-yard blockout exists.
- [x] Backyard blockout exists.
- [x] GitHub repository and project board are established.
- [x] Milestone 01 and Feature #001 are documented and approved.
- [ ] Entry Point Seal Blueprint implemented and tested.
- [ ] Prototype spider breach behavior implemented and tested.
- [ ] Complete First Breach loop playable in PIE.

**Important:** Do not mark an Unreal Engine feature implemented merely because its GitHub issue or documentation exists. Only record implementation after the user confirms it or verifiable project evidence is supplied.

## 3. Core Gameplay Direction

The first gameplay loop is:

1. A spider approaches one designated door or window.
2. The spider reaches the entry point and attacks its seal.
3. The seal loses health over time.
4. The player can intervene to stop the spider.
5. If the seal reaches zero health, it becomes breached.
6. The spider is allowed to move through the opening.

Longer-term ideas include multiple household objectives, multiple entry points, repairs, resources, and wave progression. These are not part of the current MVP unless explicitly approved later.

## 4. Development Principles

- Build a playable prototype before expanding scope.
- Prefer the smallest implementation that proves the mechanic.
- Keep design decisions, implementation status, and assumptions distinct.
- Do not invent project progress or claim tests were run when they were not.
- Ask for clarification when a decision would materially change approved design.
- Preserve existing work; propose changes rather than silently replacing approved decisions.

## 5. Current Milestone

### Milestone 01 — The First Breach

**Goal:** Prove one complete spider-versus-entry-point interaction in Unreal Engine 5.

**Minimum playable setup:**
- One player.
- One spider.
- One damageable entry point (one door or one window).
- Existing house blockout.
- Spider approaches, attacks, and breaches the seal.
- Player can intervene.
- The sequence works in Play In Editor (PIE) without developer intervention.

**Milestone status:** In planning / implementation not yet verified.

## 6. Active Feature

### Feature #001 — Entry Point Seal System

- **Status:** Approved for Milestone 01; implementation not yet verified.
- **Priority:** Critical foundation feature.
- **Primary owner:** Blueprint Engineer.
- **Supporting roles:** Spider AI Specialist, Level Design Architect as needed, QA & Playtesting Specialist.
- **GitHub parent issue:** [#1 — BP_EntryPointSeal](https://github.com/CameronTPena/ItsiBitsiSpider/issues/1)

#### Initial tuning assumptions

| Property | Initial value |
|---|---:|
| MaxHealth | 100 |
| CurrentHealth | 100 |
| Breached | false |
| Prototype spider damage | 10 |
| Prototype attack interval | 1 second |

These are starting values for prototype validation, not final balance.

#### Required behavior

- Entry point has health.
- Damage reduces health.
- Health never exceeds MaxHealth or falls below zero.
- At zero health, the entry point becomes breached.
- Further damage is ignored after breach.
- The breach state can be read by the spider behavior so it can proceed through the opening.
- The player can observe damage progression and intervene.

#### Acceptance criteria

- [ ] One entry point exists.
- [ ] Entry point has working health.
- [ ] Spider can locate and reach the entry point.
- [ ] Spider can attack the entry point.
- [ ] Seal takes damage.
- [ ] Health reaches zero and clamps there.
- [ ] Seal enters the breached state exactly once.
- [ ] Spider can move through the breached opening.
- [ ] Player can visually identify damage progression.
- [ ] Feature works in PIE without developer intervention.

## 7. Approved Decisions

- Third-person perspective is the current direction.
- Milestone 01 uses one entry point only: one door or one window.
- The seal's initial health is 100.
- Prototype spider damage starts at 10 every 1 second.
- The player protects the seal; a temporary player attack method is acceptable for testing.
- A breach must allow the spider to proceed through the opening.
- Repairs, reinforcements, resources, advanced AI, multiple entry points, household objectives, waves, and polish systems are excluded from the initial Feature #001 scope.

## 8. Development Backlog

1. Complete Feature #001 — Entry Point Seal System.
2. Build Feature #002 — Prototype Spider Breach AI, focused on locating the seal, damaging it, and entering after breach.
3. Add the minimum visual feedback needed to communicate healthy, damaged, and breached states.
4. Validate the full First Breach loop with QA.

Do not begin later backlog items ahead of required dependencies without Game Director approval.

## 9. Bug Tracking and QA

QA must record:
- Reproduction steps.
- Expected result.
- Actual result.
- Severity / impact.
- Test environment and whether the test was performed in PIE.
- Evidence where available.
- Retest result after a fix.

A feature is not QA-complete until the relevant acceptance criteria have been tested and results recorded.

## 10. Completed Features

No gameplay features are confirmed complete yet.

**Production setup completed:**
- GitHub repository created.
- GitHub Project board created.
- Milestone 01 created.
- Feature #001 parent issue and task breakdown created.
- Specialist labels created.

Production setup does not count as gameplay implementation.

## 11. Next Development Action

Begin the Unreal Engine implementation of the Entry Point Seal Actor Blueprint. The Blueprint Engineer should provide a beginner-friendly, node-by-node implementation plan for the first task, beginning with the Actor Blueprint and its health variables. Confirm the actual component setup and project state with the user rather than assuming it exists.

## 12. Change Log

| Date | Change |
|---|---|
| 2026-12-01 | Initial GitHub Master Document created from the approved Studio Master Document and current project decisions. |
