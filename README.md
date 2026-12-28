# EchoPath Skills

Public skill hub for EchoPath XR / Echo Labs workflow skills.

This repository is structured as a marketplace-ready directory of lightweight AI skills, templates, and workflow agents. Each skill folder is designed to be discoverable on skill marketplaces such as ClawHub/OpenClaw while pointing users to the full paid version on Gumroad when appropriate.

## Current skills

| Skill | Status | Purpose |
|---|---:|---|
| [OSF Pre-Registration Generator](skills/osf-preregistration/) | Free / Lite | Helps independent researchers draft clearer OSF-ready pre-registration plans before data collection. |
| [Literature Synthesis Builder](skills/literature-synthesis/) | Free / Lite | Turns source notes and papers into structured, balanced literature syntheses. |
| [Creator Project Brief Architect](skills/creator-project-brief/) | Free / Lite | Converts loose project ideas into execution-ready briefs with milestones and risk planning. |
| [EchoPath Living Memory Game Loops](skills/echopath-living-memory-game-loops/) | Free / Lite | Installs a memory-driven gameplay loop into a Unity game using EchoPath Living Memory presets, without building a behaviour tree. |

## Example: plan a small playable demo

The following is hypothetical and illustrates the free/lite [Creator Project Brief Architect](skills/creator-project-brief/) workflow.

**Sample input:** I want to build a five-minute desktop puzzle demo for first-time players in two weeks, with six hours per week, using an engine I already know and no new purchases. The player should find a key, open a door, and reach an exit.

**Example brief:**

- **Scope:** One room, one key, one locked door, one exit and a restart option. Extra levels, online features and custom art are out of scope.
- **Milestones:** Week 1 (six hours): block out the room, implement movement and key/door interaction. Week 2 (six hours): add restart and completion feedback, then playtest and fix blocking defects.
- **Dependencies:** Existing engine, local development environment and placeholder assets with appropriate usage rights.
- **Risks and mitigations:** If custom art consumes time, retain placeholders. If interaction is unreliable, simplify to one key and one door before adding polish.
- **Acceptance criteria:** A new player can collect the key, unlock the door and reach the exit within five minutes without developer intervention; restarting restores the initial state; three consecutive local playthroughs complete without blocking defects.

These are proposed milestones and acceptance checks, not results from an existing game or a completed test.

## Repository structure

```text
echopath-skills/
├── skills/
│   └── osf-preregistration/
│       ├── SKILL.md
│       ├── README.md
│       ├── phases.md
│       └── free-checklist.md
├── marketplace/
│   ├── gumroad-listing-osf-preregistration.md
│   └── clawhub-listing-osf-preregistration.md
├── assets/
│   └── README.md
└── README.md
```

## Free vs. paid strategy

The public repository contains free/lite versions that demonstrate the workflow and help marketplace users discover the skill. Paid Gumroad versions may include expanded templates, complete phase prompts, example outputs, updates, and support materials.

## Public positioning

EchoPath Skills focuses on practical creator, research, and development workflows. The goal is to package repeatable workflows into clear, useful, downloadable tools that save time and improve output quality.

## Notes

This repository is public-facing. Do not commit private credentials, proprietary kernel code, private simulation data, or confidential EchoPath XR internals here.
