# IF #3 – Borio (2016): Article Summary

**Borio, C., McCauley, R., McGuire, P. & Sushko, V. (2016). "Covered interest parity lost: understanding the cross-currency basis." *BIS Quarterly Review*, September 2016, 45–64.**

**TL;DR:** Covered interest parity (CIP) is supposed to be a no-arbitrage law, yet it has failed since 2007, and the gap (the "cross-currency basis") widened again after 2014, when the crisis was over. The authors explain this with two forces. Large, price-insensitive demand for FX hedges opens the basis. Post-crisis balance-sheet costs stop arbitrageurs from closing it. They support this with cross-country patterns and a yen/dollar time series.

## 1. Motivation: why the study was done

CIP is the "closest thing to a physical law" in international finance, yet it has been broken since 2007. The real puzzle is that the violation *widened* after 2014, when banks were healthy and dollar funding was easy again.

**Context: what CIP says.** Say you need dollars for 3 months and hold yen. You can either borrow dollars directly, or borrow yen and swap them into dollars, locking in today's exchange rate for paying back (an FX swap). Because the swap removes all currency risk, both routes should cost the same. If one were cheaper, you could borrow the cheap way, lend the expensive way, and pocket a riskless profit.

```latex
\frac{F}{S} = \frac{1+r}{1+r^*}
```

Here F is the forward rate, S the spot rate, and r and r* the dollar and foreign interest rates.

**Context: CIP vs UIP.** UIP is about *expected* future exchange rates, so it involves risk and can fail because of risk premia. CIP uses the *forward* rate, which is fixed today, so there is no currency risk at all. That's why CIP failing is so surprising: it looks like free money left on the table.

**Context: the cross-currency basis.** The basis is the size of the CIP violation: the extra interest you pay to borrow a currency via a swap compared with borrowing it directly. Since 2007 the dollar basis against the euro and yen has been negative, so getting dollars through swaps costs more than borrowing them directly. Against the Australian dollar it has been positive.

**Why earlier explanations fall short.**

- **The crisis story:** during the GFC (2007–08) and the euro crisis (2011–12), banks feared counterparty default and couldn't get dollar funding, so nobody arbitraged. That made sense then.
- **The problem:** the basis widened again from 2014 at both short and long maturities, while counterparty risk (Libor-OIS spreads) and the VIX were back to normal. Banks barely used central bank dollar swap lines. So stress can't be the whole story.

The question the authors ask: *why hasn't arbitrage closed the basis?*

## 2. Methods and data

This is a BIS policy article, not a classic econometrics paper. It sets out a conceptual framework, then checks it in three ways: a cross-country comparison, a yen/dollar time series, and a small regression. The fuller econometrics is in a companion working paper (Sushko et al., 2016).

**The framework: two ingredients.**

1. **Hedging demand opens the basis.** Some players need to hedge FX exposure and will pay almost any price for it, since their demand is "insensitive to the basis". If many more people want to borrow dollars via swaps than lend them, the forward price moves and the basis opens.
2. **Limits to arbitrage stop it closing** (the idea is from Shleifer & Vishny, 1997). Arbitrage isn't free: it uses up balance sheet, which now has a cost. Dealers pass that cost into swap prices, so the gap survives.

The key formula, from Box A, is that the CIP deviation is roughly proportional to hedging demand times the per-dollar balance-sheet cost:

```latex
\text{CIP deviation} \;\propto\; \text{hedging demand} \times \text{balance-sheet cost}
```

*Context:* this is why the basis can be large even when risk is low. A small cost per dollar, multiplied by a huge hedging position, gives a big deviation.

**The three sources of hedging demand they measure:**

- **Banks:** their "funding gap" in dollars, meaning dollar assets minus dollar liabilities on the balance sheet, from the BIS international banking statistics. If a Japanese bank lends dollars funded by yen deposits, it must swap yen into dollars.
- **Institutional investors** such as insurers and pension funds: foreign bond holdings times their hedge ratio, from central banks and industry sources. For example, a Japanese life insurer buying US Treasuries hedges back into yen.
- **Non-financial firms:** bonds issued in a foreign currency and swapped home, from the BIS debt securities statistics. The main case is US firms issuing in euros ("reverse yankees") and swapping into dollars.

**Test 1: cross-section.** Using 2015 data, they compare the sign and size of each country's basis with its net hedging position, scaled by GDP or in USD. The detailed sector data cover Australia, the euro area, Japan and Sweden. A banks-only comparison covers eight economies (adding Canada, Norway, Switzerland and the UK).

**Test 2: time series for yen/dollar.** It is the most extreme basis and has the best data. They track total Japanese dollar-hedging demand against the 3-year basis from 2005 to 2015, and look for direct signs of tighter arbitrage limits: repo spreads, quarter-end spikes, bank exposures to Japan, and supranational bond issuance.

**Test 3: regression for yen/dollar, Dec 2007–Dec 2015.** Their starting point is a standard model of the basis with three drivers: counterparty risk (the Libor-OIS spread), funding liquidity (the US–Japan repo spread) and market liquidity (the FX bid-ask spread). They then add their hedging-demand measure, on its own and interacted with Libor-OIS. They run it for the 3-month basis (67–72 observations) and the 2-year basis.

**Monetary policy (Box C).** An informal event study of how the basis moved around ECB and BoJ easing announcements.

## 3. Key findings and magnitudes

The headline: the direction of a country's net hedging demand predicts the sign of its basis, and for yen/dollar the size of hedging demand tracks the size of the basis closely after 2008.

**Finding 1: the cross-section. The sign of the basis matches who needs dollars.**

- **Japan, negative basis:** banks fund dollar lending with yen deposits and need to swap into dollars. Life insurers also hedge their US bonds. Both want dollars via swaps, so dollars-via-swap are expensive.
- **Australia, positive basis:** banks have large Australian-dollar mortgage books and fund them partly in foreign currency, so they *supply* dollars in swaps. That offsets insurers' demand.
- **Sweden:** it looks like an exception (negative dollar basis), but the krona/euro basis is positive. That's because Swedish banks fund through euros, so Sweden matches Australia once you pick the right currency pair.
- **Euro area:** the fit only works once reverse-yankee issuance is added, which raises EUR/USD hedging demand from under $28bn to about $250bn.
- **Banks are the swing factor:** across all eight economies, the banks' position alone gets the sign of the basis right.

*Context, the reverse-yankee example (Box B):* a BBB US telecom pays 100 bp over swaps in dollars but only 50 bp in euros, because ECB bond buying compressed euro spreads. It issues in euros and swaps into dollars, which adds demand for dollar swaps and widens the basis until the saving disappears.

**Finding 2: the time series. Yen/dollar hedging demand tracks the basis.**

- Total Japanese dollar-hedging demand rose from **$0.9trn (2009) to over $1.2trn (2015)**. Most of it came from banks, whose funding gap went from about $0.6trn to $0.9trn. Life insurers hedge 60–70% of their US bonds.
- **Before the crisis**, the basis was about zero whatever the hedging volume. **After it**, the basis moved closely with hedging demand: more demand meant a more negative basis. The sudden break in 2008 is read as the point where arbitrage limits started to bind.

**Finding 3: direct signs of tighter arbitrage limits.**

- **Repo:** BoJ bond buying made yen collateral scarce while the Fed stopped buying, so dollar repo funding got relatively expensive. The basis widened even with a normal VIX.
- **Quarter-end spikes:** since 2014 the basis jumps at quarter-ends, when banks shrink their balance sheets for regulatory reporting.
- **Exposure limits:** foreign banks' claims on Japan's official sector rose from **$200bn (Q4 2014) to $323bn (end-2015)**, about 10–19% of their equity. After S&P downgraded Japan in 2015 the basis widened, consistent with internal limits on exposure to Japan.
- **Supranationals:** issuers like the EIB and KfW arbitrage by issuing in dollars and swapping to euros, shifting over $10bn a quarter into dollar issuance. This slowed in Q3 2015, when US swap rates fell below Treasury yields.

**Finding 4: the regression for yen/dollar (Table 1).**

| Specification | Key coefficient | R² |
| --- | --- | --- |
| 3-month, standard model | Libor-OIS −113.6***, repo −29.3*, bid-ask 2.2*** | 0.68 |
| 3-month, + hedging demand | Interaction (Libor-OIS × demand) −44.5***; Libor-OIS alone now insignificant | 0.79 |
| 2-year, + hedging demand | Demand −0.91** (direct effect); interaction insignificant | 0.51 |

- **3-month:** a 1% rise in Libor-OIS combined with 1% more hedging demand means a basis about **45 bp wider**. Hedging demand matters through its *interaction* with money-market stress, and stress on its own loses significance.
- **2-year:** 1% more hedging demand means about a **1 bp wider** basis, directly.

*Context:* short-term FX swaps are more sensitive to bank funding stress, while long-term cross-currency swaps are a cleaner gauge of structural hedging imbalances.

**Finding 5: monetary policy moves the basis (Box C).** The dollar basis widened around ECB easing (negative rates on 5 Jun 2014, QE on 22 Jan 2015) and BoJ easing (QQE, negative rates). When the ECB disappointed markets on 3 Dec 2015, the basis *narrowed*. The authors' reading is that dealers anticipate more hedged outflows from the euro or yen and price swaps higher.

## 4. Interpretation

The authors' bottom line: CIP violations are no longer a crisis phenomenon. They are a *structural* feature of post-crisis markets and are "here to stay" as long as hedging demand stays large and one-sided.

**The core logic in one picture.** Think of the FX swap market like any market with supply and demand.

- **Demand:** hedgers (Japanese banks and insurers, US firms issuing in euros) want to borrow dollars via swaps and barely react to price.
- **Supply:** arbitrageurs (global banks, supranationals, hedge funds) can lend dollars via swaps, but each extra dollar now costs balance sheet: capital charges, leverage ratios, credit limits and quarter-end window dressing.
- **Result:** when demand is large and one-sided, the price of dollars-via-swap rises until arbitrage just covers its balance-sheet cost. That price gap is the basis.

**Why it changed after the crisis.** Before 2008, banks treated CIP arbitrage as riskless and their balance sheets as practically free. Leverage was high, and the basis was near zero whatever the hedging demand. Since then, pressure from shareholders, creditors and regulators (Basel III, leverage ratios, credit valuation adjustments) has put a price on balance-sheet space. The authors' phrase: *balance sheet space is "rented, not free".*

**Hedging demand mattered even in the crisis.** The regression suggests that in 2008–09 and 2011–12 hedging demand was already a driver, working together with counterparty stress. Earlier research had largely ignored it.

**Monetary policy spills over.** Unconventional easing by the ECB and BoJ pushes local investors to buy foreign bonds (and hedge them) and pushes foreign firms to issue in euros (and swap). Either way it raises hedging demand and widens the dollar basis.

**So what?** (my reading, partly beyond the paper)

- **For textbook theory:** "no-arbitrage" conditions only hold if arbitrage capital is cheap and plentiful. Regulation changes the price of arbitrage, and so changes asset prices.
- **For firms and investors:** the basis is a real cost. A Japanese insurer hedging US bonds pays the basis on top of the interest differential, which eats into the yield pickup.
- **For policy:** post-crisis regulation made banks safer but left a side-effect, a persistent wedge in FX markets. It also gives the dollar's global funding role a measurable price.

## 5. Main limitations

The story is intuitive and well documented, but the evidence is mostly descriptive: graphs, a handful of countries and one short regression. Points 1–3 are acknowledged by the authors; 4–6 are my critique.

**Acknowledged by the authors:**

1. **Hedging demand is hard to measure.** No statistic covers it fully. Banks play two roles at once, as hedgers and as arbitrageurs, so their positions mix both. Japanese bank figures include client trust accounts. The insurer estimate is an upper bound and the corporate one a lower bound. Speculative positions (e.g. yen carry trades) and trade hedging are left out entirely.
2. **Small sample.** The cross-section has only eight economies, limited to freely traded, highly rated currencies with good data. The time-series test covers only yen/dollar.
3. **Drivers left open.** They explain the *proximate* causes of the basis, not why hedging demand arises in the first place. Monetary policy is only touched on, through an informal event study.

**My critique:**

4. **Weak identification.** The regression has about 67–72 observations for one currency pair, with no instrument. A correlation between hedging volumes and the basis doesn't show the direction of causation. The paper itself admits (Box B) that the basis also changes issuance decisions, so the price can drive the quantity too. The "demand is insensitive to the basis" assumption carries a lot of weight.
5. **Limits to arbitrage are inferred, not measured.** There's no direct variable for balance-sheet cost in the regression. The evidence is circumstantial: the 2008 break, quarter-end spikes, repo spreads. The framework predicts a demand × cost interaction, but at the 2-year horizon it isn't significant.
6. **A policy piece, not a peer-reviewed paper.** It's a short, non-refereed BIS Quarterly Review article, with the formal model and broader tests in Sushko et al. (2016). The regression units are also loosely described, e.g. what "1% higher demand" means for a Libor-OIS spread.

## Must-know facts

- CIP: F/S = (1+r)/(1+r*). It's a riskless no-arbitrage condition, unlike UIP. The cross-currency basis measures how far it's violated.
- The dollar basis has been negative against EUR and JPY since 2007, so borrowing dollars via swaps is pricier. It has been positive against AUD.
- The puzzle is that the basis *widened* after 2014, with no crisis and normal Libor-OIS and VIX.
- The explanation has two parts: price-insensitive **hedging demand** opens the basis, and **limits to arbitrage** (costly balance sheets after the crisis and Basel III) keep it open. Balance sheet is "rented, not free".
- Three hedgers: banks (dollar funding gap), institutional investors (hedged foreign bonds) and non-financial firms (reverse yankees).
- Japan's dollar-hedging demand rose from $0.9trn (2009) to over $1.2trn (2015). Reverse yankees lift EUR/USD demand from about $28bn to about $250bn.
- Regression: 3-month interaction about −45 bp, with R² rising from 0.68 to 0.79. 2-year: 1% more demand means about 1 bp wider basis.
- ECB and BoJ easing announcements widened the basis.

## Likely exam questions

1. **Why is the persistence of CIP deviations after 2014 a puzzle?**
   - CIP is riskless arbitrage. The crisis explanation (counterparty risk, dollar funding stress) no longer applied, yet the basis widened.
2. **Explain the Borio et al. framework.**
   - Hedging demand that ignores price opens the basis. Balance-sheet costs limit arbitrage and keep it open. The deviation is roughly demand × per-unit balance-sheet cost.
3. **Why is the yen basis negative but the Australian dollar basis positive?**
   - Japanese banks and insurers both need dollars, so demand piles up on one side. Australian banks supply dollars in swaps to fund mortgages, which offsets insurers. Banks are the swing factor.
4. **What role did monetary policy play?**
   - ECB and BoJ easing compressed yields and spreads, which increased hedged foreign investment and reverse-yankee issuance. That raised hedging demand and widened the basis around announcements.
5. **Critically assess the evidence.**
   - Rough proxies, few countries, one currency pair in the time series, and a small regression without causal identification.
   - Arbitrage limits are inferred rather than measured, and price can affect quantity as well.
