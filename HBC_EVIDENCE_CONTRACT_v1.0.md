# HBC Evidence Contract v1.0

**Status:** Canonical architecture contract, pending independent verification by Rune  
**Owner:** HBC XO / HOD Systems  
**Contract version:** 1.0.1  
**Document date:** 2026-08-25

## 1. Purpose and scope

The HBC Evidence Contract defines the minimum shared interface for observations exchanged across the five HBC systems: **Drama Scout, Resonance, Sankofa, Sextant, and Agra Veda**. It governs the metadata envelope that must accompany every observation crossing a system boundary, regardless of the domain adapter or internal implementation that produced it.

The contract exists to preserve provenance, temporal meaning, domain identity, and schema compatibility while allowing each system to evolve independently. A receiving system may therefore validate whether an observation is admissible without needing to understand the producing system's internal database, prompts, models, collection methods, or processing pipeline.

This contract deliberately does **not** govern domain-specific payload structures, adapter internals, storage technologies, user interfaces, model architectures, collection procedures, engagement taxonomies, or operational retention controls. Those concerns remain owned by the relevant domain adapter and system. The shared contract governs only the six-field envelope and the rules for interpreting and validating it.

> **Normative principle:** Domain payloads may vary; the shared envelope may not. Every cross-boundary observation must carry exactly the six envelope fields defined in this document, while domain-specific content remains inside the adapter-produced payload.

## 2. The six-field envelope

Every observation crossing a system boundary carries exactly this envelope:

```json
{
  "provenance_class": "OBSERVED",
  "source_id": "meta_ad_library_ZA",
  "domain_tag": "ad_creative",
  "period_start": "2026-08-25T00:00:00Z",
  "period_end": "2026-08-25T23:59:59Z",
  "schema_version": "1.0.0"
}
```

The envelope is intentionally closed. No seventh shared field may be added without a contract version change and XO sign-off. A domain adapter may retain additional metadata internally, but it must not expose that metadata as part of the shared envelope.

### 2.1 Field definitions

| Field | Type | Required | Valid values and constraints | Ad creative example | Pharmacy script example | Organic content example |
|---|---|---:|---|---|---|---|
| `provenance_class` | String enum | Yes | Exactly one of `OBSERVED`, `MODELLED`, or `SIMULATED`. The value records the strongest permissible provenance state reached by the observation. It is directional and cannot move backward. | `OBSERVED` — creative retrieved from a specified ad library. | `MODELLED` — interpretation or structured representation produced from script evidence. | `OBSERVED` — post or content item captured from a source platform. |
| `source_id` | String | Yes | Stable identifier for the source or source event. It must be non-empty, reproducible within the producing system, and sufficiently specific to distinguish the origin. | `meta_ad_library_ZA` | `elize_maximed_20260825` | `organic_content_tiktok_ZA_20260825` |
| `domain_tag` | String enum-like tag | Yes | A non-empty domain identifier owned by the adapter registry. v1.0 examples are `ad_creative`, `pharmacy_script`, and `organic_content`. Unknown tags must be rejected until registered. | `ad_creative` | `pharmacy_script` | `organic_content` |
| `period_start` | ISO 8601 datetime string | Yes | A valid ISO 8601 datetime with an explicit timezone or UTC marker. It identifies the beginning of the observation period. | `2026-08-25T00:00:00Z` | `2026-08-25T09:00:00+02:00` | `2026-08-24T00:00:00Z` |
| `period_end` | ISO 8601 datetime string | Yes | A valid ISO 8601 datetime with an explicit timezone or UTC marker. It identifies the end of the observation period and must not precede `period_start`. **`period_end` may not be null.** For observations where the source period has no confirmed end (e.g. an active ad still running at time of capture), `period_end` must be set to the observation snapshot datetime — the datetime the record was retrieved from the source. Open-interval semantics (e.g. `still_active: true`) are carried in the domain payload, not the shared envelope. | `2026-08-25T23:59:59Z` | `2026-08-25T09:30:00+02:00` | `2026-08-25T23:59:59Z` |
| `schema_version` | Semver string | Yes | A valid semantic version such as `1.0.0`. It identifies the envelope and contract semantics used by the producer. It must be bumped when field definitions, validation rules, or `engagement_definition_version` semantics change. | `1.0.0` | `1.0.0` | `1.0.0` |

### 2.2 Envelope semantics by domain

For **ad creative**, the adapter may contain creative text, media references, placement, advertiser information, or performance measures inside its private payload. The envelope identifies whether the creative was directly captured, interpreted, or forecast, where it came from, which period it represents, and which contract semantics apply.

For **pharmacy script**, the adapter may contain script text, call metadata, persona information, coding outputs, or domain-specific engagement definitions inside its private payload. The envelope does not expose or standardize those internals; it only makes their provenance, source, domain, time range, and schema semantics explicit.

For **organic content**, the adapter may contain post text, media references, platform metadata, creator information, or engagement observations inside its private payload. The envelope remains identical even when the domain payload and producing system differ.

## 3. The three rules

### Rule 1 — Provenance class is directional and irreversible

Provenance may move only forward through the following sequence: `OBSERVED` to `MODELLED` to `SIMULATED`. An observation may retain its current class when no transformation occurs, but it may never move in reverse. `OBSERVED` means the relevant evidence was directly harvested or captured. `MODELLED` means evidence has been transformed, interpreted, inferred, or structured by a model or analytical process. `SIMULATED` means a forecast, scenario, or synthetic output has been produced from observed or modelled inputs.

The rationale is epistemic integrity. A transformation can add interpretation or hypothetical content, but it cannot restore direct observation that no longer exists. A forecast labelled `OBSERVED` must therefore be rejected at ingestion rather than silently corrected, because silent correction hides a producer defect and can make downstream decisions appear evidence-backed when they are not.

**Concrete failure example:** Agra Veda produces a forecast of likely future response from a modelled signal and labels it `OBSERVED`. A receiving system must reject the envelope. It must not rewrite the value to `SIMULATED`, because doing so would conceal the provenance error and weaken auditability.

### Rule 2 — Provenance classes may never be silently blended

A dataset containing both observed and simulated rows is invalid if the provenance distinction is represented only once at dataset level or is omitted from individual rows. Mixed-provenance datasets must carry explicit provenance on every row or observation. The envelope travels with each observation, not merely with the batch that contains it.

The rationale is that aggregation can otherwise erase the difference between evidence and hypothesis. A downstream consumer must be able to filter, compare, reproduce, and qualify results by provenance class. Dataset-level labelling is insufficient because a single aggregate can contain materially different epistemic statuses.

**Concrete failure example:** Sextant exports a table that combines directly harvested ad observations with Agra Veda simulations and labels the whole file `MODELLED`. The file is invalid. Each row must retain its own envelope, with direct observations marked `OBSERVED` and simulations marked `SIMULATED`; otherwise the receiving system must reject the batch.

### Rule 3 — `schema_version` is mandatory, not advisory

Every envelope must include `schema_version`. A producer must bump the version whenever a field definition, validation rule, or `engagement_definition_version` semantic changes. Consumers must use the version to select the appropriate validation and interpretation behavior. Missing, malformed, or semantically incompatible versions must cause rejection rather than best-effort acceptance.

The rationale is to prevent silent drift. The version marker makes changes visible at the boundary, allowing producers and consumers to coordinate migrations and preserving the meaning of historical observations.

**Concrete historical failure example:** During Resonance development, South African persona framing was silently applied to Nigerian persona calls across **19 of 76 planned calls** because semantic content drifted without a version marker. The absence of a version signal allowed a materially different interpretation to pass as if it were governed by the same semantics. This is exactly the failure that mandatory versioning is designed to catch: a semantic change must be marked, reviewable, and rejectable by consumers that do not yet support it.

## 4. Domain adapter pattern

A domain adapter is the boundary-owned component that converts a system's private payload into a contract-compliant observation. The adapter keeps domain-specific structure private and emits the six-field envelope alongside, or as the metadata wrapper for, the payload. Consumers depend on the envelope and the registered domain adapter contract; they do not depend on the producer's internal tables, prompts, models, or storage layout.

The adapter must derive provenance from the actual operation performed, assign a stable source identifier, use a registered domain tag, normalize the observation period to explicit datetimes, and declare the schema version used. It must never infer or silently repair provenance after the fact.

### 4.1 Pseudocode example: organic content adapter

```text
function wrapOrganicContent(private_record):
    class = determine_provenance(private_record.operation)

    if class == "OBSERVED" and private_record.operation != "direct_capture":
        reject("OBSERVED requires direct capture")

    envelope = {
        "provenance_class": class,
        "source_id": stable_source_id(private_record.platform,
                                       private_record.content_id,
                                       private_record.capture_date),
        "domain_tag": "organic_content",
        "period_start": to_iso8601(private_record.period_start),
        "period_end": to_iso8601(private_record.period_end),
        "schema_version": "1.0.0"
    }

    validate_envelope(envelope)
    return {
        "envelope": envelope,
        "payload": private_record.domain_payload
    }
```

The returned `payload` may contain any fields governed by the organic-content adapter, but those fields are not part of the shared envelope. An adapter for ad creative or pharmacy script follows the same boundary pattern while using its own private payload and registered `domain_tag`.

## 5. Provenance propagation diagram

```text
                         transformation / interpretation
                    Resonance or Sextant produces MODELLED
                                      │
                                      ▼
Sankofa harvests OBSERVED ─────────► MODELLED
          │                           │
          │                           │ forecasting / scenario generation
          │                           ▼
          └──────────────────────► Agra Veda produces SIMULATED

Allowed direction: OBSERVED ─────────► MODELLED ─────────► SIMULATED
Forbidden direction: SIMULATED ─────► MODELLED ─────► OBSERVED
```

Sankofa is the named harvesting system for directly captured observations. Resonance and Sextant may produce modelled observations through transformation or interpretation. Agra Veda produces simulated observations through forecasting or scenario generation. Drama Scout consumes and/or produces domain observations according to its adapter registration, but no system may claim a provenance class stronger than the operation actually supports.

## 6. Validation rules

A receiving system must validate the envelope before accepting the observation or making it available to downstream consumers. Validation must be deterministic, explicit, and recorded with the acceptance or rejection outcome.

| Check | Acceptance condition | Rejection condition |
|---|---|---|
| Envelope shape | The shared envelope contains exactly the six required fields and no additional shared fields. | Any required field is missing, duplicated, null, or an unapproved seventh envelope field is present. |
| `provenance_class` | The value is exactly `OBSERVED`, `MODELLED`, or `SIMULATED`, and is consistent with the producer operation and declared transition. | The value is unknown, misspelled, contradictory to the operation, or moves backward in the provenance sequence. |
| Provenance mixing | Every observation in a batch carries its own envelope and provenance class. | A mixed-provenance batch has only dataset-level provenance or silently blends classes. |
| `source_id` | The string is non-empty and stable enough to identify the source or source event. | It is absent, empty, ambiguous, or unusable for traceability. |
| `domain_tag` | The tag is non-empty and registered for the receiving environment. | The tag is unknown, unregistered, or inconsistent with the adapter payload. |
| Time fields | Both values are valid ISO 8601 datetimes with explicit timezone information, and `period_start` is no later than `period_end`. | Either value is malformed, timezone-free where timezone is required, or the interval is reversed. |
| `schema_version` | The value is a supported semantic version and the receiving system has a compatible validator for it. | The field is missing, malformed, unsupported, or semantically incompatible with the consumer. |
| Payload boundary | Domain-specific content is carried inside the adapter payload and does not redefine the shared envelope. | Domain internals are presented as shared contract fields or the payload contradicts the envelope. |

A rejection is a contract event, not a silent repair opportunity. The receiver should return the failing field or rule, the producer and source identifiers when available, and the supported contract versions. The receiver must not downgrade provenance, invent timestamps, guess a domain tag, or substitute a schema version in order to force acceptance.

## 7. Versioning policy

`schema_version` follows semantic-version notation. Version changes are required when the meaning or validation of the shared interface changes. A patch increment is appropriate for a backward-compatible clarification that does not alter field meaning or acceptance behavior. A minor increment is appropriate for backward-compatible contract additions approved for the shared interface. A major increment is required when existing field meanings, requiredness, validation behavior, provenance semantics, or compatibility guarantees change.

The version must be bumped whenever any of the following occurs: a field definition changes; a valid-value set or validation rule changes; the interpretation of a required field changes; the semantics of `engagement_definition_version` change; or the closed-envelope rule is altered. Domain-adapter payload changes that do not alter the shared envelope may be versioned within the adapter and do not automatically require a shared contract bump.

The **HBC XO / HOD Systems owner** is responsible for proposing and documenting a version change. **XO sign-off is required before any new shared schema version is published or treated as canonical.** Producers and consumers must declare the versions they support and must reject unsupported versions rather than silently applying the nearest known interpretation. Historical observations retain the version under which they were produced; they are not rewritten merely because a newer contract exists.

## 8. Known open questions

This v1.0 contract intentionally leaves several governance and implementation questions unresolved. Cross-border data handling, including jurisdiction-specific transfer restrictions and localization requirements, has not yet been standardized. Retention policy by domain, including deletion timing, archival status, and legal holds, remains outside this contract. The registry and ownership process for new `domain_tag` values is described only at a principle level and needs an operational procedure.

The contract also does not yet define a shared identifier for linking related observations across systems, a common mechanism for cryptographic integrity or signatures, a formal timezone policy beyond requiring explicit timezone information, or a complete compatibility matrix for consumers supporting multiple schema versions. It does not settle how corrections to source observations should be represented, how disputed observations should be flagged, or whether adapter payloads require a shared minimum audit trail. These questions should be resolved in a future contract revision without weakening the six-field boundary or the three provenance rules.

## References

[1]: https://semver.org/ "Semantic Versioning 2.0.0"

[2]: https://www.iso.org/iso-8601-date-and-time-format.html "ISO 8601 Date and Time Format — International Organization for Standardization"

---

**End of HBC Evidence Contract v1.0**

> This document is an architecture contract. Rune will independently verify the commit and review the document for architectural consistency before it is filed as canonical.

> **Implementation note:** The contract defines `schema_version` semantics for `engagement_definition_version` changes even though `engagement_definition_version` is not one of the six shared envelope fields. If that domain-specific semantic is promoted into or changes the shared interface, the versioning policy applies.
