# DB Hausbank AI Revenue Engine
## Final Data-Constrained Implementation Plan for an AI Coding Agent

**Purpose:** Build a 24-hour PoC that generates explainable, client-specific, human-reviewed banking recommendations from the seven available CSV datasets.  
**Primary user:** Relationship Manager (RM).  
**Core principle:** **Available data determines the claim. Rules calculate. AI phrases. The RM decides.**

---

# 0. Mandatory Instructions to the Coding Agent

Before writing production code for any phase, the coding agent **must verify every assumption relevant to that phase** in the Assumption Register at the end of this document.

For each assumption, the agent must record one of:

- `VERIFIED_FROM_DATA`
- `VERIFIED_FROM_CONFIG`
- `ACCEPTED_FOR_POC`
- `REJECTED`
- `UNRESOLVED`

The agent must not implement a formula when any required assumption is `REJECTED` or `UNRESOLVED`. It must instead use the documented fallback, mark the related output `INSUFFICIENT_DATA`, and continue only with unaffected parts of the system.

## Non-negotiable coding rules

1. Use Python `Decimal` for money, percentages, rates, and scores.
2. Use timezone-aware timestamps and ISO dates.
3. Use OOP, SOLID, dependency inversion, repositories, strategies, specifications, and adapters.
4. Domain and application code must not depend on FastAPI, SQLAlchemy, Pandas, or an LLM SDK.
5. No formula may read free-text `description`, `note`, `market_event`, or `instrument_name` to infer a financial number.
6. `market_event` may appear as contextual text only after deterministic pair matching.
7. Only `Completed` transactions are used.
8. Every calculation must store its inputs, formula ID, formula version, configuration version, source row IDs, and output.
9. No client contact or product execution is automatic.
10. The LLM must never calculate, select products, alter scores, or invent numbers.
11. An AI narrative is rejected if it contains a number, product, action, currency, or claim absent from its approved fact package.
12. The UI must distinguish:
    - observed raw data;
    - bank-provided derived indicators;
    - system-derived heuristic scores;
    - illustrative assumptions.
13. A percentage confidence is **evidence confidence**, not conversion probability.
14. Do not claim actual open exposure, forecast liquidity, monetary risk reduction, or expected bank revenue when the supplied data cannot support it.
15. Every phase has a hard stop gate. Do not proceed if a mandatory check fails.

---

# 1. Problem and MVP Scope

Deutsche Bank's relationship managers should receive proactive, explainable opportunities based on recent client activity instead of waiting for clients to ask for help. The system observes a common-date snapshot containing client data, recent completed transactions, cash balances, holdings, bank-provided risk indicators, simplified hedge data, and current FX market data.

The PoC produces actionable recommendation records containing:

- Recommendation
- Recommendation type
- Priority: `High`, `Medium`, or `Low`
- Evidence-confidence percentage
- Explanation
- Next Best Action
- Status: `Pending`, `Approved`, or `Dismissed`
- Qualitative client impact
- Qualitative risk-reduction potential
- Commercial Opportunity Index, 0–100
- Supporting evidence and calculation breakdown

## Supported recommendation types

1. `FX_HEDGE_REVIEW`
2. `TREASURY_LIQUIDITY_REVIEW`
3. `TRADE_FINANCE_REVIEW`
4. `WORKING_CAPITAL_REVIEW`
5. `RATE_RISK_REVIEW`
6. `HOLDINGS_LIQUIDITY_REVIEW`
7. `EXPORTER_GROWTH_BUNDLE`
8. `LIQUIDITY_RESILIENCE_BUNDLE`
9. `GLOBAL_MARKET_RISK_BUNDLE`

## Explicitly unsupported claims

The MVP must not calculate or claim:

- actual open receivable or payable exposure;
- exact residual unhedged amount;
- exact hedge-effectiveness ratio;
- monetary FX Value at Risk;
- future cash flow or liquidity gap;
- suggested credit-line amount;
- invoice payment delay or DSO;
- finance-eligible invoice amount;
- calibrated probability of product acceptance;
- production product pricing;
- monetary DB revenue;
- monetary risk reduction.

---

# 2. Available Data and Join Model

## 2.1 `clients.csv`

```text
client_id, name, industry, country, revenue_band, rm_id, description
```

Use `description` for display only; never for calculation.

## 2.2 `cash_balances.csv`

```text
client_id, date, currency, balance
```

## 2.3 `client_holdings_mock_data.csv`

```text
holding_id, client_id, asset_class, instrument_name, isin, currency,
units, unit_price, market_value, purchase_date, maturity_date,
interest_rate_pct, risk_score, risk_rating
```

Use `instrument_name` only for display. Use structured fields for calculations.

## 2.4 `risk_profiles.csv`

```text
client_id, name, industry, country, revenue_band, rm_id,
fx_exposure_level, hedge_status, rate_exposure, liquidity_risk,
overall_risk_score
```

These are existing bank-derived input indicators, not labels to predict.

## 2.5 `transactions.csv`

```text
transaction_id, client_id, date, currency, amount, direction,
counterparty_country, type, note, status
```

Use only `status == Completed`. Do not use `note` for financial reasoning.

## 2.6 `existing_hedges.csv`

```text
hedge_id, client_id, instrument_type, currency_pair, notional,
maturity_date, strike_rate
```

The default MVP uses this file only as supporting active-hedge evidence because direction and notional currency are absent. It must not derive exact coverage from hedge notional.

## 2.7 `fx_market_data.csv`

```text
market_id, timestamp, currency_pair, exchange_rate,
daily_change_percent, market_trend, interest_rate, volatility,
market_sentiment, market_event
```

Use structured market fields in calculation. `market_event` is contextual only.

## 2.8 Join rules

- `client_id` is the client join key.
- A client has one account and one legal entity.
- `risk_profiles.csv` and `clients.csv` must have a one-to-one client relationship.
- Holdings, transactions, balances, and hedge rows have many-to-one client relationships.
- FX data joins by a normalized currency-pair key, not by `client_id`.

---

# 3. Recommended Technology Stack

## Frontend

- React + TypeScript + Vite
- Tailwind CSS and shadcn/ui
- TanStack Query
- Recharts
- Zod
- Vitest, React Testing Library, Playwright

## Backend

- Python 3.12+
- FastAPI and Uvicorn
- Pydantic v2 for boundaries only
- SQLAlchemy 2.x and Alembic
- Python `Decimal`
- Pandas only in ingestion/profiling adapters
- pytest, pytest-cov, Hypothesis
- Ruff, Black, mypy, Bandit, pip-audit

## Storage and orchestration

- PostgreSQL
- In-process domain events for the PoC
- Server-Sent Events for dashboard updates
- Optional Redis adapter only if needed
- Docker Compose

## AI layer

- Azure OpenAI or approved compatible LLM
- JSON-schema/structured output
- deterministic template fallback
- LLM input limited to validated facts

---

# 4. Clean Architecture and OOP Structure

```text
backend/app/
├── domain/
│   ├── entities/
│   ├── value_objects/
│   ├── enums/
│   ├── events/
│   ├── specifications/
│   └── services/
├── application/
│   ├── ports/
│   ├── use_cases/
│   ├── features/
│   ├── detectors/
│   ├── scoring/
│   ├── bundling/
│   ├── explanation/
│   └── dto/
├── infrastructure/
│   ├── csv/
│   ├── persistence/
│   ├── llm/
│   ├── events/
│   ├── configuration/
│   └── observability/
├── api/
└── tests/
```

## Required abstractions

```python
class FeatureExtractor(ABC):
    @abstractmethod
    def extract(self, snapshot: ClientSnapshot) -> FeatureSet: ...

class RecommendationDetector(ABC):
    @abstractmethod
    def evaluate(self, context: RecommendationContext) -> DetectorResult: ...

class ScoreStrategy(ABC):
    @abstractmethod
    def score(self, context: ScoringContext) -> ScoreBreakdown: ...

class BundlePolicy(ABC):
    @abstractmethod
    def match(self, recommendations: Sequence[Recommendation]) -> Sequence[BundleCandidate]: ...

class NarrativeGenerator(ABC):
    @abstractmethod
    async def generate(self, facts: FactPackage) -> NarrativeResult: ...
```

Use Strategy for scores, Specification for eligibility, Registry/Factory for detectors, Repository for storage, Adapter for CSV/LLM/API, and domain events for regeneration.

---

# 5. Technical Workflow and Constrained Mathematics

```mermaid
flowchart TB
  D[Seven CSV files] --> V[Schema + assumption validator]
  V -->|valid| S[Client snapshot as of latest market timestamp]
  V -->|invalid| I[Insufficient Data record]

  S --> FXF[FX activity features]
  S --> CF[Cash-flow and balance features]
  S --> TF[Trade activity features]
  S --> HF[Holdings features]
  S --> RF[Bank risk-profile features]
  S --> MF[Market features]

  FXF --> FXR[FX Hedge Review Detector]
  RF --> FXR
  MF --> FXR

  CF --> TR[Treasury/Liquidity Detector]
  HF --> TR
  RF --> TR

  TF --> TFR[Trade Finance Detector]
  RF --> TFR
  MF --> TFR

  CF --> WCR[Working Capital Review Detector]
  RF --> WCR

  HF --> RR[Rate/Holdings Review Detector]
  RF --> RR
  MF --> RR

  FXR --> SC[Evidence Confidence + Priority + Commercial Index]
  TR --> SC
  TFR --> SC
  WCR --> SC
  RR --> SC

  SC --> B[Bundle Rules]
  B --> F[Allow-listed fact package]
  F --> L[LLM phrasing only]
  L --> NV[Narrative validator]
  NV --> RM[RM queue]
  RM --> A[Append-only recommendation-event history]
```

## 5.1 Common transformations

### Analysis date

```text
AsOfDate = max(valid FxMarketData.timestamp)
WindowStart = AsOfDate - 90 calendar days
```

### Eligible transaction set

```text
T_c = transactions for client c
      where status == Completed
      and WindowStart <= date <= AsOfDate
```

### Signed amount

```text
SignedAmount(t) = +amount(t), if direction == Inbound
                = -amount(t), if direction == Outbound
```

### Currency conversion

For transaction currency `x` and client base currency `b`:

```text
AmountBase(t) = amount(t) × FX(x -> b)
```

Pair conversion rules:

```text
If pair x/b exists: FX(x -> b) = exchange_rate
If pair b/x exists: FX(x -> b) = 1 / exchange_rate
If x == b: FX(x -> b) = 1
Otherwise: conversion unavailable
```

Store the selected pair, inversion flag, market row, and rate. If a required conversion is unavailable, exclude that amount from magnitude features and reduce confidence; do not invent a cross rate.

### Revenue-band midpoint

Configuration maps bands to illustrative midpoint values solely for normalization:

```text
10M-20M -> 15M
20M-50M -> 35M
50M-100M -> 75M
100M-250M -> 175M
250M+ -> configurable 300M PoC cap
```

This is not asserted client revenue. The UI calls it `Revenue Band Reference`.

### Robust normalization

If the population has enough non-null observations:

```text
PercentileScore(x) = 100 × empirical_percentile_rank(x)
```

Otherwise use configured bounded reference:

```text
BoundedScore(x, B) = min(100, 100 × x / B)
```

The agent must verify the population threshold before selecting percentile normalization.

---

# 6. Feature Algorithms

## 6.1 FX activity features

These describe **historical completed FX activity**, not open exposure.

```text
ForeignTurnover_c = Σ AmountBase(t), for currency(t) != BaseCurrency(c)
TotalTurnover_c = Σ AmountBase(t), for all convertible t
ForeignShare_c = ForeignTurnover_c / max(TotalTurnover_c, ε)
ForeignTxnFrequency_c = count(foreign-currency t) / max(count(T_c), 1)
DistinctForeignCurrencies_c = count(distinct foreign currencies)
FXRecency_c = exp(-DaysSinceLatestForeignTxn / 30)
DirectionalImbalance_x = abs(InboundBase_x - OutboundBase_x)
                         / max(InboundBase_x + OutboundBase_x, ε)
```

`DirectionalImbalance` is activity imbalance, not open exposure.

### Bank-derived FX indicator map

```text
None/blank/N/A -> missing
Low -> 25
Medium -> 60
High -> 90
```

### Hedge-status map

```text
Fully Hedged -> 10
Partially Hedged -> 55
Unhedged -> 90
blank/N/A -> missing
```

Active hedge rows may add evidence that a hedge exists:

```text
ActiveHedgeCount = count(hedges where maturity_date >= AsOfDate)
```

They do not alter monetary exposure or coverage.

## 6.2 Market features

### Movement score

```text
MovementScore = min(100, abs(daily_change_percent) / MovementReferencePct × 100)
```

### Volatility categorical score

```text
Low -> 25
Medium -> 60
High -> 90
missing -> unavailable
```

### Trend and sentiment alignment

```text
MarketDirectionScore = 50 by default
Bearish or adverse trend for observed flow direction -> 80
Neutral -> 50
Favorable -> 25
```

Because hedge direction is unavailable, default to 50 unless a deterministic activity-direction rule is verified.

### Event urgency

```text
market_event nonblank -> 70
market_event blank -> 40
```

`market_event` text is displayed but not semantically scored.

### Market Urgency Score

```text
MarketUrgency = weighted_mean(
    MovementScore: 0.35,
    VolatilityScore: 0.35,
    EventUrgency: 0.20,
    MarketDirectionScore: 0.10
)
```

Only available components participate; weights are renormalized.

## 6.3 Cash and transaction-flow features

If multiple balance dates exist:

```text
LatestBalanceBase = latest convertible balance
MedianBalance = median(converted balances)
BalanceVolatility = stdev(converted balances) / max(abs(mean(balance)), ε)
PositiveBalancePersistence = count(balance > 0) / count(balance observations)
```

If one balance date exists, only `LatestBalanceBase` is calculated.

Completed transaction features:

```text
Inbound90 = Σ AmountBase(t), direction == Inbound
Outbound90 = Σ AmountBase(t), direction == Outbound
NetFlow90 = Inbound90 - Outbound90
Turnover90 = Inbound90 + Outbound90
FlowCoverage = LatestBalanceBase / max(Outbound90 / 90 × BufferDays, ε)
```

`FlowCoverage` is a historical activity proxy, not working capital.

```text
CashToRevenueReference = LatestBalanceBase / RevenueBandReference
```

### Liquidity indicator map

```text
Low -> 25
Medium -> 60
High -> 90
blank/N/A/None -> missing
```

## 6.4 Trade activity features

Without counterparty IDs or invoice linkage, use completed transaction activity only.

```text
CrossBorderTurnover = Σ AmountBase(t),
  where counterparty_country is nonblank
  and counterparty_country != client.country

CrossBorderShare = CrossBorderTurnover / max(TotalTurnover, ε)
ForeignCurrencyShare = ForeignTurnover / max(TotalTurnover, ε)
TradeTxnCount = count(t where type in {Invoice, Payment})
TradeFrequencyScore = min(100, TradeTxnCount / TradeTxnReference × 100)
CountryDiversityScore = min(100, DistinctCounterpartyCountries /
                            CountryReference × 100)
```

No counterparty concentration or delay calculation is permitted.

## 6.5 Holdings features

### Authoritative value

```text
HoldingValueBase = market_value converted to client base currency
```

Do not recompute from units and price when `market_value` is present. Recompute only as a validation check.

### Portfolio totals

```text
PortfolioValue = Σ HoldingValueBase
AssetClassWeight_a = Value_a / max(PortfolioValue, ε)
LargestClassConcentration = max(AssetClassWeight_a)
ForeignHoldingShare = ForeignCurrencyHoldingValue / max(PortfolioValue, ε)
WeightedHoldingRisk = Σ(market_value_i × risk_score_i) / Σ market_value_i
```

### Default PoC liquidity weights; verify before use

```text
Government Schemes -> 0.85
Mutual Funds -> 0.75
Domestic Equities -> 0.60
Fixed Income -> 0.60
Alternative Investments -> 0.10
Unknown -> excluded from liquid estimate
```

```text
LiquidHoldingProxy = Σ(HoldingValueBase_i × LiquidityWeight(asset_class_i))
LiquiditySupportRatio = LiquidHoldingProxy /
                        max(LatestBalanceBase + LiquidHoldingProxy, ε)
```

This is a heuristic liquidity proxy, not realizable cash.

### Maturity features

```text
Maturing12MValue = Σ HoldingValueBase, when 0 <= maturity_date-AsOfDate <= 365
Maturing12MShare = Maturing12MValue / max(PortfolioValue, ε)
```

### Rate-sensitive holding proxy

```text
RateSensitiveValue = Σ HoldingValueBase,
  where interest_rate_pct is present OR asset_class == Fixed Income
RateSensitiveShare = RateSensitiveValue / max(PortfolioValue, ε)
```

This is not duration or DV01.

## 6.6 Data completeness and recency

For recommendation type `r`:

```text
Completeness_r = 100 × AvailableRequiredFeatures_r /
                       TotalRequiredFeatures_r
SourceAgreement_r = 100 × SupportingSourceGroups /
                          ExpectedSourceGroups
Recency_r = weighted average of exp(-age_days / decay_days)
```

Required minimum completeness defaults to 70. If below threshold, do not generate a recommendation.

---

# 7. Recommendation Algorithms

## 7.1 FX Hedge Review

### Eligibility

Require:

- active client;
- base currency resolved;
- risk-profile FX indicator and hedge status;
- at least one completed non-base-currency transaction within 90 days;
- matching market pair for at least one material foreign currency;
- completeness at or above threshold.

### Signal score

```text
FXActivityScore = weighted_mean(
    Percentile/BoundedScore(ForeignTurnover): 0.35,
    ForeignShare × 100: 0.25,
    ForeignTxnFrequency × 100: 0.15,
    FXRecency × 100: 0.15,
    min(100, DistinctForeignCurrencies / 3 × 100): 0.10
)

FXNeedScore = weighted_mean(
    BankFXExposureScore: 0.35,
    HedgeStatusNeedScore: 0.25,
    FXActivityScore: 0.25,
    MarketUrgency: 0.15
)
```

### Evidence confidence

```text
FXConfidence = weighted_mean(
    Completeness: 0.40,
    SourceAgreement: 0.25,
    Recency: 0.20,
    MarketPairAvailability: 0.15
)
```

### Risk-reduction potential

```text
High   if BankFXExposure >= High and hedge_status == Unhedged
Medium if BankFXExposure >= Medium or hedge_status == Partially Hedged
Low    otherwise
```

### Next Best Action

```text
REVIEW_HEDGE_POSITION
```

Do not state a hedge amount.

## 7.2 Treasury Liquidity Review

### Eligibility

Require current cash balance, client profile, risk profile, and sufficient completed transactions. Holdings are optional supporting evidence.

### Signal score

```text
BalanceMagnitude = Percentile/BoundedScore(LatestBalanceBase)
CashIntensity = min(100, CashToRevenueReference / CashIntensityReference × 100)
FlowBufferScore = min(100, FlowCoverage / FlowCoverageReference × 100)
HoldingsLiquidityContext = LiquiditySupportRatio × 100, if available

ExcessLiquiditySignal = weighted_mean(
    BalanceMagnitude: 0.35,
    CashIntensity: 0.25,
    FlowBufferScore: 0.20,
    PositiveBalancePersistence × 100: 0.10 if available,
    HoldingsLiquidityContext: 0.10 if available
)
```

For a high `liquidity_risk`, generate a resilience review instead of assuming excess cash.

```text
TreasuryNeedScore = weighted_mean(
    ExcessLiquiditySignal: 0.45,
    LiquidityRiskScore: 0.25,
    OverallRiskScore: 0.15,
    DataConfidence: 0.15
)
```

The explanation must distinguish “cash optimization” from “liquidity resilience.”

## 7.3 Trade Finance Review

### Eligibility

Require at least one completed `Invoice` or `Payment`, foreign-currency or cross-border activity, risk profile, and minimum completeness.

```text
TradeActivityScore = weighted_mean(
    Percentile/BoundedScore(CrossBorderTurnover): 0.35,
    CrossBorderShare × 100: 0.20,
    ForeignCurrencyShare × 100: 0.20,
    TradeFrequencyScore: 0.15,
    CountryDiversityScore: 0.10
)

TradeFinanceNeedScore = weighted_mean(
    TradeActivityScore: 0.55,
    OverallRiskScore: 0.15,
    LiquidityRiskScore: 0.15,
    MarketUrgency: 0.15
)
```

If the bank-derived risk profile contains a structured trade-finance-gap value in an approved controlled field, it may add a configured bonus. Do not parse arbitrary text.

### Next Best Action

```text
DISCUSS_TRADE_FINANCE
```

Do not recommend a specific facility amount or invoice-finance amount.

## 7.4 Working Capital Review

This is a historical-flow review, not a forecast.

```text
OutflowPressure = Percentile/BoundedScore(Outbound90)
NegativeFlowScore = min(100, max(0, -NetFlow90) /
                        max(Outbound90, ε) × 100)
LowBufferScore = 100 - min(100, FlowCoverage / FlowCoverageReference × 100)

WorkingCapitalNeedScore = weighted_mean(
    LiquidityRiskScore: 0.30,
    OutflowPressure: 0.20,
    NegativeFlowScore: 0.20,
    LowBufferScore: 0.15,
    OverallRiskScore: 0.15
)
```

### Next Best Action

```text
REVIEW_WORKING_CAPITAL
```

The narrative must say “review” and must not claim a projected shortfall.

## 7.5 Rate Risk Review

```text
RateExposureScore = categorical map from risk profile
RateSensitiveHoldingsScore = RateSensitiveShare × 100
RateMovementScore = configured transform of market interest_rate

RateReviewNeedScore = weighted_mean(
    RateExposureScore: 0.45,
    RateSensitiveHoldingsScore: 0.25,
    RateMovementScore: 0.15,
    OverallRiskScore: 0.15
)
```

The recommendation is a review only. No duration, DV01, or price-impact claim is permitted.

## 7.6 Holdings Liquidity Review

```text
ConcentrationScore = LargestClassConcentration × 100
IlliquidShare = 100 - weighted average liquidity score
RiskIntensity = normalize WeightedHoldingRisk from configured scale

HoldingsReviewScore = weighted_mean(
    ConcentrationScore: 0.35,
    IlliquidShare: 0.30,
    RiskIntensity: 0.20,
    Maturing12MShare × 100: 0.15
)
```

This generates a review opportunity, not personalized investment advice.

---

# 8. Shared Scores and Output Mapping

## 8.1 Evidence Confidence

For each recommendation:

```text
EvidenceConfidence = weighted_mean(
    Completeness: 0.40,
    SourceAgreement: 0.25,
    Recency: 0.20,
    CalculationCoverage: 0.15
)
```

`CalculationCoverage` is the percentage of intended score components that were calculable without fallback.

Display as a percentage and label:

```text
Evidence confidence — heuristic, not probability of conversion
```

## 8.2 Commercial Opportunity Index

Because pricing and conversion data are unavailable, use a non-monetary index:

```text
CommercialOpportunity = weighted_mean(
    OpportunityNeedScore: 0.40,
    ActivityMagnitudeScore: 0.30,
    RevenueBandScore: 0.15,
    ProductBreadthPotential: 0.15
)
```

Revenue-band score uses ordinal mapping, not estimated revenue:

```text
10M-20M -> 20
20M-50M -> 40
50M-100M -> 60
100M-250M -> 80
250M+ -> 100
```

Do not label this “estimated revenue.” Label it `Commercial Opportunity Index`.

## 8.3 RM Action Priority

High client risk increases review urgency, not product suitability.

```text
RMActionPriorityScore = weighted_mean(
    OpportunityNeedScore: 0.35,
    MarketUrgency: 0.20 when applicable,
    OverallRiskScore: 0.15,
    CommercialOpportunity: 0.15,
    EvidenceConfidence: 0.15
)
```

Map:

```text
High   >= 75
Medium >= 50 and < 75
Low    >= MinimumActionableScore and < 50
No recommendation < MinimumActionableScore
```

Default `MinimumActionableScore = 35`, verified through control clients before acceptance.

## 8.4 Qualitative business impact

```text
High   CommercialOpportunity >= 75
Medium 50 <= CommercialOpportunity < 75
Low    CommercialOpportunity < 50
```

## 8.5 Qualitative expected risk reduction

Use deterministic recommendation-specific rules. Never display a currency amount or official-risk-score reduction.

```text
High   strong need + suitable review action + strong evidence
Medium moderate need or moderate evidence
Low    weak but actionable signal
```

## 8.6 Explanation payload

Every recommendation stores:

```json
{
  "observed_facts": [],
  "bank_derived_indicators": [],
  "market_context": [],
  "formula_id": "...",
  "formula_version": "...",
  "component_scores": {},
  "assumptions_used": [],
  "data_limitations": [],
  "supporting_row_ids": []
}
```

---

# 9. Bundle Algorithms

Bundles combine independently supported recommendations. They do not create unsupported products.

## 9.1 Eligibility

- Same client only.
- At least two actionable component recommendations.
- Each component confidence at least 60.
- No component is `INSUFFICIENT_DATA`.
- No duplicate recommendation type.

## 9.2 Bundle rules

```text
FX_HEDGE_REVIEW + TRADE_FINANCE_REVIEW
    -> EXPORTER_GROWTH_BUNDLE

TREASURY_LIQUIDITY_REVIEW + WORKING_CAPITAL_REVIEW
    -> LIQUIDITY_RESILIENCE_BUNDLE

FX_HEDGE_REVIEW + RATE_RISK_REVIEW
    -> GLOBAL_MARKET_RISK_BUNDLE
```

## 9.3 Bundle scores

Avoid an unsupported numerical synergy matrix.

```text
BundleConfidence = min(component confidence scores)
BundleNeedScore = weighted average of component need scores
BundleCommercialIndex = min(100,
    average(component commercial indices) + ConfiguredBundleBreadthBonus
)
BundlePriority = weighted_mean(
    BundleNeedScore: 0.45,
    BundleConfidence: 0.25,
    BundleCommercialIndex: 0.20,
    max(component market urgency): 0.10
)
```

Default bundle breadth bonus is 5 points and must be verified as a PoC assumption.

---

# 10. Recommendation Lifecycle

## Event triggers

Regenerate on:

- new completed transaction;
- cash-balance update;
- holdings update;
- risk-profile update;
- FX-market update;
- manual RM refresh.

## Active client rule

Default assumption:

```text
ActiveClient = client exists
               AND at least one of:
                   completed transaction in 90 days,
                   current balance row,
                   current holding row
```

## Deduplication fingerprint

```text
Fingerprint = hash(
    client_id,
    recommendation_type,
    material_feature_bucket,
    relevant_currency_pairs,
    hedge_status,
    market_event_id
)
```

- An approved recommendation is not recreated with the same fingerprint.
- A dismissed recommendation can reappear only when the fingerprint changes materially.
- Current state lives in `recommendations`.
- Append-only history lives in `recommendation_events`.
- “No versioning” means no user-facing numbered recommendation versions; audit history is still preserved.

## Status transitions

```text
Pending -> Approved
Pending -> Dismissed
```

RM cannot edit generated content.

---

# 11. LLM Grounding and Validation

## LLM responsibilities

- Turn approved fact package into short RM-facing language.
- Mention limitations.
- Use only approved product labels and Next Best Actions.

## LLM prohibitions

- No arithmetic.
- No text-based numerical inference.
- No product selection.
- No score changes.
- No unsupported news interpretation.
- No client communication.

## Validator

```text
Numbers(output) subset of AllowedDisplayNumbers
Currencies(output) subset of AllowedCurrencies
Products(output) subset of ApprovedRecommendations
Actions(output) subset of ApprovedActions
Claims(output) constrained by approved templates
```

On failure, use a deterministic template.

---

# 12. API and Persistence

## API

```text
GET  /api/v1/clients
GET  /api/v1/clients/{id}
GET  /api/v1/clients/{id}/features
GET  /api/v1/recommendations
GET  /api/v1/recommendations/{id}
GET  /api/v1/recommendations/{id}/explanation
POST /api/v1/recommendations/{id}/approve
POST /api/v1/recommendations/{id}/dismiss
POST /api/v1/recommendations/refresh
GET  /api/v1/recommendation-events
GET  /api/v1/config/assumptions
GET  /api/v1/config/formulas
GET  /api/v1/events
```

## Tables

```text
clients
cash_balances
holdings
risk_profiles
transactions
existing_hedges
fx_market_data
client_snapshots
feature_values
recommendations
recommendation_components
recommendation_evidence
recommendation_events
rm_decisions
assumption_verifications
formula_versions
configuration_versions
```

---

# 13. Phased Build Plan and Hard Gates

## Phase 0 — Assumption verification harness

### Build

- Machine-readable assumption registry.
- CLI/API that reports phase-blocking assumptions.
- CSV schema contracts.
- Configuration files for mappings, thresholds, and weights.

### Mandatory checks

- [ ] Every assumption has owner, status, fallback, and affected phase.
- [ ] Missing category mapping blocks only affected detector.
- [ ] No detector can start with unresolved required assumptions.
- [ ] Assumption report is stored with the build.

**STOP on failure.**

## Phase 1 — Repository and Clean Architecture skeleton

### Build

- Monorepo, backend/frontend, Docker Compose, CI.
- Domain, application, infrastructure, and API packages.
- Logging, correlation IDs, health checks.

### Mandatory checks

- [ ] Clean checkout starts locally.
- [ ] Domain imports no infrastructure/framework module.
- [ ] Lint, format, typing, tests, and dependency scans pass.
- [ ] No secrets in repository.

**STOP on failure.**

## Phase 2 — Domain model and value objects

### Build

- Money, Currency, Percentage, Score, DateRange.
- Client, Holding, Transaction, RiskProfile, Hedge, MarketSnapshot, Recommendation, Bundle, RMDecision.
- Repository and configuration ports.

### Mandatory checks

- [ ] Decimal round-trip is exact.
- [ ] Unlike currencies cannot be added.
- [ ] Overall risk is constrained to 0–100.
- [ ] All entity invariants are tested.

**STOP on failure.**

## Phase 3 — CSV ingestion and profiling

### Build

- One adapter per CSV.
- Header, type, null, enum, uniqueness, and referential checks.
- Common as-of snapshot builder.
- Quarantine for invalid rows.

### Mandatory checks

- [ ] All seven schemas match exactly.
- [ ] `client_id` joins reconcile.
- [ ] Duplicate keys are rejected.
- [ ] Only Completed transactions enter analysis.
- [ ] Unknown categories are reported, not silently mapped.
- [ ] ISO dates parse consistently.

**STOP on failure.**

## Phase 4 — Base currency and FX pair service

### Build

- Configured country-to-currency map.
- Direct/inverse pair resolution.
- No cross-rate inference.
- Conversion audit record.

### Mandatory checks

- [ ] Every analyzed client resolves base currency.
- [ ] Direct and inverse conversions pass exact fixtures.
- [ ] Missing pair reduces coverage and never invents a rate.
- [ ] Latest valid market timestamp becomes AsOfDate.

**STOP on failure.**

## Phase 5 — Feature extraction

### Build

- FX activity, market, cash-flow, trade, holdings, confidence, and recency extractors.
- Population profiling to choose percentile versus reference normalization.

### Mandatory checks

- [ ] Features reproduce hand-calculated fixtures.
- [ ] Free text is not used in calculations.
- [ ] No completed transaction is called open exposure.
- [ ] Balance persistence is disabled when only one date exists.
- [ ] Holdings liquidity proxy is visibly labeled heuristic.
- [ ] Missing values propagate into completeness.

**STOP on failure.**

## Phase 6 — Recommendation detectors

### Build

- FX, Treasury, Trade Finance, Working Capital, Rate, and Holdings detectors.
- Data sufficiency specification for each detector.

### Mandatory checks

- [ ] Each detector uses only approved fields.
- [ ] Negative controls do not produce high-priority recommendations.
- [ ] Insufficient data produces no actionable card.
- [ ] Same data/config produces identical output.
- [ ] New detector can be registered without modifying existing detectors.

**STOP on failure.**

## Phase 7 — Confidence, commercial index, and priority

### Build

- Decomposed score strategies and mappings.
- Stable tie-breaking.
- Priority thresholds.

### Mandatory checks

- [ ] Scores remain in 0–100.
- [ ] Weights renormalize only across available approved components.
- [ ] Confidence is labeled heuristic evidence confidence.
- [ ] Commercial index is never labeled monetary revenue.
- [ ] High risk increases review urgency, not automatic suitability.
- [ ] Control clients validate actionable threshold.

**STOP on failure.**

## Phase 8 — Bundle engine

### Build

- Three bundle specifications.
- Independent-signal requirement.
- Bundle breadth bonus configuration.

### Mandatory checks

- [ ] Same-client components only.
- [ ] Minimum confidence enforced.
- [ ] Unsupported products are never introduced.
- [ ] Bundle does not double count or claim monetary synergy.
- [ ] Config-only bundle addition works.

**STOP on failure.**

## Phase 9 — Recommendation lifecycle and audit

### Build

- Event-driven regeneration.
- Fingerprints, deduplication, current state, append-only history.
- RM approval/dismissal.

### Mandatory checks

- [ ] Same approved fingerprint is not regenerated.
- [ ] Dismissed signal reappears only after material fingerprint change.
- [ ] RM actions are immutable audit events.
- [ ] Recommendation content cannot be edited.
- [ ] Inactive clients are excluded.

**STOP on failure.**

## Phase 10 — Grounded narrative

### Build

- Fact-package builder.
- Structured LLM output.
- Numeric/product/action validator.
- Deterministic fallback.

### Mandatory checks

- [ ] Invented number is rejected.
- [ ] Unsupported product is rejected.
- [ ] Prompt injection in note/description has no effect.
- [ ] LLM outage still produces a valid card.
- [ ] Every explanation distinguishes raw, bank-derived, and heuristic facts.

**STOP on failure.**

## Phase 11 — RM dashboard

### Build

- Actionable recommendation queue.
- Client detail, live refresh, score cards, explainability drawer.
- Approve/dismiss controls and history view.

### Mandatory checks

- [ ] Required demo outputs are visible.
- [ ] UI and API values match.
- [ ] Insufficient-data state is visible but not actionable.
- [ ] Synthetic/heuristic labels are prominent.
- [ ] Keyboard and essential accessibility tests pass.

**STOP on failure.**

## Phase 12 — End-to-end calibration and demo hardening

### Build

- Golden fixtures for target and negative-control clients.
- Failure injection.
- Formula catalogue and assumption report.

### Mandatory checks

- [ ] Fresh environment passes migrations and all tests.
- [ ] Same snapshot produces same ranking.
- [ ] Control clients do not trigger material false positives.
- [ ] Demonstrated recommendations trace to source IDs.
- [ ] No unsupported monetary claim appears.
- [ ] Assumption register has no unresolved item used by implemented formulas.

**STOP and do not declare completion on failure.**

---

# 14. Required Test Matrix

## Unit tests

- Currency conversion and pair inversion.
- Signed amount and 90-day filtering.
- Every feature formula.
- Category maps and unknown handling.
- Confidence, opportunity, commercial, and priority scores.
- Bundle rules.
- Narrative allow-list validator.

## Property tests

- All scores remain in 0–100.
- Row order does not change results.
- Adding a valid positive magnitude does not reduce its magnitude component.
- Missing data never increases confidence.
- Bundle confidence never exceeds its weakest component.

## Integration tests

- All CSV adapters.
- Database repositories.
- Regeneration events.
- LLM fallback.
- RM state transitions.

## End-to-end tests

1. Foreign-currency/high-risk/unhedged client -> FX review.
2. Cross-border activity client -> Trade Finance review.
3. Cash-rich client -> Treasury review, only if data supports it.
4. Fully hedged low-risk control -> no FX action.
5. Domestic low-risk control -> no action.
6. Missing market pair -> insufficient data/reduced coverage.
7. Approved recommendation -> same fingerprint suppressed.
8. Dismissed recommendation + material market change -> new pending recommendation.

---

# 15. Final Acceptance Criteria

- [ ] All seven CSVs are ingested and validated.
- [ ] Only Completed transactions drive features.
- [ ] All calculations use available structured fields only.
- [ ] No open-exposure or forecast claim is made.
- [ ] Six recommendation detectors and three bundles are implemented or explicitly disabled by failed assumptions.
- [ ] Confidence, priority, explanation, action, and status are present.
- [ ] Expected business impact and risk reduction are qualitative.
- [ ] Commercial potential is a non-monetary 0–100 index.
- [ ] Every score is decomposable and auditable.
- [ ] RM approval/dismissal and history work.
- [ ] Event-driven refresh and manual refresh work.
- [ ] LLM output is grounded and optional.
- [ ] Control-client tests pass.
- [ ] No assumption used by the implementation remains unverified.

---

# 16. Assumption Register — Must Be Verified Before Implementation

The coding agent must check these against actual files/configuration before implementing affected features.

| ID | Assumption | Default PoC decision | If verification fails |
|---|---|---|---|
| A01 | All seven files represent the same business snapshot | Use latest valid FX timestamp as `AsOfDate` | Block snapshot creation |
| A02 | Transactions cover at least some portion of the preceding 90 days | Filter available Completed rows to 90 days | Lower confidence; block if zero eligible rows |
| A03 | Cash balances may have multiple dates | Enable persistence only with >= 5 valid dates | Use latest balance only |
| A04 | `balance` is closing account balance | Treat as point-in-time balance | Label unknown and disable persistence/coverage claims |
| A05 | Country-to-base-currency mapping is configured | No silent EUR fallback | Mark client insufficient data |
| A06 | Currency pairs use standard base/quote notation | Direct/inverse conversion allowed | Disable conversion for affected pair |
| A07 | FX market timestamps are parseable | Latest valid record used | Block market-dependent recommendation |
| A08 | `daily_change_percent` is stored as percentage points | `1.2` means 1.2% | Correct transform in config before scoring |
| A09 | `interest_rate` is stored as percentage points | `2` means 2% | Disable rate-movement component |
| A10 | Volatility values are Low/Medium/High | Map to 25/60/90 | Unknown -> missing, not zero |
| A11 | Risk values are Low/Medium/High | Map to 25/60/90 | Unknown -> missing |
| A12 | `overall_risk_score` is 0–100, high means risky | Use directly for review urgency | Block risk component |
| A13 | Hedge status values are Unhedged/Partially Hedged/Fully Hedged | Map to 90/55/10 need score | Unknown -> missing |
| A14 | Hedge file lacks reliable direction/notional currency | Use only active-hedge presence as evidence | Never calculate coverage |
| A15 | Only Completed transaction status is eligible | Exclude every other status | Unknown status excluded |
| A16 | Direction values are Inbound/Outbound and amounts positive | Construct signed amount | Invalid row quarantined |
| A17 | Transaction types include Invoice/Payment/Transfer | Invoice and Payment support trade activity | Unknown type excluded from type-specific feature |
| A18 | Free text is unreliable | Never use description/note/event text numerically | Block code path that parses it |
| A19 | `market_value` is authoritative | Use units × price only for validation | Exclude inconsistent holding after tolerance check |
| A20 | Holding risk score scale is consistent | Infer scale from data and config; expected 1–5 | Disable weighted-holding-risk feature |
| A21 | Holdings are unencumbered is unknown | Treat liquidity amount as a proxy only | Never call it available cash |
| A22 | Liquidity weights 0.85/0.75/0.60/0.60/0.10 are accepted PoC heuristics | Use versioned config | Disable liquid-holdings proxy |
| A23 | Revenue bands use listed controlled values | Use ordinal and midpoint configurations | Unknown band -> missing commercial component |
| A24 | Dataset is large enough for percentile ranks | Require configured minimum, default 20 clients | Use bounded reference normalization |
| A25 | Minimum completeness is 70 | Block recommendation below 70 | Show insufficient data |
| A26 | Minimum actionable priority score is 35 | Verify with target and control clients | Tune config before demo |
| A27 | Confidence means evidence confidence | Display explicit label | Do not display percentage |
| A28 | Monetary revenue is unsupported | Use Commercial Opportunity Index | Never display estimated currency revenue |
| A29 | Monetary risk reduction is unsupported | Use qualitative Low/Medium/High | Never display currency risk reduction |
| A30 | High overall risk increases review urgency, not suitability | Keep separate in explanation | Remove risk from automatic product suitability |
| A31 | `counterparty_country` can support cross-border flag | Compare with client country | Disable cross-border feature if semantics unreliable |
| A32 | Company/industry event linkage is unavailable | Use market event only for matched currency pair context | Do not claim company/industry relevance |
| A33 | Active client is inferred from recent transaction, balance, or holding | Apply default rule | Require explicit active flag/config override |
| A34 | Approved same-fingerprint recommendation is suppressed | Use fingerprint rules | Prevent regeneration until decision rule resolved |
| A35 | Dismissed recommendation can return after material signal change | Fingerprint must change | Keep dismissed |
| A36 | Bundle breadth bonus is 5 | Use config only after control testing | Set bonus to zero |
| A37 | LLM access is optional | Deterministic template always available | Run without LLM |
| A38 | Market movement reference, flow references, and normalization benchmarks are configurable | Calibrate from dataset profile/control clients | Do not hard-code guessed thresholds |
| A39 | Missing/blank/N/A/None are missing, not zero | Normalize to null | Block affected calculation |
| A40 | Recommendation status values are Pending/Approved/Dismissed | Enforce transition rules | Reject unknown status |

## Assumption verification artifact

The coding agent must write:

```text
artifacts/assumption_verification.json
```

with this shape:

```json
{
  "snapshot_id": "...",
  "verified_at": "...",
  "assumptions": [
    {
      "id": "A01",
      "status": "VERIFIED_FROM_DATA",
      "evidence": "file/column/profile result",
      "fallback_used": false,
      "affected_components": ["SnapshotBuilder"]
    }
  ]
}
```

No production code path for a formula may activate until its assumptions are verified or explicitly accepted for the PoC.

---

# 17. Final Engineering Principle

> **Use observed activity as evidence, bank-derived indicators as context, market data as urgency, holdings as supporting context, and heuristic scores only as transparent RM prioritization aids. Never transform unavailable data into false precision.**
