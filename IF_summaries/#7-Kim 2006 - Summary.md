# IF #7 – Kim (2006): Article Summary

**Kim, Y.S., Mathur, I. & Nam, J. (2006). "Is operational hedging a substitute for or a complement to financial hedging?" *Journal of Corporate Finance*, 12, 834–853.**

**TL;DR:** Comparing 212 US firms with foreign operations ("operationally hedged") against 212 matched pure exporters in 1998, the authors ask whether geographic diversification replaces or complements currency derivatives. Exporters use *more* derivatives relative to their exposure (hedge ratio 0.38 vs 0.14), yet across firms more geographic spread goes with *more* derivative use. They conclude the two are **complements**: operational hedging for long-term economic exposure, derivatives for short-term transaction exposure. Only derivatives significantly reduce measured FX exposure, but both are linked to higher firm value.

## 1. Motivation: why the study was done

Research on corporate hedging focused almost entirely on **financial** hedging with derivatives. Firms can also hedge **operationally**, by spreading production and sales across countries. The paper asks how the two relate, and whether operational hedging adds value.

**Context: the two ways to hedge currency risk.**

- **Financial hedging:** forwards, futures, options and swaps. They're cheap, quick and flexible, but short-dated (months to a couple of years). Best for **transaction exposure**, i.e. known foreign-currency cash flows.
- **Operational hedging:** having plants, subsidiaries, costs and sales in several currencies, so that a currency move hits revenues and costs together. It's slow and expensive to set up but long-lasting. Best for **economic exposure**, the long-run effect of currency shifts on competitiveness.

**Context: substitutes or complements?**

- **Substitutes:** if a firm is naturally hedged by its global footprint, it needs fewer derivatives. One replaces the other.
- **Complements:** they cover *different* risks (short-term vs long-term), so firms use both together, and global firms use more of each.

Earlier evidence leaned towards complements. Allayannis, Ihrig & Weston (2001) found operational hedging adds value only *with* financial hedging, and Pantzalis et al. (2001) found operational hedges lower MNC exposure. Still, nobody had looked at how firms *without* foreign operations manage their exposure, or measured the value of operational hedging directly.

**A puzzle the paper wants to explain.** Why do some highly global firms use surprisingly few derivatives despite large currency exposure?

**The questions.**

1. Are operational and financial hedging substitutes or complements?
2. Does each reduce FX exposure?
3. Does each raise firm value (Tobin's q)?

## 2. Methods and data

The authors exploit an accounting rule to split firms into those that are operationally hedged and those that aren't. They then run three sets of regressions: on derivative use, on FX exposure, and on firm value.

**The identification trick.** Under the new segment-reporting rule SFAS 131 (effective 1998), sales of goods *made in the US* and sold abroad are reported as **export sales**, while sales from *foreign operations* are reported as **foreign sales**. So:

- **Non-operationally hedged:** firms reporting only export sales, i.e. pure exporters. They have FX revenue but dollar costs.
- **Operationally hedged:** firms reporting foreign sales, i.e. they have foreign plants or subsidiaries.

**Sample.** Fiscal year 1998, US non-financial, non-utility firms with sales over $300m. **212 exporters are each matched to an operationally hedged firm** in the same industry with sales within ±10%, giving **424 firms**. Derivative data are hand-collected from annual reports: 236 firms use derivatives, 183 of them currency derivatives (forwards are the most common). Subsidiary counts come from the *Directory of Corporate Affiliations*.

**Measuring operational hedging (four proxies, very highly correlated, 0.86–0.98):**

1. Log number of foreign countries.
2. Log number of foreign subsidiaries.
3. **Dispersion index I** = 1 − the Herfindahl index of subsidiaries across countries (0 = all in one country, close to 1 = widely spread). Mean 0.45.
4. **Dispersion index II**: the same across regions. Mean 0.32.

**Measuring financial hedging.** A user dummy (CUSER) and the **financial hedge ratio** = notional currency derivatives ÷ (foreign sales + export sales).

**Three tests.**

1. **Substitute or complement?** Logit (user yes/no) and tobit (hedge ratio) regressions of financial hedging on operational hedging, total foreign activity and controls (size, leverage, R&D, tax losses, quick ratio, segments, foreign debt, industry). A *positive* coefficient on operational hedging means complements.
2. **Exposure:** first estimate each firm's FX beta (Jorion two-factor model, monthly returns 1996–2000, trade-weighted dollar). Then regress the **absolute** exposure on financial and operational hedging, separately for positive-exposure firms (net importers) and negative-exposure firms (net exporters). This uses 3SLS because hedging and exposure affect each other, with weighted least squares.
3. **Value:** regress Tobin's q on the hedge ratio, operational hedging and their interaction, with controls (size, leverage, R&D, capex, ROA, credit rating, industry).

*Context:* Tobin's q is market value ÷ book value of assets. If hedging adds value, hedgers should trade at higher q, holding other things equal.

## 3. Key findings and magnitudes

The headline: global firms use fewer derivatives *per unit of exposure*, but within the sample more geographic spread goes with more derivative use. That's evidence of complements. Derivatives cut FX exposure; operational hedging doesn't significantly. Both are linked to higher firm value.

**Finding 1: exporters hedge more per unit of exposure (Table 2).**

| | Exporters (not op. hedged) | Op. hedged firms |
| --- | --- | --- |
| Foreign activity / sales | 13% | 33% |
| Financial hedge ratio (mean) | **0.38** | **0.14** |
| Leverage | 0.26 | 0.22 |
| \|FX exposure\| | 1.03 | 1.10 (n.s. difference) |

The mean hedge-ratio gap is significant at 1%. *Context:* operationally hedged firms have 2.5 times the foreign activity but cover far less of it with derivatives, because their global footprint already offsets much of the risk. This answers the "why do global firms use so few derivatives?" puzzle.

**Finding 2: but operational and financial hedging move together (Tables 3–4).**

- Derivative users have far more foreign subsidiaries (16 vs 4) and countries (9.5 vs 3.1), and a higher dispersion index (0.57 vs 0.27).
- In the **logit**, operational hedging raises the odds of using currency derivatives, significant at 1% for all four proxies (e.g. Dispersion I coefficient 1.28). The **tobit** on the hedge ratio confirms this (e.g. 0.93***).
- Other drivers: firm size (+), R&D (+, the underinvestment motive) and number of segments (+). Leverage, tax losses and foreign debt are insignificant.
- **Conclusion: complements.** More geographically diversified firms also use more financial hedging, *after* controlling for foreign activity.

**Finding 3: only financial hedging reduces exposure (Table 5, 3SLS).**

- Financial hedge ratio → lower absolute exposure for both **net importers** (−0.27 to −0.29***) and **net exporters** (−0.22 to −0.24***).
- Operational hedging is **insignificant** in all specifications: slightly negative for importers, slightly positive for exporters.

**Finding 4: both linked to higher firm value (Table 6, Tobin's q).**

- Financial hedge ratio: +0.05 (significant at 10%, sometimes 5%). The authors say this equals about **+5.4% firm value**, in line with Allayannis & Weston's 4.8%.
- Operational hedging: positive, significant in most specifications. The authors give a **+4.8% to 17.9%** value range.
- Interaction (derivative user × operational hedging): **negative, insignificant**.
- R&D and ROA are strong positive controls.

## 4. Interpretation

The authors' reading: operational and financial hedging are **complements because they target different horizons of risk**. Global firms use both, but because their footprint already absorbs much of the risk, they need relatively fewer derivatives per unit of exposure.

**How the two findings fit together (partly my reconciliation).**

- **"Less per unit" (Finding 1):** a firm with foreign plants already matches some foreign revenues with foreign costs, so it hedges a smaller *share* of exposure with derivatives. This is how a global firm can look under-hedged on paper.
- **"More in total" (Finding 2):** the same global firms are bigger, more complex and more sophisticated. They have treasury departments, so they're *more likely* to use derivatives at all. Operational hedging handles long-run economic exposure, and derivatives handle near-term transaction exposure.

**Why only derivatives cut measured exposure.** Exposure is estimated from 1996–2000 monthly stock returns. Derivatives act directly and quickly on cash flows, which the market prices immediately. Operational hedging works on long-term competitiveness, which may not show up in a five-year return beta. So the authors call financial hedging "more effective" at reducing exposure.

**Value.** Both strategies are linked to higher Tobin's q, and the derivative effect (about 5%) matches earlier studies. The authors extend the value result to operational hedging, which no earlier study had measured directly.

**So what?** (my reading)

- **For managers:** don't treat "build a plant abroad" and "buy forwards" as either/or. Structural decisions set the long-run exposure; derivatives fine-tune the near term.
- **For analysts:** judge a firm's hedging relative to its *net* exposure after natural hedges, not its gross foreign sales. A low derivative-to-sales ratio at a global firm isn't necessarily under-hedging.
- **For exams:** be careful with the word "complement". Here it means "used together and more by the same firms", not "one makes the other more valuable". The value interaction is actually negative and insignificant.

## 5. Main limitations

The export-sales vs foreign-sales split is clever, but the evidence is a single-year cross-section, and several results are weaker than the conclusions suggest. Point 1 is the authors' own caveat; 2–7 are my critique.

**Acknowledged by the authors:**

1. **Univariate patterns are confounded by size.** The authors note that derivative users are much larger, so raw comparisons need controls. The regressions add them, but this is one year with 424 firms.

**My critique:**

2. **Operational hedging is measured crudely.** Counting subsidiaries and countries captures *geographic spread*, not actual hedging behaviour such as matching costs to revenues, shifting production or pricing flexibility. A firm with ten sales offices abroad but all production in the US scores as "hedged".
3. **The headline results pull in different directions.** Exporters hedge *more* relative to exposure, which looks like substitutes, yet the regressions say complements. The tobit also has a *negative* foreign-activity coefficient. The "complement" result may mostly reflect that big, complex firms do everything more (size and sophistication) rather than a true strategic complementarity.
4. **The hedge-ratio gap isn't robust.** The 0.38 vs 0.14 mean difference is significant, but the medians are 0 vs 0.002 and the median test is *insignificant* (z = −0.95). The mean is driven by a few heavy hedgers.
5. **The exposure evidence doesn't support "both reduce exposure".** Operational hedging is insignificant in every specification, yet the abstract and conclusion claim both reduce exposure. Individual exposure betas are also noisy, with a mean absolute value of about 1.0 and a standard deviation of about 1.0.
6. **The value results are weak and may run backwards.** Most q coefficients are significant only at 10%. Higher-value firms may expand abroad *because* they are valuable (reverse causality), and no instrument is used for the q regressions. The 4.8–17.9% range comes from untabulated industry-adjusted results.
7. **A single year and pre-2000 data.** One cross-section (1998, using 1996–2000 returns) can't show how hedging changes as firms globalise, and it predates mandatory fair-value derivative reporting (SFAS 133).

## Must-know facts

- **Financial hedging** (derivatives) targets short-term **transaction** exposure; **operational hedging** (geographic spread of operations) targets long-term **economic** exposure.
- **Sample:** 424 US firms in 1998, 212 pure exporters matched to 212 firms with foreign operations (same industry, sales within ±10%). The split uses SFAS 131's export sales vs foreign sales.
- Operational hedging is measured by the number of foreign countries and subsidiaries, and by **dispersion indices** (1 − Herfindahl).
- Exporters' financial hedge ratio is **0.38 vs 0.14** for operationally hedged firms, which explains why global firms use relatively few derivatives.
- Regressions show a **positive** link between operational and financial hedging, so the authors conclude **complements**.
- **Exposure:** only financial hedging significantly reduces it (about −0.22 to −0.29); operational hedging is insignificant.
- **Value:** financial hedging adds about **5.4%** to firm value and operational hedging about **4.8–17.9%** (Tobin's q).

## Likely exam questions

1. **Are operational and financial hedging substitutes or complements? Discuss using Kim et al. (2006).**
   - Complements: they cover different horizons (economic vs transaction exposure), and more dispersed firms are more likely to use derivatives. But per unit of exposure, global firms use fewer derivatives.
2. **Why might a highly global firm use few derivatives despite large FX exposure?**
   - Natural or operational hedges (foreign costs matching foreign revenues) offset much of the exposure, so less needs financial hedging.
3. **How do the authors identify operationally hedged firms?**
   - SFAS 131 segment data: foreign sales (foreign operations) means operationally hedged; export sales only means not. Matched on industry and size.
4. **Which hedging type reduces FX exposure more, and why?**
   - Financial hedging significantly cuts absolute exposure; operational hedging is insignificant. Derivatives act directly on near-term cash flows.
5. **Critically evaluate.**
   - The operational-hedging proxy is crude (spread, not behaviour). There's a single year and a size confound, the median hedge-ratio gap is insignificant, the q regressions may suffer from reverse causality, and the claims go beyond the exposure evidence.
