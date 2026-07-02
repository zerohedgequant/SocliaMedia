# AHQ Risk Library — Captions (ready to paste)

Each caption is written in the same plain, hook-first voice as the slides. Copy the whole block per post. Hashtags are at the end of each — trim to ~10-15 if your platform prefers fewer.

═══════════════════════════════════════════
## CREDIT SERIES
═══════════════════════════════════════════

────────────────────────────────
### 1 · Probability of Default (PD)
────────────────────────────────
A bank lends to 1,000 people. How many won't pay it back?

It can't read minds — so it turns a gut feeling into a number. That number is the Probability of Default, and it quietly decides your interest rate, whether you're approved, and how much the bank must keep in reserve.

Think of it like a weather forecast for loans: not "you WILL default," but "4% chance you will." Swipe through for how the model learns it, the formula in plain English, and why a 0.1% error moves crores. →

No jargon. Just the idea, properly explained.

#creditrisk #probabilityofdefault #riskmanagement #banking #lending #quantfinance #fintech #financialmodelling #datascience #machinelearning #riskanalytics #creditscoring #finance #explained #alphahedgequant

────────────────────────────────
### 2 · Loss Given Default (LGD)
────────────────────────────────
Someone defaults on a ₹10 lakh loan. Do you lose ₹10 lakh?

Almost never. There's usually collateral — a house, a car, inventory — the bank can sell to claw back part of it. The slice you DON'T recover is Loss Given Default.

Here's what trips people up: PD and LGD are different questions. PD asks IF you'll default. LGD asks, if you do, HOW BAD it is. A loan can be likely to default but barely lose anything — or rarely default and lose everything when it does.

Swipe for what drives recovery, the formula decoded, and the surprising reason LGD is "lumpy," not average. →

#creditrisk #lossgivendefault #LGD #riskmanagement #banking #collateral #lending #quantfinance #financialmodelling #basel #creditmodelling #finance #riskanalytics #explained #alphahedgequant

────────────────────────────────
### 3 · Exposure at Default (EAD)
────────────────────────────────
You have a ₹5 lakh credit card limit. You owe ₹1 lakh today. If you default in 6 months — will you still owe just ₹1 lakh?

Almost certainly not. People in trouble draw down every rupee they can right before they default. How much you'll actually owe AT default is the Exposure — and for anything with a limit, it's sneaky to predict.

The borrower controls the tap, not the bank. The riskiest customers use the most credit, at the worst possible moment. Swipe for the CCF trick that estimates it, and why getting this wrong throws off every loss number downstream. →

#creditrisk #exposureatdefault #EAD #riskmanagement #banking #creditcards #lending #quantfinance #basel #financialmodelling #creditmodelling #finance #riskanalytics #explained #alphahedgequant

────────────────────────────────
### 4 · Expected Loss (PD × LGD × EAD)
────────────────────────────────
How does a bank price the risk that a loan goes bad?

It can't predict any single default. But across thousands of loans, it can budget for the average loss — and that budget has a name: Expected Loss.

It's just three ideas you already know, multiplied: How likely is default (PD)? How bad if it happens (LGD)? On how much money (EAD)? A ₹10 lakh loan at 4% × 50% × ₹10L = ₹20,000 expected loss. Tiny per loan — but across a whole book, it's the bank's entire risk budget.

The twist: expected loss isn't the scary part. The surprise on top is. Swipe to see why. →

#creditrisk #expectedloss #riskmanagement #banking #PD #LGD #EAD #quantfinance #basel #financialmodelling #creditmodelling #finance #riskanalytics #explained #alphahedgequant

────────────────────────────────
### 5 · Credit Scorecards
────────────────────────────────
A bank rejects your loan. By law, it has to tell you exactly why.

That single rule rules out black-box AI for a lot of lending. The bank needs a model so transparent it can point to the precise reason — and that's a credit scorecard.

It works like a points system: each fact about you adds or subtracts points (+40 here, −20 there), and the total maps to a default probability. Every point is traceable. Swipe for the clever "binning" trick, Weight-of-Evidence explained simply, and why regulators prefer explainable over slightly-more-accurate. →

#creditrisk #creditscorecard #scorecard #riskmanagement #banking #lending #WOE #quantfinance #financialmodelling #creditscoring #machinelearning #finance #riskanalytics #explained #alphahedgequant

────────────────────────────────
### 6 · Rating Migration
────────────────────────────────
A company is rated 'A' today. Where will it be next year?

Credit ratings aren't frozen. Companies get upgraded, downgraded, or default — and a 10-year bond can drift from safe to shaky long before it ever misses a payment. Tracking those moves is rating migration.

The whole idea fits in one table: given your rating now, what's the chance of each rating a year later? Want two years? Multiply the table by itself. Swipe for the migration matrix visualised, the math in plain English, and why this drives the price of every long-dated bond. →

#creditrisk #ratingmigration #creditrating #bonds #riskmanagement #banking #IFRS9 #quantfinance #financialmodelling #fixedincome #creditmodelling #finance #riskanalytics #explained #alphahedgequant

═══════════════════════════════════════════
## MARKET SERIES
═══════════════════════════════════════════

────────────────────────────────
### 7 · Value at Risk (VaR)
────────────────────────────────
You run a trading desk. The CEO asks: "How much can we lose?" — "It depends" won't fly.

You need one honest number, in rupees, that sums up the risk of a thousand positions. That number is Value at Risk: "₹1 crore max loss, 99% of days." A speed limit for losses.

Three ways to find it — replay history, assume a bell curve, or simulate thousands of futures. But VaR has a famous blind spot that nearly broke the system in 2008. Swipe to see it, and why regulators eventually replaced it. →

#marketrisk #valueatrisk #VaR #riskmanagement #trading #quantfinance #investing #financialmarkets #riskanalytics #portfoliomanagement #finance #hedgefund #derivatives #explained #alphahedgequant

────────────────────────────────
### 8 · Expected Shortfall (ES)
────────────────────────────────
You measured your risk. So why did you still blow up?

A bank says "we're 97.5% sure we won't lose more than ₹1 crore tomorrow." Sounds safe. But it hides the one question that actually bankrupts people: on the bad days — how bad is it, actually?

Think like an insurer. VaR asks "how often will the house burn?" Expected Shortfall asks "when it burns, how much do we pay?" Take your 5 worst days: VaR looks at the gentlest one. ES averages all five. VaR says ₹2. ES says ₹9. That gap is the risk you couldn't see — and it's why every bank switched after 2008.

Swipe for the whole idea in 8 slides, no jargon. →

#marketrisk #expectedshortfall #CVaR #valueatrisk #riskmanagement #trading #quantfinance #basel #FRTB #riskanalytics #portfoliomanagement #finance #derivatives #explained #alphahedgequant

────────────────────────────────
### 9 · Stressed VaR
────────────────────────────────
Your risk model trained on calm markets. Then 2008 hit.

A risk model built only on recent quiet data thinks the world is safe — right up until it isn't. It's calmest exactly when danger is building. That's the trap Stressed VaR was invented to kill.

Same math, different memory: it deliberately feeds the model a past crisis year, so your capital buffers stay robust even when markets feel sleepy. It roughly doubled trading-book capital after the crisis — an expensive lesson, made permanent. Swipe for why "calm" is dangerous, and how the crisis window is chosen. →

#marketrisk #stressedvar #valueatrisk #riskmanagement #trading #quantfinance #basel #2008 #riskanalytics #stresstesting #finance #banking #portfoliomanagement #explained #alphahedgequant

────────────────────────────────
### 10 · The Greeks
────────────────────────────────
You own an option. The stock moves ₹1. How much do you make?

It depends — on the price, the time left, how jumpy the stock is. One option reacts to several forces at once, so traders split that risk into gauges, like a car's dashboard. Those gauges are the Greeks.

Delta = direction. Gamma = how fast direction changes. Theta = time bleeding away. Vega = sensitivity to volatility. Pros don't watch the option price — they watch the Greeks and hedge the risks they don't want. You can be dead right on direction and still lose if you ignored the rest. Swipe for each one, pictured. →

#marketrisk #optionsgreeks #options #delta #gamma #theta #vega #optionstrading #quantfinance #derivatives #riskmanagement #trading #finance #explained #alphahedgequant

────────────────────────────────
### 11 · Volatility Models (GARCH)
────────────────────────────────
Markets are calm for months. Then chaos — for weeks. Why?

Because risk isn't constant. Wild days cluster together; so do quiet ones. A model that assumes steady risk gets blindsided every single time. Volatility models exist to capture that rhythm.

GARCH's insight is simple: today's volatility depends on yesterday's shock AND yesterday's volatility. Calm breeds calm; chaos breeds chaos — just like weather has seasons. It quietly powers option prices, position sizing, and better risk numbers. Swipe for the fingerprint of real markets, the formula in plain English, and the honest limits. →

#marketrisk #volatility #GARCH #riskmanagement #trading #quantfinance #optionstrading #timeseries #econometrics #riskanalytics #finance #derivatives #volatilitytrading #explained #alphahedgequant

────────────────────────────────
### 12 · VaR Backtesting
────────────────────────────────
Your model says "₹1 crore max loss, 99% of the time." Is it actually true?

A risk model is a promise about the future. Left unchecked, it's just a hopeful guess. Backtesting is how you grade it against what really happened — like checking a weather forecaster who says "10% chance of rain" every day.

A 99% VaR should be broken about 1 day in 100. Count the real breaches over a year. Too many? Regulators literally make you hold more capital — green, yellow, red, like traffic lights. The twist: too FEW breaches is suspicious too. Swipe for how the test works. →

#marketrisk #backtesting #valueatrisk #riskmanagement #trading #quantfinance #modelvalidation #basel #riskanalytics #finance #banking #portfoliomanagement #datascience #explained #alphahedgequant

═══════════════════════════════════════════
## REUSABLE BITS
═══════════════════════════════════════════

**Short hook variants** (if you want a punchy first line for Reels covers or alt text):
- PD: "Turning a gut feeling into a number."
- LGD: "Default ≠ losing everything."
- EAD: "People max out right before they default."
- Expected Loss: "The bank's risk budget, in one line."
- Scorecards: "Why your loan rejection comes with a reason."
- Migration: "Ratings move. Here's the map."
- VaR: "One number for 'how much can we lose?'"
- ES: "97.5% safe — and still bankrupt."
- Stressed VaR: "Calm markets are a trap."
- Greeks: "An option's dashboard."
- GARCH: "Why markets have seasons."
- Backtesting: "Holding the model accountable."

**Pinned-comment CTA** (paste as the first comment on any post):
Building AlphaHedgeQuant — risk and quant, explained without the jargon. Follow @alphahedgequant for the full series. Which model should I break down next?

**Hashtag core** (always-safe base set if you want to keep it tight):
#quantfinance #riskmanagement #finance #trading #explained #alphahedgequant
