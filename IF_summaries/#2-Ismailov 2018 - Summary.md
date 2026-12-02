# IF #2 – Ismailov (2018): Article Summary

**Ismailov, A. & Rossi, B. (2018). "Uncertainty and deviations from uncovered interest rate parity." *Journal of International Money and Finance*, 88, 242–259.**

**TL;DR:** Uncovered interest parity (UIP) says high-interest currencies should depreciate by the interest gap. In the data they usually don't, which is the "UIP puzzle". Ismailov and Rossi build a new exchange-rate uncertainty index and show that UIP roughly holds in calm periods and breaks down in highly uncertain ones (the top 25% of uncertainty). Uncertainty also helps explain why UIP estimates jump around so much over time.

## 1. Motivation: why the study was done

The paper tackles two old puzzles about UIP: it fails in the data, and its estimated coefficients keep changing over time. The authors' bet is that uncertainty explains both.

**Context: what UIP says.** Say a US investor can earn 1% in dollars or 4% in Australian dollars. UIP says the higher-yielding currency should, on average, depreciate by the 3% gap, so the two investments pay the same once converted back. If it didn't, investors could make expected profits for free (an "arbitrage"). UIP is a building block of most international macro models, so its failure matters.

**Context: the puzzle.** Test it with a regression of the exchange-rate change on the interest gap. Theory says the slope should be 1. In practice it is usually near 0 or even negative, so high-yielding currencies tend to *appreciate*. That is why the carry trade (borrow cheap currencies, invest in high-yielding ones) is profitable on average. On top of that, the slope is unstable: it can flip sign depending on the sample.

**Context: earlier explanations.**

- **Time-varying risk premia** (Fama, 1984): the interest gap partly pays investors for risk, so the currency need not fall by the full amount.
- **Rare disasters** (Farhi & Gabaix, 2016): risky currencies pay higher rates to compensate for crash risk. This is hard to test, because disasters rarely happen in a sample.
- **Currency crashes and carry trades** (Brunnermeier et al., 2009): a high VIX predicts bigger UIP violations.
- **Small samples and long horizons** (Chinn & Meredith, 2004): UIP works better at horizons over a year.

**The gap this paper fills.** The short-horizon failure is still unexplained. The authors argue that when uncertainty is high, expected arbitrage gains become uncertain, investors hold back, and the link between interest gaps and exchange rates blurs. Their selling point is an *observable* measure that can be tested, unlike the rare-disaster story.

## 2. Methods and data

The method has three steps: build an uncertainty index, confirm UIP fails, then split the sample into calm and uncertain periods and re-estimate UIP in each.

**Data.** Monthly data from Nov 1993 to Jan 2015 for five currencies against the USD: CHF, CAD, GBP, JPY and EUR (EUR from Jul 2001). Interest rates are 3-month Euro LIBOR. The horizon is 3 months to match the survey forecasts. A robustness section adds six more currencies (AUD, SEK, DKK, NOK, NZD, ZAR) for 1997–2016.

**Step 1: the uncertainty index.** This is the paper's first contribution: the first index of *exchange-rate* uncertainty. The method is borrowed from Rossi & Sekhposyan (2015).

- Take professional forecasters' 3-month-ahead exchange-rate forecasts from Consensus Economics (about 250 forecasters, averaged).
- Compute the forecast error: what happened minus what was expected.
- Ask how unusual this error is relative to the historical distribution of errors. An error deep in the tails means the move was very hard to predict, so the environment was uncertain.
- The index runs from 0.5 (typical error, low uncertainty) to 1 (extreme error, high uncertainty).

*Context:* other well-known uncertainty measures are stock volatility (the VIX, Bloom 2009) and newspaper-based policy uncertainty (Baker, Bloom & Davis 2016). Neither is specific to exchange rates, which is why the authors build their own. Survey forecasts are used so the index doesn't depend on one particular exchange-rate model.

**Step 2: re-test UIP.** They run the standard UIP regression, where theory predicts a = 0 and b = 1:

```latex
E_t(s_{t+h}-s_t) = a + b\,(i_{t+h}-i^*_{t+h})
```

Here s is the log exchange rate and the bracket on the right is the home-minus-foreign interest gap. They then check whether a and b are stable over time using 10-year rolling windows and formal structural-break tests (QLR, Exp-W, Nyblom). They also use Rossi's (2005) tests, which stay valid even when parameters drift.

**Step 3: split by uncertainty.** This is the core test. They re-estimate UIP with separate coefficients for normal and high-uncertainty periods. "High" means the smoothed index is in its top 25%:

```latex
E_t(s_{t+h}-s_t) = a_1(1-d_t) + b_1(1-d_t)(i-i^*) + a_2 d_t + b_2 d_t (i-i^*)
```

Here d is a dummy equal to 1 in high-uncertainty months. If the story is right, b₁ (calm periods) should be near 1 and b₂ (uncertain periods) far from it. They also add the index directly as an extra regressor to see whether it helps explain the exchange-rate moves.

**Robustness checks.**

- Five other uncertainty measures, mostly global: the VIX, Jurado et al. macro uncertainty, Ludvigson et al. financial uncertainty, Baker et al. policy uncertainty, and Menkhoff et al. FX volatility.
- An index built from random-walk forecast errors (assuming "no change") instead of surveys. This lets them cover the six extra currencies.
- A zero-lower-bound sub-sample (Dec 2008–Dec 2014), to check whether monetary policy alone explains the pattern.

## 3. Key findings and magnitudes

The headline: in calm periods the UIP slope moves toward 1 and is statistically consistent with UIP. In the top-25% uncertainty periods it is far from 1, sometimes wildly so.

**Finding 1: the standard puzzle shows up (Table 2).** Over the full sample the slope is negative for CHF (−0.59, significantly below 1), CAD (−0.20) and JPY (−0.12). Only EUR (0.39) and GBP (0.38) are positive and can't be statistically distinguished from 1. *Context:* the estimates are less extreme than in older studies such as Chinn & Quayyum (2013), because this sample skips the 1970s–80s, when UIP violations were largest.

**Finding 2: the coefficients are unstable.** Every stability test rejects at p ≈ 0 for all five currencies. In rolling windows the EUR slope runs from about 0 to almost 4, and the CHF and GBP slopes swing from negative to large and positive. Tests that allow for this drift still reject UIP, mainly because the slope isn't 1.

**Finding 3: the core result, UIP by uncertainty state (Table 5).** These are the slope (b) estimates:

| Currency vs USD | Full sample | Calm periods (b₁) | High uncertainty (b₂) |
| --- | --- | --- | --- |
| CHF | −0.59 | 0.47 | −9.39 |
| JPY | −0.12 | 0.74 | −0.33 |
| CAD | −0.20 | 1.63 | −0.11 |
| EUR | 0.39 | 1.92 | 3.45 |
| GBP | 0.38 | 0.33 | 6.95 |

Theory says b = 1. In calm periods no currency's slope is significantly different from 1. In high-uncertainty periods slopes are negative (CHF, JPY, CAD) or far above 1 (EUR, GBP). Calm-period estimates are also more precise.

*Context: how to read the table.* A slope below 1, especially a negative one, means high-yield currencies didn't fall as much as UIP predicts, or even rose. That's the carry-trade profit. A slope far above 1 means they fell by far more than the interest gap, which is what happens in a carry-trade crash.

**Finding 4: uncertainty itself helps explain exchange rates.** Added as a regressor, the uncertainty index is significant for all five currencies (p ≈ 0).

**Finding 5: the risk premium only lines up with the interest gap in uncertain times.** The risk premium here is the excess return on holding the foreign currency. It is correlated with the interest gap in high-uncertainty periods (significantly for CHF and JPY) and never significantly so in calm periods.

**Finding 6: robustness.**

- **Other uncertainty measures:** with the VIX and the Jurado et al. and Ludvigson et al. indices, the calm-period slope moves toward 1 for all countries. US policy uncertainty fails for Japan.
- **Global vs country-specific:** the authors' bilateral, country-specific index works better than a purely global one (the common factor across currencies). Both global and local uncertainty matter.
- **Monetary policy alone doesn't explain it:** during the zero lower bound, UIP moved closer to holding for CHF and EUR but not for CAD, JPY or GBP.
- **Random-walk-based index:** it gives the same pattern for the main five. For the extra six currencies, the calm-period slope is closer to 1 for all except Norway. The puzzle is resolved for AUD, SEK and DKK, but not fully for ZAR, NZD and NOK, which are commodity currencies.

## 4. Interpretation

The authors' reading is that UIP isn't simply wrong. It holds in normal times and breaks in turbulent ones, and the average over both looks like a failure. This explains both puzzles at once.

- **Puzzle 1, UIP fails:** a full-sample regression mixes calm periods (slope about 1) with uncertain ones (slope far from 1). The average lands somewhere meaningless, often near 0 or negative.
- **Puzzle 2, the coefficients drift:** each rolling window contains a different mix of calm and uncertain months, so the estimated slope moves with it. CHF, for example, has its most negative slopes at the start of the sample, when uncertainty was highest. GBP and CAD come closest to 1 around 2005–08, when uncertainty was lowest.

**The economic mechanism.** When uncertainty is high, the expected gain from exploiting an interest gap becomes very uncertain. Investors postpone or scale back their positions, so the arbitrage that should enforce UIP doesn't happen. *Context:* think of the carry trade in 2008. Investors piled into high-yield currencies in calm times, then the unwind caused crashes far bigger than the interest gap, which matches the slopes far above 1 during uncertain periods.

**How it fits the risk-premium view.** The paper doesn't replace the risk-premium explanation; it gives it an observable driver. A rare disaster, or even a feared disaster that never happens, makes the forecast error large, which pushes the index up. So the index can be read as an empirical proxy for the Farhi & Gabaix (2016) mechanism, which had only been supported by calibrated models before. The finding that the risk premium is linked to the interest gap only in uncertain times supports this.

**So what? (my reading; the paper doesn't spell these out)**

- **For models:** UIP is usable as a building block in normal times, but models need a regime or uncertainty dimension.
- **For investors:** carry-trade returns, which are the UIP failure, are concentrated in uncertain periods. Uncertainty is exactly when the strategy's risk shows up.
- **For policymakers:** interest-rate differentials transmit predictably to exchange rates only when uncertainty is low.

## 5. Main limitations

The pattern is convincing, but it's weaker evidence of *causation* than the paper's framing suggests. The first three points are my critique; the rest are limits of scope.

**My critique:**

1. **The index is partly built from the outcome.** Uncertainty is measured with the *realised* forecast error at t+h, which comes from the same exchange-rate move the regression explains. Months with big, surprising moves are labelled "high uncertainty" partly by construction, so the link between uncertainty and UIP failure is partly mechanical. The 10-year smoothing reduces this but doesn't remove it. It also means the index isn't known in real time, so an investor couldn't trade on it.
2. **"Not rejected" doesn't mean "confirmed".** Calm-period confidence intervals are wide: CHF runs from −0.27 to 1.21 and GBP from −0.49 to 1.15. They include 1, but often 0 as well, so UIP "holding" is mostly a failure to reject. The authors also admit (fn. 16) that high-uncertainty intervals are so wide they often include 1 too.
3. **The threshold is arbitrary.** "High uncertainty" is the top 25% of a smoothed index. There is no theory for that cut-off, and the results may depend on it.

**Scope limits (the authors flag 5 and 6 themselves):**

4. **Small, narrow sample.** Five advanced-economy currencies against the USD over about 20 years. Survey data limits coverage, and the euro only starts in 2001. For CHF, GBP and EUR the index sits in a few long regimes, so the "high uncertainty" observations come from a handful of episodes.
5. **Mixed evidence beyond the core five.** Commodity currencies (NZD, ZAR, NOK) aren't fully fixed, since commodity prices are left out of the model, and US policy uncertainty fails for Japan.
6. **Short horizon only.** The paper tests 3-month UIP; whether this holds at longer horizons is left for future work.
7. **No structural model.** It's a reduced-form, correlational result. The "investors postpone decisions" mechanism is a conjecture, not something the data tests directly.

## Must-know facts

- UIP regression: theory says slope b = 1 and constant a = 0. The puzzle is that b is usually below 1, often negative, and unstable.
- First *exchange-rate* uncertainty index, built from how surprising survey (Consensus Economics) forecast errors are (Rossi & Sekhposyan, 2015 method). It runs from 0.5 (low) to 1 (high).
- Five currencies vs USD (CHF, CAD, GBP, JPY, EUR), monthly, 1993–2015, 3-month horizon.
- High uncertainty means the top 25% of the smoothed index.
- Calm periods: slopes are close to 1 and none is significantly different from 1. Uncertain periods: CHF −9.4, GBP 7.0.
- Uncertainty also explains why the coefficients drift over time.
- It is consistent with the risk-premium and rare-disaster story (Farhi & Gabaix, 2016), and gives it an observable proxy.
- It's not just monetary policy: the zero-lower-bound period helps only for CHF and EUR.

## Likely exam questions

1. **What is the UIP puzzle and how do Ismailov & Rossi explain it?**
   - UIP says the interest gap predicts depreciation one-for-one (b = 1); estimates are near 0 or negative.
   - Their explanation: UIP holds when uncertainty is low and fails when it's high, and the full-sample average blends the two.
2. **How is their uncertainty index built, and why use survey forecasts?**
   - Realised forecast error compared with its historical distribution; the further into the tails, the more uncertain.
   - Surveys use all available information and don't depend on a specific model. The downside is that surveys exist for only a few currencies.
3. **Why are UIP coefficients unstable over time?**
   - Rolling windows contain different mixes of calm and uncertain periods.
4. **How does the paper relate to risk-premium explanations?**
   - Complementary: disasters, real or feared, raise the index, so it's an observable proxy for Farhi & Gabaix. The risk premium is tied to the interest gap only in uncertain periods.
5. **Critically evaluate the paper.**
   - The index uses realised errors, so it's partly mechanical and not available in real time.
   - Wide confidence intervals mean "UIP holds" is really a failure to reject.
   - The 25% threshold is arbitrary, the sample is small, and commodity currencies aren't explained.
