# IF #5 – Lel (2012): Article Summary

**Lel, U. (2012). "Currency hedging and corporate governance: A cross-country analysis." *Journal of Corporate Finance*, 18, 221–237.**

**TL;DR:** Why do firms use currency derivatives: to hedge risk for shareholders, or to serve managers? Using 253 non-US firms cross-listed in the US (30 countries, 1990–1999), Lel finds the answer depends on governance. **Strongly governed** firms use derivatives as theory says they should, to reduce FX exposure and avoid costly external financing. **Weakly governed** firms use them for **managerial reasons**, hedging more when managers have more personal wealth tied up in the firm, and they hedge more selectively.

## 1. Motivation: why the study was done

The evidence on *why* firms hedge is mixed, and the paper argues that's because researchers ignored corporate governance. The same tool, a currency derivative, can serve shareholders or serve managers, depending on how closely managers are watched.

**Context: why hedge at all?** In a perfect Modigliani–Miller world, hedging adds no value, because shareholders can hedge themselves. Hedging only makes sense because of market frictions. Theories fall into two groups.

**1. Shareholder-value ("financial policy") theories:**

- **Financial distress** (Smith & Stulz, 1985): hedging lowers the chance of default and its deadweight costs, so more leveraged firms should hedge more.
- **Costly external finance** (Froot, Scharfstein & Stein, 1993): hedging stabilises cash flow, so firms can fund good projects internally rather than raising expensive outside money. Firms with bigger financing needs should hedge more.
- **Taxes:** with a convex tax schedule, smoother income lowers expected taxes.

**2. Managerial ("contractual") theories:**

- **Undiversified managers** (Stulz, 1984): managers have their wealth and career tied to one firm, so they want to cut firm risk for *their own* benefit, even if shareholders (who are diversified) don't care.
- **Signalling and noise** (DeMarzo & Duffie, 1995): hedging removes noise from earnings so the board can judge managers' performance more clearly.

**The problem with existing evidence.**

- Almost all of it is from US firms, which have strong governance and little variation, so it's hard to see governance effects.
- Derivative use is used as a proxy for hedging, but firms also use derivatives to **speculate** or "selectively hedge", meaning they hedge only when managers expect a currency to move against them. Surveys suggest taking a view is common. *Context:* Volkswagen lost about $1.5bn in 2003 from unhedged currency swings.

**The hypothesis.** Governance determines which motive dominates:

- **Weak governance** gives managers freedom to hedge for personal reasons and to selectively hedge or speculate, because no one disciplines them.
- **Strong governance** means derivatives are used the way shareholder-value theories predict.

A cross-country sample gives far more variation in governance than the US alone, including country-level investor protection that individual firms can't choose.

## 2. Methods and data

Lel hand-collects derivative and governance data for foreign firms listed in the US, then regresses derivative use on the hedging-theory variables *interacted with* governance. The interactions show whether each motive works differently in well- and badly-governed firms.

**Sample.**

- **253 non-financial firms from 30 countries, 1990–1999, giving 1,039 firm-years.** The UK is 31% of observations, Japan 12% and France 7%.
- All are **exchange-listed ADRs** (foreign firms whose shares trade on US exchanges).
- Only firms with foreign sales, i.e. a real FX exposure, are included.

*Context: why ADRs?* In most countries, disclosing derivative use is voluntary; a UN report found only about half of users disclose it. US-listed foreign firms *must* file with the SEC and disclose under US GAAP and FASB rules (from 1990). That gives consistent, comparable data, and these firms can access US derivative markets.

**What's measured.**

- **Hedging (two measures):** the **FX hedge ratio** (notional value of currency derivatives ÷ foreign sales; mean 0.21) and **FCD user**, a yes/no for using currency derivatives (67% of observations do).
- **Firm-level governance index (0–7)**, built by hand from SEC filings. A firm earns one point for each of:
    1. CEO and chair are separate people.
    2. No wedge between cash-flow and voting rights.
    3. No dual-class shares.
    4. A large outside (non-managerial, non-institutional) shareholder.
    5. A large institutional shareholder.
    6. No large family shareholder.
    7. No state ownership.

    The mean is 4.5. "Strong" means 5–7 and "weak" means 1–4.
- **Country-level governance:** rule of law, judicial efficiency, anti-director rights, creditor rights and property rights (La Porta et al.; Spamann). These can't be chosen by the firm, so they are less endogenous.
- **Theory variables:** leverage (financial distress), financing needs = (capex − operating cash flow) ÷ assets (costly external finance), and log dollar value of managers' shareholdings (undiversified managers).
- **Controls:** firm size, dividends, convertible debt, GDP per capita, plus country, industry and year fixed effects.

**Estimation.** A tobit model for the hedge ratio (since it's stuck at zero for non-users) and a logit for user vs non-user. The key terms are **theory variable × governance**.

**Endogeneity fix.** Hedging, leverage, ownership and governance may be chosen together; a Durbin–Wu–Hausman test confirms this. So these are instrumented in a simultaneous system. For example, governance is instrumented with NYSE listing, Level 2/3 ADR status, past losses, M&A activity and the number of outside blockholders. The instruments pass the standard checks: Cragg–Donald F = 43.6 against a critical value of 20.7, and a Sargan p-value of 0.82.

**Robustness.** Firm fixed effects (conditional logit), firm-average data, median-split subsamples, country-level governance instead of the firm index, each index component separately, CEO-turnover sensitivity as governance, foreign-currency debt as an alternative hedge, and Heckman-style corrections for cross-listing selection.

## 3. Key findings and magnitudes

The headline: governance changes *why* firms use currency derivatives. Shareholder-value motives (financing needs) show up in strongly governed firms. Managerial motives (managers' wealth in the firm) show up in weakly governed ones.

**Finding 1: strongly governed firms hedge more (Table 3, IV estimates).**

- The governance index has a positive, significant coefficient on the hedge ratio (0.373, t = 3.06).
- **Size:** strongly governed firms hedge **6.2 percentage points more** of their FX exposure, over 30% above the sample mean of about 20%.
- They are **56.1 percentage points more likely** to use currency derivatives at all, comparing an index of 7 with an index of 1.
- *Context:* so weakly governed firms leave more exposure unhedged. Lel reads this as **selective hedging**: managers choose when to hedge based on their own currency views.

**Finding 2: managers' wealth drives hedging, but only in weak firms.**

- Managerial ownership has a positive coefficient (0.465) and its interaction with governance a negative one (−0.071), both significant.
- **Size:** moving across the managerial-ownership quartiles shifts hedging by **13.9 pp in weakly governed firms** but only **1.3 pp in strongly governed** ones.
- *Context:* this is Stulz's (1984) undiversified-manager story. Where no one watches, managers hedge to protect their own portfolio and career.

**Finding 3: financing needs drive hedging, but only in strong firms.**

- Financing needs alone have a negative coefficient (−1.726), and the interaction with governance is positive (0.313), both significant.
- So with good governance, firms with larger financing gaps hedge more, as Froot–Scharfstein–Stein predict. In weak firms, no such link appears.

**Finding 4: leverage (financial distress) is mostly insignificant in the main model.** It appears in some robustness tests, mainly for strong-governance firms (e.g. with country-level governance). The tax variables (net operating losses, cash-flow volatility) are insignificant.

**Finding 5: robustness holds.**

| Check | Result |
| --- | --- |
| Firm fixed effects (399 obs.) | Governance and the ownership × governance effect hold; the financing-needs link loses power |
| Firm-average data (251 firms) | Same pattern |
| Country-level governance (rule of law, anti-director rights, property rights, judicial efficiency) | Same pattern; creditor rights is the exception (insignificant) |
| Each index component separately | 6 of 7 work; only state ownership is insignificant |
| Foreign-currency debt as alternative hedge | Not significant; results unchanged |
| Cross-listing selection (Heckman, ~62,000 firm-years) | No selection bias detected |

**Finding 6: simple splits (Table 5) tell the same story.** Strongly governed firms hedge more when leverage is high (0.245 vs 0.169). Weakly governed firms hedge *more* when managers hold more stock (0.226 vs 0.174) and *less* when financing needs are high (0.162 vs 0.238).

## 4. Interpretation

Lel's reading is that corporate hedging is an **agency problem as much as a risk-management choice**. How a firm uses derivatives depends on who is watching the managers.

**Two kinds of firm.**

- **Strong governance:** managers are monitored, so derivatives serve shareholders. They cut FX exposure and protect internal funding for investment. This matches the shareholder-value theories.
- **Weak governance:** managers have discretion, so derivatives serve managers. They hedge to protect their own undiversified wealth, and they hedge only partially and selectively, mixing in their own currency views. Shareholders may tolerate this as an implicit part of compensation, letting risk-averse managers cut risk instead of paying them a risk premium.

**Why earlier studies were mixed.** Some found managerial risk aversion drives hedging (e.g. Tufano, 1996) and others didn't (e.g. Haushalter, 2000). If the effect exists only in weakly governed firms, then pooled samples dilute it, and US samples, where governance is mostly strong, may miss it.

**A link to firm value.** Firms with good governance did better in crises (Mitton, 2002). This paper suggests one channel: their hedging is aimed at the right risks.

**So what?** (my reading)

- **For investors:** "this firm uses derivatives" is not a signal of prudence by itself. In a weakly governed firm it may mean managers are playing currency views or protecting themselves.
- **For risk management:** hedging policy should be overseen by the board, with clear limits and disclosure, to stop it turning into speculation (e.g. the Volkswagen case).
- **For international finance:** country-level institutions (investor protection, rule of law) shape firms' FX risk management, not just their valuation.

## 5. Main limitations

The paper is thorough on robustness, but its key claim, that weak firms *selectively hedge*, is inferred rather than shown directly, and the sample is unusual. Points 1–3 are acknowledged by the authors; 4–7 are my critique.

**Acknowledged by the authors:**

1. **Cross-listed firms aren't typical.** US-listed firms likely have better governance than their home-market peers. The selection tests find no bias, but generalising to all firms in, say, Mexico or Indonesia is a stretch.
2. **Derivative use is not the same as hedging.** Notional amounts don't reveal direction, offsetting positions or option-like payoffs. The binary user measure helps, but neither measure tells you whether a position reduces or adds risk.
3. **Limited managerial-incentive data.** There's no option holdings or career-concern measures, so "managerial reasons" rest on share ownership alone. A direct test of selective hedging (the volatility of the hedge ratio) is insignificant, but with only 110 observations.

**My critique:**

4. **Selective hedging is inferred, not observed.** "Weak firms hedge less" is read as speculation. But it could also mean less sophisticated treasuries, natural hedges, or higher hedging costs.
5. **Headline numbers compare extremes.** The 56.1 pp effect compares a governance index of 7 against 1, and very few firms score 1 (the weak group's mean is 3.4). In the raw data, users are 69% of strong firms vs 64% of weak ones, a much smaller gap.
6. **Unbalanced, dated sample.** The UK alone is 31% of observations and many countries have fewer than 10. The data is from the 1990s, before IFRS 9 and modern derivative disclosure rules.
7. **Small inconsistencies.** The hedge ratio is described as scaled by foreign *sales* in the text but by foreign *assets* in table notes. The ownership-quartile effect is described in opposite directions in two places. These don't change the story, but they muddy the exact magnitudes.

## Must-know facts

- **Sample:** 253 US-listed foreign firms (ADRs), 30 countries, 1990–1999, 1,039 firm-years. ADRs are used because SEC rules force derivative disclosure.
- **Hedging measures:** the FX hedge ratio (notional ÷ foreign sales; mean about 0.21) and derivative user yes/no (67% of observations).
- **Governance:** a 7-point firm-level index (CEO/chair split, blockholders, no dual-class, no family or state control, etc.) plus country investor-protection indices.
- **Strong governance:** hedging rises with **financing needs**, in line with Froot–Scharfstein–Stein. They hedge **6.2 pp more** and are **56.1 pp more likely** to use derivatives.
- **Weak governance:** hedging rises with **managers' wealth in the firm** (a 13.9 pp swing vs 1.3 pp in strong firms), in line with Stulz's undiversified managers. They hedge selectively.
- Endogeneity is handled with instrumental variables and a simultaneous system. Results survive firm fixed effects, country-level governance, foreign-currency debt and selection checks.
- **Main message:** governance explains the mixed evidence on why firms hedge.

## Likely exam questions

1. **Why might firms hedge FX risk if Modigliani–Miller says hedging is irrelevant?**
   - Shareholder motives: distress costs, costly external finance, taxes. Managerial motives: undiversified managers, reducing noise in performance measures.
2. **How does governance change firms' use of currency derivatives, according to Lel?**
   - Strong governance: used for financing needs and to cut exposure. Weak governance: used for managers' own risk and selective hedging.
3. **Why use cross-listed ADR firms? What are the drawbacks?**
   - Pros: mandatory SEC disclosure, comparable accounting, access to derivatives. Cons: not representative, possible selection bias.
4. **How does the paper deal with endogeneity?**
   - A Durbin–Wu–Hausman test, instruments for governance, ownership and leverage in a simultaneous system, plus firm fixed effects and country-level governance as an exogenous measure.
5. **Critically evaluate.**
   - Selective hedging is inferred, not observed. Notional amounts are an imperfect hedging measure. The sample is unusual and dated, and the headline effects compare extreme index values.
