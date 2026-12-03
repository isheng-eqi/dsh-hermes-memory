# Changelog

## Unreleased

- Address [#30](https://github.com/isheng-eqi/dsh-hermes-memory/issues/30): add the three-state background-review acknowledgement agreed for [#26](https://github.com/isheng-eqi/dsh-hermes-memory/issues/26) point 3. A fresh snapshot with no explicit `backgroundReview.enabled` starts as `awaiting-acknowledgement`, sends zero review requests, and shows a one-time Memory panel confirmation with **Enable** / **Keep off**. The decision is stored as typed `reviewAcknowledged` metadata beside `pending` / `reviews` and fails closed to unset; explicit config wins; snapshots that already contain review records migrate to acknowledged (`source: migration`). The status payload and Memory panel expose the acknowledgement source (`source` / `at`) and mark a migrated auto-enable. Thanks to [@kuangmi-bit](https://github.com/kuangmi-bit) for the design.
- Disclose in both README install notices that each background review sends the available conversation text up to the triggering turn (user messages, assistant replies, and text from tool results) and saved context from enabled memory banks to the review model, and that a separately configured review provider receives that content. Thanks to [@crwvrosenblum](https://github.com/crwvrosenblum) for the documentation in [PR #28](https://github.com/isheng-eqi/dsh-hermes-memory/pull/28).

## 2.1.0 — 2026-11-27

- Support the current DSH `connection.admit` authentication surface through optional `connection.authentication` injection, alongside the older `connection.requestRejection` path; this fixes panel HTTP routes reporting `auth_service_unavailable` on DSH 0.2.3 without requiring connection services in TUI/headless hosts. The dynamic Host sandbox, which withholds `ctx.inject`, keeps the legacy path.
- Move the Memory panel from the `sidebar.footer.action` + `shell.overlay` modal to a global `main` panel opened from `sidebar.panellist`. The React slot UI, theme tokens, locale following, row-version CAS, storage-safety handling, and existing entry workflows remain in the client; no iframe page is served.
- Replace the brain emoji sidebar icon and dynamic statistics title with a simple monochrome notebook glyph that inherits the host row color and matches the neighboring panel icons.
- Address [#26](https://github.com/isheng-eqi/dsh-hermes-memory/issues/26): state the typical 1–2 requests per background review next to the 16-request ceiling in both install banners, and document the review record's `status` / `iterations` / `toolCalls` / `writes` / `pending` / `usage` fields plus the correct way to estimate cost from them, instead of publishing price estimates. Thanks to [@kuangmi-bit](https://github.com/kuangmi-bit) for the feedback.
- Localize the Memory panel and the dynamic statistics card in Simplified Chinese and English, as offered in [#22](https://github.com/isheng-eqi/dsh-hermes-memory/issues/22). Both follow the DSH interface language through the optional `locale` service (Chinese locales use Chinese, other languages use English) and switch live without losing drafts. The service is not added to `inject`, so hosts without it still load the plugin and keep the previous language of each client. Recovery, conflict, status and action labels and accessible names are translated; server-provided error details stay verbatim. The collapsed 56px sidebar rail keeps a compact glyph entry because a localized word cannot fit; its accessible name stays localized.
- Resolve [#20](https://github.com/isheng-eqi/dsh-hermes-memory/issues/20): use the selected row version and full text together to edit or remove one of several identical-text entries, retaining stale-version and delete/recreate protection.
- Resolve [#21](https://github.com/isheng-eqi/dsh-hermes-memory/issues/21): expose stable panel error codes and persistent storage status; distinguish login/reload requirements from retryable reads, retain local drafts without stale resubmission, and show actionable conflict recovery.
- Resolve [#22](https://github.com/isheng-eqi/dsh-hermes-memory/issues/22): improve row-action contrast and targets, accessible names, modal focus and keyboard handling, and word wrapping. Replace the damaged panel image with a synthetic-data screenshot and embed it in both READMEs. Thanks to [Bounty13](https://github.com/Bounty13) for the detailed reproductions and accessibility review.
- Integrate [#17](https://github.com/isheng-eqi/dsh-hermes-memory/pull/17), [#18](https://github.com/isheng-eqi/dsh-hermes-memory/pull/18), and [#19](https://github.com/isheng-eqi/dsh-hermes-memory/pull/19): bind approval pins and mutation targets, keep owner approvals outside model retry lockout, persist review usage through compaction, improve scheduling, and normalize Unicode/CJK search. Follow-up regressions cover legacy plugin-source exclusion and supplementary-Han bigrams by code point. Thanks to [@victorftrdba](https://github.com/victorftrdba) for the implementation and tests.
- Integrate the contributor and agent guidance from [#11](https://github.com/isheng-eqi/dsh-hermes-memory/pull/11), updated for the current strict pinned-host verification gate. Thanks to [Magnus Hedemark (@magnus919)](https://github.com/magnus919) for the bilingual contribution.

- Add row-version preconditions to the updated official panel's direct `replace` / `remove` calls, rejecting change-back, identical-text recreation, and pre-reload stale forms with HTTP 409 while retaining drafts. Preserve legacy string lists and unversioned HTTP behavior without a new persisted format; agent tools, approvals, and `patch` / `batch` are outside this protocol.
- Clarify that same-instance panel/model/background writes already share one queue and full-old-text panel checks. Name the default host-JSON lost-update hazard for separate processes or backend instances sharing cached files, and distinguish it from opt-in native storage protection. Add a configuration example for selecting a tested low-cost review model and complete reusable introductions that disclose default additional requests, opt-out, and model overrides. Thanks to [Devio (@D0xedDevi0)](https://github.com/D0xedDevi0) for testing and feedback.

- Address [#16](https://github.com/isheng-eqi/dsh-hermes-memory/issues/16): require main-unit ownership before runtime recovery, persist entry sequence high-water marks, and add opt-in native `storageRoot` protection with a shared lease, external-change checks, and bounded Windows rename retries. Keep default host-JSON limits explicit.
- Add owner-only export and history-detail compaction in the Memory panel and an offline backup/compaction/v1-extraction command. Keep replay claims, proposal identities/hashes, and complete unresolved approval evidence; no total metadata cap or automatic downgrade is claimed. Thanks to [BrierAinz](https://github.com/BrierAinz) for the persistence feedback.

- Put default background-review requests, quota/cost impact, and the opt-out setting before installation in both READMEs. Add reusable outreach wording that matches v2.0.0, correcting earlier emails that said the plugin made no separate LLM requests. Thanks to Simin Yuan and Aleksandar for pointing out the mismatch.

- Archive the obsolete lifecycle design, distinguish static and dynamic message sources, and document resource and runtime-metadata retention limits. Thanks to [Magnus Hedemark (@magnus919)](https://github.com/magnus919) for PRs #8–#10 and #12–#14.
- Add offline quality scoring, synthetic resource characterization, and pinned-host release CI. Harden the release runner against inherited Node test filters/shards; normalize mirror generation across LF/CRLF checkouts. Require successful review outcomes and complete disposal in resource reports, and count replayed user evidence across all phases.
- Add ten offline Hermes compatibility scenarios with fixed upstream sources and explicit DSH storage/response differences, following Eric's suggestion. These tests cover a selected reviewed subset and do not detect newer upstream changes.

- Require an exact full-entry match for panel edits and deletes, so stale rows cannot modify another entry through substring matching. Thanks to [Teo (@teo-nex)](https://github.com/teo-nex) for [PR #3](https://github.com/isheng-eqi/dsh-hermes-memory/pull/3) and four static/dynamic regression cases.
- Keep the active edit draft until save or cancel, including after list reordering or removal of its original entry. Show save errors next to the editor and require an inline full-text confirmation before deletion.
- Add five panel regression tests covering draft protection, save retry errors, refreshed or missing entries, and delete confirmation/failure behavior.
- Add a complete English README and reciprocal language links, include it in the published package, and clarify the additional background model requests and default limits in both introductions.

## 2.0.0 — 2026-11-11

Built-in memory behavior is pinned to Hermes `c0c4357744d1a6994d332b826aea4c77fcccaf38` and adapted to current DSH v4 session persistence.

- Add periodic background model review after successful responses, every 10 genuine user turns by default. Inherit the actual parent request route, isolate review tools, cap requests at 16, cancel and drain on unload, and persist trigger outcomes to avoid duplicate runs after reload.
- Require an explicit enabled target and expose `operations` with add, unique-span patch and remove. Preserve internal panel editing compatibility, typography-aware entry location, Unicode budgets, final-budget atomic batches and nonempty consolidation protection.
- Add independent bank switches and durable proposals. Background changes to existing entries require review; approval pins full entries and identities, rejects stale proposals, and never replays an uncertain application automatically. Model-visible pending lists exclude disabled banks after reload; authenticated owner management retains them.
- Replace removed `session.events` reads with async registered projections. Preserve request-series decisions and producer-owned message sources accepted by the real v4 encoder.
- Quarantine any rejected durable publication until reopen. Preserve current v2 memory data and retain v1 recovery records. Runtime metadata uses a separate storage unit.
- Generate the dynamic Host mirror from the same source modules. Dynamic sandboxes explicitly report background review unavailable because this DSH version provides no native request cancellation controller.
- Show background status and pending proposals in the existing authenticated memory panel. Add exported English/Chinese metadata and an original icon.
- Add real JSONL and Zstandard write/close/reopen tests, real JSON storage, real current Session/projections and a real LLM service with an isolated test adapter. Cover the complete tenth-user-turn review, durable write, reopen and fresh-session injection path.

Background review adds model requests. Existing memory is preserved; the model-facing memory schema and default automatic behavior change in this major version. See the README for DSH platform boundaries and recovery procedures.

## 1.2.0 — 2026-11-09

Validated against DSH 0.2.2-alpha.2 (`ce7073d512`) and compared with Hermes upstream `0f0e96fc8e7fd35aba406e4a9fa341fb969d0b41`.

### Changed

- Serialize whole read/validate/commit transactions and persist each batch through a single v2 global snapshot. Both banks survive close/reopen. Existing v1 table records remain an upgrade recovery copy.
- Add unique-span `patch`; retain whole-entry `replace` for compatibility. Count Unicode code points consistently in budgets and usage, including emoji.
- Freeze initially empty banks and await cold storage initialization before injecting a session snapshot. Count consolidation failures across model steps, including empty batches; failed calls no longer suppress persistence nudges.
- Apply bounded, local memory-content checks inspired by Hermes. Block new matching content and withhold matching legacy entries from prompt snapshots without deleting their original text. Preserve normal joined emoji and natural-language joiners.
- Require the DSH owner authentication and Host/Origin trust fence on memory HTTP routes. Reject unsupported methods, malformed operations and bodies exceeding 64 KiB of UTF-8 data.

### Fixed

- Preserve the existing `slots.inject()` declaration gate; explicitly inject the slots service. Reclaim styles and registrations on unload.
- Show initial loading and retryable HTTP/business/schema errors instead of reporting empty banks. Keep drafts, editing state and last successful data on failures, ignore obsolete requests, and prevent Enter/click duplicate writes.
- Wait for pending writes before storage disposal and refuse to close another plugin's handle. Reject malformed or duplicate sequence identities; refuse unsafe sequence allocation. Quarantine unknown durable outcomes until reload.
- Avoid superlinear whitespace backtracking in content checks.

### Verification and migration

- `npm test` now runs all 85 tests. Two real-DSH checks additionally require `DSH_CLIENT_TEST_CHECKOUT`; all 85 passed with that variable set during this release.
- Authenticated original-URL browser verification covered the sidebar/panel, existing-bank reads, synthetic write/read failures, retained draft and retained last successful list.
- **Back up the memory JSON before upgrading.** First actual change writes v2. Downgrading requires restoring the old backup; earlier plugin versions do not read subsequent v2 updates.
- Added upstream MIT attribution and detailed comparison/validation notes.
