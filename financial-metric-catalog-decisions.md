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
| Dimensions and unknown scope | Scope values are `consolidated`, `segment` and `unknown`; cash restriction distinguishes `restricted` and `unrestricted`; share basis distinguishes `basic` and `diluted`. Preserve raw provider dimensions and never guess canonical dimensions. Unknown scope is never represented by `{}`; empty dimensions are reserved for metrics where dimensions genuinely do not apply. Whether unknown cash status is a canonical dimension or diagnostic, and remaining attribution, class, maturity and comparison vocabularies, require review. |
| Source values and signs | Preserve exact raw provider values and signs. Apply only explicit, reviewed, auditable sign transformations defined by a versioned mapping or formula; retain the raw observation and record the transformation/version. Never use an implicit absolute value or overwrite the raw observation. |
| Free cash flow | Standard SPDE FCF is `operatingCashFlow - capexSpendMagnitude`. Capex spend magnitude is positive only through an explicit, reviewed transformation; original reported values/signs remain intact. |
| Working capital | `workingCapital = currentAssets - currentLiabilities`. Keep it distinct from `operatingNetWorkingCapital`; do not use the terms interchangeably. |
| Cash-flow conversion key | Use `operatingCashFlowToNetIncome`; avoid ambiguous labels such as `cashConversion`. Its detailed interpretation and edge-case handling are classified in section 4. |
| Diluted share measures | `dilutedShareCountPremium = (diluted weighted-average shares / basic weighted-average shares) - 1`. It measures only the weighted-average share-count difference, not actual issuance or realized dilution. Keep `dilutedShareCountGrowth` separate as a proxy trend. |
| Standard debt and net debt | Standard `totalDebt` includes interest-bearing borrowings and excludes lease liabilities. Keep leases separate; an optional lease-inclusive debt measure has a separate identity. Do not double-count current maturities. Standard net debt is standard total debt less confirmed unrestricted cash and cash equivalents; exclude restricted cash and short-term investments by default. |
| Standard EBITDA | Standard SPDE EBITDA is operating income plus depreciation and amortization where both inputs are compatible in periods, scope, dimensions, definitions, currency and source coverage. Preserve reported EBITDA separately and accept it as equivalent only after reconciliation. |
| Adjusted EBITDA | Keep adjusted EBITDA separate from standard EBITDA. Preserve its issuer-defined adjustments and reconciliation; do not assume common comparability or general SEC Company Facts coverage. |
| Market, valuation and forecasts | Keep market prices, valuation measures, analyst estimates and forecasts outside the historical financial statement catalog. Their corresponding domains may consume approved historical financial metrics as inputs. |
| Provider sequence | SEC EDGAR is the first implementation target for US financial statements. Canadian source coverage is a later investigation. Do not introduce FMP Basic or Yahoo Finance as production dependencies. |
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

- Broad registry refactoring or bulk SEC mapping expansion is deferred. Phase 1 may implement only the validated SEC source concepts in its bounded scope, using the single authoritative registry and per-concept accounting-definition, scope, period, unit, dimension and sign review.
- Generalized translation of provider raw dimensions into canonical segment dimensions until a provider supplies facts that require it and stable identity rules are approved. Preserve raw dimensions in the meantime.
- Implementing a SEDAR+ or other Canadian provider. Assess source permissions, issuer identity, accounting standards, document coverage and achievable history first.
- Implementing market-price, forecast, valuation or scoring calculations in the historical financial statement catalog.
- Implementing financial scoring, assessment integration, investment decisions, or changes to methodology, weights, thresholds, missing-data policy or portfolio rules.
- Automatic backfill of legacy `FinancialRecord` data or inference of issuer relationships.
- Treating adjusted EBITDA as a standardized provider-independent value without issuer reconciliation.
- Calculating ROIC until its exact formula receives separate approval.
- Segment normalization until segment identifiers and aggregation/elimination behavior are defined.

## 4. Decision classification and remaining questions

Each item is classified as already decided, a proposed default requiring explicit approval, a deferred implementation decision, or an open question requiring further research. These classifications do not approve mappings or authorize implementation. See section 10 of the [proposal](./financial-metric-catalog-proposal.md) for the narrow Phase 1 scope and checklist.

1. **OCF-to-net-income key — already decided:** Use `operatingCashFlowToNetIncome`, not ambiguous `cashConversion`. Its formula interpretation and treatment of zero/negative/near-zero net income are proposed defaults requiring explicit approval.
2. **Diluted-share metrics — already decided:** Use `dilutedShareCountPremium = (diluted weighted-average shares / basic weighted-average shares) - 1`; this is not actual issuance/realized dilution. Keep `dilutedShareCountGrowth` as a separate proxy trend. No additional key decision is required.
3. **Working capital — already decided:** `workingCapital = currentAssets - currentLiabilities`, distinct from `operatingNetWorkingCapital`. Operating-component classification/coverage is an open research question; operating NWC is deferred until those components are validated.
4. **Reported-versus-derived selection — proposed default requiring explicit approval:** Preserve immutable reported and derived revisions. The general current-selection ranking for conflicting valid candidates is not decided; retain both and report conflict until an explicit policy is approved. Reported EBITDA and FCF can be considered equivalent only after reconciliation to their approved SPDE definitions.
5. **Debt components — open question requiring further research:** Standard borrowing-only debt, lease separation and no double-counting of current maturities are decided. Eligibility of supplier finance/other financing categories and mappings must be researched against accounting definitions and filings. The optional lease-inclusive measure is approved in principle; `leaseInclusiveTotalDebt` is a proposed key.
6. **Dimensions — scope and share basis already decided; remaining values are proposed defaults:** Use scope `consolidated|segment|unknown`, cash restriction `restricted|unrestricted`, and share basis `basic|diluted`. `{}` is reserved for genuinely dimensionless metrics. Whether unknown cash status is a canonical dimension or diagnostic, plus attribution, class, maturity and comparison vocabularies beyond source-supported facts, requires approval/review; unknowns must not be guessed or collapsed.
7. **ROIC — open question requiring further research and approval:** Numerator, tax treatment, invested-capital definition, averaging and lease treatment remain undecided.
8. **TTM provenance — already decided:** Every operand period/revision must be traceable. **TTM representation — deferred implementation decision:** Before implementing TTM ratios, determine whether current period/metadata fields suffice or an explicit trailing-duration representation is needed.
9. **Catalog/formula authority — already decided:** Version-controlled configuration is authoritative. **Schema sufficiency — deferred implementation decision:** Verify whether `algorithmVersion`, `derivationParameters` and `sourceFingerprint` preserve catalog and mapping-registry versions for reported and derived revisions. Any schema change needs a separate proposal.
10. **Segment data — deferred implementation decision:** Stable segment identity, eliminations and source dimensional support require further research. No segment normalization is in Phase 1.
11. **Missing-data behavior — already decided:** Missing values are never zero; incomplete sources do not prove absence. **Coverage thresholds — proposed defaults requiring approval:** Exact denominator, confidence thresholds and broader diagnostic taxonomy remain open. Do not change scoring or criterion aggregation.
12. **Canadian source sequencing — already decided:** SEC EDGAR first, Canadian coverage later. **Canadian source availability — open question requiring further research:** SEDAR+ permissions, access, document structure, issuer coverage and attainable history remain unverified.
13. **Currency handling — already decided:** Preserve source currency and do not mix currencies. **FX conversion — deferred domain decision:** Any downstream FX source, timing and conversion policy requires separate approval; no conversion is assumed.
14. **FCF — already decided:** `operatingCashFlow - capexSpendMagnitude`; capex magnitude is positive only through explicit reviewed transformation, and the raw sign is preserved. Exact SEC capex concept mappings and transformation behavior are open research items.
15. **Standard EBITDA — already decided:** `operatingIncome + depreciationAndAmortization` where compatible; reported EBITDA only after reconciliation; adjusted EBITDA remains separate.
16. **Sign-transform revision semantics — deferred implementation decision:** Before Phase 1 applies a transformed capex value, define how it is represented under the existing reported/derived origin model and how the transformation is queried/audited. The immutable raw value/sign must remain unchanged.

## 5. Phase 1 implementation gate

Before a Phase 1 implementation begins:

- [ ] Limit the implementation to the Phase 1 reported-fact candidates in section 10 of the proposal; do not activate every catalog metric.
- [ ] Establish the version-controlled catalog and single mapping-registry workflow, including safe persistence that preserves manual customizations and disabled mappings.
- [ ] Validate every enabled US-GAAP/IFRS concept against actual annual and interim SEC filings from representative US issuers; record taxonomy, accession, value, unit, period, scope and sign evidence.
- [ ] Preserve immutable raw observations, exact filing/source provenance and registry/catalog versions; identify any required schema changes separately before implementation.
- [ ] Normalize only supported reported facts and compatible annual/quarterly periods; standalone-quarter derivation requires complete, additive, compatible cumulative operands.
- [ ] Preserve source signs; apply capex-to-positive-spend transformation only when reviewed and auditable.
- [ ] Define how the transformed capex candidate is represented and queried without mislabeling the immutable raw observation or losing reported/derived origin.
- [ ] Preserve historical revisions; incomplete/malformed snapshots or a missing individual fact cannot alone withdraw a prior selection. Report ambiguity rather than inventing precedence.
- [ ] Add focused tests with isolated data and actual filing-evidence comparisons. Use only the disposable API test database workflow; do not modify/migrate `dev.db` or existing `test.db`.
- [ ] Exclude cross-metric calculations, TTM, ROIC, segments, Canadian providers, scoring, valuation, forecasts and portfolio decisions.

See section 10 of the [proposal](./financial-metric-catalog-proposal.md) for the bounded source metric list, period targets, SEC filing review gate, provenance, regression tests and exclusions.
