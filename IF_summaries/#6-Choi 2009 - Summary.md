# IF #6 – Choi (2009): Article Summary

**Choi, J.J. & Jiang, C. (2009). "Does multinationality matter? Implications of operational hedging for the exchange risk exposure." *Journal of Banking & Finance*, 33, 1973–1982.**

**TL;DR:** Textbooks assume multinationals (MNCs) face *more* currency risk than domestic firms. Comparing matched US MNCs and non-MNCs over 1983–2006, the authors find the opposite. MNCs' stock returns show smaller and statistically insignificant exchange-rate exposure, while non-MNCs' exposure is larger and significant. The proposed reason is **operational hedging**: MNCs offset currency risk through their global production and sourcing networks, and this (not financial derivatives) lowers measured exposure.

## 1. Motivation: why the study was done

The paper tests a textbook assumption: that the more international a firm is, the more exchange-rate risk it faces. Theory doesn't actually say this must be true, and almost nobody had compared MNCs with similar domestic firms directly.

**Context: what "exchange risk exposure" means.** It is how much a firm's value, measured by its stock return, moves when the exchange rate moves. Researchers estimate it as an **exchange-rate beta**, the coefficient on the currency change in a stock-return regression. There are three types:

- **Transaction exposure:** contracts already signed in foreign currency.
- **Accounting (translation) exposure:** foreign assets and liabilities converted back into dollars.
- **Economic (operating) exposure:** the effect on future cash flows and competitiveness. A purely domestic firm has this too, for example a US furniture maker competing against cheaper imports when the dollar strengthens.

**The two competing views.**

- **The conventional view** (textbooks; e.g. Allayannis & Ofek, 2001): MNCs face all three types at home and abroad, so they should have *bigger* exposure than domestic firms, which face mainly indirect competitive exposure.
- **The alternative view** (Marston, 2001; Choi, 1986): exposure depends on operations, not on where a firm is headquartered. A domestic firm can be hit hard by foreign competition, while an MNC's exposures across many currencies can partly **cancel out**. MNCs can also hedge better, both financially (derivatives) and **operationally** (shifting production, sourcing inputs where they sell, netting flows across subsidiaries).

So which effect dominates is an empirical question.

**Why earlier evidence is weak.** Studies mostly pool all firms together, which makes exposure look weak or insignificant on average (the "exposure puzzle"). Little work compares MNCs and non-MNCs directly, and even less looks at operational hedging. MNCs are also much bigger than domestic firms, so a naive comparison mixes up size and multinationality.

## 2. Methods and data

The study has two stages. First, estimate exchange-rate betas for MNCs and comparable non-MNCs and compare them. Second, check whether hedging, financial or operational, explains the difference.

**Data.**

- **889 US firms** with complete data, monthly stock returns 1983–2003 (CRSP).
- **240 MNCs.** An MNC is defined (following the *Directory of Multinationals*) as having over $500m in foreign sales and a presence in at least 3 countries, as of 1996. The key is foreign **production**, not just exports.
- **Exchange-rate factor:** the Fed's real broad trade-weighted dollar index (35 currencies). It is defined so that an increase means the dollar weakens. Bilateral £ and ¥ rates are used as a check.

**Stage 1: matching.** In the raw data MNCs are about 40 times larger than non-MNCs. So the authors use **propensity-score matching** (following Villalonga, 2004). A probit predicts the chance a firm is an MNC from size, profitability and risk. Each year, each MNC is paired *within its industry* with non-MNCs whose scores are within ±25%. The matched sample has about 135 MNCs and 243 non-MNCs on average (95,196 firm-months), with similar size, leverage and book-to-market. Foreign sales are 34% for MNCs vs 9% for non-MNCs.

*Context:* matching works like building a control group. The aim is to compare an MNC with a domestic firm that looks the same in every way *except* being multinational, so the size difference doesn't drive the result.

**Stage 1: exposure regressions.** Panel fixed-effects regressions for each group:

```latex
R_{it} = a_i + b_m R_{mt} + b_e R_{et} + v_{it}
```

Here R_i is the firm's excess return, R_m the market's excess return and R_e the change in the exchange rate. **b_e is the exposure.** A Fama–French version adds the size (SMB) and value (HML) factors. Variants add lagged and squared exchange-rate terms and a strong/weak-dollar dummy. They also compare results by industry and by quartiles of size, book-to-market and foreign-sales ratio, and split non-MNCs into exporters and purely domestic firms.

**Stage 2: does hedging explain it? (2000–2006).** From 2000, FASB 133 required firms to report derivatives at fair value. Hedging dummies are hand-collected from annual reports for 1,812 matched firm-years:

- **Financial hedging:** uses currency derivatives (forwards, futures, options, swaps). In 2000, 79% of MNCs vs 52% of non-MNCs did.
- **Operational hedging:** reports any operational strategy, such as shifting production, netting exposures, risk sharing, marketing strategy or input mix (Shapiro's definition). In 2000, 24% of MNCs vs 6% of non-MNCs did.

They then regress (a) the exposure beta and (b) monthly stock returns on the MNC dummy, both hedging dummies, foreign sales, size and industry. The return regression is estimated by OLS and by 2SLS, because hedging choices may be endogenous.

## 3. Key findings and magnitudes

The headline: exposure is **smaller and insignificant for MNCs, larger and (often) significant for non-MNCs**, the opposite of the textbook view. Operational hedging, not derivatives, is linked to lower exposure.

**Finding 1: pooled together, exposure is weak.** For all firms combined, exchange-rate betas are negative but mostly insignificant: about −0.10 unmatched and −0.07 matched. This is the familiar "exposure puzzle". The negative sign means a weaker dollar goes with lower US stock returns.

**Finding 2: MNCs vs non-MNCs (Table 3), the core result.**

| Sample | Model | MNC beta | Non-MNC beta |
| --- | --- | --- | --- |
| Unmatched | Two-factor | −0.04 | −0.10* |
| Unmatched | Fama–French | −0.07 | −0.13** |
| Matched | Two-factor | −0.00 | −0.08 |
| Matched | Fama–French | −0.02 | −0.09* |

(* 10%, ** 5% significance)

MNC exposure is never significant, and it is always smaller in absolute size. The difference is statistically significant in three of the four cases, all except the matched two-factor model.

**Finding 3: by industry (matched sample).** No industry shows significant MNC exposure. Non-MNCs are significantly exposed in **transport, communication and utilities** (−0.24 to −0.35), **wholesale and retail** (−0.16 to −0.25), and finance (FF model). Manufacturing is insignificant for both. *Context:* industries with commodity-like, easily substituted products face more import competition, so domestic firms there get hit by currency moves.

**Finding 4: sorted portfolios (Table 4).** Sorting by size, book-to-market and foreign-sales ratio, none of the MNC coefficients are significant in the unmatched sample. Non-MNC coefficients are significant in 9 of 12 (FF model) and always larger in absolute size. Holding foreign sales constant, the gap remains, so it's about foreign **production**, not just exporting.

**Finding 5: exporters vs purely domestic firms.** Among non-MNCs, exporters have larger exposure than purely domestic firms (e.g. −0.13 vs −0.08 unmatched, two-factor model). Even purely domestic firms can be significantly exposed (−0.15** matched, FF model), through competition.

**Finding 6: hedging (Table 5, 2000–2006).**

- **Exposure equation:** the MNC dummy is −0.03*. **Operational hedging lowers exposure** (−0.01* overall; −0.03* for MNCs vs −0.01* for non-MNCs). **Financial hedging is insignificant** (0.00).
- **Return equation:** operational hedging is linked to about **+0.1% per month (about 1.2% a year)** higher stock returns, significant in 3 of 4 specifications. Financial hedging is insignificant.

*Context:* the larger operational-hedging coefficient for MNCs suggests they use it more, and more effectively, which helps explain their low measured exposure.

## 4. Interpretation

The authors' reading: **multinationality matters, but it *reduces* exposure.** Being spread across many countries gives MNCs natural and operational ways to offset currency risk that domestic firms lack.

**Why MNCs end up less exposed.**

- **Natural netting:** an MNC earns and spends in many currencies. When the dollar moves, gains in some units offset losses in others.
- **Operational hedging:** MNCs can shift production to cheaper-currency locations, source inputs in the currencies they sell in, adjust pricing and marketing, and share risk across subsidiaries. *Context:* this is "real" hedging. Unlike a forward contract that expires in months, moving a factory protects against long-lasting, unexpected currency shifts (Pringle & Connolly).
- **Domestic firms have no such tools.** A US firm competing with imports loses when the dollar strengthens, and it can't relocate production to compensate.

**Why financial hedging doesn't show up.** Derivatives typically cover short-term transaction exposure, a small part of a non-financial firm's total risk (Guay & Kothari, 2003). Long-term economic exposure needs operational solutions. This contrasts with Allayannis & Ofek (2001) and Allayannis & Weston (2001), who found derivatives mattered, though they used single-year 1993 data.

**The return effect.** The authors argue that since operational hedging lowers a (negative) exposure beta, it raises returns. They estimate about +1.2% a year for firms using it.

**So what?** (my reading)

- **For textbooks and exams:** "more international means more FX risk" is too simple. Exposure depends on how operations are structured, and a well-diversified MNC can be *less* exposed than a domestic firm facing foreign competitors.
- **For managers:** currency risk management is more than a treasury task. Where to produce and source is a risk decision.
- **For investors:** a purely domestic company in an import-competing industry can carry hidden currency risk.

## 5. Main limitations

The matching design is a real improvement, but the result rests on mostly *insignificant* coefficients, and the hedging evidence is thin. Points 1–2 are acknowledged by the authors; 3–7 are my critique.

**Acknowledged by the authors:**

1. **A joint test.** Exposure betas are only as good as the return model (two-factor or Fama–French). A misspecified model could create or hide exposure.
2. **Rough hedging data.** Derivative use is a yes/no dummy, and the data doesn't separate hedging from speculation (pre-FASB 161). Operational hedging relies on what firms *chose* to mention in management discussion, and annual data is repeated across months.

**My critique:**

3. **"Insignificant" isn't "zero".** The core claim, that MNCs aren't exposed, is a failure to reject. Most betas (even for non-MNCs) are significant only at 10%, and in the matched two-factor model the MNC vs non-MNC gap is not significant. The economic difference is small: about −0.02 vs −0.09.
4. **Survivorship and look-ahead bias.** Only firms with complete 1983–2003 data are kept, and MNC status is fixed as of 1996, the middle of the sample. Firms that failed or changed status drop out.
5. **Netting can hide exposure.** A pooled beta near zero can mask firms with large positive and large negative exposures that cancel out, and the time-varying, asymmetric exposure literature shows this matters. The authors report only a weak test (positive vs negative split), not firm-level distributions.
6. **Hedging evidence is weak and the return story is questionable.** The effects are only about −0.01 to −0.03 at 10% significance. Claiming that hedging *raises* average returns is odd: lowering risk should, if anything, lower expected returns. The "two negatives make a positive" logic mixes up a risk sensitivity with an expected return. Operational hedgers may simply be better-run firms (omitted variable).
7. **Timing mismatch and small details.** Exposure is measured 1983–2003 but hedging only 2000–2006. The matching rule is described as within ±25% of *asset size* in the text but of the *propensity score* in the table.

## Must-know facts

- **Exchange-rate exposure** is the beta of a firm's stock return on exchange-rate changes, controlling for the market (and Fama–French factors).
- **MNC** is defined by foreign *production* (over $500m foreign sales, 3+ countries), not just exports. The sample is 240 MNCs out of 889 US firms, 1983–2003.
- **Propensity-score matching** on size, profitability and risk within industry gives a fair MNC vs non-MNC comparison.
- **Core result:** MNC betas are about 0 and insignificant (−0.00 to −0.07). Non-MNC betas are larger and often significant (−0.08 to −0.13). This contradicts the textbook view.
- Non-MNC exposure is strongest in transport and utilities and in wholesale and retail. Even purely domestic firms are exposed through competition.
- **Operational hedging** (production shifting, netting, sourcing) lowers exposure and is linked to about 1.2% a year higher returns. **Financial hedging is insignificant.**
- Use is higher among MNCs: 24% vs 6% for operational hedging, and 79% vs 52% for derivatives (2000).

## Likely exam questions

1. **Do MNCs face greater exchange-rate exposure than domestic firms? Discuss using Choi & Jiang.**
   - The textbook says yes. The evidence says no: matched MNCs show smaller, insignificant betas. Reasons: netting across currencies and operational hedging. Domestic firms face competitive exposure they can't offset.
2. **Why use propensity-score matching here?**
   - MNCs are about 40 times larger. Matching on size, profitability and risk within industry isolates the effect of multinationality from firm size.
3. **Distinguish financial and operational hedging. Which matters more, according to this paper?**
   - Derivatives cover short-term transaction exposure. Operational strategies (relocating production, sourcing, netting) cover long-term economic exposure. Only operational hedging is significant.
4. **How can a purely domestic firm be exposed to exchange rates?**
   - Through competition: a stronger dollar makes imports cheaper, which hurts domestic competitors' cash flows and value.
5. **Critically evaluate.**
   - The results rest on insignificant betas (a failure to reject). There's survivorship and look-ahead bias, rough self-reported hedging dummies, and a questionable return interpretation.
