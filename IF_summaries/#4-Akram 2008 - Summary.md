# IF #4 – Akram (2008): Article Summary

**Akram, Q.F., Rime, D. & Sarno, L. (2008). "Arbitrage in the foreign exchange market: Turning on the microscope." *Journal of International Economics*, 76, 237–253.**

**TL;DR:** Using tick-by-tick Reuters quotes for 2004, the authors find that covered interest parity (CIP) holds *on average*, but thousands of tiny, short-lived arbitrage opportunities appear. They last from about 30 seconds to a few minutes, long enough to trade but too short to show up in daily data. This is evidence for the Grossman–Stiglitz idea that markets are efficient *because* fleeting arbitrage keeps traders watching.

## 1. Motivation: why the study was done

The paper asks a basic question: does riskless arbitrage *ever* exist in the world's most liquid market? Earlier studies said no, but their data were too coarse to see opportunities that might last only seconds.

**Context: CIP as the test case.** CIP says that borrowing in one currency, converting, lending in another, and locking in the exchange back with a forward contract should earn exactly zero. There's no currency risk, so any profit would be free money. Once bid-ask spreads are included there are two no-arbitrage conditions, one for each direction. Borrowing costs the *ask* rate, lending earns the *bid*, and you buy currency at the ask and sell at the bid.

```latex
(1+r_d^a) \ge \frac{F^b}{S^a}(1+r_f^b)
```

This is one of the two conditions: borrowing at home and investing abroad must not pay. The other runs in reverse.

**Context: the Grossman–Stiglitz "arbitrage paradox" (1976, 1980).** If markets never offered arbitrage, nobody would pay traders to watch for it. But if nobody watches, opportunities would appear. The proposed resolution is that *very short-lived* opportunities do appear, traders grab them, and that's what keeps prices arbitrage-free on average. The paper tests whether this is visible in data.

**Why previous research couldn't answer it.**

- **Taylor (1987)**, the landmark study, phoned London brokers every 10 minutes over 3 days in 1985 and found zero profitable CIP deviations. But 3 days is a tiny sample, quotes weren't truly simultaneous, and 10-minute snapshots can't capture opportunities lasting seconds.
- Most other work uses daily or lower-frequency data, where short-lived gaps are invisible.
- Electronic trading platforms (from the 1990s) changed how the market works and made real-time data available, so a fresh test was both needed and finally possible.

## 2. Methods and data

This is a measurement paper. The authors build the cleanest possible dataset, compute the CIP deviation at every tick, and then describe how often, how big and how long the profitable ones are.

**Data.** Tick quotes from the Reuters trading system, bought on special order, from 13 Feb to 30 Sep 2004. It was the longest, highest-frequency dataset used for FX arbitrage at the time.

- **Instruments:** spot, FX swaps and euro-currency deposit rates, with bid and ask for each.
- **Currencies:** EUR/USD, GBP/USD and USD/JPY.
- **Maturities:** 1, 3, 6 and 12 months.
- **Firm vs indicative:** spot quotes are *firm*, meaning tradable on Reuters' electronic broker. Swap and deposit quotes are *indicative*, because those trade bilaterally by phone and direct dealing, so firm quotes don't exist in data.
- **Cleaning:** only 07:00–18:00 GMT on 151 active trading days (weekends, holidays and thin days dropped), to avoid stale quotes. All quotes are synchronised to the second.
- **Size:** about 2.0m deviations for EUR, 2.5m for GBP and 0.8m for JPY. JPY has fewer because Japanese hours are excluded and yen mainly trades on a rival platform, EBS.

**What counts as an arbitrage opportunity.**

- **Deviation:** quoted swap points minus the swap points implied by CIP from the spot and deposit quotes. It's measured in pips, the smallest price increment, e.g. 0.0001 USD per EUR.
- **Realistic costs:** all prices use the side a trader would actually face (ask to buy or borrow, bid to sell or lend), plus real day-count and settlement conventions (360 vs 365 days, holidays, value dates).
- **Profitable:** a deviation above 0.1 pip, enough to cover brokerage and settlement fees for a standard $10m deal.
- **Cluster:** two or more profitable deviations in a row. Its length is the opportunity's *duration*.

*Context:* doing all this by hand-coding market conventions is the paper's main contribution. Small errors in day counts or bid/ask sides can create fake arbitrage or hide real arbitrage.

**Analyses.**

1. **Frequency and size:** how many deviations are profitable, and by how many pips.
2. **Duration:** how long clusters last.
3. **Economic significance:** whether the market is deep enough to trade. They count limit orders in the spot order book within the price band where arbitrage stays profitable.
4. **Robustness and extra checks:**
   - A strict "fresh quotes only" filter: a quote counts as stale if it hasn't changed in the last 2 minutes and won't change in the next 2.
   - Whether any one instrument is priced *from* the CIP formula.
   - Day-of-week and hour-of-day patterns.
   - An OLS regression of the share, size and duration of opportunities on market pace (seconds between quotes) and volatility uncertainty (the max–min implied volatility range).

## 3. Key findings and magnitudes

The headline: CIP arbitrage loses money on average, but thousands of genuine profitable opportunities appear. They are rare as a share of all ticks, worth up to about 15 pips, and they last from tens of seconds to a few minutes.

**Finding 1: on average, CIP arbitrage is loss-making.** The mean deviation is *negative* for every currency, maturity and direction, and statistically significant, e.g. −0.9 pips for EUR 1-month and −12.4 pips for EUR 1-year. *Context:* the authors' explanation is that dealers set quotes slightly "conservatively" so they don't get picked off if another price moves in the next few seconds. Prices sit a little inside the no-arbitrage band on average.

**Finding 2: but profitable deviations do occur.**

| Currency | Profitable deviations (count, per maturity/side) | Share of all ticks | Annualised mean profit |
| --- | --- | --- | --- |
| EUR | 73 – 30,116 | 0 – 1.5% | 2 – 5 pips |
| GBP | 4,593 – 57,523 | 0.2 – 2.4% | 3 – 12 pips |
| JPY | 491 – 4,358 | 0.1 – 0.5% | 3 – 15 pips |

- In most cases that means at least one opportunity per trading hour.
- **Size:** profits go up to about 15 pips annualised. A typical bid-ask spread is about 2 pips, so this isn't trivial, especially since it's riskless and needs no own capital.
- **No maturity pattern:** profit size doesn't rise with maturity, which contradicts Taylor's (1989) idea of a "maturity effect".
- **Market pace:** a new CIP deviation appears every 2–3 seconds for EUR and GBP and every 6–7 seconds for JPY.

**Finding 3: duration is short but tradable.**

- Average cluster duration is mostly **30 seconds to under 4 minutes**.
- Medians are shorter: under 1 minute for EUR, at most 1:43 for GBP and at most 4:34 for JPY.
- A few long outliers push the averages up, with standard deviations sometimes over 10 minutes.
- Duration tends to fall with maturity, where markets move faster.

*Context:* one Reuters deal takes about 25 seconds, and an arbitrage needs three legs (a swap and two deposits). So these windows are just long enough to act on, especially with money-market and swap desks working together.

**Finding 4: the market is deep enough to trade.** When an opportunity exists, there are on average about 3–7 spot limit orders at the best price, and about 4–13 within the band where the trade stays profitable. The spot price can move 0.1–9 pips before the opportunity disappears.

**Finding 5: robustness and extra checks.**

- **Stale quotes:** under the strict fresh-quotes filter, profitable shares stay similar at 0–3%. So at least some opportunities are genuine, not data artefacts.
- **No instrument is priced by formula:** profitable deviations show up just as often when only the swap, only the spot or only a deposit rate changes. The common belief that dealers set forwards mechanically from CIP is not supported at tick level.
- **No timing pattern:** opportunities occur on every weekday and at all hours, slightly more often early in the day and around midday, when quotes update more slowly. So they are unpredictable.
- **Pace and volatility matter (Table 10):** opportunities are more frequent, larger and longer-lasting when the market is slower (longer time between quotes) and when volatility is less stable. The share and duration results are clearly significant; the size results are mixed.

## 4. Interpretation

The authors' reading is that the FX market is efficient in the *Grossman–Stiglitz* sense, not the textbook sense. Prices aren't correct at every instant, but mispricings are found and traded away within minutes, and that process is what keeps CIP holding on average.

**Resolving the arbitrage paradox.** Short-lived opportunities are the "reward" that makes it worth paying traders to watch screens. Their trading then closes the gaps. So the existence of small arbitrage is not a sign of inefficiency; it's the mechanism *behind* efficiency.

**Why earlier studies saw nothing.** If gaps last about a minute and appear in under 2.5% of ticks, then daily, hourly or even 10-minute snapshots will almost never catch one. The authors' message is to "turn on the microscope": testing arbitrage needs tick data with exact institutional details.

**Where mispricing comes from.** No single instrument is priced from the CIP formula in real time. Spot, swap and deposit quotes are each set by different dealers, often on different platforms, so for brief moments they get out of line. It happens more when the market is slow (quotes update less often) and when volatility is unsettled (it's harder to price consistently).

**The practical takeaway the authors stress.** For macro-finance researchers using daily or lower-frequency data, it's **safe to assume CIP holds**. The violations are too brief, too small and too unpredictable to matter at that frequency.

**So what?** (my reading)

- **For market efficiency:** efficiency is a process, not a state. Liquid markets can be efficient while still producing micro-mispricings, which is the logic behind high-frequency arbitrage desks.
- **For traders:** the profits are real but need speed, good credit lines (to get the quoted prices) and coordinated desks. They're a reward for infrastructure, not a free lunch for anyone.

## 5. Main limitations

The measurement is careful, but whether these opportunities could actually be *executed* for real money is never shown. Points 1–3 are acknowledged by the authors; 4–6 are my critique.

**Acknowledged by the authors:**

1. **Indicative quotes for swaps and deposits.** Only spot quotes are tradable. Indicative quotes can go stale in busy moments and create false arbitrage signals. The fresh-quote filter helps, but it wipes out almost all the JPY data, leaving only 14–19 profitable cases at 1 year.
2. **No volume data for swaps and deposits.** Depth is measured only in the spot market, the deepest leg, which gives an upper bound. Even there, they know the *number* of limit orders but not their *size*.
3. **Execution risk.** There are three legs, and a Reuters deal takes about 25 seconds, so a full arbitrage can take over a minute. Prices may move before all three legs are done, and a dealer with a weaker credit rating might be quoted worse prices than the screen shows.

**My critique:**

4. **Short, pre-crisis sample.** Seven months of 2004 is a calm, low-spread world. Since 2008, CIP deviations have become large and persistent for months or years, not minutes. So the conclusion that it's "safe to assume CIP holds" is very much time-bound.
5. **One platform and limited hours.** Only Reuters data is used, while EUR and JPY trade mostly on EBS, and Asian trading hours are excluded. Opportunities that look open on Reuters may already be closed elsewhere.
6. **A simple regression.** The pace and volatility regression is plain OLS with pooled observations across maturities and directions. It's illustrative, and the results for size are mixed. It also shows correlation, not why slower markets cause more mispricing.

## Must-know facts

- Akram, Rime & Sarno (2008) used Reuters tick data from Feb–Sep 2004: EUR, GBP and JPY vs USD, at 1, 3, 6 and 12-month maturities, with millions of observations.
- CIP is tested with bid-ask prices; "profitable" means a deviation above 0.1 pip after fees.
- The average deviation is **negative**: arbitrage loses money on average.
- Profitable opportunities number in the thousands but are only **0–2.4% of ticks**, worth up to about **15 pips** annualised (against a typical spread of about 2 pips).
- Duration is usually **30 seconds to 4 minutes**, with medians often under 1 minute. That's long enough to trade but invisible in daily data.
- No asset (spot, swap or deposit) is priced from the CIP formula in real time.
- Opportunities are more frequent and longer-lasting in slower markets and when volatility is unstable.
- This supports the **Grossman–Stiglitz** resolution of the arbitrage paradox. With daily data, it's safe to assume CIP holds (in 2004).

## Likely exam questions

1. **What is the Grossman–Stiglitz arbitrage paradox and how does this paper address it?**
   - If arbitrage never existed, no one would monitor markets, so arbitrage would appear.
   - The paper finds brief, unpredictable opportunities that reward monitoring and get eliminated quickly, which is consistent with the resolution.
2. **Why did earlier studies (e.g. Taylor, 1987) find no CIP violations?**
   - Low-frequency, non-synchronous data and short samples. Opportunities lasting about a minute are invisible in 10-minute or daily snapshots.
3. **Describe the frequency, size and duration of CIP arbitrage found.**
   - 0–2.4% of ticks, up to about 15 pips annualised, typically 30 seconds to 4 minutes. On average the deviations are negative (loss-making).
4. **Does CIP hold, according to this paper?**
   - On average and at daily frequency, yes. At tick frequency, no: brief profitable violations occur.
5. **Critically assess the evidence.**
   - Indicative swap and deposit quotes (risk of stale quotes), no volume or size data, execution and credit risk across three legs.
   - A single platform (Reuters) and a short, pre-2008 sample that doesn't generalise to post-crisis CIP failures.
