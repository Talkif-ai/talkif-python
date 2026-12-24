# Changelog

All notable changes to `talkif` are documented here. The SDK is generated from the
public Talkif API definition; see the [API reference](https://docs.talkif.ai) for details.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). While the
version is below 1.0.0, a minor release may contain breaking changes; they are listed under
**Removed** or **Changed**.

## [Unreleased]

## [0.5.0]

Generated from the API as it runs in production on 2026-12-24.

### Added

- Billing: every charge type the charge history can be filtered by, with its name (`GET /billing/charge-types`, `billing.list_charge_types`).
- Call details: `carrier`, the phone carrier's own answer to a call attempt (SIP code, release cause, whether the phone rang), and the failure code `carrier_rejected`.
- Campaign contacts: `skip_reason` and `last_attempt_at`.
- Flow versions: `published_by_name` and `change_count`. Phone numbers: the `flow_version` a number is pinned to.
- Flow definitions: `speak_before_tools` on an agent.
- Web calls: an unusable SDP offer is a `BadRequestError` (400).
- Error codes `daily_budget_reached` and `mcp_tool_try_limited`.

### Changed

- **Breaking:** `billing.list_charges` takes `start_date` and `end_date` as `datetime.datetime` (were strings).
- Descriptions: an agent's actions are `tts_say` and `wait` only; an empty string clears a contact field; a function URL is absolute, with placeholders in the path only; the services a cost breakdown can list.

### Documentation

- README: AI agents (Claude Code, Cursor or another MCP client) are pointed to the Talkif MCP server instead of the SDK, with a link to [MCP server](https://docs.talkif.ai/integrate/mcp). Removed the outdated "pre-release, not published" note.

## [0.4.0] — 2026-12-01

Generated from the API as it runs in production on 2026-12-01.

### Added

- Calls: list a call's open follow-ups and mark one done or dismissed (`GET /calls/actions`, `PATCH /calls/actions/{actionId}`); list active calls and call history; full call details; end a live call (`POST /calls/{callId}/end`).
- Web calls: create, read, cancel and test a browser call, fetch ICE servers and relay the SDP offer (`/calls/webrtc`).
- `POST /calls` answers `202` with `type: "queued"` (`queue_id`, `position`, `estimated_wait_seconds`) when the call waits for capacity.
- Flows: duplicate, save as template, change status, update tags, list published flows. Account templates: list and delete.
- Billing: cost breakdown per campaign and per phone number. Phone numbers: owned numbers and per-number usage.
- Campaigns: counts per status. Contacts: import preview. Transfers: per-member stats. Models: default TTS voices. Events: `GET /ws/events` call-event stream.
- Pricing: platform fee, plans, top-up and limit levels on the public pricing response. New error codes for plans, App Store / Google Play purchases, destination rules and spend caps.

### Changed

- `PhoneNumberPricing` follows the provider's shape: `country`, `iso_country`, `phone_number_prices`, `price_unit` (replaces `countryCode`, `countryName`, `pricePerMonth`, `priceUnit`).
- Now always present: `postCallNotifications` and `transcribeAfterTransfer` on flow details, `agentText` on STT capabilities, `limitLevels` and `topUp` on public pricing.
- Call windows (`startTime`/`endTime`) are wall-clock times in each contact's local time zone when `respectContactTimezone` is on (the default); the description no longer says UTC.

### Removed

- `GET /permissions` and `GET /roles` (no longer served) and their types (`AccountRole`, `PermissionsResponse`, `RoleDefinition`, `RolesResponse`).
- `MakeCallRequest`: `source`, `campaignId`, `campaignContactId` — the API always ignored them.
- Error codes `phone_number_in_use` (now `phone_already_registered`) and `phone_verification_code_used`.

## [0.3.0] — 2026-10-04

### Added

- Models: `deprecation` on `LlmModel`, `SttModel` and `TtsModel` — a `ModelDeprecation` with
  `retires_on` and `replaced_by` when a model is scheduled for retirement. Until that date the
  model works as before; from that date calls on it run on the named replacement from the same
  provider. See [When a model is retired](https://docs.talkif.ai/build/choose-models-and-voices#when-a-model-is-retired).

## [0.2.0] — 2026-10-02

### Added

- `transfers`: transfer destinations and destination groups (`create_destination`, `list_destinations`, …, `create_group`, `list_groups`, …), testing an
  app destination and rotating its signing secret, its delivery log, accepting or declining
  transfer offers (`accept_offer`, `decline_offer`, `get_offer`), and member tags, available hours and availability
  (`list_members`, `set_member_tags`, `set_member_hours`, `set_member_availability`, …).
- `accounts`: `get_roles()` and `get_permissions()`.
- `calls`: `calls.list_calls()` — one paginated list of calls, filterable by status.
- `public_calls`: `public_calls.create_call()`, `get_call_status()`, `relay_offer()` and `end_call()` use the documented `/public/calls` paths.

### Removed

- `calls`: `calls.get_active_calls()` and `calls.get_call_history()` are replaced by `calls.list_calls()`. The endpoints still answer, so 0.1.x keeps
  working, but they are no longer part of the SDK.

## [0.1.1] — 2026-09-12

### Changed

- List methods for billing, calls and voice agents take `limit`/`offset` and return typed
  list responses.

### Fixed

- Auto-pagination starts at the first item instead of skipping it.

## [0.1.0] — 2026-09-12

### Added

- First release: calls, public (embedded) calls, voice agents and their functions and
  templates, phone numbers and providers, contacts, do-not-call, campaigns, schedules,
  billing, analytics, models and error codes.

[Unreleased]: https://github.com/Talkif-ai/talkif-python/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/Talkif-ai/talkif-python/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/Talkif-ai/talkif-python/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Talkif-ai/talkif-python/releases/tag/v0.1.0
