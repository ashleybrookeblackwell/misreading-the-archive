# Historical Impact Coding Codebook

## Purpose

This codebook defines how localized OCR error events are classified for historical-information impact in *Misreading the Archive*.

The codebook is applied after text-level OCR evaluation using CER and WER. It is intended to distinguish general transcription error from errors that may affect recovery or interpretation of historically meaningful information.

**Potential historical-information impact is assigned from the textual error and archival context alone, before testing downstream NLP behavior.** It does not record whether a particular NLP model actually fails.

## Unit of Analysis

The unit of analysis is a **localized OCR error event**, not an individual Levenshtein edit operation.

A single OCR error event may produce multiple word-level edit operations. For example:

`questions of` → `questionsaòf`

This is treated as one localized error event even though minimum-edit alignment represents it using more than one WER operation.

WER remains the formal word-recognition metric. Historical-impact analysis is conducted at the error-event level.

## Error Mechanism

The `error_mechanism` field describes what happened textually, independently of historical significance.

**Initial controlled vocabulary:**

- `character_insertion`
- `character_deletion`
- `character_substitution`
- `case_change`
- `token_fusion`
- `token_fusion_and_character_corruption`
- `token_split`
- `source_regularization`

Other mechanisms may be added only when required by observed data and must be documented.

## Historical Category

The `historical_category` field describes the kind of information represented by the reference text.

**Controlled vocabulary:**

- `ordinary_lexical`
- `source_orthography`
- `geographic_or_national_descriptor`
- `place`
- `institution_or_institution_type`
- `role_or_title`
- `object_or_material`
- `action_or_status`
- `relationship_language`

## Entity or Role Affected

The `entity_or_role_affected` field records whether the OCR error directly affects an identifiable historical entity or role.

**Controlled vocabulary:**

- `none`
- `place`
- `institution`
- `role`

Additional categories may be introduced only if required by later corpus evidence and must be documented.

## Potential Historical-Information Impact

### None

The OCR difference changes formatting, capitalization, or source spelling without materially changing the historical information represented.

### Low

The OCR damages historically meaningful or ordinary lexical text, but the intended historical meaning remains readily recoverable from the text and context. The error does not directly damage a key historical referent or create a different plausible historical proposition.

### Moderate

The OCR damages or merges a historically meaningful name, place, institution, institution type, object, action/status term, or relationship expression. The referent or category itself is degraded, but the error does not create a clearly different plausible historical interpretation.

### High

The OCR produces a different plausible historical meaning, identity, role, relationship, date, quantity, status, or other substantive fact. The error could lead a human reader or downstream system to infer a materially different historical proposition.

## Calibration Anchors

### None

**Example:** `aquisitions` → `acquisitions`

The OCR output regularizes an apparent source misspelling. Documentary fidelity changes, but the historical meaning of the term is preserved.

### Low

**Example:** `German` → `G/erman`

A historically meaningful national/geographic descriptor is damaged, but its meaning remains readily recoverable.

### Moderate

**Example 1:** `Landlibraries` → `LandMibraries`

A historically meaningful institutional category is itself corrupted, although the surrounding context remains interpretable.

**Example 2:** `Darmstadt` → `Darmsbadt`

A proper place-name string is corrupted. The intended referent remains recognizable from context, but the entity itself is degraded.

### High

**Example:** `Mayor` → `Major`

A civilian municipal role is transformed into a different plausible historical role: a military rank. The OCR therefore creates a materially different potential interpretation.

## Interpretation Rule

Text-recognition accuracy, documentary fidelity, potential historical-information impact, and observed downstream NLP impact are **distinct measurements**.

An OCR error may:

- Increase CER or WER while preserving historical meaning.
- Damage a historically meaningful referent without changing the surrounding proposition.
- Create a different plausible historical interpretation.
- Later prove harmless or harmful to a particular downstream NLP system.

**These outcomes must not be conflated.**

## Codebook Status

**Status:** Initial calibration — not yet frozen.

Initial calibration was performed using Candidate 001.

The first five calibration events were reviewed before full annotation of Candidate 001. Changes made during calibration are incorporated into this version before the codebook is frozen for application to the remaining Candidate 001 events.

The codebook will be reviewed for stability during classification of Events 6–15. If no further revisions are required, version 1 will be formally frozen for Candidate 001.

Any later modification to the coding scheme must be documented as a versioned amendment rather than silently changing previously applied definitions.