# CTR Recovery Inventory

A complete survey of reusable Cybertown Revival restoration work across every fork of
[`CybertownRevival/ctr`](https://github.com/CybertownRevival/ctr), so that new
implementation does not duplicate work that already exists somewhere.

Compiled 2026-08-25 for
[ctr-restoration#9](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/9).

> **Nothing in this document changes any application repository.** It is a catalog. No
> branch was merged, rebased, cherry-picked or pushed to produce it.

---

## Baseline

| | |
|---|---|
| Upstream | [`CybertownRevival/ctr`](https://github.com/CybertownRevival/ctr) |
| Default branch | `master` |
| Master SHA at audit | `2c744e2d7038247bbc792bd634e308c9a0d8399e` |
| Master commit date | 2026-07-15 — *"Update Chat.vue"* |
| Last merged PR | [#408](https://github.com/CybertownRevival/ctr/pull/408) *Context Menu Update*, 2026-07-15 |
| Forks | 13 |
| Branches surveyed | 223 (across upstream + all 13 forks) |
| Upstream PRs surveyed | 278 — 226 merged, 45 closed-unmerged, 7 open |
| Open issues | 46 |

Master did **not** move during the audit. Nothing has merged upstream since 2026-07-15.

## Method

All analysis ran against a disposable bare mirror with every fork added as a remote, plus
`refs/pull/*/head` so that closed PRs whose branches later moved could still be examined.

Three things this survey does that a PR listing cannot:

1. **Pure-mirror detection.** 87 of the 204 fork branches "ahead" of master are
   byte-identical to an upstream branch head — forks carrying upstream's own branches.
   They are not recoverable work and are excluded.
2. **Real conflict detection.** Overlap is measured with `git merge-tree --write-tree`,
   an actual three-way merge — not by comparing file names. This matters: see
   [Open-upstream interaction map](#open-upstream-interaction-map).
3. **Patch-level supersession.** Branches in this project are routinely *reimplemented*
   rather than rebased, so `git merge-base --is-ancestor` is used to test containment
   rather than trusting branch names or dates.

After filtering, **117 branches** carry original work.

---

## Maintainer / fork map

| Contributor | Repository | Original branches | Last activity | Notes |
|---|---|---|---|---|
| DJAscendance | [`DJAscendance/ctr`](https://github.com/DJAscendance/ctr) | 28 | 2026-08-25 | Most active. Carries the four restoration lanes below plus the `beta` integration branch. |
| smile0711 | [`smile0711/ctr-1`](https://github.com/smile0711/ctr-1) | 33 | 2026-04-19 | Upstream maintainer. Author of the **merged** City Jobs system. Deep history in access rights, voting, clubs, mall. |
| SalleeMatthew | [`SalleeMatthew/ctr_2`](https://github.com/SalleeMatthew/ctr_2) | 19 | 2026-08-23 | Note the repo is `ctr_2`, not `ctr`. 3D worlds, mall, blackmarket, context menu. |
| crazifil | [`crazifil/ctr`](https://github.com/crazifil/ctr) | 4 | 2026-08-18 | All four branches are `behind=0` and all four have open PRs. The cleanest fork in the network. |
| y3tiCrypto | [`y3tiCrypto/cybertownrevival`](https://github.com/y3tiCrypto/cybertownrevival) | 1 | 2026-07-21 | Renamed fork. Holds [#416](https://github.com/CybertownRevival/ctr/pull/416) — 29 commits fixing ~40 issues. See below. |
| theotherredman | [`theotherredman/ctr`](https://github.com/theotherredman/ctr) | 1 | 2026-03-07 | `inbox-multi-delete`, 7 commits. PRs [#391–#393](https://github.com/CybertownRevival/ctr/pull/393) closed. |
| dashed | [`dashed/ctr`](https://github.com/dashed/ctr) | 7 | 2023-12 | **Historically important.** Original author of the jobs system and the role-credit cron. |
| Rhlp-Engineering | [`Rhlp-Engineering/ctr`](https://github.com/Rhlp-Engineering/ctr) | 1 | 2024-11 | `patch-1` (image size reduction), PR [#316](https://github.com/CybertownRevival/ctr/pull/316) closed. |
| buddysal | [`buddysal/ctr`](https://github.com/buddysal/ctr) | 1 | 2024-09 | `master`, 11 commits. PR [#296](https://github.com/CybertownRevival/ctr/pull/296) closed. |
| DerrickLamers, jmcmillion89, mjarduk, XDKRGL | — | 0 | 2024–2026 | Clean forks, nothing ahead of master. No recoverable work. |

## Active upstream PR map

All seven open PRs, verified 2026-08-25.

| PR | Author | Head | Review | Mergeable | Area |
|---|---|---|---|---|---|
| [#415](https://github.com/CybertownRevival/ctr/pull/415) | DJAscendance | `DJAscendance:fix/validate-primary-role-assignment` | REVIEW_REQUIRED | yes | Security — role impersonation |
| [#417](https://github.com/CybertownRevival/ctr/pull/417) | crazifil | `crazifil:phil00-News` | **APPROVED** | yes | News/CVN system |
| [#418](https://github.com/CybertownRevival/ctr/pull/418) | crazifil | `crazifil:phil00-LiveEvent` | REVIEW_REQUIRED | yes | Live events |
| [#419](https://github.com/CybertownRevival/ctr/pull/419) | crazifil | `crazifil:phil00-AdminMenu` | REVIEW_REQUIRED | yes | Admin menu |
| [#420](https://github.com/CybertownRevival/ctr/pull/420) | crazifil | `crazifil:phil00-SecurityRoles` | REVIEW_REQUIRED | yes | Security roles / jail |
| [#421](https://github.com/CybertownRevival/ctr/pull/421) | SalleeMatthew | `SalleeMatthew:Fleamarket-Beaming-Fix` | REVIEW_REQUIRED | yes | 3D world fix |
| [#422](https://github.com/CybertownRevival/ctr/pull/422) | DJAscendance | `DJAscendance:feat/mall-staff-workflow` | REVIEW_REQUIRED | yes | Mall staff workflow |

**#417 is approved and unmerged.** Nothing has merged upstream in six weeks.

---

## Recovered branch inventory

Every branch below is `behind=0` unless noted, i.e. already based on current upstream
master. Classification per [§14 criteria](#recommendations).

### City-jobs / authority lane

| Source | Head | Ahead | PR | Classification |
|---|---|---|---|---|
| `DJAscendance/ctr:fix/access-rights-place-scoping` | `4871469e` | 31 (6 own) | fork [#6](https://github.com/DJAscendance/ctr/pull/6) | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:fix/deputy-reconciliation` | `d1f6d025` | 33 | fork [#9](https://github.com/DJAscendance/ctr/pull/9) | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:fix/primary-role-atomicity` | `702af0b1` | 35 | fork [#10](https://github.com/DJAscendance/ctr/pull/10) | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:fix/daily-credit-await` | `cd915c79` | 29 (2 own) | fork [#11](https://github.com/DJAscendance/ctr/pull/11) | **EXTRACT / RECONSTRUCT** |
| `smile0711/ctr-1:city-job-update` | — | 7 | none | **REFERENCE ONLY** (behind 479) |
| `smile0711/ctr-1:Jobs-Update-2` | — | 5 | none | **REFERENCE ONLY** (behind 974) |
| `dashed/ctr:52-implement-jobs-system` | — | 1 | none | **REFERENCE ONLY** (2023 original) |

> **Important:** the four fork PRs above each carry ~25 commits of *inherited* history
> from an older home-image-moderation lane. Their own payloads are much smaller:
> **#6 is 6 commits** (`20e04dc2`, `5fc6caad`, `e514c60e`, `74a64810`, `6e3e131b`,
> `4871469e`) and **#11 is 2 commits** (`4cc7fb2d`, `cd915c79`). The inherited
> home-image commits are stale and are superseded — see the supersession map.

### Worker UI / place administration lane

| Source | Head | Ahead | PR | Classification |
|---|---|---|---|---|
| `DJAscendance/ctr:beta` | `b19f41eb` | 107 (68 unique) | none | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:place-map-backgrounds` | `cba05087` | 9 | [#411](https://github.com/CybertownRevival/ctr/pull/411) closed | **USE DIRECTLY** |
| `DJAscendance/ctr:upstream/home-image-upload` | `ca7fe34c` | 11 | [#410](https://github.com/CybertownRevival/ctr/pull/410) closed | **USE DIRECTLY** |
| `DJAscendance/ctr:upstream/citizen-directory` | `b90e5205` | 6 | [#409](https://github.com/CybertownRevival/ctr/pull/409) closed | **USE DIRECTLY** |
| `DJAscendance/ctr:fix/classic-place-admin-*` (4 branches) | — | 79–107 | none | **SUPERSEDED** by `beta` |
| `DJAscendance/ctr:planning/place-map-backgrounds` | — | 26 | none | **REFERENCE ONLY** (planning docs) |
| `smile0711/ctr-1:access-rights-update` | — | 7 | none | **REFERENCE ONLY** (`HireRoles.vue`, behind 86) |
| `smile0711/ctr-1:post-office-access-rights-fix` | — | 2 | [#374](https://github.com/CybertownRevival/ctr/pull/374) closed | **REFERENCE ONLY** |
| `SalleeMatthew/ctr_2:Fix-Block-Home-Images` | — | 3 | none | **REFERENCE ONLY** (behind 71) |

### `beta` decomposition

`beta` is an **integration branch**, not a feature branch: 107 commits, 4 merge commits
(`pr5`, `pr410`, `pr411`, `pr412`), 162 files, +26,166/−700.

Excluding everything reachable from the standalone extraction branches leaves **68 unique
commits touching 81 unique files**. That unique payload is the real asset:

| Unit | Key commits | Notes |
|---|---|---|
| **Place Update Hub** | `c752ab83`, `986ca15c`, `c8b21bd7`, `673dcb6c`, `f12803dd`, `bcc76668` | Capability-driven hub; the only source for Colony/Neighborhood Update. No standalone branch exists. |
| **Place information split** | `7a59c9fe`, migration `20260729010000_split_place_information` | Separates public information from administrative description. |
| **Role dedupe migration** | `49c35f7e` → `20260717120000_dedupe_role_rows.ts` | Prerequisite for the `role_assignment` seed in fork #6. |
| **Payroll eligibility** | `3b597880` *exclude non-earning roles*, `7af83c74` *broaden to XP-paying roles* | Direct source for issue #4. |
| **Home lane** | `c2b09dca`, `387d27f8`, `23f42d1a` | Owner home information, transactional reset, server-authoritative chat access. |
| **Shared libs** | `canonical-information.ts`, `sanitize-user-html.ts` | Supporting infrastructure with specs. |
| **RE research docs** | `docs/research/classic-*.md` (5 files) | Valuable independent of the code. |

Not extractable: `CLAUDE.md`, `compose.beta.yml`, `docs/handoff/*` — local deployment and
session material, not upstream content.

### Outside the current tracker

| Source | Head | Ahead | PR | Classification |
|---|---|---|---|---|
| `y3tiCrypto/cybertownrevival:master` | `15111710` | 29 | [#416](https://github.com/CybertownRevival/ctr/pull/416) closed | **EXTRACT / RECONSTRUCT** — see below |
| `DJAscendance/ctr:fix/socket-presence-foundation` | `8cb4622b` | 4 | [#412](https://github.com/CybertownRevival/ctr/pull/412) closed | **USE DIRECTLY** |
| `DJAscendance/ctr:fix/socket-reconnect-resync` | `a1bae5a2` | 10 | none | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:feat/member-data-store` | `895742fb` | 27 | fork [#7](https://github.com/DJAscendance/ctr/pull/7) | **EXTRACT / RECONSTRUCT** |
| `DJAscendance/ctr:feat/roster-privacy` | `1ae407f0` | 30 | fork [#8](https://github.com/DJAscendance/ctr/pull/8) | **EXTRACT / RECONSTRUCT** |
| `smile0711/ctr-1:voting-system` | — | 8 | none | **EXTRACT / RECONSTRUCT** (behind 53) |
| `smile0711/ctr-1:Vote-Board` | — | 5 | none | **REFERENCE ONLY** |
| `smile0711/ctr-1:token-refresh`, `new-token-policies` | — | 3, 1 | none | **REFERENCE ONLY** (auth hardening) |
| `smile0711/ctr-1:vue3` | — | 1 | none | **REFERENCE ONLY** (Vue 3 migration spike) |
| `theotherredman/ctr:inbox-multi-delete` | — | 7 | [#391–393](https://github.com/CybertownRevival/ctr/pull/393) closed | **REFERENCE ONLY** |
| `SalleeMatthew/ctr_2:HowDoI` | — | 1 | none | **SUPERSEDED** by `DJAscendance/ctr:upstream/citizen-directory` |

### PR #416 — the largest single recovered asset

29 commits, 36 files, **+6,104/−2,873**, based cleanly on current master (`behind=0`).
Closes roughly **40 numbered upstream issues** including #4, #7, #8, #9, #20, #27, #31,
#35, #40, #69, #70, #78, #86, #92, #93, #94, #98, #100, #105, #117, #118, #119, #135,
#138, #141, #144, #147, #159, #166, #174, #177, #179, #181, #187, #193, #196, #218, #227,
#284, #286, #291, #295, #301, #311, #315, #364, #367, #369, #378, #387, #401.

**It was not closed for being wrong.** It was closed for being too large to review. On the
PR thread, upstream maintainer @smile0711 wrote:

> *"For the record, I agree, it was good stuff. I asked for it to be broken up into
> smaller pieces and it was decided they did not want to do it themselves. Yeti did offer
> for me to go in and split it up myself."*

That is a standing, maintainer-stated invitation to split it up. It merges cleanly against
every other open PR. Splitting it into reviewable slices is probably the single
highest-value/lowest-risk recovery action available.

> ⚠ **Overlap warning:** #416 commit `9094087a` *"Fix #69: Socket times out after idling"*
> and `863248f8` *"Fix #40: Relocate socket server to live within the api app"* address the
> same issue #69 as `DJAscendance/ctr:fix/socket-presence-foundation` /
> `fix/socket-reconnect-resync`. These are **competing implementations**. Pick one before
> either is proposed upstream.

---

## PR / branch supersession map

| Older | → | Newer | Basis |
|---|---|---|---|
| [#321](https://github.com/CybertownRevival/ctr/pull/321) *City jobs* (closed) | → | [**#322 MERGED**](https://github.com/CybertownRevival/ctr/pull/322) 2025-01-03 | Same branch `smile0711:city-jobs`, re-opened. Head `71afed88` **is an ancestor of master**. |
| `dashed:52-implement-jobs-system` (2023) | → | `smile0711:Jobs-Update-2` → `city-job-update` → `city-jobs` | Reimplemented at each step, **not** ancestral. |
| `DJAscendance:feature/home-image-moderation` | → | `upstream/home-image-moderation` | Rebased onto upstream |
| `upstream/home-image-moderation` | → | `upstream/home-image-upload` | `a3baf19` adds block-scoped `canModerateHome` |
| fork [#3](https://github.com/DJAscendance/ctr/pull/3) (merged in fork only) | → | `upstream/home-image-upload` | Upstream-based equivalent; #3 never left the fork |
| home-image commits inside fork #6/#9/#10/#11 | → | `upstream/home-image-upload` | Stale 2026-07-17 copy vs 2026-07-20 lane |
| `DJAscendance:fix/classic-place-admin-*` (4) | → | `DJAscendance:beta` | beta contains all four |
| `SalleeMatthew:HowDoI` | → | `DJAscendance:upstream/citizen-directory` | Both implement a How Do I? modal |

### Correction to prior reporting

Earlier phase-1 notes described [#321](https://github.com/CybertownRevival/ctr/pull/321)
as closed-unmerged recovered material. That is misleading: the **same branch** was
re-opened as [#322](https://github.com/CybertownRevival/ctr/pull/322) and **merged on
2025-01-03**. The City Jobs system in upstream today *is* that work. The restoration
problem is not that City Jobs was never built — it is that the merged system was never
fully wired (place scoping, worker UI).

---

## City Jobs crosswalk

| Issue | Best source | Other sources | Missing work | Depends on |
|---|---|---|---|---|
| [#1](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/1) A1 | `DJAscendance/ctr:fix/access-rights-place-scoping` — 6 own commits | fork #9, #10; `beta` `49c35f7e` dedupe migration | Reconstruct on master; drop inherited home-image commits | #3 |
| [#2](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/2) A2 | **New work** | `smile0711/ctr-1:access-rights-update` (`HireRoles.vue`) | Place selector; policy for existing `place_id = NULL` rows | #1, #3 |
| [#3](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/3) A3 | *decision* | see evidence below | Owner decision | — |
| [#4](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/4) B1 | `DJAscendance/ctr:fix/daily-credit-await` — 2 own commits | `beta` `3b597880`, `7af83c74`; `dashed/ctr:role-cron-async` | Income filter on payroll query; wallet locking | — |
| [#5](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/5) Colony Update | `DJAscendance/ctr:beta` — `c752ab83`, `986ca15c`, `7a59c9fe`, `673dcb6c`, `f12803dd` | `bcc76668` permission tests | Extract onto master; **no standalone branch exists** | #1 |
| [#6](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/6) Nbhd Update | `beta` `986ca15c` + `place-map-backgrounds` | [#411](https://github.com/CybertownRevival/ctr/pull/411) closed | Reconcile hub vs map-background lanes | #1 |
| [#7](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/7) Access Rights | `fix/access-rights-place-scoping` `e514c60e` | smile0711 `access-rights-update`, `fix-access-2`, `post-office-access-rights-fix` | Controller, routes, SPA — `place_role_access` has **zero callers** | #1, #2, #3 |
| [#8](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/8) Block CHECK | `DJAscendance/ctr:upstream/home-image-upload` — 11 commits | [#410](https://github.com/CybertownRevival/ctr/pull/410) closed; fork #3; `SalleeMatthew/ctr_2:Fix-Block-Home-Images` | Reconcile `canModerateHome` with #1's authority model | #1 |

### Colony Representative — new evidence for issue #3

This does **not** decide the question. It adds facts the previous audit did not have.

1. **Six commits, not two.** The role enters authority checks through
   `5e031245` / `972e7504` (2025-09-20, *"Add ColonyRepresentative and PlacesChief roles
   to access checks"*), `aabf37c6` / `dcc3b6b4` (2025-10-01, *"replace CityMayor and
   DeputyMayor with ColonyRepresentative in Block, Colony, and Hood services"*), and
   `68bd3ff0` / `a312cfa8` (*"remove canMayor and canCouncil methods; replace with
   canLeader"*). All by @smile0711. Deliberate, and executed in three passes.

2. **City Mayor and Deputy Mayor are gone from the code but still paid.** On current
   master, `CityMayor` and `DeputyMayor` appear in **zero** source files. They remain in
   `api/db/seed_data/update_roles_data.json` as **City Mayor — 400 CC/week, 1000 XP** and
   **Deputy Mayor — 375 CC/week, 1000 XP**. Colony Representative, which replaced them in
   code, is seeded at **0 CC / 0 XP**. So the city's highest-paid offices confer no
   authority, and the office that confers authority over the entire city pays nothing.

3. **An open PR reintroduces City Mayor.**
   [#418](https://github.com/CybertownRevival/ctr/pull/418) adds
   `api/src/services/live-event/live-event.service.ts` gating on
   `roleMap.CityMayor`, `roleMap.PlacesChief` and `roleMap.ColonyRepresentative`
   together, and adds a `CityMayor` branch to `member.service.ts`. If #418 lands before
   issue #3 is decided, `CityMayor` returns as a live authority role in new code ten
   months after being deliberately removed from the old.

4. **Seven call sites on master**, all unscoped: `block.service.ts:168,204`,
   `colony.service.ts:149,172`, `hood.service.ts:156,185`, `member.service.ts:75`.

---

## Other recovered restoration work

Work with real user-facing value that is **not** covered by tracker issues #1–#10.

| Area | Source | State |
|---|---|---|
| ~40 open-issue bug fixes | [#416](https://github.com/CybertownRevival/ctr/pull/416) | Closed for size; maintainer endorsed splitting |
| Socket presence / reconnect | `DJAscendance/ctr:fix/socket-presence-foundation` ([#412](https://github.com/CybertownRevival/ctr/pull/412) closed), `fix/socket-reconnect-resync` | Competes with #416's #69/#40 fixes |
| Elections / voting | `smile0711/ctr-1:voting-system` (8 commits), `Vote-Board` | Never PR'd; behind 53 |
| Citizen Directory / How Do I? / Feedback | `DJAscendance/ctr:upstream/citizen-directory` ([#409](https://github.com/CybertownRevival/ctr/pull/409) closed) | Clean, upstream-based, 6 commits |
| Member data store + roster privacy | `DJAscendance/ctr:feat/member-data-store`, `feat/roster-privacy` | fork PRs #7, #8 |
| Auth hardening (refresh tokens) | `smile0711/ctr-1:token-refresh`, `new-token-policies` | Never PR'd |
| Inbox multi-delete | `theotherredman/ctr:inbox-multi-delete` | PRs #391–393 all closed |
| Home information / reset / chat access | `DJAscendance/ctr:beta` `c2b09dca`, `387d27f8`, `23f42d1a` | Inside beta only |
| Vue 3 migration | `smile0711/ctr-1:vue3` | Single-commit spike |

## Open-upstream interaction map

Measured with real three-way merges. **`ok` = merges clean; `XX` = genuine patch conflict.**

|  | #415 | #417 | #418 | #419 | #420 | #421 | #422 | #416 |
|---|---|---|---|---|---|---|---|---|
| **#415** | — | ok | ok | ok | ok | ok | ok | ok |
| **#417** | ok | — | **XX** | ok | ok | ok | ok | ok |
| **#418** | ok | **XX** | — | ok | ok | ok | ok | ok |
| **#419** | ok | ok | ok | — | ok | ok | ok | ok |
| **#420** | ok | ok | ok | ok | — | ok | ok | ok |
| **#421** | ok | ok | ok | ok | ok | — | ok | ok |
| **#422** | ok | ok | ok | ok | ok | ok | — | ok |
| **#416** | ok | ok | ok | ok | ok | ok | ok | — |

**Exactly one real conflict exists in the entire open PR set:** #417 ↔ #418, both
@crazifil's, in `api/src/repositories/index.ts`, `api/src/services/index.ts` and
`spa/src/pages/admin/admin.vue` — barrel exports and an admin menu. Both are mechanical.

### Recovered lanes vs #417

| Lane | Files | Files shared with #417 | Real merge result |
|---|---|---|---|
| `beta` | 162 | 4 | **CLEAN** |
| `fix/access-rights-place-scoping` | 67 | 5 | **CLEAN** |
| `fix/deputy-reconciliation` | 67 | 5 | **CLEAN** |
| `fix/primary-role-atomicity` | 67 | 5 | **CLEAN** |
| `fix/daily-credit-await` | 53 | 3 | **CLEAN** |
| `upstream/home-image-upload` | 21 | 1 | **CLEAN** |
| `place-map-backgrounds` | 32 | 2 | **CLEAN** |
| `feat/mall-staff-workflow` (#422) | 69 | 3 | **CLEAN** |
| `upstream/citizen-directory` | 15 | 3 | **CLEAN** |
| #416 | 36 | 3 | **CLEAN** |

#### Correction to prior reporting

Earlier phase-1 notes stated that #417 *"soft-conflicts with almost everything queued
behind it"* and that merging it first would *"unblock the most for the least effort."*
**The evidence does not support that.** #417 changes 16 files, 8 of which are new
`news.*` files; the shared surface is four barrel/router files plus `member.service.ts`,
`App.vue` and `admin.vue`. It merges cleanly against **15 of the 16** lanes tested. Only
#418 conflicts.

The correct statement is: **#417 does not gate any restoration lane.** It should be merged
because it is approved and finished, not because anything is waiting on it. Same-file
overlap was mistaken for conflict.

---

## Candidate future tracker issues

Proposed only. Nothing has been created.

| # | Proposed title | Area | Priority | Source | Why not covered by #1–#10 |
|---|---|---|---|---|---|
| C1 | Split PR #416 into reviewable slices | Recovery | **High** | [#416](https://github.com/CybertownRevival/ctr/pull/416) | ~40 issue fixes, maintainer-endorsed split, no tracker issue exists |
| C2 | Decide the socket lane: #416 vs the presence/reconnect branches | Social | High | #416 `9094087a`/`863248f8` vs `fix/socket-presence-foundation` | Competing implementations of issue #69 |
| C3 | Restore elections / voting | Social | Normal | `smile0711/ctr-1:voting-system` | No tracker issue; never PR'd |
| C4 | Reconcile City Mayor / Deputy Mayor with Colony Representative | Decisions | **High** | seed data + [#418](https://github.com/CybertownRevival/ctr/pull/418) | #3 asks only about Colony Rep, not the two paid orphan roles |
| C5 | Land the Citizen Directory / How Do I? / Feedback lane | Worker UI | Normal | `upstream/citizen-directory`, [#409](https://github.com/CybertownRevival/ctr/pull/409) | Clean branch, closed PR, no tracker issue |
| C6 | Member data store + roster privacy | Homes | Normal | fork PRs [#7](https://github.com/DJAscendance/ctr/pull/7), [#8](https://github.com/DJAscendance/ctr/pull/8) | Outside City Jobs scope |
| C7 | Auth hardening: refresh tokens and session policy | Infrastructure | Normal | `smile0711/ctr-1:token-refresh`, `new-token-policies` | Never PR'd, never tracked |
| C8 | Inbox multi-delete | Social | Low | `theotherredman/ctr:inbox-multi-delete` | Three closed PRs, no tracker issue |

## Recommendations

Classification criteria: **USE DIRECTLY** — current, cleanly based, ready for normal
review. **EXTRACT / RECONSTRUCT** — valuable implementation, but history or base makes
direct merging inappropriate. **SUPERSEDED** — a newer source contains the intended
behavior. **REFERENCE ONLY** — useful for design or behavior, code should not be carried
forward. **DO NOT USE** — incorrect, unsafe or contradicted by newer architecture.

1. **Nothing is blocked by #417.** Merge it because it is approved. Resolve the #417/#418
   barrel conflict — it is three mechanical files and belongs to one author.
2. **B1 ([#4](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/4)) can start
   immediately.** Its own payload is two commits, it conflicts with nothing, and it stops
   the weekly payroll paying roles that earn nothing.
3. **A1 ([#1](https://github.com/Cyber-Town-Next-Gen/ctr-restoration/issues/1)) is gated
   by decisions, not by code.** Issue #3 must be answered first, and the answer should
   cover City Mayor and Deputy Mayor too.
4. **Extract from the standalone branches, never from `beta` wholesale.**
   `place-map-backgrounds`, `upstream/home-image-upload` and `upstream/citizen-directory`
   are already upstream-based and clean. `beta`'s value is its 68 unique commits.
5. **Do not carry the fork PR stacks as-is.** Each carries ~25 commits of superseded
   home-image history. Take the named own-commits only.
6. **#416 deserves its own lane.** It is the largest recovered asset in the network,
   cleanly based, and its author has already been invited to split it.

---

*No application repository was modified in producing this inventory. All findings are
reproducible from the public GitHub API and read-only git analysis.*
