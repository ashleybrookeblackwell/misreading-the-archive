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

## Cross-Event Consistency Rules

### Token Fusion and Historically Meaningful Expressions

Token fusion occurs when two reference tokens are merged into one OCR token through the loss of a word boundary.

Token fusion is classified independently of the historical significance of the affected expression. Word-level Levenshtein alignment may represent a single fusion event using multiple edit operations.

The potential historical-information impact of token fusion must be evaluated from the reference wording and archival context rather than the mechanical loss of spacing alone.

### Low versus Moderate Impact

**Low impact** is appropriate when a fused or corrupted expression remains readily recoverable and does not directly degrade a historically meaningful referent, category, or relationship expression.

**Moderate impact** is appropriate when the fusion directly merges or degrades an expression identifying a historically meaningful institution, place, object/material category, action/status, or relationship, even when the intended meaning remains recoverable.

A moderate classification requires an explanation of which historically meaningful expression was affected and how the OCR altered its textual representation.

Neither token fusion nor the historical importance of the surrounding document is sufficient, by itself, to establish moderate impact.

### Calibration Examples

| Event | Reference → OCR | Impact | Rationale |
|---|---|---|---|
| 2 | `questions of` → `questionsaòf` | Low | Ordinary lexical expression is damaged, but the historical proposition remains recoverable. |
| 7 | `Statearchives at` → `Statearchivesat` | Moderate | Institution-related expression is merged with a following preposition. |
| 10 | `University library` → `Universitylibrary` | Moderate | A word boundary within an institution-type expression is lost. |
| 11 | `books of` → `booksof` | Moderate | A historically meaningful material category is merged with a following preposition. |

### Consistency Requirements

For every localized OCR error event:

1. Identify the textual mechanism independently of historical significance.
2. Determine the historical category using the verified reference and surrounding archival context.
3. Identify whether a place, institution, or role is directly affected.
4. Evaluate whether the error damages a historically meaningful expression or creates a different plausible proposition.
5. Record the reasoning for the assigned impact level.
6. Apply the same decision rule to comparable events across subsequent candidates.

Potential effects on exact-match search, tokenization, named-entity recognition, or relationship extraction may motivate downstream experiments but must not be recorded as observed failures without empirical testing.

### Ambiguous Cases

When the boundary between low and moderate remains uncertain, record the ambiguity and the competing interpretations.

Do not silently change a classification or redefine a category to accommodate an individual event.

Any substantive revision to the coding rules after the codebook is frozen must be documented as a versioned amendment.

## Interpretation Rule

Text-recognition accuracy, documentary fidelity, potential historical-information impact, and observed downstream NLP impact are **distinct measurements**.

An OCR error may:

- Increase CER or WER while preserving historical meaning.
- Damage a historically meaningful referent without changing the surrounding proposition.
- Create a different plausible historical interpretation.
- Later prove harmless or harmful to a particular downstream NLP system.

**These outcomes must not be conflated.**

## Candidate 001 - Cross-Event Calibration Audit

### Events 2 and 11 — Lexical versus Material Expressions

**Question:** Why is one damaged lexical expression low while the other, an object-category expression, is moderate?

A questionnaire can itself be a historically meaningful object. In Candidate 001, questionnaires are important because they represent a method of gathering information about archives, institutions, and potentially confiscated materials.

Event 2 (`questions of` → `questionsaòf`) receives LOW impact because the error corrupts ordinary lexical language, while the surrounding historical proposition remains readily recoverable.

Event 11 (`books of` → `booksof`) receives MODERATE impact because the fusion directly merges a historically meaningful material category (books) with the following preposition.

The distinction rests on the historical information directly affected, not simply on the fact that books are physical objects and questions are not.

### Events 7 and 10 — Institutional Token Fusion

**Question:** Does the institutional-expression rule support both moderate ratings despite their different word boundaries?

Event 7 (`Statearchives at` → `Statearchivesat`) merges an institution-related term with the following preposition.

The historical institution is not transformed into a different entity. All original letters remain intact. However, the machine-readable boundary between the institutional term and the preposition is lost.

Event 10 (`University library` → `Universitylibrary`) merges two components of an institution-type expression.

Although the university library remains recognizable, the OCR removes the boundary between the components of its institutional designation.

Both events receive MODERATE impact because historically meaningful institutional expressions are directly merged into nonstandard tokens.

The distinction between external fusion (Event 7) and internal fusion (Event 10) is retained in the annotation notes without creating additional controlled-vocabulary categories.

### Events 4 and 8 — Institutional Character Corruption

**Question:** Are character-corrupted institutional terms treated consistently?

Event 4 (`Landlibraries` → `LandMibraries`) involves character substitution.

Event 8 (`Netherlandsarchives` → `Netherlandsmarchives`) involves character insertion.

Neither error introduces a clearly different plausible historical institution, and both expressions remain recognizable from context.

However, both institutional terms are directly degraded. Therefore, both receive MODERATE potential historical-information impact.

The textual mechanisms differ, but the historical impact classification remains consistent.

### Events 6 and 15 — Status and Institutional Recipients

**Question:** Does the distinction between a historically meaningful status term and an institutional recipient category remain coherent?

Event 6 (`confiscated` → `confisvated`) corrupts a historically significant property-status term.

Event 15 (`churches` → `chirches`) corrupts an institutional category identifying potential questionnaire recipients.

Both terms carry historically meaningful information within Candidate 001.

Neither OCR error introduces a different plausible historical proposition.

Both receive MODERATE potential historical-information impact because their respective historically meaningful expressions are directly degraded.

### Calibration Audit Conclusion

The cross-event review found the proposed historical-impact classifications to be internally consistent with the codebook's definitions.

Token fusion was evaluated according to the historical information directly affected, rather than word-boundary loss alone.

Recoverability of the intended meaning was distinguished from degradation of a historically meaningful expression.

Potential effects on retrieval, tokenization, and downstream NLP were not treated as observed model failures.

The Candidate 001 classifications were retained following this consistency review.

## Codebook Status

**Version:** 1.0
**Status:** Frozen
**Freeze date:** 2026-11-18
**Calibration document:** Candidate 001

Version 1.0 was developed through initial calibration using Candidate 001 OCR events, followed by full first-pass annotation and cross-event consistency review.

The review examined comparable lexical, institutional, material, and action/status errors, including token-fusion cases involving historically meaningful expressions.

The definitions and consistency rules were finalized after review of Candidate 001.

Version 1.0 will be applied to subsequent candidates without silently changing category definitions or impact thresholds.

Any substantive revision must be documented as a versioned amendment, including its rationale and implications for previously annotated material.

