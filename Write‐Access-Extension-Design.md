# Extending Write‐Access Functionality in the VOLTTRON Home Assistant Driver

## Context and Scope

The VOLTTRON Home Assistant (HA) Driver currently supports write-access only for **lights** and **thermostats/climate**. All other HA-compatible devices are read-only. This document covers extending write-access to the **switch** and **cover** domains, which are among the most common HA-compatible device types.

**In scope:** Write support for `switch` and `cover`, example registry files, updated tests, and updated documentation.

**Out of scope:** Other HA domains, live hardware testing (stretch goal), changes to core VOLTTRON architecture. 

---

## Goals and Non-Goals

**Goals:**
- Understand why write access is currently limited to `light` and `climate` ([Spike #10](https://github.com/Willliy/volttron/issues/10))
- Implement write support for `switch` (on/off) and `cover` (open/close/position)
- Provide example registry files for both domains
- Update integration tests and driver documentation

**Non-Goals:**
- Write support for domains beyond `switch` and `cover` in this sprint
- Modifying the HA REST client or authentication mechanism
- Building any configuration UI

---

## Proposed Design

The HA Driver routes write commands via a domain-based dispatch block (likely an `if/elif` chain or domain-keyed mapping). We will extend this block to recognize `switch` and `cover` entity IDs and forward the appropriate service calls to the HA REST API. The exact dispatch method will be confirmed after [Spike #10](https://github.com/Willliy/volttron/issues/10).

**Switch:** VOLTTRON point writes map to HA service calls as follows — `1`/`true` → `switch.turn_on`, `0`/`false` → `switch.turn_off`. The driver will POST to `/api/services/switch/turn_on` or `/api/services/switch/turn_off` with the entity ID as payload.

**Cover:** Writes map to three HA service calls — `0` → `cover.close_cover`, `100` → `cover.open_cover`, and `1–99` → `cover.set_cover_position` with the integer value as the position parameter. Out-of-range values will be rejected with a descriptive error. (Note: the `100` → `open_cover` vs. `set_cover_position(100)` decision is an open question — see below.)

**Registry files:** Both domains will have a corresponding example registry JSON file modeled after the existing `light.example.json`, documenting required fields (`entity_id`, `Volttron_Point_Name`, `Writable`, `Units`).

All changes are expected to be localized within the HA Driver agent class — no changes to the VOLTTRON core or the HA REST client wrapper.

---

## Alternatives Considered

**Generic dispatcher:** Accept any HA domain/service directly from the registry config without domain-specific logic. Rejected because it removes input validation and value-mapping, and requires a larger refactor inconsistent with the existing pattern.

**Separate agent per domain:** Build standalone agents for `switch` and `cover`. Rejected because it duplicates HA client logic and fragments what should be a unified integration.

---

## Risks and Tradeoffs

- **HA API version compatibility:** Service names may differ across HA versions. Mitigation: document minimum supported HA version and surface API errors clearly.
- **No live hardware testing:** All tests will be mock-based until the stretch goal is tackled. Mitigation: mock responses will be derived directly from HA API documentation.
- **Cover position ambiguity:** Writing `100` could map to either `open_cover` or `set_cover_position(100)` — these are different HA service calls. Needs team decision before implementation.
- **Scope creep:** Pressure to add more domains mid-sprint. Mitigation: this document explicitly bounds scope to `switch` and `cover`.

---

## Open Questions

1. What is the exact method/file where the write-dispatch logic lives? (Pending [Spike #10](https://github.com/Willliy/volttron/issues/10))
2. What value type should VOLTTRON use for switch writes — boolean, integer, or string? Should match existing `light` behavior.
3. For covers, should writing `100` call `open_cover` or `set_cover_position(100)`?
4. What mock setup or HA simulator is the team using for integration tests? (Tracked in [issue #15](https://github.com/Willliy/volttron/issues/15))
5. Should docs updates ([issue #16](https://github.com/Willliy/volttron/issues/16)) be done in parallel with implementation or after merge?