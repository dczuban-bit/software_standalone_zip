# SPDE Financial Metric Catalog and Data Coverage Proposal

**Status:** Proposal for review; no catalog, mapping, code, schema, or database changes are made by this document.

**Audit basis:** Repository source and project documentation inspected on December 3, 2026.

## 1. Executive summary

SPDE already has the right architectural foundation for provider-independent financial data: issuer-level `FinancialPeriod`, a canonical metric definition, provider mappings, dimension-aware normalized metric identities, immutable revisions, and source links. Keep that architecture. The approved direction is for version-controlled application configuration to be authoritative for metric definitions, formulas and provider mappings, with database persistence of the deployed definitions and mappings.

The current catalog is not yet a complete definition of SPDE's financial needs. The runtime defaults define 23 keys, but they mostly identify a display name, period kind, value kind, and a sign-preservation rule. Every default has a null canonical unit. Several keys have no SEC concept mapping, and the SEC extraction list is maintained separately from the mapping seed. The current definitions do not specify metric semantics, canonical dimensions, formulas, required operands, coverage expectations, or history requirements.

The proposed catalog separates:

1. **Reported statement facts** from **derived measures**.
2. **Metric identity** from provider-specific concepts and source dimensions.
3. **Currency denomination** from physical unit (for example, USD amounts versus shares).
4. **Similar-looking but non-equivalent accounting concepts**, such as parent-attributable versus consolidated earnings, restricted versus unrestricted cash, and borrowings versus lease liabilities.

The catalog below is intentionally broader than SEC Company Facts. Its availability classifications are planning estimates, not issuer-level coverage guarantees or approval to add mappings. No new SEC concept mapping is proposed as an implementation change.

The approved direction resolves the catalog boundaries, raw-sign preservation, standard versus lease-inclusive debt, standard EBITDA, adjusted EBITDA separation, and exclusion of market/valuation/forecast inputs. Remaining decisions are recorded in [financial-metric-catalog-decisions.md](./financial-metric-catalog-decisions.md); no SEC mapping is approved merely by its appearance in this proposal.

## 2. Audit of the existing implementation

### 2.1 Architecture and schema

The existing models are in [schema.prisma](../apps/api/prisma/schema.prisma):

- `FinancialPeriod` is issuer-level and represents either an `INSTANT` measurement date or a `DURATION` period. Duration periods have annual/quarterly classifications.
- The model is named `FinancialMetricDefinition`, as expected.
- The provider mapping model is currently named `FinancialMetricMapping` (rather than `ProviderMetricMapping`); it is associated with a provider, namespace, source concept and source unit.
- The schema/catalog are provider-independent in shape, but the current normalizer service calls `ensureSecMetricCatalog` and filters mappings to `SEC_EDGAR`; the ingestion/normalization implementation is still SEC-specific.
- `NormalizedFinancialMetric` identity includes reporting period, definition and canonical `dimensionsKey`.
- `NormalizedFinancialMetricRevision` stores the exact decimal string, unit, optional currency, reported/derived origin, derivation metadata and source fingerprint.
- `FinancialMetricSource` records the observation versions used by each revision.
- The legacy `FinancialRecord` remains separate and unchanged. It has nullable float columns for some of the same measures (including EBITDA, FCF and total debt); those compatibility fields are not proof that the normalized pipeline currently supplies them.

The existing shape can represent the proposed dimensions, values, currencies and source-observation provenance; this proposal does not identify a schema change as a prerequisite. The approved design keeps full metric definitions and formulas in version-controlled application configuration and persists deployed runtime definitions/mappings in the existing catalog tables. The current schema has no definition text, formula/source requirements, history relevance, essentiality, catalog version or mapping-registry version fields. `expectedPeriodKind`, `valueKind` and related catalog fields are strings rather than constrained enums. During implementation, verify whether the existing revision metadata and `derivationParameters` are sufficient to preserve the deployed catalog/mapping versions; propose only additive schema work if reproducibility cannot otherwise be met.

### 2.2 Existing default metric definitions

The defaults are declared in [financial-catalog.ts](../apps/api/src/providers/financial/financial-catalog.ts). `canonicalUnit` is `null` for every seeded definition, and `signConvention` is `PRESERVE_REPORTED_SIGN`.

| Existing key | Display name | Expected period | Value kind |
|---|---|---|---|
| `revenue` | Revenue | DURATION | CURRENCY_AMOUNT |
| `grossProfit` | Gross profit | DURATION | CURRENCY_AMOUNT |
| `operatingIncome` | Operating income | DURATION | CURRENCY_AMOUNT |
| `netIncome` | Net income | DURATION | CURRENCY_AMOUNT |
| `eps` | Earnings per share | DURATION | CURRENCY_PER_SHARE |
| `operatingCashFlow` | Operating cash flow | DURATION | CURRENCY_AMOUNT |
| `capitalExpenditure` | Capital expenditure | DURATION | CURRENCY_AMOUNT |
| `cashAndEquivalents` | Cash and equivalents | INSTANT | CURRENCY_AMOUNT |
| `totalAssets` | Total assets | INSTANT | CURRENCY_AMOUNT |
| `totalLiabilities` | Total liabilities | INSTANT | CURRENCY_AMOUNT |
| `totalEquity` | Total equity | INSTANT | CURRENCY_AMOUNT |
| `currentAssets` | Current assets | INSTANT | CURRENCY_AMOUNT |
| `currentLiabilities` | Current liabilities | INSTANT | CURRENCY_AMOUNT |
| `sharesOutstanding` | Shares outstanding | INSTANT | SHARE_COUNT |
| `debt` | Debt | INSTANT | CURRENCY_AMOUNT |
| `totalDebt` | Total debt | INSTANT | CURRENCY_AMOUNT |
| `dividendsPaid` | Dividends paid | DURATION | CURRENCY_AMOUNT |
| `shareRepurchases` | Share repurchases | DURATION | CURRENCY_AMOUNT |
| `stockBasedCompensation` | Stock-based compensation | DURATION | CURRENCY_AMOUNT |
| `researchAndDevelopment` | Research and development | DURATION | CURRENCY_AMOUNT |
| `interestExpense` | Interest expense | DURATION | CURRENCY_AMOUNT |
| `ebitda` | EBITDA | DURATION | CURRENCY_AMOUNT |
| `freeCashFlow` | Free cash flow | DURATION | CURRENCY_AMOUNT |

These are catalog seeds, not proof that all metrics are currently available or that every definition is semantically complete. In particular, `totalDebt`, `ebitda`, and `freeCashFlow` have definitions but no SEC concept tags in the current adapter/mapping seed. Although `signConvention` is stored and passed to the normalizer, the current normalization logic does not apply it; seeded definitions preserve the reported sign.

Although the project status describes the catalog as covering a broader SPDE metric set, the current runtime defaults are the 23 definitions listed above. The source seed is authoritative for what normalization currently ensures.

### 2.3 Existing SEC extraction and mappings

[sec-facts-service.ts](../apps/api/src/providers/sec/sec-facts-service.ts) contains a separate `METRIC_DEFINITIONS` list. It scans only `us-gaap` and `ifrs-full`, filters supported filings and observations, preserves the exact decimal text, and emits unavailable metric names. It sets `sourceDimensionsJson` to `null`; Company Facts therefore does not currently provide the provider dimensions needed for segment-level normalization.

The current extraction/mapping seed covers the following exact concepts. This inventory reports existing configuration only; it is not a recommendation to treat all concepts in one row as interchangeable.

| Canonical key | Existing `us-gaap` mappings | Existing `ifrs-full` mappings | Audit note |
|---|---|---|---|
| `revenue` | `RevenueFromContractWithCustomerExcludingAssessedTax`, `Revenues`, `SalesRevenueNet`, `SalesRevenueGoodsNet` | `Revenue` | Candidate concepts have configured priorities. A mapping still needs filing-context and scope validation. |
| `grossProfit` | `GrossProfit` | `GrossProfit` | A reported subtotal; not universal in statement presentation. |
| `operatingIncome` | `OperatingIncomeLoss` | `OperatingProfitLoss` | Do not assume every IFRS operating-profit concept has the same scope as US-GAAP operating income. |
| `netIncome` | `NetIncomeLoss`, `ProfitLoss`, `NetIncomeLossAttributableToParent` | `ProfitLoss` | Parent-attributable and total consolidated profit can differ. The current common key does not encode attribution scope. |
| `eps` | `EarningsPerShareBasic` (`basis=basic`), `EarningsPerShareDiluted` (`basis=diluted`) | `BasicEarningsLossPerShare` (`basis=basic`), `DilutedEarningsLossPerShare` (`basis=diluted`) | Basic and diluted are correctly kept dimensionally distinct. |
| `operatingCashFlow` | `NetCashProvidedByUsedInOperatingActivities` | `CashFlowsFromUsedInOperatingActivities` | Classification can differ with cash-flow presentation and source context. |
| `capitalExpenditure` | `PaymentsToAcquirePropertyPlantAndEquipment` | None | Current mapping has no IFRS counterpart. Other investing outflows must not be assumed to be PP&E capex. |
| `cashAndEquivalents` | `CashAndCashEquivalentsAtCarryingValue`, `CashCashEquivalentsRestrictedCashAndRestrictedCashEquivalents` | None | Restricted and unrestricted cash can be conflated by the current common identity. |
| `totalAssets` | `Assets` | None | No IFRS mapping is currently configured. |
| `totalLiabilities` | `Liabilities` | None | No IFRS mapping is currently configured. |
| `totalEquity` | `StockholdersEquity`, `StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest` | None | Parent equity and equity including NCI must not be treated as identical without scope review. |
| `currentAssets` | `AssetsCurrent` | None | No IFRS mapping is currently configured. |
| `currentLiabilities` | `LiabilitiesCurrent` | None | No IFRS mapping is currently configured. |
| `sharesOutstanding` | `EntityCommonStockSharesOutstanding` | None | An instant issuer fact; class and date matter. |
| `debt` | `ShortTermBorrowings`, `LongTermDebtCurrent`, `LongTermDebtNoncurrent`, `LongTermDebtAndFinanceLeaseObligationsCurrent`, `LongTermDebtAndFinanceLeaseObligationsNoncurrent`, `LongTermDebtAndCapitalLeaseObligationsCurrent`, `LongTermDebtAndCapitalLeaseObligationsNoncurrent` | None | Mappings use maturity dimensions, but do not distinguish borrowings from lease obligations. |
| `dividendsPaid` | `PaymentsOfDividendsCommonStock`, `PaymentsOfDividendsPreferredStockAndPreferenceStock` (`class=preferred`), `PaymentsOfDividends` | None | Generic and class-specific tags can overlap; configured priorities are not a substitute for confirming the statement context. |
| `shareRepurchases` | `PaymentsForRepurchaseOfCommonStock`, `PaymentsForRepurchaseOfEquity` | None | Reported outflow scope and class need review. |
| `stockBasedCompensation` | `ShareBasedCompensation`, `ShareBasedPaymentExpense` | None | Similar labels may reflect cash-flow add-back versus recognized compensation expense; validate before treating as one measure. |
| `researchAndDevelopment` | `ResearchAndDevelopmentExpense` | None | Current adapter does not provide equivalent IFRS coverage. |
| `interestExpense` | `InterestExpenseNonOperating`, `InterestAndDebtExpense` | None | These concepts may differ in included finance costs and presentation. |
| `totalDebt`, `ebitda`, `freeCashFlow` | None | None | The definitions are currently returned as unavailable; they are not currently derived by the adapter. |

The extraction list and mapping seed duplicate source-concept knowledge in separate code locations. The runtime seed uses insert-if-missing upserts, preserving configured entries; this is desirable for configuration safety, but it means source changes need controlled catalog operations and drift checks rather than silent reset behavior. The proposed mapping registry in section 4 becomes the single version-controlled authority; provider adapters and normalization must not maintain competing tag-to-key lists.

### 2.4 Period normalization and derivation

The persisted path is [financial-normalizer.ts](../apps/api/src/providers/financial/financial-normalizer.ts), called by [financial-normalization-service.ts](../apps/api/src/providers/financial/financial-normalization-service.ts). It:

- Checks source units against the configured value kind and does not perform currency/unit conversion.
- Uses the metric definition's expected period kind to reject instant/duration mismatches.
- Classifies annual and quarterly durations using SEC fiscal labels and date spans; keeps instant facts at their measurement date.
- Derives cumulative standalone quarters only for `CURRENCY_AMOUNT` values, matching issuer, provider, namespace, source tag, definition, dimensions, unit, currency, fiscal year and fiscal-year start. It uses exact decimal subtraction and retains both source links.
- Does not derive a quarter for non-additive cumulative metrics such as EPS.
- Keeps annual values distinct from standalone quarters and records derived origin/formula metadata.

The separate [sec-quarter-normalizer.ts](../apps/api/src/providers/sec/sec-quarter-normalizer.ts) has its own preview-oriented API and tests, but repository search found no production call site for it. It should not be treated as the persisted normalization implementation. It uses JavaScript numeric subtraction and does not itself enforce the catalog's additive-value-kind check; any future reuse should be reviewed separately.

### 2.5 Existing SPDE assessment criteria and history requirements

[seed.ts](../apps/api/src/seed.ts) and [SPDE-PROJECT-STATUS.md](./SPDE-PROJECT-STATUS.md) define broad Fundamental & Quantitative criteria:

- Revenue (17%), Earnings (17%), Cash Flow (17%), Valuation (17%), Debt (12%), Capital Efficiency (10%), Shareholder (6%), Dividends (4%).
- Descriptions specifically mention revenue/earnings growth, operating and free cash flow, debt/liquidity, ROIC, dilution, repurchases and dividend sustainability.
- The project targets five complete fiscal years and up to 20 quarters; minimum acceptable history is three years, with four also acceptable. Missing data is excluded and disclosed, never treated as zero.
- Criteria weights, scoring, category methodology and confidence rules are established separately. This proposal does not define or change scores, thresholds or scoring formulas.

Assessment criteria are not currently wired to the normalized metrics; callers provide criterion evidence. Revenue-growth rates, margins, leverage ratios, return metrics, valuation calculations and history adequacy remain future calculation/evidence work. The separate Forecast & Expectations category also refers to forward revenue/earnings/cash-flow expectations; those are not SEC historical Company Facts.

The schema also contains `ForecastRecord` and `ValuationAnalysis` models. Their existence does not establish that forward-estimate or valuation acquisition/calculation is implemented. Keep forecast vintages and market-time inputs distinct from issuer-reported financial periods unless an explicit architecture decision says otherwise.

## 3. Catalog conventions proposed for review

### 3.1 Stable keys and value kinds

Retain existing keys when their meaning can be made precise. Use stable lower-camel-case keys in the existing `FinancialMetricDefinition` catalog; do not create a second financial metric model.

Recommended value kinds and unit semantics:

| Value kind | Canonical unit | Storage/display rule |
|---|---|---|
| `CURRENCY_AMOUNT` | Exact source unit (for example, `USD`) under the current implementation | Keep denomination as the revision's ISO currency; do not imply FX normalization. `valueKind` represents the general amount semantics. |
| `CURRENCY_PER_SHARE` | Exact source unit (for example, `USD/shares`) | Keep currency and share denominator explicit. |
| `SHARE_COUNT` | `shares` | Preserve share class and measurement/weighted-average basis where applicable. |
| `RATIO` (proposed) | Dimensionless `1` | Store fraction (for example, 0.125); display as 12.5% where appropriate. This value kind/unit is not currently supported by the normalizer. |
| `COUNT` (proposed) | A defined count unit | Use only for discrete count measures with a defined unit; not currently supported by the normalizer. |
| `DAYS` (proposed) | `days` | Use only for duration measures such as receivable days if later approved; not currently supported by the normalizer. |

Important implementation constraint: the current normalizer treats non-null `canonicalUnit` as an exact expected source-unit string and rejects a different `unit`; it does not treat `canonicalUnit` as an abstract semantic unit. The current `unitMatchesValueKind` also accepts only `CURRENCY_AMOUNT`, `CURRENCY_PER_SHARE` and `SHARE_COUNT`. Therefore do not seed abstract values such as `currency_amount` or `ratio` into the existing field without an approved code change. Keep source unit and currency explicit; a USD amount and a CAD amount remain incomparable until an explicit, dated FX conversion policy exists.

The `currency_amount`, `currency_per_share` and `ratio` labels in the catalog tables below are proposed semantic units for catalog review, not values to seed into today's `canonicalUnit` field. Until the field's contract is deliberately changed, denomination-specific source `unit`, `currency`, and `valueKind` remain the usable runtime data.

### 3.2 Period and dimension rules

- `INSTANT` describes a value at a measurement date. It has no annual/quarterly duration type.
- `DURATION` describes a flow or performance over start/end dates; annual and standalone quarterly are meaningful where noted.
- Use `{}` only for a metric with no applicable dimensions. It must never represent unknown scope, attribution, share basis, cash restriction status or debt maturity.
- Where scope or attribution applies, encode explicit canonical dimensions such as `scope=consolidated` or `scope=segment` and `attribution=parent` or `attribution=consolidated`. If source evidence cannot establish the value, preserve the raw fact and emit an unknown/unmapped diagnostic; do not normalize it under `{}` or guess a dimension.
- Other dimensions include `basis=basic|diluted`, `segment`, `maturity`, `cash_restriction=restricted|unrestricted`, `share_class`, `class=common|preferred`, and `comparison=year_over_year|quarter_over_quarter`, as applicable.
- Provider context remains in `sourceDimensionsJson`; canonical `dimensionsKey` records only the reviewed SPDE interpretation. Incompatible values never combine.
- Growth metrics use the current period as the normalized period identity and include comparison basis in `dimensionsKey`. Derivation metadata must identify the exact comparison-period key(s); annual year-over-year, quarterly year-over-year and quarterly quarter-over-quarter are not interchangeable.
- A point-in-time leverage ratio using trailing-twelve-month EBITDA is an `INSTANT` ratio at the balance-sheet date with an explicit `basis=ttm` dimension and complete provenance to every quarterly or annual operand period.

### 3.3 Origin, signs and calculation policy

The normalized revision's existing `valueOrigin` remains authoritative for whether an output is reported or derived. Preserve raw provider values and signs unchanged. A derived sign transformation is allowed only when it is explicit in the versioned mapping/formula configuration, records the transformation and version, and retains links to untouched source observations. A reported value must never be replaced in raw storage by a derived value. If both exist, retain both immutable revisions and apply the approved selection policy; expose the selected origin.

The current defaults preserve reported signs and the normalizer does not apply the stored `signConvention`. Therefore formulas that need positive expense/outflow magnitudes must use only inputs whose sign treatment is explicitly configured and tested; no implicit absolute-value or sign-flip behavior is permitted.

### 3.4 Single authoritative mapping registry

The proposed registry is version-controlled application configuration and the sole authority for provider-concept mappings. The database catalog/mapping tables are the deployed runtime representation of an approved registry version, not a second authoring authority. The registry includes provider, taxonomy/namespace and version where known, exact source concept and unit, canonical metric key, canonical dimensions, approved dimension transform, any explicit sign/unit transform, priority, review status and registry version/hash. Unreviewed concepts remain unmapped.

| Component | Responsibility | Must not do |
|---|---|---|
| Canonical metric catalog | Define provider-independent keys, meaning, value kind/unit contract, period kind, allowed/required dimensions, sign semantics, essentiality/history targets, and formula identifiers/versions/source requirements. It is authoritative in version-controlled application configuration. | Encode SEC tags, provider quirks, or silently change an approved definition. |
| Provider mapping registry | Map an exact provider concept and source unit into one catalog key and canonical dimension set; declare reviewed transforms, priority, effective version and evidence. It is authoritative in version-controlled application configuration; the database persists the deployed snapshot. | Infer equivalence from similar labels or permit adapters to keep duplicate tag-to-key mappings. |
| Provider adapters | Acquire/parse provider payloads and preserve raw values, units, currency, dates, native dimensions, filing/accession metadata, source URLs and content fingerprints. Emit provider-native facts for registry lookup. | Calculate ratios/scores, alter source values, discard unknown dimensions, or decide canonical metric identity independently. |
| Normalization service | Resolve provider-native facts through the approved registry; validate period kind, dimensions, units, currency, scope and attribution; create reported revisions; perform supported same-metric period normalization (such as approved cumulative-to-standalone quarter derivation) with complete source links. | Apply unregistered mappings/transforms or calculate cross-metric financial ratios. |
| Derived metric calculation service | Apply only catalog formulas/versioned algorithms to compatible normalized operands using exact decimal arithmetic; create separate immutable derived revisions and provenance to every operand period/source; apply explicit selection policy without overwriting reported history. | Treat absent operands as zero, merge incompatible dimensions, silently replace reported values, or calculate scores/valuation decisions. |

Implementation must replace the current duplicated SEC extraction/tag lists with this registry-driven boundary in a separately reviewed refactor. Runtime persistence must be controlled and versioned: missing approved defaults may be deployed, but manual configuration or disabled mappings must not be silently reset.

## 4. Proposed canonical statement metric catalog

Coverage codes are defined in section 7. A code describes expected SEC Company Facts suitability, not guaranteed issuer availability. `R` means reported, `D` means derived, and `R/D` means either origin is allowed only under the stated definition and must remain distinguishable.

| Stable key | Display name and definition | Value kind / semantic unit | Period; applicable dimensions | Origin; annual / quarterly history; priority | SEC expectation |
|---|---|---|---|---|---|
| `revenue` | Revenue recognized from ordinary activities; distinguish consolidated totals from segments and avoid mixing gross/net presentation. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R; yes / yes; Essential | G |
| `costOfRevenue` | Direct costs associated with revenue; company presentation can say cost of sales/services and may classify costs by nature or function. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment`, `classification` | R; yes / yes; Recommended | S |
| `grossProfit` | Revenue less cost of revenue only when that subtotal is reported or components have compatible scope and accounting basis. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R/D; yes / yes; Recommended | S |
| `sellingGeneralAdministrative` | Selling, general and administrative expense; exclude other operating expenses unless source definition explicitly includes them. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R; yes / yes; Optional | S |
| `researchAndDevelopment` | Research and development expense, not capitalized development assets. Retain the source's expense-versus-capitalized distinction. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R; yes / yes; Recommended | S |
| `operatingExpenses` | A reported operating-expense subtotal only. Do not derive by summing a partial list of expense accounts. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, `classification` | R; yes / yes; Recommended | U |
| `operatingIncome` | Reported operating profit/loss. A derived gross-profit-minus-operating-expenses value is permitted only with a complete, compatible expense scope. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R/D; yes / yes; Essential | S |
| `depreciationAndAmortization` | Depreciation and amortization expense/add-back for the period. Do not assume cash-flow add-back, income-statement expense and segment disclosures are interchangeable without context. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, optionally `segment` | R; yes / yes; Recommended | S |
| `ebitda` | SPDE-defined EBITDA. Proposed calculation is operating income plus depreciation/amortization; accept a reported EBITDA only after its definition reconciles to this basis. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, segment if compatible | R/D; yes / yes; Recommended | C |
| `adjustedEbitda` | Management-defined adjusted EBITDA with its reconciliation/adjustments retained; not interchangeable with SPDE EBITDA or another issuer's adjusted EBITDA. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, canonical `adjustment_basis` only if definitions can be normalized | R only; yes / yes; Optional | N |
| `interestExpense` | Interest/finance expense recognized during the period; document whether leases and capitalized interest are included. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, `financing_type` if material | R; yes / yes; Recommended | S |
| `pretaxIncome` | Profit/loss before income taxes, with consistent attribution and continuing/discontinued operation scope. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, attribution if available | R; yes / yes; Recommended | S |
| `incomeTaxExpense` | Income-tax expense/benefit for the period; retain negative benefits and avoid deriving an effective rate from incomparable tax bases. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope` | R; yes / yes; Recommended | S |
| `netIncome` | Profit/loss after tax. Scope and attribution must identify consolidated profit versus parent/common-owner profit where applicable. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, `attribution` | R; yes / yes; Essential | G |
| `eps` | Earnings/loss per share with independent basic and diluted facts. Use `basis=basic` or `basis=diluted`; preserve scope, attribution and share class where applicable. | CURRENCY_PER_SHARE / currency_per_share | DURATION; `basis`, `scope`, `attribution`, share class | R; yes / yes; Essential | S |
| `weightedAverageShares` | Period-weighted share count used for EPS; separate basic and diluted counts with `basis` and share class. Do not substitute period-end shares outstanding. | SHARE_COUNT / shares | DURATION; `basis`, `scope`, `attribution`, share class | R; yes / yes; Recommended | S |
| `operatingCashFlow` | Net cash provided by/used in operating activities for the period; preserve reported sign and cash-flow classification. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope` | R; yes / yes; Essential | G |
| `capitalExpenditure` | Cash paid for property, plant and equipment (or a separately approved capex definition); not all investing cash outflows. Proposed formula inputs use positive spend magnitude only after explicit sign policy. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, asset class if supported | R; yes / yes; Essential | S |
| `investingCashFlow` | Net cash from investing activities; not a proxy for capex because acquisitions, investments and asset disposals may dominate. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope` | R; yes / yes; Optional | G |
| `financingCashFlow` | Net cash from financing activities, distinct from its components such as borrowing, repayment, dividends and repurchases. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope` | R; yes / yes; Optional | G |
| `dividendsPaid` | Cash dividends paid during the period. Use `class=common`/`preferred` when known; do not add overlapping generic and class-specific observations. | CURRENCY_AMOUNT / currency_amount | DURATION; `class`, `scope` | R; yes / yes; Recommended | S |
| `dividendsPerShare` | Cash dividends declared/paid per share for the period, with class and basis explicit. It is not dividend yield. | CURRENCY_PER_SHARE / currency_per_share | DURATION; `class`, basis/frequency if needed | R; yes / yes; Optional | S |
| `shareRepurchases` | Cash spent repurchasing shares during the period; does not by itself establish net share-count reduction. | CURRENCY_AMOUNT / currency_amount | DURATION; share class, `scope` | R; yes / yes; Recommended | S |
| `stockBasedCompensation` | Recognized share-based compensation expense for the period. Do not equate it with every noncash cash-flow adjustment without verifying the source definition. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, award type if available | R; yes / yes; Recommended | U |
| `cashAndEquivalents` | Cash and cash equivalents at a measurement date; explicitly distinguish `cash_restriction=unrestricted` from `restricted`. If the source does not establish restriction status where it matters, do not treat it as unrestricted cash. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `cash_restriction` | R; no / no; Essential | G |
| `shortTermInvestments` | Short-term/current investments at a measurement date. Do not automatically treat all investments as cash equivalents for liquidity or net-debt formulas. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, investment type | R; no / no; Recommended | S |
| `accountsReceivable` | Trade/accounts receivable at a measurement date, net/gross basis and current/noncurrent scope identified where available. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, classification | R; no / no; Recommended | S |
| `inventory` | Inventory at a measurement date; retain source measurement basis and industry-specific valuation context. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, inventory class if available | R; no / no; Recommended | S |
| `operatingCurrentAssets` | Explicitly classified operating current assets; exclude cash, cash equivalents and short-term investments. Do not treat the whole current-assets total as operating assets. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `attribution` | R/D; no / no; Optional | U |
| `operatingCurrentLiabilities` | Explicitly classified operating current liabilities; exclude borrowings and lease liabilities. Do not treat total current liabilities as operating liabilities. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `attribution` | R/D; no / no; Optional | U |
| `currentAssets` | Total current assets at a measurement date; do not reconstruct from only the components that happen to be available. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope` | R; no / no; Essential | G |
| `currentLiabilities` | Total current liabilities at a measurement date; retain current maturity classification and scope. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope` | R; no / no; Essential | G |
| `totalAssets` | Total assets at a measurement date. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope` | R; no / no; Recommended | G |
| `totalLiabilities` | Total liabilities at a measurement date; do not treat as debt. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope` | R; no / no; Recommended | G |
| `debt` | Interest-bearing borrowings at a measurement date, excluding lease liabilities from standard SPDE debt; retain maturity components without aggregation at acquisition. | CURRENCY_AMOUNT / currency_amount | INSTANT; `maturity`, `scope`, `attribution` where applicable | R; no / no; Essential | S |
| `leaseLiabilities` | Lease liabilities at a measurement date, separate from borrowings and from standard SPDE debt. | CURRENCY_AMOUNT / currency_amount | INSTANT; `maturity`, `scope`, `attribution` | R; no / no; Recommended | S |
| `totalDebt` | Standard SPDE total debt: non-overlapping borrowing components only; excludes all lease liabilities. A reported total is eligible only if it reconciles to this definition. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `attribution` where applicable | R/D; no / no; Essential | C |
| `leaseInclusiveTotalDebt` | Optional total debt including separately reported lease liabilities; never substitute for standard `totalDebt`. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `attribution` where applicable | D; no / no; Optional | C |
| `totalEquity` | Equity at a measurement date; distinguish parent-attributable equity from total equity including non-controlling interests. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, `attribution` | R; no / no; Recommended | G |
| `goodwill` | Goodwill at a measurement date, kept distinct from other intangible assets. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope` | R; no / no; Optional | S |
| `intangibleAssets` | Identifiable intangible assets at a measurement date, separate from goodwill where the source permits. | CURRENCY_AMOUNT / currency_amount | INSTANT; `scope`, identifiable/unidentifiable basis | R; no / no; Optional | S |
| `sharesOutstanding` | Issued/common shares outstanding at a measurement date; retain share class and do not confuse issuer shares with listed instrument/CDR units. | SHARE_COUNT / shares | INSTANT; share class | R; no / no; Essential | S |

`freeCashFlow` is intentionally placed among calculated metrics below rather than treated as a directly reported statement line.

## 5. Derived metrics, formulas and source requirements

All formulas require compatible issuer, currency, dimensions, accounting scope and period alignment. Exact decimal arithmetic is required. A missing operand, zero denominator, incompatible dimension, unsupported sign convention or incomplete period makes the result unavailable with a diagnostic; it must not be filled with zero or a proxy. Every derived revision must link to every operand revision/source observation.

For percentage and ratio outputs, store dimensionless fractions and apply percent formatting only at presentation. Formula outputs remain `valueOrigin=DERIVED`, with a versioned derivation method. If a provider reports the same measure, retain it as `REPORTED` and do not silently substitute one origin for another.

Every row below describes a derived candidate (`D`). `grossProfit`, `operatingIncome`, `ebitda`, `freeCashFlow` and `totalDebt` may also have a reported candidate (`R`) only when it reconciles to the approved definition; the origin remains explicit on each revision.

| Stable key | Display name and definition | Value kind / period / dimensions | Formula and required source metrics | History / priority | SEC availability |
|---|---|---|---|---|---|
| `revenueGrowth` | Revenue growth for a defined comparison basis. | RATIO / DURATION; `comparison=year_over_year` or `quarter_over_quarter`, plus matching scope/segment | `(current revenue / comparable prior revenue) - 1`; requires same metric dimensions and comparable fiscal periods. | Annual and quarterly; Essential | C |
| `netIncomeGrowth` | Growth in comparable profit after tax; negative/zero base needs an explicit interpretation rather than a misleading percentage. | RATIO / DURATION; comparison and attribution dimensions | `(current netIncome / prior comparable netIncome) - 1`; same attribution and discontinued-operation basis. | Annual and quarterly; Recommended | C |
| `dilutedEpsGrowth` | Growth in diluted EPS across comparable periods. | RATIO / DURATION; `basis=diluted`, comparison | `(current diluted EPS / prior comparable diluted EPS) - 1`; do not calculate across zero or sign-changing bases as an ordinary growth rate. | Annual and quarterly; Recommended | C |
| `grossProfit` | Gross profit when no compatible reported subtotal exists and complete components are available. | CURRENCY_AMOUNT / DURATION; scope/segment | `revenue - costOfRevenue`; same period, currency, scope and classification. | Annual and quarterly; Recommended | C |
| `grossMargin` | Gross profit as a proportion of revenue. | RATIO / DURATION; scope/segment must match | `grossProfit / revenue`; requires reported or approved compatible gross profit and nonzero revenue. | Annual and quarterly; Recommended | C |
| `operatingIncome` | Operating income when no compatible reported subtotal exists and complete components are available. | CURRENCY_AMOUNT / DURATION; scope/segment | `grossProfit - operatingExpenses`; only if the expense subtotal is complete and defined on the same basis. | Annual and quarterly; Essential | C |
| `operatingMargin` | Operating income as a proportion of revenue. | RATIO / DURATION; scope/segment must match | `operatingIncome / revenue`; requires matching operating-profit and revenue definitions. | Annual and quarterly; Essential | C |
| `netMargin` | Net income as a proportion of revenue. | RATIO / DURATION; scope/attribution must match | `netIncome / revenue`; parent-attributable net income must not be mixed with a differently scoped revenue without an approved rule. | Annual and quarterly; Recommended | C |
| `ebitda` | SPDE EBITDA when no compatible reported value exists. | CURRENCY_AMOUNT / DURATION; scope/segment | `operatingIncome + depreciationAndAmortization`; only after resolving what D&A and operating income include. | Annual and quarterly; Recommended | C |
| `freeCashFlow` | Cash generated after PP&E capital expenditure under the SPDE definition. | CURRENCY_AMOUNT / DURATION; scope | `operatingCashFlow - capexSpendMagnitude`; requires compatible period/currency and an explicit capex sign convention. A reported company-defined FCF is a separate reported-origin candidate only if its reconciliation matches this definition. | Annual and quarterly; Essential | C |
| `freeCashFlowMargin` | Free cash flow as a proportion of revenue. | RATIO / DURATION; scope must match | `freeCashFlow / revenue`; requires nonzero revenue and compatible period/scope. | Annual and quarterly; Recommended | C |
| `workingCapital` | Broad balance-sheet working capital; not operating net working capital. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | `currentAssets - currentLiabilities`; same date/currency/scope. | At annual and quarterly balance dates; Recommended | C |
| `operatingNetWorkingCapital` | Operating current assets net of operating current liabilities; exclude cash/investments and interest-bearing borrowings/lease liabilities. Keep separate from broad working capital. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | `operatingCurrentAssets - operatingCurrentLiabilities`; requires complete, explicitly classified operands. Do not infer by subtracting only cash and debt from totals unless the catalog-approved component policy proves no material omitted items. | At annual and quarterly balance dates; Optional; defer until components are validated | C |
| `currentRatio` | Current assets relative to current liabilities. | RATIO / INSTANT; scope | `currentAssets / currentLiabilities`; same measurement date, nonzero liabilities. | At annual and quarterly balance dates; Essential | C |
| `quickRatio` | Liquid current assets relative to current liabilities. | RATIO / INSTANT; `scope`, attribution | Proposed strict formula: `(unrestricted cashAndEquivalents + shortTermInvestments + accountsReceivable) / currentLiabilities`; requires confirmed unrestricted cash and compatible, non-overlapping components. | At annual and quarterly balance dates; Recommended | C |
| `netDebt` | Standard SPDE debt (borrowings, excluding leases) less confirmed unrestricted cash and cash equivalents. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | `totalDebt - cashAndEquivalents[cash_restriction=unrestricted]`; do not calculate if cash restriction status or debt definition is unknown. | At annual and quarterly balance dates; Essential | C |
| `leaseInclusiveNetDebt` | Optional lease-inclusive debt less confirmed unrestricted cash; separate from standard net debt. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | `leaseInclusiveTotalDebt - cashAndEquivalents[cash_restriction=unrestricted]`; same date, currency and scope. | At annual and quarterly balance dates; Optional | C |
| `debtToEquity` | Standard borrowings relative to equity; leases excluded. | RATIO / INSTANT; `scope`, attribution | `totalDebt / totalEquity`; same date and compatible equity/debt scope; unavailable for zero equity. | At annual and quarterly balance dates; Recommended | C |
| `netDebtToEbitda` | Standard net debt relative to trailing-twelve-month standard EBITDA at the balance-sheet date; leases excluded. | RATIO / INSTANT; `basis=ttm`, `scope`, attribution | `netDebt at date / TTM ebitda`; requires compatible four-quarter operands (or approved equivalent) and complete provenance to all component periods. | At annual and quarterly balance dates; Essential | C |
| `totalDebt` | Standard SPDE total debt when no compatible directly reported total exists. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | Sum non-overlapping borrowing components only; exclude all lease liabilities. Do not double count current maturities in long-term debt. | At annual and quarterly balance dates; Essential | C |
| `leaseInclusiveTotalDebt` | Optional lease-inclusive debt when no directly reported equivalent exists. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | `totalDebt + leaseLiabilities` for the same date, scope, currency and attribution; preserve the lease-inclusive identity as a separate metric. | At annual and quarterly balance dates; Optional | C |
| `returnOnEquity` | Profit attributable to the relevant owners relative to average matching equity. | RATIO / DURATION; scope/attribution | `period net income attributable to owners / average(start,end) equity attributable to those owners`; requires opening and closing equity and matching attribution. | Annual and quarterly; Recommended | C |
| `returnOnAssets` | Profit from the period relative to average assets. | RATIO / DURATION; consolidated scope | `consolidated period net income / average(start,end) total assets`; require same consolidated scope and opening/closing balances. | Annual and quarterly; Optional | C |
| `returnOnInvestedCapital` | Return on invested capital; retain as a proposed metric but do not implement a formula until separately approved. | RATIO / DURATION; `scope`, attribution and any approved capital/tax basis | Formula not approved. Candidate inputs include operating income, taxes, debt, equity and cash; exact NOPAT, invested-capital, lease, tax and average-balance treatment requires separate approval. | Annual and quarterly; Recommended proposal; defer calculation | C |
| `operatingCashFlowToNetIncome` | Explicitly named ratio of operating cash flow to net income; avoid the ambiguous label "cash conversion." | RATIO / DURATION; `scope`, attribution must match | `operatingCashFlow / netIncome`; unavailable for zero denominator; flag negative/near-zero earnings because the ratio can mislead. The proposed stable key and use require approval. | Annual and quarterly; Recommended proposal | C |
| `interestCoverage` | Operating profit available to cover interest/finance expense. | RATIO / DURATION; scope, financing/lease treatment | `operatingIncome / interestExpenseMagnitude`; only after expense sign and finance-cost scope are normalized consistently. | Annual and quarterly; Recommended | C |
| `dilutiveShareOverhangRatio` | Potential incremental dilutive share overhang represented by diluted weighted-average shares above basic weighted-average shares; not realized issuance or dilution over time. | RATIO / DURATION; `scope`, attribution, share class | `(diluted weightedAverageShares / basic weightedAverageShares) - 1`; requires the same period, scope, attribution and class, plus nonzero basic shares. The stable key and label require approval. | Annual and quarterly; Optional proposal | C |
| `dilutedShareCountGrowth` | Year-over-year change in diluted weighted-average shares; a proxy trend, not a pure measure of issued-share dilution. | RATIO / DURATION; `basis=diluted`, comparison, `scope`, attribution, share class | `(current diluted weighted-average shares / prior-year comparable diluted weighted-average shares) - 1`; adjust for splits/reorganizations or mark incomparable. | Annual and quarterly; Recommended | C |
| `dividendPayoutRatio` | Common cash distributions relative to comparable earnings attributable to common owners. | RATIO / DURATION; `class=common`, attribution | `common dividends paid / net income attributable to common owners`; negative/zero earnings require explicit diagnostic, not an ordinary payout interpretation. | Annual and quarterly; Recommended | C |
| `capitalExpenditureToRevenue` | Capital expenditure intensity relative to revenue. | RATIO / DURATION; scope/segment | `capexSpendMagnitude / revenue`; requires compatible scope, period, currency and sign policy. | Annual and quarterly; Optional | C |
| `stockBasedCompensationToRevenue` | Recognized share-based compensation relative to revenue. | RATIO / DURATION; scope/segment | `stockBasedCompensation / revenue`; only when the SBC definition and revenue scope match. | Annual and quarterly; Optional | C |
| `investedCapital` | Optional supporting balance measure for ROIC, not a standalone score. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | Formula and included balance components are not approved; requires a separate ROIC policy decision. | At annual and quarterly balance dates; Optional; defer | C |

### 5.1 Directly reported versus derived preference

The proposed values should follow these rules:

- Facts such as revenue, cash, total assets, EPS and cash-flow statement lines are reported observations if actually present in source data.
- Derived ratios and growth values are separate metric definitions with explicit periods/dimensions and complete source links.
- `grossProfit`, `operatingIncome`, `totalDebt`, `ebitda`, and `freeCashFlow` may have both a reported candidate and an SPDE-derived candidate only when the reported definition can be reconciled to the canonical definition. They remain distinct revisions with distinct `valueOrigin`.
- Company-defined adjusted EBITDA is not an alias for SPDE EBITDA. Keep `adjustedEbitda` as a separate optional key and retain management's reconciliation/definition as evidence; do not aggregate it with standard EBITDA.
- SEC facts already mapped to a canonical key do not automatically prove a compatible definition. Source tags, dimensions, currency, units, filing form, attribution and period must pass mapping validation first.

### 5.2 Formula versioning, comparison identity and reproducibility

Metric definitions and formula specifications are authoritative in version-controlled application configuration. Each formula must have a stable identifier and explicit version. A formula change creates a new derived revision; it never edits or deletes prior revisions. A recalculation under a new formula version may become current only through the explicit revision-selection policy.

For reproducibility, each derived revision/run must retain:

- Canonical metric key and definition/catalog version.
- Formula identifier, formula version and calculation implementation version.
- Provider-mapping registry version/hash used to normalize each source fact.
- Exact input normalized metric revision identifiers and `FinancialPeriod.periodKey` values.
- Canonical dimensions, currency/unit, explicit transformations and calculation parameters.
- Exact source-observation version IDs/content fingerprints for every operand, filing accession/date/form, and source URL where available.
- A deterministic source fingerprint over the formula/configuration version and ordered operand revisions.

Use the existing `algorithmVersion`, `derivationParameters`, `sourceFingerprint` and `FinancialMetricSource` records where they provide durable, queryable storage. `FinancialMetricSource` must link to every underlying observation version; `derivationParameters` must identify the exact normalized operand revisions and period keys. Verify during implementation that this is sufficient for audit/reconstruction. If a durable registry version or operand link cannot be represented safely, stop and propose a minimal additive schema design before implementing that part.

For growth, the current observation's annual/quarterly `periodKey` identifies the result period, while `dimensionsKey` includes the comparison basis. The derivation parameters identify the exact comparison-period key(s). Thus annual YoY, quarterly YoY and quarterly QoQ are distinct identities. Changes in fiscal calendars, stubs, restatements or split adjustments must either satisfy explicit comparability rules or produce a diagnostic instead of a result.

For TTM ratios, record each input quarter's immutable revision ID, period key, currency, dimensions and source observation versions. Do not retain only a rolled-up TTM number or link only to the latest quarter. The reported net-debt operand is from the ratio's measurement date; EBITDA operands must cover the approved trailing window. If required periods are missing or incompatible, the ratio is unavailable.

## 6. US GAAP and IFRS considerations

The current implementation proves only the tags explicitly listed in section 2.3. The following are mapping-review concerns, not proposed new SEC concept mappings:

1. **Revenue and gross profit:** Revenue may be presented gross or net, with industry-specific recognition. Gross profit may not be a face-statement subtotal, particularly where expenses are classified by nature. Segment revenue is not additive to consolidated revenue if eliminations or intersegment sales exist.
2. **Operating profit:** US-GAAP operating income and IFRS operating profit labels can differ in included items and presentation. Do not map by label alone; verify definition, scope and issuer filing context.
3. **Net income attribution:** Consolidated profit/loss and amounts attributable to parent owners/non-controlling interests are not equivalent. The existing mapping combines concepts with different possible attribution; this deserves review before downstream ROE, EPS or margin use.
4. **Equity attribution:** Total equity including NCI is not interchangeable with parent-attributable equity. Numerator/denominator attribution must align for return ratios.
5. **Cash and restricted cash:** Cash-flow statements may reconcile cash, cash equivalents and restricted cash differently. Keep restricted status distinct if source facts permit; do not use restricted cash in net debt or quick ratio by default.
6. **Debt and leases:** Balance-sheet maturity may combine borrowings and lease liabilities. Current mappings include lease-obligation concepts under `debt` without a financing-type dimension. A reviewed policy must decide whether leases are included in total debt/leverage ratios and preserve separate components.
7. **Cash-flow classification:** IFRS choices can differ from US-GAAP classification for interest/dividends, and issuers may present totals/components differently. Match actual reported statement classification; do not infer operating cash flow or capex from labels alone.
8. **Expenses and signs:** Taxonomy facts may represent income, expense, or cash outflow with different signs. A mapping-specific sign convention is necessary before deriving margins, EBITDA, FCF or coverage ratios. Raw source values remain untouched.
9. **EPS and shares:** Basic/diluted EPS and weighted-average shares are period measures and can be affected by split restatements, continuing operations and attribution. They are not interchangeable with instant shares outstanding.
10. **Non-GAAP disclosures:** EBITDA and adjusted EBITDA often use issuer-specific definitions, reconciliations, exclusions and add-backs. Company Facts does not guarantee a standardized fact for these measures. Filing/earnings-release extraction may be necessary, and reported adjustments must remain auditable.
11. **SEC scope:** Company Facts supplies standardized facts for a subset of standard taxonomies and does not expose every filing context, custom extension, dimensional fact or reconciliation. A valid Company Facts payload is not proof that every metric or period is covered.

For Canadian SEDAR+ issuers, the same SPDE keys can generally represent economically equivalent measures, but mapping must be based on the issuer's actual accounting standard, filing language, currency, reporting periods, dimensions and definitions. The project status says no SEDAR+ adapter or verified public bulk API is established. A Canadian filing path may need document extraction rather than Company-Facts-style structured facts. No SEC coverage assumption should be applied to Canadian-only issuers.

## 7. SEC Company Facts availability matrix

### 7.1 Availability classes

| Code | Classification | Meaning |
|---|---|---|
| G | Generally available | Common standardized statement fact for many reporting issuers; still not guaranteed for every issuer, period or taxonomy. |
| S | Some issuers | A standard fact may exist, but presentation, taxonomy tag, industry or issuer reporting choices materially affect availability. |
| U | Unreliable/inconsistent | Similar tags can encode different scopes or definitions, or the statement line is not consistently standardized. |
| N | Not reliably available through Company Facts | Usually requires custom concepts, detailed notes, management disclosure or another source. |
| C | Requires calculation or another source | Not a directly comparable Company Facts fact under the proposed definition; depends on compatible base facts and/or market data. |

These classes describe expected source capability, not measured coverage of SPDE's authorized universe. An implementation phase should measure actual metric-period coverage by issuer and keep unavailable, unsupported, unmapped, invalid and ambiguous observations as separate diagnostic outcomes.

### 7.2 Metric-by-metric expected coverage

| Metric key(s) | Class | Coverage and mapping caution |
|---|---|---|
| `revenue` | G | Current mappings exist for several US-GAAP tags and one IFRS tag; verify gross/net, scope and period context. |
| `costOfRevenue` | S | Industry terminology and presentation vary; no current mapping. |
| `grossProfit` | S | Current tags exist, but many issuers do not report the subtotal as a standard line. |
| `sellingGeneralAdministrative` | S | May be split, combined or absent; no current mapping. |
| `researchAndDevelopment` | S | One current US-GAAP mapping; capitalized development and issuer-specific presentation limit comparability. |
| `operatingExpenses` | U | Definitions vary by presentation and included components; no safe subtotal should be inferred from partial expense tags. |
| `operatingIncome` | S | Current US-GAAP/IFRS mappings exist; validate operating-profit scope and unusual items. |
| `depreciationAndAmortization` | S | May be a cash-flow add-back, note disclosure, combined total or custom fact; no current mapping. |
| `interestExpense` | S | Current US-GAAP mappings exist; finance cost, lease interest and capitalized interest scope can vary. |
| `pretaxIncome` | S | Common statement concept but not currently extracted/mapped; attribution/continuing-operation context matters. |
| `incomeTaxExpense` | S | Common fact, but tax expense/benefit signs and discrete tax items need care; no current mapping. |
| `netIncome` | G | Current mappings exist, but parent-attributable and total consolidated profit must be dimensioned/reconciled. |
| `eps` | S | Basic/diluted tags exist in current US-GAAP/IFRS mappings; may be restated for splits and differ by attribution basis. |
| `weightedAverageShares` | S | Often present in EPS disclosures but no current extraction; basic/diluted and split-adjusted context required. |
| `operatingCashFlow` | G | Current US-GAAP/IFRS mappings exist; classification and sign must follow the actual cash-flow statement. |
| `capitalExpenditure` | S | One US-GAAP PP&E-payment mapping exists; no current IFRS mapping; broader capex may not be represented by one fact. |
| `investingCashFlow` | G | A standardized subtotal is common, but acquisitions/investments make it unsuitable as a capex proxy. |
| `financingCashFlow` | G | A standardized subtotal is common; classification of components may differ. |
| `dividendsPaid` | S | US-GAAP mappings exist; generic/class-specific concepts can overlap and IFRS classification varies. |
| `dividendsPerShare` | S | Company Facts may include per-share disclosures, but payment frequency, class and declared/paid basis vary; no current mapping. |
| `shareRepurchases` | S | Current US-GAAP mappings exist; gross spend does not equal net share reduction. |
| `stockBasedCompensation` | U | Current US-GAAP mappings exist, but recognized expense and cash-flow adjustment may not be semantically identical. |
| `cashAndEquivalents` | G | Current US-GAAP mappings exist; restricted/unrestricted status must be explicit, and unknown status is not eligible as unrestricted cash. |
| `shortTermInvestments` | S | Varies by issuer and instrument classification; not all marketable securities are cash equivalents. |
| `accountsReceivable` | S | Often disclosed but current/noncurrent, trade/other and net/gross distinctions matter. |
| `inventory` | S | Common for manufacturers/retailers; naturally absent or immaterial for many issuers. |
| `currentAssets`, `currentLiabilities` | G | Common statement totals; no current IFRS mapping. |
| `totalAssets`, `totalLiabilities`, `totalEquity` | G | Common totals; current implementation maps US-GAAP only, and equity attribution differs. |
| `debt` | S | Components may be disclosed in multiple tags/notes; current mappings cover US-GAAP only and currently mix lease/borrowing concepts. Future reviewed mappings must classify lease liabilities separately and exclude them from standard debt. |
| `leaseLiabilities` | S | May require balance sheet notes and maturity detail; no current normalized key/mapping exists. |
| `totalDebt` | N | No current tag mapping; standard SPDE total excludes leases and must be reconciled to non-overlapping borrowing components. |
| `leaseInclusiveTotalDebt`, `leaseInclusiveNetDebt` | C | Derived optional views; require separately classified borrowings and lease-liability components plus compatible unrestricted cash. |
| `goodwill`, `intangibleAssets` | S | Standard facts may be available but separate identifiable intangibles and goodwill vary by issuer and filing detail. |
| `sharesOutstanding` | S | Current US-GAAP DEI mapping exists; measurement date, share class and later events matter. |
| `revenueGrowth`, `netIncomeGrowth`, `dilutedEpsGrowth` | C | Derived from comparable periods; Company Facts may contain issuer-calculated growth but that should not be substituted without definition matching. |
| `grossMargin`, `operatingMargin`, `netMargin`, `freeCashFlowMargin` | C | Derived ratios; numerator/denominator scope and sign must match. |
| `freeCashFlow` | C | Requires a specified FCF formula and reliable capex/OCF; issuer-reported FCF is often non-GAAP and inconsistent. No current calculation is implemented. |
| `workingCapital`, `currentRatio`, `quickRatio` | C | Derived from balance-sheet facts at the same measurement date; quick-ratio components may be unavailable or overlap. |
| `operatingCurrentAssets`, `operatingCurrentLiabilities`, `operatingNetWorkingCapital` | U/C | Operating/non-operating classification is issuer- and presentation-dependent; require complete reviewed components and keep distinct from broad working capital. |
| `netDebt`, `debtToEquity`, `netDebtToEbitda`, `investedCapital` | C | Require explicit debt/lease/cash definitions; leverage ratio also needs a comparable TTM EBITDA series. |
| `returnOnEquity`, `returnOnAssets`, `returnOnInvestedCapital` | C | Require aligned period income and average opening/closing balances; ROIC additionally requires approved tax/invested-capital policy. |
| `operatingCashFlowToNetIncome`, `interestCoverage` | C | Require compatible flow facts and denominator/sign rules; negative/zero denominators can make interpretation invalid. |
| `dilutiveShareOverhangRatio`, `dilutedShareCountGrowth` | C | Require basic/diluted weighted-average shares, comparable periods and split/reorganization handling; neither alone measures actual issuance. |
| `dividendPayoutRatio` | C | Requires common dividends and matching common-attributable earnings; negative earnings need a diagnostic. |
| `capitalExpenditureToRevenue`, `stockBasedCompensationToRevenue` | C | Derived ratios; coverage limited by capex/SBC definitions and matching scope. |
| `ebitda` | C | No current tag mapping or calculation exists. Derivation depends on approved operating-income and D&A definitions; any reported candidate must reconcile to that basis. |
| `adjustedEbitda` | N | Requires issuer-specific non-GAAP disclosure and reconciliation; Company Facts is not a reliable standardized source. |

### 7.3 Canadian-source outlook

The same canonical keys should be reusable for SEDAR+ and future providers when the underlying economic definition matches. Provider mapping must retain provider namespace, source tag/document location, source unit/currency, filing date/accession or document identifier, raw dimensions and transformation provenance.

Likely SEDAR+ document extraction needs include cost of sales, detailed expenses, D&A, debt maturity/lease breakdown, working-capital components, capex, segment facts, SBC, dividends and any non-GAAP EBITDA reconciliation. Do not classify these as reliably available from SEDAR+ until retrieval method, permitted use, source structure and actual issuer coverage are verified.

Canadian statements may report in CAD or another functional/presentation currency and may use IFRS or another permitted accounting basis. Preserve the reported currency and standard; do not convert currencies or translate tags solely from similar labels. Currency conversion for valuation must be a separate explicit calculation with dated FX provenance.

## 8. Annual and quarterly history requirements

The project target remains five complete fiscal years and up to 20 quarters, with an approved minimum of three years (four also acceptable). Missing or unreliable history remains missing and lowers coverage/confidence under the existing policy; it is never a zero value or a reason to fabricate a period.

| Metric family | Annual history | Quarterly history | Period kind |
|---|---|---|---|
| Income statement and cash-flow statement facts | Essential for long-term trends | Essential for recent momentum and changes | DURATION |
| EPS and weighted-average shares | Meaningful | Meaningful; split restatements and period basis must match | DURATION |
| Balance-sheet facts | Meaningful at fiscal year-end | Meaningful at each quarter-end | INSTANT |
| Margins, growth and cash-flow ratios | Annual comparisons are meaningful | Standalone-quarter comparisons are meaningful; YoY is preferred for seasonality, QoQ is a separate comparison dimension | DURATION |
| Current ratio, quick ratio, working capital, debt/equity, net debt | Measure at each reporting date | Measure at each reporting date | INSTANT |
| ROE, ROA, ROIC | Annual period income divided by aligned average balances | Quarterly-period income divided by aligned average balances; may require annualization for display only | DURATION |
| Net debt / EBITDA | Measure at reporting date using a defined trailing-12-month EBITDA window | Measure at each quarter-end using comparable TTM EBITDA | INSTANT with `basis=ttm` |
| Share dilution trend | Annual comparable weighted-average shares | Quarterly same-quarter-prior-year comparisons; sequential comparison is distinct | DURATION |

SEC filings can report YTD durations rather than discrete quarters. The active normalizer can derive supported additive currency-amount flows by subtracting compatible cumulative values and preserves source links; it does not derive EPS or balance-sheet values by subtraction. Missing cumulative periods remain unavailable. For annual history, keep the reported fiscal-year period even when the annual observation is also used with a nine-month fact to derive Q4.

Five years of import range does not by itself prove five complete fiscal years are present. Coverage reporting should count complete, comparable issuer fiscal periods for each metric/dimension and distinguish fiscal-year lengths, stub periods, restatements and missing quarters.

## 9. Missing-data and coverage diagnostic recommendations

Every issuer/period/metric/dimension should resolve to one of explicit states, with source facts and prior revisions retained:

- `AVAILABLE_REPORTED`
- `AVAILABLE_DERIVED`
- `NOT_REPORTED` (complete authoritative snapshot has no compatible fact)
- `NOT_COLLECTED` (adapter currently does not request/extract the measure)
- `UNMAPPED_SOURCE_CONCEPT`
- `UNSUPPORTED_TAXONOMY_OR_CUSTOM_CONCEPT`
- `INCOMPATIBLE_PERIOD_KIND`
- `INCOMPATIBLE_UNIT_OR_CURRENCY`
- `INCOMPATIBLE_DIMENSIONS_OR_SCOPE`
- `INVALID_SOURCE_FACT`
- `INCOMPLETE_SOURCE_SNAPSHOT` (do not withdraw an earlier selection)
- `AMBIGUOUS_OR_CONFLICTING`
- `DERIVATION_INPUT_MISSING`
- `DERIVATION_NOT_APPROVED`
- `OUTSIDE_HISTORY_WINDOW`

Recommended coverage reports should include:

1. Metric key, display definition, dimensions and period kind.
2. Expected versus observed annual/quarterly periods and the dates/fiscal labels actually present.
3. Reported/derived origin, currency/unit, source provider, filing date/accession and revision selected.
4. Missing-period count and explicit diagnostic code/reason.
5. Source completeness/authority state. An incomplete Company Facts response must not be reported as proof a metric disappeared.
6. Separate coverage for standard SEC concepts and custom/unmapped concepts; no inference that absence means zero.
7. Aggregated coverage by Fundamental & Quantitative criterion only after an approved criterion-to-metric evidence design. Do not change criterion weights or score rules in this catalog milestone.

The existing normalization issue mechanism can represent many of these outcomes, but the complete user-facing coverage model and its criterion aggregation are not implemented. Coverage percentages should use an explicitly approved denominator and period window; they should not obscure whether a missing value is unsupported, not collected, incomplete or invalid.

## 10. Proposed Phase 1 implementation specification

Phase 1 establishes one version-controlled, provider-independent catalog and mapping registry; deploys their approved definitions/mappings to the existing database tables; and normalizes validated reported statement facts with full provenance. The approved mapping registry is the only source of provider-concept mappings. This is a specification only: no mappings or runtime changes are made by this proposal.

### 10.1 Essential Phase 1 source metrics

Phase 1 prioritizes these issuer-level source facts. "Essential" here is a data-pipeline priority, not a new scoring weight, score threshold or automatic scoring gate.

| Metric family | Phase 1 source metrics | Period and required dimensions |
|---|---|---|
| Revenue and earnings | `revenue`, `netIncome`, `eps`, `weightedAverageShares`; `operatingIncome` and `depreciationAndAmortization` are required source inputs for the approved standard EBITDA formula when available. | Revenue/net income are DURATION with explicit `scope`; `netIncome`, EPS and shares also require explicit `attribution` where applicable. EPS and weighted average shares require `basis=basic|diluted`; weighted-average shares are DURATION. |
| Cash generation | `operatingCashFlow`, `capitalExpenditure`; `freeCashFlow` is a later derived value unless its formula and capex sign treatment are approved and validated. | DURATION, explicit scope and compatible currency; source sign preserved. Any transform to spend magnitude must be declared in mapping/formula configuration. |
| Liquidity | `cashAndEquivalents`, `currentAssets`, `currentLiabilities`; `shortTermInvestments` and `accountsReceivable` support later liquidity ratios. | INSTANT, explicit scope; cash requires `cash_restriction=restricted|unrestricted`. Unknown restriction status is not eligible as unrestricted cash. |
| Leverage | `debt` borrowing components by maturity; `totalDebt` derived only from non-overlapping borrowing components. `leaseLiabilities` is separately captured when validated, but excluded from standard debt. | INSTANT, explicit scope and maturity; attribution where applicable. Lease liabilities use the separate `leaseLiabilities` key and maturity dimension. |
| Equity and instrument-independent shares | `totalEquity`, `totalAssets`, `totalLiabilities`, `sharesOutstanding`. | INSTANT, explicit scope; equity requires explicit attribution where applicable. Shares require share class and issuer identity, not listing/CDR units. |
| Capital allocation | `dividendsPaid`, `shareRepurchases`. | DURATION, explicit scope and `class=common|preferred` where source supports it; preserve cash outflow signs. |

Phase 1 does not normalize segments unless the source adapter can preserve and the registry can validate a stable segment identity. A fact with unknown scope/attribution is retained raw and diagnosed; it is not normalized with `{}`. Unknown may be represented as an explicit diagnostic state, but not as a fabricated canonical dimension value.

### 10.2 History and period targets

- Target five complete fiscal years and up to 20 quarters for DURATION metrics, subject to actual filing coverage.
- Normalize annual facts and standalone quarterly facts separately. Derive a standalone quarter from cumulative facts only where the existing period rules and the catalog value kind establish additivity and all operands are compatible.
- Capture INSTANT source metrics at annual and quarterly statement dates; do not label them annual/quarterly flows.
- Count completeness by metric, dimensions and fiscal period. Do not equate an import range with complete history.
- Report missing periods and source limitations; never use zero to fill a missing value.

### 10.3 Mapping-validation gate for US GAAP and IFRS

No concept is approved by a similar name, this proposal's coverage code, or a previous mapping alone. For each provider/taxonomy concept proposed for the registry, reviewers must verify:

1. Exact concept definition, taxonomy/version and reporting standard.
2. Whether it is an instant or duration, its start/end semantics, fiscal label and YTD/cumulative behavior.
3. Unit, currency, scale, precision and source sign convention.
4. Consolidated/segment scope and parent/NCI/common attribution, including whether the source has enough context to establish canonical dimensions.
5. Whether the reported concept is the same business/accounting measure as the SPDE metric, including restricted cash, debt versus lease liability, expense versus cash-flow add-back, and total versus parent-attributable amounts.
6. Whether alternative tags overlap or can coexist in one filing. Define source priority only after proving how duplicates and restatements should be selected.
7. Representative annual and interim filing examples across issuers and periods, including amendments/restatements and unavailable/custom-tag cases.
8. A mapping record with source evidence, reviewer status, registry version, any explicit dimension/sign transform and regression tests.

Review US-GAAP and IFRS concepts independently. A US-GAAP mapping does not authorize an IFRS mapping, and vice versa. Any unreviewed concept remains unmapped and produces a coverage diagnostic.

### 10.4 Source provenance and formula reproducibility

Every reported revision must be reproducible from its immutable observation version and deployed catalog/mapping registry version. Preserve exact provider value/text, source unit and currency, period boundaries/fiscal labels, raw dimensions, provider namespace/tag, source URL, filing form/accession/date, retrieval timestamp and content fingerprint.

Every derived revision must additionally preserve formula ID/version, implementation version, exact operand revision IDs and period keys, canonical dimensions, parameter values, explicit sign/unit transforms, deterministic source fingerprint, and links to every source observation version. For TTM outputs, include all periods in the trailing window. New formula/config versions create new revisions rather than rewriting historic output.

### 10.5 Required Phase 1 regression tests

- Catalog/config and database deployment idempotency; configured definitions and disabled mappings are not overwritten.
- Registry uniqueness, provider/taxonomy/source-unit lookup, version/hash capture, explicit dimensions and rejected unreviewed mappings.
- Raw-value and sign preservation; each explicitly approved sign transform is deterministic, auditable and leaves the raw version unchanged.
- INSTANT versus DURATION classification; annual, standalone quarter, cumulative-to-quarter operands, missing periods, fiscal-year boundaries and unsupported periods.
- Explicit scope/attribution requirements; unknown scope is never normalized under `{}`; incompatible consolidated/segment and parent/NCI facts cannot combine.
- Basic/diluted EPS and weighted-average shares remain distinct; neither is confused with instant shares outstanding.
- Borrowings are distinct from lease liabilities; standard `totalDebt` excludes lease liabilities; lease-inclusive totals use a separate key; overlapping maturities cannot be double-counted.
- Restricted and unrestricted cash remain distinct; unknown-restriction cash cannot feed standard net debt or quick-ratio calculations.
- Reported and derived gross profit, operating income, EBITDA, FCF and total debt create separate immutable revisions; source values remain unchanged and the approved selection policy is deterministic.
- Revenue/net-income/EPS growth uses the configured comparison dimension and exact comparison period; annual YoY, quarterly YoY and QoQ do not collide.
- Formula-version changes, restatements and mapping-registry changes are reproducible without modifying earlier revisions.
- TTM ratios retain all four-quarter (or separately approved equivalent) operands, normalized revision IDs, source observation versions and period keys; missing/incompatible operands produce no result.
- Decimal precision, currency/unit compatibility, provenance reconstruction, idempotency and authoritative versus incomplete snapshot reconciliation.
- US-GAAP and IFRS mapping tests are separate and tied to evidence for the exact concepts approved in the registry; no mapping is inferred from a similar label.
- All API database integration tests use the isolated temporary test runner only. Never use `dev.db` or the existing `test.db`.

### 10.6 Explicit Phase 1 exclusions and deferred metrics

- No SPDE scoring, valuation, portfolio decisions, or changes to criteria, weights, thresholds or missing-data policy.
- Market prices, market capitalization, enterprise value and valuation ratios remain in the market/valuation domains. Forecasts and analyst/management expectations remain in the forecast domain. These domains may consume the approved historical financial metrics as inputs.
- Adjusted EBITDA remains a separate optional issuer-reported metric requiring its reconciliation; no standard SEC Company Facts coverage is assumed.
- ROIC remains a proposed metric; its exact formula requires a separate approval before implementation.
- Operating net working capital and ratios dependent on unclassified current-asset/current-liability components are deferred until the operating-component policy and mappings are reviewed.
- The proposed `operatingCashFlowToNetIncome` and `dilutiveShareOverhangRatio` keys/names require approval before being treated as authoritative catalog keys.
- No segment mapping, currency conversion, custom-XBRL/document extraction, SEDAR+ adapter, automatic legacy `FinancialRecord` backfill, or issuer-link inference.

### 10.7 Implementation-ready Phase 1 checklist

- [ ] Approve the remaining catalog keys/definitions in section 11 and the companion decisions record.
- [ ] Define version-controlled canonical catalog configuration and its versioning/retirement rules.
- [ ] Define one provider-mapping registry in version-controlled configuration; remove duplicate mapping authority from adapter lists only in a separately reviewed implementation change.
- [ ] Specify how approved catalog and registry versions are deployed/persisted in existing database tables without overwriting manual customizations or disabled mappings.
- [ ] Identify and review each Phase 1 source concept individually for US GAAP and IFRS; do not activate unreviewed mappings.
- [ ] Require explicit scope/attribution and other applicable dimensions; keep unknown source context raw and diagnostic.
- [ ] Implement only validated reported metrics and approved period normalization; preserve exact raw values and signs.
- [ ] Implement standard EBITDA and borrowing-only total debt only after their operands pass the mapping/scope/unit gates; keep reported and derived revisions separate. Keep lease-inclusive total debt under its own key.
- [ ] Gate FCF, gross-profit/operating-income derivations and all ratios on approved formula/sign/operand policy; keep ROIC deferred for separate approval.
- [ ] Persist formula/catalog/registry version and exact operand provenance sufficient for historical reconstruction, including complete TTM period lineage.
- [ ] Add the regression tests in section 10.5 using isolated test data.
- [ ] Measure annual/quarterly coverage per essential metric and issuer; report limitations without changing SPDE scores or thresholds.

## 11. Remaining questions requiring approval

The architectural direction in the companion decisions record is approved. The following items remain open; they must not be inferred from this proposal:

1. **Stable key and definition for OCF conversion:** Approve or revise `operatingCashFlowToNetIncome` and confirm whether OCF/net income is the intended cash-conversion measure, including treatment of negative/near-zero earnings.
2. **Share-overhang key:** Approve or revise `dilutiveShareOverhangRatio`; confirm whether the ratio of diluted to basic weighted-average shares is useful for SPDE, while keeping it distinct from realized share issuance/dilution.
3. **Working-capital priority:** Confirm whether broad `workingCapital` is in scope and whether `operatingNetWorkingCapital` is deferred until operating current asset/liability components can be classified consistently.
4. **Reported-versus-derived policy:** Approve the exact eligibility/reconciliation test for accepting reported gross profit, operating income, EBITDA, FCF and total debt alongside derived candidates. FCF's capex definition and sign transform require particular review.
5. **Debt component scope:** Standard debt excludes leases by decision. Confirm the eligible borrowing categories (including supplier finance/other financing arrangements) and which source disclosures can support a reconciled total. Confirm whether optional `leaseInclusiveTotalDebt` is the desired display key.
6. **Cash restriction and attribution vocabulary:** Confirm the finite canonical dimension values needed for unrestricted/restricted/unknown cash, consolidated/segment scope, and parent/NCI/common attribution. Unknown values must remain diagnostics, not `{}`.
7. **ROIC:** Approve its exact numerator, tax treatment, invested-capital definition, opening/closing balance policy and lease treatment separately before calculation.
8. **TTM representation:** Confirm whether an `INSTANT` ratio plus exact operand period keys in derivation metadata is sufficient, or if the period model needs an explicit trailing-duration representation. Provenance to every operand is mandatory either way.
9. **Formula/config version persistence:** Confirm the required audit fields and whether existing `algorithmVersion`, `derivationParameters` and `sourceFingerprint` are sufficient to retain catalog and mapping-registry versions for both reported and derived revisions.
10. **Segment phase:** Determine which segment reporting and stable segment identities are in scope after Phase 1.
11. **Metric priority/coverage denominator:** Confirm essential/recommended/optional labels and how issuer coverage is measured before assessment integration. This must not alter existing scoring weights or missing-data behavior.
12. **Canadian acquisition:** Determine SEDAR+ retrieval permissions, documentation coverage, issuer identity and attainable history before implementation.
13. **FX policy:** Decide separately whether and how any downstream market/valuation calculation converts reporting currency, with dated FX provenance. No conversion is assumed in this proposal.

## 12. Files inspected

- [AGENTS.md](../AGENTS.md)
- [SPDE-PROJECT-STATUS.md](./SPDE-PROJECT-STATUS.md)
- [financial-metric-catalog-decisions.md](./financial-metric-catalog-decisions.md) (companion decision record)
- [schema.prisma](../apps/api/prisma/schema.prisma)
- [financial-catalog.ts](../apps/api/src/providers/financial/financial-catalog.ts)
- [financial-catalog.test.ts](../apps/api/src/providers/financial/financial-catalog.test.ts)
- [financial-dimensions.ts](../apps/api/src/providers/financial/financial-dimensions.ts)
- [financial-normalizer.ts](../apps/api/src/providers/financial/financial-normalizer.ts)
- [financial-normalization-service.ts](../apps/api/src/providers/financial/financial-normalization-service.ts)
- [sec-facts-service.ts](../apps/api/src/providers/sec/sec-facts-service.ts)
- [sec-quarter-normalizer.ts](../apps/api/src/providers/sec/sec-quarter-normalizer.ts)
- [sec-import-routes.ts](../apps/api/src/routes/sec-import-routes.ts)
- [seed.ts](../apps/api/src/seed.ts)

