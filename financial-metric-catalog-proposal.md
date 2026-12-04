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

The catalog below is intentionally broader than SEC Company Facts. Its availability classifications are planning estimates, not issuer-level coverage guarantees or approval to add mappings. SEC EDGAR is the first implementation target for US financial statements. Canadian source coverage is a later investigation. FMP Basic and Yahoo Finance are not production dependencies. No new SEC concept mapping is proposed as an implementation change.

The approved direction also fixes the `operatingCashFlowToNetIncome` and `dilutedShareCountPremium` keys, the separate `dilutedShareCountGrowth` proxy, working-capital and FCF formulas, borrowing-only debt, net-debt cash treatment, scope vocabulary, sign/provenance rules, standard versus adjusted EBITDA, and the separation of market/valuation/forecast data. Remaining decisions and implementation research are classified in [financial-metric-catalog-decisions.md](./financial-metric-catalog-decisions.md); no SEC mapping is approved merely by its appearance in this proposal.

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
- The agreed scope vocabulary is `scope=consolidated`, `scope=segment` or `scope=unknown`. Unknown scope is an explicit state, never an empty (`{}`) dimensions object and never a synonym for consolidated. Preserve original provider dimensions and do not guess canonical dimensions. If source evidence cannot establish scope, retain the raw fact and diagnose it; use `scope=unknown` only where an explicitly unknown-scope normalized identity is supported and useful.
- Use `{}` only for a metric to which dimensions genuinely do not apply. It must never represent unknown scope, attribution, share basis, cash restriction status or debt maturity.
- Where attribution applies, encode an explicit reviewed value such as `attribution=parent` or `attribution=consolidated`; the complete attribution vocabulary remains to be approved.
- Preserve `basis=basic|diluted` and `cash_restriction=restricted|unrestricted` explicitly where applicable. Unknown cash restriction is not eligible as unrestricted cash; whether to encode that state as a canonical dimension or diagnostic remains a proposed default requiring approval. Other dimensions may include `maturity`, `share_class`, `class=common|preferred`, and `comparison=year_over_year|quarter_over_quarter`, but their allowed values require source review. A `segment` identifier accompanies `scope=segment`; stable identifiers require review before segment normalization.
- Provider context remains in `sourceDimensionsJson`; canonical `dimensionsKey` records only the reviewed SPDE interpretation. Incompatible values never combine.
- Growth metrics use the current period as the normalized period identity and include comparison basis in `dimensionsKey`. Derivation metadata must identify the exact comparison-period key(s); annual year-over-year, quarterly year-over-year and quarterly quarter-over-quarter are not interchangeable.
- A point-in-time leverage ratio using trailing-twelve-month EBITDA is an `INSTANT` ratio at the balance-sheet date with an explicit `basis=ttm` dimension and complete provenance to every quarterly or annual operand period.

### 3.3 Origin, signs and calculation policy

The normalized revision's existing `valueOrigin` remains authoritative for whether an output is reported or derived. Preserve raw provider values and signs unchanged. A sign transformation is allowed only when it is explicit in the versioned mapping/formula configuration, records the transformation and version, and retains links to untouched source observations. In particular, standard FCF is `operatingCashFlow - capexSpendMagnitude`; capex must be normalized to a positive spending magnitude through an explicit, reviewed transformation. Never use an implicit absolute value or overwrite the original observation. A reported value must never be replaced in raw storage by a derived value. If reported and derived candidates coexist, retain both immutable revisions and apply only the subsequently approved selection policy; expose the selected origin.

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
| `capitalExpenditure` | Cash paid for property, plant and equipment under the reviewed SPDE capex definition; not all investing cash outflows. A canonical spend-magnitude value is positive only after an explicit, reviewed sign transformation; the raw reported value/sign remains unchanged. | CURRENCY_AMOUNT / currency_amount | DURATION; `scope`, asset class if supported | R; yes / yes; Essential | S |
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
| `freeCashFlow` | Cash generated after PP&E capital expenditure under the standard SPDE definition. | CURRENCY_AMOUNT / DURATION; scope | `operatingCashFlow - capexSpendMagnitude`; capex is a positive spend amount produced only by an explicit, reviewed transformation. Preserve the original capex value/sign. A reported company-defined FCF is a separate reported-origin candidate and is equivalent only after reconciliation to this formula. | Annual and quarterly; Essential | C |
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
| `operatingCashFlowToNetIncome` | Operating cash flow relative to net income; use this explicit key rather than the ambiguous label "cash conversion." | RATIO / DURATION; `scope`, attribution must match | Proposed formula: `operatingCashFlow / netIncome`; interpretation for negative/near-zero net income and zero-denominator diagnostics remain to be approved. | Annual and quarterly; Recommended proposal | C |
| `interestCoverage` | Operating profit available to cover interest/finance expense. | RATIO / DURATION; scope, financing/lease treatment | `operatingIncome / interestExpenseMagnitude`; only after expense sign and finance-cost scope are normalized consistently. | Annual and quarterly; Recommended | C |
| `dilutedShareCountPremium` | Difference between diluted and basic weighted-average share counts as a proportion of basic weighted-average shares. It is not actual issuance or realized dilution. | RATIO / DURATION; `scope`, attribution, share class | `(diluted weighted-average shares / basic weighted-average shares) - 1`; requires the same period, scope, attribution and class, plus nonzero basic shares. | Annual and quarterly; Optional proposal | C |
| `dilutedShareCountGrowth` | Year-over-year change in diluted weighted-average shares; a proxy trend, not a measure of actual issuance or realized dilution. | RATIO / DURATION; `basis=diluted`, comparison, `scope`, attribution, share class | `(current diluted weighted-average shares / prior-year comparable diluted weighted-average shares) - 1`; adjust for splits/reorganizations or mark incomparable. | Annual and quarterly; Recommended | C |
| `dividendPayoutRatio` | Common cash distributions relative to comparable earnings attributable to common owners. | RATIO / DURATION; `class=common`, attribution | `common dividends paid / net income attributable to common owners`; negative/zero earnings require explicit diagnostic, not an ordinary payout interpretation. | Annual and quarterly; Recommended | C |
| `capitalExpenditureToRevenue` | Capital expenditure intensity relative to revenue. | RATIO / DURATION; scope/segment | `capexSpendMagnitude / revenue`; requires compatible scope, period, currency and sign policy. | Annual and quarterly; Optional | C |
| `stockBasedCompensationToRevenue` | Recognized share-based compensation relative to revenue. | RATIO / DURATION; scope/segment | `stockBasedCompensation / revenue`; only when the SBC definition and revenue scope match. | Annual and quarterly; Optional | C |
| `investedCapital` | Optional supporting balance measure for ROIC, not a standalone score. | CURRENCY_AMOUNT / INSTANT; `scope`, attribution | Formula and included balance components are not approved; requires a separate ROIC policy decision. | At annual and quarterly balance dates; Optional; defer | C |

### 5.1 Directly reported versus derived preference

The proposed values should follow these rules:

- Facts such as revenue, cash, total assets, EPS and cash-flow statement lines are reported observations if actually present in source data.
- Derived ratios and growth values are separate metric definitions with explicit periods/dimensions and complete source links.
- `grossProfit`, `operatingIncome`, `totalDebt`, `ebitda`, and `freeCashFlow` may have both a reported candidate and an SPDE-derived candidate only when the reported definition can be reconciled to the canonical definition. They remain distinct revisions with distinct `valueOrigin`. The deterministic current-selection rule when both candidates exist is not yet approved; until then, preserve both and report conflicts rather than silently selecting or replacing one.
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
6. **Debt and leases:** Standard `totalDebt` includes interest-bearing borrowings and excludes lease liabilities. Capture lease liabilities separately; an optional lease-inclusive measure must use a distinct metric. Current mappings include lease-obligation concepts under `debt` without a financing-type dimension, so they cannot be treated as approved standard-debt mappings. Validate borrowing components and avoid double-counting current maturities before any aggregation.
7. **Cash-flow classification:** IFRS choices can differ from US-GAAP classification for interest/dividends, and issuers may present totals/components differently. Match actual reported statement classification; do not infer operating cash flow or capex from labels alone.
8. **Expenses and signs:** Taxonomy facts may represent income, expense, or cash outflow with different signs. A mapping-specific sign convention is necessary before deriving margins, EBITDA, FCF or coverage ratios. Raw source values remain untouched.
9. **EPS and shares:** Basic/diluted EPS and weighted-average shares are period measures and can be affected by split restatements, continuing operations and attribution. They are not interchangeable with instant shares outstanding.
10. **Non-GAAP disclosures:** EBITDA and adjusted EBITDA often use issuer-specific definitions, reconciliations, exclusions and add-backs. Company Facts does not guarantee a standardized fact for these measures. Filing/earnings-release extraction may be necessary, and reported adjustments must remain auditable.
11. **SEC scope:** Company Facts supplies standardized facts for a subset of standard taxonomies and does not expose every filing context, custom extension, dimensional fact or reconciliation. A valid Company Facts payload is not proof that every metric or period is covered.

For Canadian SEDAR+ issuers, the same SPDE keys can generally represent economically equivalent measures, but mapping must be based on the issuer's actual accounting standard, filing language, currency, reporting periods, dimensions and definitions. Canadian source coverage is a later investigation. The project status says no SEDAR+ adapter or verified public bulk API is established. A Canadian filing path may need document extraction rather than Company-Facts-style structured facts. No SEC coverage assumption should be applied to Canadian-only issuers. Do not introduce FMP Basic or Yahoo Finance as production dependencies.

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
| `dilutedShareCountPremium`, `dilutedShareCountGrowth` | C | Require basic/diluted weighted-average shares, comparable periods and split/reorganization handling; the premium measures only a weighted-average share-count difference and growth is a proxy trend, neither is actual issuance. |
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
| `dilutedShareCountPremium` | Annual diluted/basic weighted-average shares from the same fiscal period | Quarterly diluted/basic weighted-average shares from the same quarter | DURATION; measures the share-count premium, not realized issuance |
| `dilutedShareCountGrowth` | Annual YoY change in diluted weighted-average shares | Quarterly same-quarter-prior-year comparisons; sequential comparison is distinct | DURATION; proxy trend, not actual issuance |

SEC filings can report YTD durations rather than discrete quarters. The active normalizer can derive supported additive currency-amount flows by subtracting compatible cumulative values and preserves source links; it does not derive EPS or balance-sheet values by subtraction. Missing cumulative periods remain unavailable. For annual history, keep the reported fiscal-year period even when the annual observation is also used with a nine-month fact to derive Q4.

Five years of import range does not by itself prove five complete fiscal years are present. Coverage reporting should count complete, comparable issuer fiscal periods for each metric/dimension and distinguish fiscal-year lengths, stub periods, restatements and missing quarters.

## 9. Missing-data and coverage diagnostic recommendations

The following is a recommended candidate diagnostic vocabulary, not an approved exhaustive enum. Final labels and coverage denominators remain subject to the decision gate in section 11. Whatever labels are chosen, retain source facts and prior revisions:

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

Phase 1 targets SEC EDGAR Company Facts first for US financial statements. It is a narrow reported-fact ingestion and normalization milestone, not an implementation of the entire proposed catalog. It uses the approved version-controlled catalog and single mapping-registry architecture, but only individually validated source concepts and the minimum period/sign normalization needed for reliable history. No mapping or implementation change is authorized by this document.

### 10.1 Phase 1 source-data scope

The following is the bounded Phase 1 candidate set, not a scoring rule. A metric is enabled only after its exact source concept and issuer filing context pass the validation gate in section 10.3.

| Statement group | Phase 1 reported facts | Period kind and dimensions | Phase 1 boundary |
|---|---|---|---|
| Income and earnings | `revenue`, `netIncome`, `eps`, `weightedAverageShares`; capture `operatingIncome` and `depreciationAndAmortization` only where their reported definitions and scope are validated. | DURATION. Explicit `scope`; EPS and weighted-average shares require `basis=basic|diluted`; attribution and share class only where established by source evidence. | Preserve reported facts. Do not calculate growth, margins or EBITDA in Phase 1. |
| Operating cash generation | `operatingCashFlow`, `capitalExpenditure`. | DURATION, explicit scope, source currency/unit. | Preserve original signs. For capex, store/use a positive spend-magnitude candidate only through an explicit, reviewed mapping transformation; retain the raw sign and transformation provenance. Do not calculate FCF in Phase 1. |
| Liquidity | `cashAndEquivalents`, `currentAssets`, `currentLiabilities`. | INSTANT, explicit scope; cash restriction status must distinguish confirmed unrestricted, restricted and unknown. | Unknown cash restriction is never treated as unrestricted. Do not calculate quick/current ratios or net debt in Phase 1. |
| Borrowings and leases | `debt` borrowing observations by maturity; `leaseLiabilities` separately when source evidence identifies them. | INSTANT, explicit scope and source-supported maturity; unknown scope is explicit, never `{}`. | Exclude leases from standard debt. Do not sum debt components into `totalDebt` until their overlap and current-maturity treatment are validated. |
| Capital allocation | `dividendsPaid`, `shareRepurchases`, only where the source concept and common/preferred or share-class context are clear. | DURATION, explicit scope and source-supported class. | Preserve source signs; no payout, yield or capital-allocation ratio in Phase 1. |
| Supporting identity/balance facts | `sharesOutstanding`, `totalAssets`, `totalEquity` only where required by a validated source mapping and useful to preserve statement context. | INSTANT, explicit scope; share class/attribution when evidenced. | Do not treat issuer shares as listed-instrument/CDR units or infer missing attribution. These are not a mandate to map every available concept. |

`totalDebt` is standard borrowings excluding leases; a directly reported candidate may be retained only if its accounting definition and components reconcile to that rule. A derived total is outside Phase 1. Standard net debt is `totalDebt - confirmed unrestricted cashAndEquivalents`; restricted cash and short-term investments are excluded by default. Net-debt calculation is also outside Phase 1.

### 10.2 History and period targets

- Preserve exact provider unit, currency, precision/value text, start/end dates, instant date, fiscal year/quarter labels and filing period. Do not convert currency or silently rescale values.
- Keep `INSTANT` balance facts distinct from `DURATION` flows. Preserve annual facts separately from standalone quarterly facts.
- Target five complete fiscal years and up to 20 quarters for available DURATION facts, subject to actual filing coverage. Capture INSTANT facts at each reported annual/quarter-end date.
- This is a data-acquisition target, not a scoring threshold or a change to the existing minimum-history policy (three years minimum; four also acceptable).
- Normalize a standalone quarter from cumulative observations only when facts are additive and match on issuer, provider concept, scope/dimensions, unit, currency and compatible fiscal boundaries. Keep annual facts and source observations intact; do not subtract EPS or balance-sheet values.
- Approved scope values are `consolidated`, `segment` and `unknown`. Do not guess scope. Phase 1 may normalize validated consolidated facts; segment normalization is deferred. If source scope cannot be established, preserve provider dimensions/raw facts and emit an explicit unknown-scope diagnostic; any normalized identity must carry `scope=unknown`, never `{}`.
- Attribution and other dimension vocabularies remain subject to section 11 review. Do not combine facts whose scope, attribution, share basis, class, maturity or restriction status is incompatible or unknown.
- Report achieved history by issuer, metric and dimensions. A five-year import request does not prove five complete years; no zero-fill or completeness claim based only on requested range.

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

Review US-GAAP and IFRS concepts independently. A US-GAAP mapping does not authorize an IFRS mapping, and vice versa. Phase 1 may defer a taxonomy/metric combination when actual filing evidence is insufficient. Any unreviewed concept remains unmapped and produces a coverage diagnostic. Use multiple representative US issuers and annual/interim filing examples, including a non-calendar fiscal year and amended/restated facts where available. Record which issuer/accession evidence supports each mapping; do not generalize one issuer's tag context to all issuers without validation.

### 10.4 Source provenance and formula reproducibility

Every immutable raw observation version must preserve provider/issuer identity, taxonomy and tag, exact raw value/text, source unit/currency, raw provider dimensions, period dates/fiscal labels, filing form/accession/date, source location/URL where available, retrieval time and content fingerprint. Each normalized reported revision must link to the exact raw observation version and identify the catalog/mapping-registry version and transformations used.

Derived standalone quarters must be marked derived, retain all cumulative-period operands and source links, and use deterministic exact-decimal arithmetic. Preserve amendments, restatements, duplicates and conflicting observations as history. Apply only a documented deterministic rule supported by filing authority and chronology. If evidence is insufficient, report ambiguity. Do not silently delete old revisions or change a selected value because a fetch is incomplete, malformed or missing individual metrics. Distinguish structural source completeness from metric availability.

### 10.5 Required Phase 1 regression tests

- Reported annual duration and instant observations retain exact units, currency, period dates, dimensions, raw values and filing provenance.
- Standalone quarterly observations remain distinct; cumulative-to-standalone conversion uses compatible operands and exact arithmetic, while missing/incompatible periods produce diagnostics.
- Basic/diluted EPS and weighted-average shares remain distinct; weighted-average shares are not replaced with instant shares outstanding.
- Raw signs are preserved. Approved capex sign transformations produce positive spend magnitude without changing the raw observation; unapproved transformations do not run.
- Consolidated, segment and unknown scope remain distinct; unknown scope is never represented by `{}` or guessed as consolidated. Phase 1 does not aggregate segment facts.
- Lease liabilities remain distinct from borrowings; standard debt excludes leases; overlapping current maturities are not double-counted.
- Duplicate facts, amendments, restatements and conflicting values preserve history and follow the reviewed precedence rule; unresolved conflicts remain ambiguous.
- Missing metrics, unavailable periods and incomplete/malformed Company Facts snapshots produce explicit diagnostics and cannot withdraw prior selections solely through absence.
- Repeated imports/normalization are idempotent and do not overwrite configured catalog/mapping customizations.
- For each Phase 1 mapping, compare normalized output against actual cited SEC filing values, units, periods, dimensions and signs for representative US issuers.
- All database-backed API tests use the verified isolated disposable test database workflow. Never target `dev.db` or the existing `test.db`.

### 10.6 Explicit Phase 1 exclusions and deferred metrics

- No SPDE scoring, valuation, portfolio decisions, or changes to criteria, weights, thresholds or missing-data policy.
- Market prices, market capitalization, enterprise value and valuation ratios remain in the market/valuation domains. Forecasts and analyst/management expectations remain in the forecast domain. These domains may consume the approved historical financial metrics as inputs.
- No FCF, EBITDA, total-debt aggregation, net-debt, growth, margin, liquidity, leverage, return, payout or share-overhang calculations. Their formulas and approved definitions remain documented for later phases; standard EBITDA, FCF, total debt and net debt definitions in this proposal remain the intended direction.
- Adjusted EBITDA remains a separate optional issuer-reported metric requiring its reconciliation; no standard SEC Company Facts coverage is assumed.
- ROIC calculation remains deferred pending formula approval.
- Segment normalization, generalized raw-dimension translation, custom-XBRL/document extraction, SEDAR+ adapter and Canadian source integration are deferred.
- No FMP Basic or Yahoo Finance production dependency.
- No automatic legacy `FinancialRecord` backfill or issuer-link inference.

### 10.7 Implementation-ready Phase 1 checklist

- [ ] Limit implementation to the Phase 1 reported-fact candidates in section 10.1; do not enable every metric listed in the wider catalog.
- [ ] Use SEC EDGAR Company Facts first. Do not add FMP Basic, Yahoo Finance or a Canadian provider.
- [ ] Establish the version-controlled catalog and single mapping-registry workflow; persist deployed versions without overwriting manual customizations or disabled mappings.
- [ ] For each enabled `us-gaap` or `ifrs-full` concept, review exact definition, filing context, unit/currency, period kind, dimensions, sign, duplicates and amendments independently.
- [ ] Validate each enabled mapping against actual annual and interim SEC filings from representative US issuers; preserve issuer/accession evidence and compare exact reported values.
- [ ] Keep raw observations immutable and preserve filing, period, source-dimension and retrieval provenance.
- [ ] Normalize only supported reported facts and compatible annual/quarterly periods; derive standalone quarters only from complete compatible cumulative operands.
- [ ] Implement explicit reviewed capex-to-positive-spend transformation while preserving the original reported sign and transform provenance.
- [ ] Keep reported and derived revisions distinct; Phase 1 derives standalone quarters only and does not calculate cross-metric financial formulas.
- [ ] Preserve old revisions; incomplete snapshots or absent metric facts cannot alone withdraw prior selections. Report invalid, missing, ambiguous and unsupported data explicitly.
- [ ] Add focused isolated regression tests from section 10.5, including filing-evidence comparisons, and verify idempotency.
- [ ] Report actual annual/quarterly coverage by metric and dimensions without asserting unapproved coverage thresholds or changing scoring.

## 11. Decision classification and remaining gates

The companion [decision record](./financial-metric-catalog-decisions.md) classifies each topic as already decided, a proposed default requiring explicit approval, a deferred implementation decision, or an open question requiring further research. Only unresolved items that are prerequisites to Phase 1 block its start. TTM ratios, ROIC, segment data, Canadian source work and FX conversion are not Phase 1 prerequisites.

1. **OCF-to-net-income key — already decided; formula details are a proposed default requiring approval:** Use `operatingCashFlowToNetIncome`. Proposed formula: `operatingCashFlow / netIncome`; interpretation and handling of zero, negative or near-zero net income still need approval.
2. **Diluted-share metrics — already decided:** Use `dilutedShareCountPremium = (diluted weighted-average shares / basic weighted-average shares) - 1`; keep it distinct from actual issuance or realized dilution. Keep `dilutedShareCountGrowth` separate as a proxy trend.
3. **Working capital — already decided:** `workingCapital = currentAssets - currentLiabilities`; keep it distinct from `operatingNetWorkingCapital`. Classification of operating current asset/liability components remains open research.
4. **Reported-versus-derived selection — proposed default requiring approval:** Preserve distinct reported/derived revisions. Reconciliation is required before accepting a reported EBITDA or FCF candidate as equivalent, but the general current-selection ranking for conflicting valid candidates remains unapproved. Until decided, retain both and report conflict.
5. **Debt components — open question requiring further research:** Standard debt includes interest-bearing borrowings and excludes leases; do not double-count current maturities. Eligible categories (including supplier finance/other financing arrangements) and valid source mappings require accounting and filing review. The optional separate lease-inclusive measure is established in principle; `leaseInclusiveTotalDebt` is a proposed key.
6. **Dimensions — scope and share basis already decided; other vocabularies are proposed defaults requiring approval:** Scope values `consolidated`, `segment` and `unknown` and share basis `basic|diluted` are established. `{}` is reserved for genuinely dimensionless metrics. Cash restriction `restricted|unrestricted` is explicit; encoding unknown cash status as a canonical dimension rather than a diagnostic, plus attribution, class, maturity and comparison values beyond source-supported facts, requires approval. Never guess or collapse unknown context.
7. **ROIC — open question requiring further research and approval:** Its numerator, tax treatment, invested-capital definition, opening/closing balance policy and lease treatment are not decided.
8. **TTM representation — deferred implementation decision:** Full period-level operand provenance is established. Whether the current period and metadata model is sufficient or an explicit trailing-duration representation is needed must be evaluated before implementing TTM ratios.
9. **Formula/config version persistence — deferred implementation decision:** Version-controlled configuration is authoritative. Verify whether `algorithmVersion`, `derivationParameters` and `sourceFingerprint` can preserve catalog and mapping-registry versions for reported and derived revisions; any required schema change needs a separate proposal.
10. **Segment data — deferred implementation decision:** Stable segment identity, eliminations and source dimensions require further research. No segment normalization is in Phase 1.
11. **Coverage diagnostics and thresholds — missing-data behavior already decided; thresholds are proposed defaults requiring approval:** Missing values are never zero and incomplete sources do not prove absence. Exact coverage denominator, confidence thresholds and broader diagnostic taxonomy are not approved and must not affect scoring in this milestone.
12. **Canadian source availability — open question requiring further research:** SEDAR+ permissions, access, document structure, issuer coverage and attainable history must be investigated in a later milestone.
13. **FX conversion — deferred domain decision:** Preserve source currency and do not combine currencies. Any downstream FX source, timing and conversion policy requires separate approval; no conversion is assumed here.
14. **FCF — formula already decided; SEC source mapping requires further research:** `operatingCashFlow - capexSpendMagnitude`; capex magnitude must use an explicit reviewed transformation and raw sign remains preserved. Exact source concepts and transforms require filing validation.
15. **Standard EBITDA — already decided:** `operatingIncome + depreciationAndAmortization` where compatible; retain reported EBITDA separately and accept it only after reconciliation; adjusted EBITDA remains separate.
16. **Net debt — already decided:** `totalDebt - confirmed unrestricted cashAndEquivalents`; exclude restricted cash and short-term investments by default.
17. **Provider sequence — already decided:** SEC EDGAR first for US statements, Canadian source coverage later; FMP Basic and Yahoo Finance are not production dependencies.
18. **Sign-transform origin metadata — deferred implementation decision:** Before Phase 1 applies a capex transformation, define how the transformed normalized candidate is represented under the existing reported/derived origin model and how the transformation is queried/audited. The immutable raw value/sign must remain unchanged.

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

