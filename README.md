# PP-SPEC-058: Proof of Efficacy Mapping to the EU NIS2 Directive

<!-- DRAFT-BANNER -->
> **DRAFT, under revision (December 7, 2026).** This specification is being corrected. Do not implement against this version until this notice is removed.

**Status:** DRAFT v0.2  
**Author:** Craig Thomas Ellrod  
**License:** CC BY 4.0. See LICENSE.md.

**Normative specification:** [`PP-SPEC-058-EU-NIS2-Mapping.md`](./PP-SPEC-058-EU-NIS2-Mapping.md)

## Purpose

This repository defines a Proof Protocol mapping between the EU NIS2 Directive, Directive (EU) 2022/2555, and Commission Implementing Regulation (EU) 2024/2690 and Proof Protocol evidence, efficacy, and proof semantics.

The external framework supplies context describing what may be tested or examined. Proof Protocol remains framework-agnostic and independently establishes whether a selected control performed as claimed. Non-empirical requirements remain distinct from empirically tested efficacy results.

NIS2 is public law of the European Union, applied through national transposing measures. A Proof Protocol result is not a legal or regulatory determination and does not establish compliance with NIS2 or any national law.

## Repository contents

- `PP-SPEC-058-EU-NIS2-Mapping.md`: normative mapping specification
- `README.md`: repository overview
- `LICENSE`: license for original Proof Protocol material
- `CONTRIBUTING.md`: contribution guidance
- `CITATION.cff`: citation metadata

## Architectural principle

> **Threat, control, audit, and regulatory frameworks are pluggable inputs to Proof Protocol. Proof Protocol is framework-agnostic.**

External frameworks identify what may be tested. Proof Protocol independently establishes whether a control worked and what evidence proves the result.

## Ownership and external-framework notice

This Proof Protocol mapping is independently authored. External names, identifiers, trademarks, standards text, legal text, and upstream materials remain subject to their applicable ownership and licensing. Mapping establishes interoperability, not dependency, endorsement, certification, or transfer of ownership.

Source: EUR-Lex, https://eur-lex.europa.eu, © European Union. Directive (EU) 2022/2555 (NIS2 Directive), OJ of 27 December 2022, and Commission Implementing Regulation (EU) 2024/2690. Reused under Commission Decision 2011/833/EU. Only the Official Journal versions are authentic.
