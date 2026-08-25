# Domain Tag Registry

**Status:** Operational registry for `domain_tag` values used with the HBC Evidence Contract v1.0.
**Owner:** HBC XO / HOD Systems.
**Registry version:** 1.0.0 · **Date:** 2026-08-25 · **Prepared by:** Rune (HOD Engineering), directive HBC-20260825-001 verification + queue item (Brief 001).

## 1. Purpose

This document is the operational procedure required by §2.1 and §8 of the HBC Evidence Contract v1.0. It records every `domain_tag` that may appear on a cross-boundary observation, who owns the tag's semantics, and the process for registering a new one. Receiving systems validate `domain_tag` against this registry: **unknown tags must be rejected until registered** (contract §6).

The registry governs the tag namespace only. Payload structure, adapters, storage, and domain semantics remain owned by the producing system's adapter; a payload-semantics change that does not alter the tag's meaning is versioned inside the payload (via the domain adapter's own versioning, e.g. `engagement_definition_version`), not by re-registering the tag.

## 2. Registered tags

| Tag | Registered | Definition | Owning adapter | Reference source_id examples | Notes |
|---|---|---|---|---|---|
| `ad_creative` | v1.0 · 2026-08-25 | Paid advertising creative material retrieved from an ad library or ads archive. | Sankofa — Meta Ad Library adapter | `meta_ad_library_ZA`, `meta_ad_library_NG` | Provenance is `OBSERVED` when directly retrieved from the source archive. |
| `pharmacy_script` | v1.0 · 2026-08-25 | Pharmacy workflow observations (scripts, debtors, COD monitoring) produced for Maximed. | Rhapsody domain adapter | `elize_maximed_20260825` | Interpreted/structured records are `MODELLED`, never `OBSERVED`. |
| `organic_content` | v1.0 · 2026-08-25 | Organic (non-advertising) content items captured from a source platform. | Sankofa / Drama Scout organic capture adapter | `organic_content_tiktok_ZA_20260825` | Direct capture is `OBSERVED`; any model-derived enrichment moves the row to `MODELLED`. |

These three tags are the examples named in contract §2.1 and are hereby confirmed as the v1.0 registered set. No other tag is registered at this time.

## 3. Registration procedure

1. **Proposal.** The producing system's owner submits to HBC XO / HOD Systems: the proposed tag (lowercase `snake_case`, max 64 chars), a one-line definition, the owning adapter, an example `source_id`, and the provenance classes the adapter may legitimately emit for it.
2. **Review.** XO / HOD Systems checks: (a) the tag is not already registered; (b) the definition does not silently overlap an existing tag's semantics; (c) the declared provenance classes respect the directional rule (`OBSERVED → MODELLED → SIMULATED`); (d) the tag has a single owning adapter.
3. **Publication.** On approval, the tag is appended to the table above with its registration version and date, and the registry version is bumped (patch for additions, per contract §7's minor/patch semantics).
4. **Rejection.** Until step 3 completes, the tag is unknown and receiving systems must reject observations carrying it (contract §6). Producers must not pre-emptively emit unregistered tags and consumers must not guess.

## 4. Renames, deprecation, and removal

- Tags are immutable once registered. A rename is a **new tag** (registered via §3) plus a deprecation notice on the old tag.
- A deprecated tag remains valid for historical observations but must not be emitted for new ones. Consumers keep supporting deprecated tags until XO / HOD Systems declares removal.
- Removal is never silent: it requires a contract-revision note and a supported-versions declaration from every consumer (contract §7).

## 5. Relationship to the shared envelope

`domain_tag` is one of the six envelope fields. The registry governs its value space only. Changes to the envelope itself (fields, validation rules, closed-envelope rule) are contract changes and follow the contract's versioning policy with XO sign-off — they are out of scope for this registry.

---

*Prepared by Rune on 2026-08-25 as part of Brief 001 verification. This file registers the v1.0 tag set named in the contract; the procedure above remains owned by HBC XO / HOD Systems.*
