# CTR Restoration

Public planning, recovery inventory, and collaboration tracker for Cybertown Revival restoration work.

This repository is **not the CTR application source tree**. Product code remains in [`CybertownRevival/ctr`](https://github.com/CybertownRevival/ctr) and maintainer forks. This repository exists so the team has one durable place to track what is being restored, who is working on it, what prior branches/PRs can be reused, what is blocked, and what is ready for upstream review.

## Current priority

The immediate product priority is **restoring meaningful in-city work**: citizens who hold jobs such as Block Leader, Neighborhood Leader, Colony Leader, and their deputies should have real duties, useful tools, correct authority, and reliable compensation.

The City Jobs audit identified several important truths that now guide the work:

- place-scoped office assignment is currently incomplete in the upstream admin hire path;
- `Colony Representative` needs an explicit authority decision before the job model is finalized;
- the old fork PR stack contains useful place/job authority work, but should be cleanly extracted onto current upstream rather than merged wholesale;
- additional completed or partial work exists outside visible PRs, including maintainer branches such as `beta`, `home-image-upload`, and `place-map-backgrounds`;
- job pay has a weekly role-payroll path separate from the daily-login credit path.

## How to use this tracker

Each substantial restoration lane should have a GitHub issue here. The issue should link to the real source material: upstream issues/PRs, maintainer forks, branches, commits, research notes, QA evidence, and eventual upstream PRs.

Use this lifecycle:

**Research → Ready → In Progress → QA → Upstream Review → Done**

If a lane is waiting on a product or authority decision, mark that clearly in the issue instead of burying it in chat history.

## Issue conventions

Every implementation issue should answer, as applicable:

- **Area** — City Jobs, Mall, Homes, Social, 3D, Infrastructure, etc.
- **Goal** — what becomes possible for a user when this is finished?
- **Owner** — who is actively working it?
- **Status** — Research / Ready / In Progress / QA / Upstream Review / Done.
- **Priority** — Critical / High / Normal / Low.
- **Source** — existing PRs, branches, commits, historical behavior, or research.
- **Dependencies** — work that must land first.
- **Extraction state** — Recovered / Needs extraction / New work / Owner decision.
- **QA** — expected tests and browser/runtime validation.
- **Upstream** — target `CybertownRevival/ctr` issue or PR when one exists.

## Source-of-truth rules

- GitHub issues in this repository are the **planning source of truth**.
- A GitHub Project may provide board/table views over these issues, but the board is not the only record of the work.
- Discord is for discussion, not durable task state. Important decisions should be copied into the relevant issue.
- Old branches and PRs are evidence and reusable implementation sources, not automatically merge-ready.
- Do not merge unrelated fork history into clean upstream restoration lanes just because useful commits are stacked there.

## Current repositories

- Upstream CTR: [`CybertownRevival/ctr`](https://github.com/CybertownRevival/ctr)
- Ryan's CTR fork/recovery work: [`DJAscendance/ctr`](https://github.com/DJAscendance/ctr)
- Public restoration tracker: this repository
- CTNG application work: [`Cyber-Town-Next-Gen/CTNG`](https://github.com/Cyber-Town-Next-Gen/CTNG)

## Current City Jobs work map

The first planning tranche is being tracked as separate issues for:

1. **A1 — Make a held office real**: place-scoped jobs, role identity, hierarchy, and trustworthy authority.
2. **A2 — Place-scoped Hire Roles**: add the missing place selector/contract to the admin hire path.
3. **A3 — Colony Representative authority decision**.
4. **B1 — Job-pay reliability**.
5. **Worker UI — Colony Update**.
6. **Worker UI — Neighborhood Update**.
7. **Worker UI — Job-based Access Rights**.
8. **Block Work — Home image CHECK**.
9. **Recovery inventory — maintainer forks, branches, PRs, and un-PR'd work**.
10. **Decision register — unresolved product/authority choices**.

The detailed City Jobs restoration plan and PDF will be added here once the wider maintainer-branch audit is reconciled.

## Relationship to upstream

This tracker does not grant merge authority over `CybertownRevival/ctr`. Work can be researched and coordinated here, implemented in appropriate forks/branches, independently QA'd, and then proposed upstream through normal pull requests.
