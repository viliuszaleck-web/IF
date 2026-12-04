# IF #1 – Tavlas (2008): Article Summary

**Tavlas, G., Dellas, H. & Stockman, A.C. (2008). "The classification and performance of alternative exchange-rate systems." *European Economic Review*, 52, 941–963.** (Review paper)

**TL;DR:** Countries often don't run the exchange-rate regime they officially claim. So researchers built "de facto" classifications based on what countries actually do, and used them to ask whether pegs or floats deliver better growth, inflation and stability. This review finds the codings disagree with each other a lot. The only fairly robust results are that pegs come with lower inflation (mainly in developing countries) and higher output volatility. Growth effects and the "vanishing middle" are unresolved.

## 1. Motivation: why the study was done

The choice between fixed and floating exchange rates is one of the oldest debates in international economics. A new wave of research claimed to settle it with better regime data. This review asks how reliable that data is and what it actually tells us.

**Context: the menu of regimes.** Regimes run on a spectrum from most flexible to most rigid:

1. **Free float:** the market sets the rate and the central bank doesn't intervene.
2. **Managed float:** no target, but the central bank intervenes to smooth swings.
3. **Soft pegs:** an adjustable peg (target rate, narrow band of about ±2.25%) or a crawling peg (a target that moves along a preset path). The commitment is a *conditional promise*.
4. **Hard pegs:** a currency board (domestic money fully backed by the anchor currency, fixed by law), dollarisation or euroisation (using a foreign currency), or a monetary union (a shared currency and central bank). The commitment is *institutional* and hard to reverse.

The authors stress that what really separates regimes is **how much they constrain domestic monetary policy**. A float leaves it free; a currency board removes it completely.

**Three reasons the topic became hot again:**

- **More data:** 30+ years of post-Bretton Woods experience gave many regime episodes to compare.
- **"Fear of floating":** researchers had relied on the IMF's *de jure* classification, meaning what governments *said* they did. Calvo & Reinhart (2002) showed many countries behave differently. Declared floaters quietly use interest rates and reserves to stabilise the rate, and declared peggers devalue often. Studies built on official labels could therefore be misleading, which led to new *de facto* classifications.
- **The bipolar ("vanishing middle") hypothesis:** the 1990s crises (e.g. Asia 1997–98) hit mostly intermediate regimes. This led to the view (Eichengreen, Fischer) that countries open to capital flows must choose a corner, a hard peg or a free float, because the middle is crisis-prone.

**The paper's aim.** A critical review that (1) describes how the de facto codings are built, (2) surveys what they find about growth, inflation, volatility and the bipolar view, and (3) lays out the problems in constructing them.

## 2. Methods and data

This is a **literature review**, not an original empirical study. The authors map out 13 de facto classification schemes, critique how they are built, add two small exercises of their own, and summarise what the empirical studies found.

**Part 1: the classification schemes, in two families.**

**Mixed de jure–de facto (8 schemes):** these start from the IMF's official labels and correct them.

- **GGOW (1997):** splits official pegs into "frequent" and "infrequent" adjusters.
- **IMF de facto (from 1999):** IMF economists reclassify 190 countries using reserves and exchange-rate behaviour. It's judgment-heavy and monthly from 1990.
- **GGW (2002):** a volatility "z-score" per country. Only observations where de facto and de jure *agree* are kept, as a "consensus" classification, and the rest are discarded.
- **Reinhart & Rogoff (RR, 2004):** the most radical revision, covering 153 countries from 1946. It uses parallel (black) market rates, 5-year windows and a ±1% band test. It adds a new "**freely falling**" category for countries with inflation above 40% or a post-crisis collapse.
- **BLP (2003), Eichengreen & Leblang (2003), Dubas, Lee & Mark (2005):** volatility rules or probit/logit models that predict the official regime from economic data.

**Pure de facto (5 schemes):** these ignore official labels entirely.

- **Levy-Yeyati & Sturzenegger (LYS, 2005):** cluster analysis on three variables: exchange-rate changes, their volatility, and reserve volatility.
- **Shambaugh (2004):** peg or non-peg, depending on whether the rate stays in a band.
- **Others:** De Grauwe & Schnabl, Bénassy-Quéré & Coeuré, and Poirson.

*Context:* the core idea of a pure de facto coding is that a country whose rate barely moves while its reserves swing a lot is really pegging, whatever it says.

**Part 2: the authors' own checks.**

1. **Agreement test:** pairwise correlations between six codings (IMF de facto, BLP, DLM, GGW, LYS, RR) for 190 countries, 1990–1999, each collapsed into peg, intermediate or float.
2. **Case studies:** Germany and Italy, 1990–2001. These are advanced economies with good data, so they should be the *easiest* to classify.

**Part 3: how the performance studies work.** Most use a panel growth regression in the Barro style:

```latex
y_{it} = a_i + g_t + R_{itk} + V_{it}\beta + X_{it}\delta + \epsilon_{it}
```

Here y is per-capita GDP growth, a and g are country and time effects, R is the regime dummy (or the probability of being in a regime), V holds initial conditions and X holds control variables. Inflation and output volatility are run the same way. Because regime choice may depend on performance (for example, low-inflation countries choose pegs), many studies use 2SLS or GMM, with logit or probit predicted regime probabilities as instruments.

## 3. Key findings and magnitudes

The headline: the codings often disagree on which regime a country even has, so results about regime performance are fragile. Only two patterns hold up reasonably well: pegs mean lower inflation and higher output volatility.

**Finding 1: the classifications disagree (Table 2, 1990–1999).**

| Pair of codings | Correlation |
| --- | --- |
| IMF de facto – GGW | 0.83 |
| RR – IMF de facto | 0.75 |
| RR – GGW | 0.72 |
| All other pairs | below 0.5 (as low as 0.17) |

The high ones are high mainly because those schemes are all built from the official IMF labels. Truly independent schemes barely agree. Reinhart & Rogoff's own coding matches the de jure label in only about half of observations.

**Finding 2: lots of missing data.** GGW discards about 35% of observations, about 33% are unclassifiable under LYS, and RR can't classify about 30% of de facto floats.

**Finding 3: even Germany is a mess (1990–2001).** The IMF de jure and de facto labels say *intermediate*, EL says *peg*, LYS and RR say *float*, BLP never classifies Germany at all, and GGW leaves most years blank. *Context:* the Deutsche mark was the anchor of the European ERM, so measured against the French franc it looks pegged. But the Bundesbank set its own policy and the mark floated against the dollar and yen. By the monetary-independence test, Germany was a floater. No scheme picks up German reunification (a 1990 monetary union) either. Italy's 1992 ERM exit gets labelled "freely falling" by RR, putting it in the same bin as hyperinflations, while the UK's identical exit doesn't.

**Finding 4: growth shows no clear-cut pattern.**

- Depending on the study and coding, intermediates, floats *or* pegs grow fastest.
- **Common threads:** for advanced economies the regime makes little difference (or floats do slightly better). For developing economies pegs are somewhat linked to higher growth.
- What seems to matter is a **strong monetary framework (a nominal anchor)**, not the regime itself. BLP find that pegs and flexible regimes *with* an anchor (e.g. inflation targeting) both beat flexible regimes without one.
- Eichengreen & Leblang (1880–1997) find the regime–growth link is driven by the interwar years. After 1972 it isn't significant.

**Finding 5: inflation is the most robust result. Pegs have lower inflation.**

| Regime | Inflation, de jure coding | Inflation, GGW coding |
| --- | --- | --- |
| Pegs | 13.3% | 9.4% |
| Intermediate | 22.0% | 30.2% |
| Floats | 24.3% | 58.8% |

This is from GGW (2002), 150 countries, 1970–1999. Harder pegs, single-currency pegs and rarely adjusted pegs give lower inflation still. **But** for upper-income and advanced economies, floats have the *lowest* inflation, thanks to strong, independent central banks.

**Finding 6: output volatility. Pegs are more volatile.** In LYS the standard deviation of growth is 4.3% under pegs, 4.0% under intermediates and 3.4% under floats. Dollarised economies are the most volatile. *Context:* with a fixed rate, shocks can't be absorbed by the exchange rate, so they hit output instead.

**Finding 7: the bipolar hypothesis gets mixed evidence.**

- **For:** GGW find intermediates fell from about 84% (1975) to about 50% (1999), floats rose from about 5% to 27% and hard pegs from about 12% to 23%. Bubula & Ötker-Robe find intermediates fell from about 70% (1990) to about 40% (2001).
- **Against:** in BLP's coding, intermediates *rose* from about 20% to 45% (1974–1998). Rogoff et al. find intermediates steady at about half, and DLM see no change since the early 1980s.
- The answer depends heavily on definitions, e.g. whether managed floats count as a "corner".

## 4. Interpretation

The authors' verdict echoes Stockman (1999): we are "a long way" from reliable evidence that could help a country choose its regime. De facto codings are a real step forward in separating what countries *say* from what they *do*, but they are estimates of something unobservable, and nobody knows the "true" regime to check them against.

**Why the codings struggle.**

- **They mostly measure exchange-rate movements.** But a stable rate doesn't prove a peg. A large, diversified economy might just face small shocks, while a small, open one floating freely could swing a lot.
- **Reserves data are unreliable.** They are distorted by valuation changes and official borrowing, and they miss intervention done through forwards or FX-linked debt.
- **Interest rates are left out.** This is "the dog that did not bark": many countries defend their currency with interest rates, but long interest-rate series don't exist for many countries, so the algorithms ignore them.
- **The base currency is a choice**, as the Germany example shows, and so is how much judgment to use. RR's team even dates Greece's euro entry wrongly (1999 instead of 2001).

**Why the performance results are fragile.** Growth regressions suffer from the usual problems. There's no consensus growth theory, over 50 candidate variables, and results that flip when controls change (Levine & Renelt, 1992). Regimes are also chosen endogenously. So a link between a regime and an outcome may reflect country type rather than the regime itself.

**The economic logic behind the robust results.**

- **Pegs and inflation:** a peg imports credibility. It ties the hands of a central bank that lacks an anti-inflation track record. That's why pegs help developing countries most. Advanced economies with independent central banks don't need the crutch, so floats do as well or better.
- **Pegs and volatility:** with no exchange-rate shock absorber, adjustment shows up in output instead.
- **The real lesson:** a credible **nominal anchor** matters more than the regime label.

**Research agenda.** Classify regimes by what really defines them, **the degree of monetary-policy independence**, not just exchange-rate movements. That needs better data on reserves and interest rates.

**So what?** (my reading)

- **For exams and essays:** be careful with any claim that "pegs cause X". The answer depends on which coding is used and on country type.
- **For policy:** the regime choice is country-specific. A developing country with weak institutions may gain from a peg's discipline, while an advanced economy gains from flexibility. Since crises hit the soft middle, the hard-peg vs float debate is about credibility and institutions.

## 5. Main limitations

As a review, the paper is strong at diagnosing problems but offers no new answer of its own. Points 1–2 are limits the authors acknowledge; 3–6 are my critique of the review itself.

**Acknowledged by the authors:**

1. **Results are not comparable across studies.** Studies differ in sample period, data frequency, regime definitions, country groups, control variables and estimation method. So the summary is closer to "vote counting" than a meta-analysis, and nobody knows how robust any result is.
2. **No ground truth.** Without knowing the "true" regime, there's no way to tell which coding is best. The authors can only show the codings disagree.

**My critique:**

3. **No formal synthesis.** There's no meta-regression or attempt to explain *why* results differ, e.g. by coding or sample. The reader gets a list of conflicting results rather than a weighting of the evidence.
4. **A small, selective agreement test.** The correlation exercise collapses everything into three categories and covers only 1990–1999, the only overlap period, because the IMF de facto series starts in 1990. The Germany and Italy cases are vivid but anecdotal.
5. **Its own proposal isn't operationalised.** The authors argue regimes should be classified by monetary-policy independence, but they give no method or data to do it. Shambaugh (2004) had already started measuring this with interest-rate co-movement, but the review mentions it only in passing.
6. **Dated and pre-crisis.** It covers studies up to about 2007, so it misses the GFC, the euro crisis, the later RR and IMF updates, and the post-2008 debate on the trilemma and the global financial cycle (e.g. Rey's "dilemma").

## Must-know facts

- **De jure** means what governments declare (the IMF's labels); **de facto** means what they actually do. The two diverge because of "fear of floating" (Calvo & Reinhart, 2002).
- What defines a regime is **how much it constrains monetary policy**.
- **Hard pegs** (currency board, dollarisation, monetary union) are institutional commitments; **soft pegs** are conditional promises.
- **Bipolar / vanishing-middle hypothesis:** with open capital markets, only hard pegs or floats are sustainable.
- Key codings are Reinhart & Rogoff (adds "freely falling"), Levy-Yeyati & Sturzenegger (pure de facto, cluster analysis) and the IMF de facto. They often disagree: most pairwise correlations are below 0.5.
- **Growth:** no clear link. A nominal anchor matters more than the regime.
- **Inflation:** pegs are lower, 9.4% vs 58.8% for floats in GGW's coding, but in advanced economies floats are lowest.
- **Output volatility:** pegs are higher, with a growth standard deviation of 4.3% vs 3.4% for floats in LYS.
- **Bipolar evidence:** mixed, and it depends on definitions.

## Likely exam questions

1. **Why did researchers move from de jure to de facto classifications?**
   - Official labels misstate behaviour: declared floaters intervene ("fear of floating") and declared peggers devalue often, so studies based on labels can mislead.
2. **What problems arise in building de facto classifications?**
   - Choice of base currency (e.g. Germany), similar shocks hitting countries differently, unreliable reserves data, interest rates left out, judgment errors, and missing observations (30–35%).
3. **What does the evidence say about regimes and inflation, growth and volatility?**
   - Inflation: pegs are lower (mostly in developing countries). Growth: no robust link, and the nominal anchor matters. Volatility: pegs are higher.
4. **Explain the bipolar hypothesis and assess the evidence.**
   - The soft middle is crisis-prone with open capital accounts. The evidence is mixed: some codings show a move to the corners, others don't, depending on definitions.
5. **What do the authors propose for future research?**
   - Classify by monetary-policy independence, not just exchange-rate moves. This requires better reserve and interest-rate data.
