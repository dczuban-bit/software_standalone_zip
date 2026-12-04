# SPDE Financial Metric Catalog Decisions

**Status:** Decision record for the financial metric catalog proposal. Approved direction below is authoritative for subsequent design work; it does not by itself authorize code, schema, mapping, database, scoring, or provider changes.

**Scope:** Provider-independent historical financial statement metrics and their mapping, normalization, and derivation architecture.

## 1. Approved decisions

| Topic | Decision |
|---|---|
| Canonical catalog | Keep one provider-independent financial metric catalog based on the existing `FinancialMetricDefinition` architecture. The catalog describes SPDE's intended measures, not whichever concepts a particular provider happens to expose. |
| Definition authority | Keep canonical definitions and formulas authoritative in version-controlled application configuration. Persist deployed runtime definitions and mappings in the existing database catalog tables. Changes to definitions/formulas are controlled, versioned operations; runtime normalization must not silently reset customized or disabled entries. |
| Mapping authority | Establish one authoritative, version-controlled provider-mapping registry. Provider adapters acquire and describe provider-native facts; they do not maintain competing canonical mapping lists. The registry maps reviewed provider concepts and context to canonical metrics and explicit transformations. |
| Reported and derived values | Preserve reported and derived revisions separately, including when both represent the same canonical metric and period. Never rewrite a reported source value into a derived value or silently substitute one origin for another. |
| Dimensions and unknown scope | Scope and attribution are explicit canonical dimensions when applicable. Do not use an empty dimensions object (`{}`) to hide unknown scope, attribution, share basis, cash restriction, or other relevant context. Facts whose context cannot be established remain raw and are diagnosed rather than assigned a guessed dimension. |
| Source values and signs | Preserve exact raw provider values and signs. Apply only explicit, auditable sign transformations defined by a versioned mapping or formula; retain the raw observation and record the transform and its version. |
| Standard debt | Standard SPDE debt excludes lease liabilities. Capture lease liabilities separately. An optional lease-inclusive measure may be provided under a distinct key and must never replace standard debt/net debt. |
| Standard EBITDA | Define standard SPDE EBITDA as operating income plus depreciation and amortization, only where the operands have compatible periods, scope, dimensions, definitions, currency and source coverage. Preserve reported EBITDA separately and accept it as equivalent only after its definition is validated against this basis. |
| Adjusted EBITDA | Keep adjusted EBITDA separate from standard EBITDA. Preserve its issuer-defined adjustments and reconciliation; do not assume common comparability or general SEC Company Facts coverage. |
| Market, valuation and forecasts | Keep market, valuation and forecast inputs outside the historical financial statement catalog. Their corresponding domains may consume approved historical financial metrics as inputs. |
| TTM provenance | Every TTM-derived ratio must retain complete period-level operand provenance, including the exact normalized revisions and periods used for the trailing window. Missing or incompatible operands produce no result. |
| ROIC | Retain ROIC as a proposed metric, but its exact formula and component policies require separate approval before implementation. |
| Architecture preservation | Continue using the existing issuer-level periods, metric definitions, dimension-aware normalized identities, immutable revisions and source relationships. Do not introduce a separate financial metric model. |

## 2. Component responsibilities

These are architectural responsibilities for future implementation; no refactor is authorized by this document.

| Component | Responsibility | Must not |
|---|---|---|
| Canonical metric catalog | Define provider-independent metric keys, meaning, value kind/unit, period kind, dimensions, formula metadata, history applicability and priority. | Encode one provider's concept names as the metric definition or imply unavailable data is zero. |
| Provider-mapping registry | Be the sole authoritative mapping from provider/taxonomy concepts and source context to canonical metrics, including reviewed dimensions, units, explicit sign transforms, version and evidence. | Infer equivalence from similar labels or allow adapters to maintain a second mapping authority. |
| Provider adapters | Retrieve provider data, validate payload structure, preserve raw values and provider-specific dimensions/provenance, and report unavailable or unsupported facts. | Calculate SPDE scores, silently translate unknown dimensions, or mutate raw source values. |
| Normalization service | Validate registry matches and period/unit/dimension compatibility; create reported revisions; perform supported same-metric period normalization; retain immutable source links and diagnostics. | Apply unregistered mappings/transforms or combine incompatible facts. |
| Derived metric calculation service | Apply approved, versioned formulas with exact decimal arithmetic; create distinct derived revisions and link every operand revision, period and source observation; apply explicit selection policy. | Fill missing operands with zero, overwrite reported history, combine incompatible dimensions, or make scoring/valuation decisions. |

## 3. Deferred work

The following work is deliberately deferred or outside this catalog milestone:

- Implementing the single-registry refactor, expanding SEC mappings, or adding any provider mapping. Every source concept requires individual accounting-definition, scope, period, unit, dimension and sign review.
- Generalized translation of provider raw dimensions into canonical segment dimensions until a provider supplies facts that require it and stable identity rules are approved. Preserve raw dimensions in the meantime.
- Implementing a SEDAR+ or other Canadian provider. Assess source permissions, issuer identity, accounting standards, document coverage and achievable history first.
- Implementing market-price, forecast, valuation or scoring calculations in the historical financial statement catalog.
- Implementing financial scoring, assessment integration, investment decisions, or changes to methodology, weights, thresholds, missing-data policy or portfolio rules.
- Automatic backfill of legacy `FinancialRecord` data or inference of issuer relationships.
- Treating adjusted EBITDA as a standardized provider-independent value without issuer reconciliation.
- Calculating ROIC until its exact formula receives separate approval.
- Segment normalization until segment identifiers and aggregation/elimination behavior are defined.

## 4. Remaining questions requiring approval

These are open decisions, not approved defaults. The accompanying [proposal](./financial-metric-catalog-proposal.md) describes their implications and the Phase 1 checklist.

1. **Metric names and definitions:** Approve or revise the proposed `operatingCashFlowToNetIncome` and `dilutiveShareOverhangRatio` keys. Confirm the former's interpretation and handling of zero/negative net income, and distinguish the latter from actual share issuance/dilution.
2. **Working capital:** Confirm whether broad `workingCapital` is in scope and whether `operatingNetWorkingCapital` remains deferred until operating current assets/liabilities can be classified consistently.
3. **Reported-versus-derived selection:** Define eligibility and reconciliation rules when reported and derived candidates exist for gross profit, operating income, EBITDA, FCF and total debt. Approve FCF's capex definition and sign treatment.
4. **Debt components:** Define eligible standard borrowing categories, treatment of supplier finance and other financing arrangements, how non-overlapping components reconcile to total debt, and whether `leaseInclusiveTotalDebt` is the desired optional key.
5. **Cash dimensions:** Approve canonical dimension values for restricted, unrestricted and unknown cash, and when cash can be used in quick ratio/net debt. Unknown restriction status must not be interpreted as unrestricted.
6. **Scope and attribution vocabulary:** Confirm the canonical values for consolidated/segment scope and parent/NCI/common attribution, including behavior when a provider lacks enough evidence to classify a fact.
7. **ROIC:** Approve numerator, tax treatment, invested-capital definition, opening/closing balance policy and lease treatment separately.
8. **TTM representation:** Decide whether an `INSTANT` ratio with exact operand period identities in derivation metadata is sufficient, or whether the period model needs explicit trailing-duration representation. Full operand provenance is mandatory either way.
9. **Version persistence:** Determine whether existing revision fields (`algorithmVersion`, `derivationParameters` and `sourceFingerprint`) can reliably retain catalog and mapping-registry versions for both reported and derived revisions, or whether additive schema changes are necessary.
10. **Segment scope:** Define which segment facts are in scope, how segment identities remain stable across filings, and how eliminations/reconciliation are handled.
11. **Metric priorities and coverage:** Approve essential/recommended/optional labels and the issuer-level coverage denominator/window before assessment integration. Do not use this to change existing scoring methodology.
12. **Canadian source requirements:** Determine permitted SEDAR+ retrieval/use, document and language coverage, issuer identity strategy, provenance requirements and attainable history.
13. **Foreign exchange:** Decide separately whether downstream calculations convert reporting currency and, if so, the dated FX source and provenance requirements. This proposal assumes no conversion.

## 5. Phase 1 implementation gate

Before a Phase 1 implementation begins:

- [ ] Resolve the open key, definition, formula and dimension questions that affect Phase 1 source metrics.
- [ ] Specify version-controlled catalog and mapping-registry configuration, versioning and retirement behavior.
- [ ] Review each proposed US-GAAP and IFRS concept independently; no mapping is approved by similarity of label or by inclusion in the proposal.
- [ ] Define how deployed definitions and registry versions are persisted without overwriting manual customizations or disabled mappings.
- [ ] Confirm the required provenance/version fields and whether the current schema can preserve them.
- [ ] Define unknown-scope, attribution, cash-restriction and debt-maturity diagnostics.
- [ ] Use only isolated test data and the approved disposable API test-database workflow. Do not modify or migrate `dev.db` or the existing `test.db`.
- [ ] Keep Phase 1 limited to validated reported facts, approved period normalization and explicitly approved derivations. Do not implement scoring or change portfolio methodology.

See section 10 of the [proposal](./financial-metric-catalog-proposal.md) for the detailed Phase 1 source metric list, annual/quarterly history targets, mapping-validation requirements, provenance specification, regression test inventory, exclusions and implementation checklist.
