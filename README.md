# Trading Benchmarks for AI, Compared

How do you know whether an AI can trade? You need a fair test. This page compares the main public benchmarks in plain words: what each one tests, what it found, and what it leaves out.

> **On iPhone?** Search **Charlie AI** in the App Store, or [open it here](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-benchmark&mt=8). Charlie is our AI app that puts investing first.

## The short answer

| Benchmark | How it tests | What the authors found |
|---|---|---|
| [StockBench](https://arxiv.org/abs/2510.02209) ([code](https://github.com/ChenYXxxx/stockbench)) | Daily buy, sell or hold decisions over several months, on 20 large US stocks, using recent data | Most models struggled to beat buy-and-hold |
| [LiveTradeBench](https://arxiv.org/abs/2511.03628) | 50 days of live markets, 21 models, US stocks and Polymarket | A high chatbot ranking did not mean better trading |
| [FINSABER](https://arxiv.org/abs/2505.07078) ([code](https://github.com/waylonli/FINSABER)) | Two decades of past data, more than 100 stocks | Advantages reported earlier shrank a lot in longer, wider tests |
| [FinBen](https://arxiv.org/abs/2402.12659) ([code](https://github.com/The-FinAI/FinBen)) | 36 datasets and 24 financial tasks, including stock trading | Models were good at pulling out facts, weaker at forecasting |

**What they have in common:** knowing a lot about finance is not the same as making good decisions with money.

## Past data or live markets?

| | Past data | Live markets |
|---|---|---|
| Speed | Years of results in a day | One day at a time |
| Can cover a crash | Yes | Only if one happens |
| AI may already know the answer | Yes, a real danger | No |
| Easy to repeat | Yes | No |

A strong claim should survive both.

## What to measure

- **Total return, next to buy-and-hold.** Without the comparison, a return means little.
- **Biggest drop.** Could you have sat through it?
- **Return for the risk taken,** such as the Sharpe or Sortino ratio.
- **Costs.** Fees, spreads and slippage.
- **Consistency.** Run it several times. Do the answers agree?
- **Reasons.** Can a person read why it acted?

## Five ways a benchmark can fool you

1. **Leaks.** The model saw the future during training.
2. **Survivors only.** Companies that failed were left out.
3. **A lucky window.** The test covers one good season.
4. **Many tries, one shown.** Only the best run was published.
5. **No simple rival.** It was never compared with an index.

## Trading is not the only test

These benchmarks mostly ask whether an AI can time or size trades. A different question is whether it can judge a **business**. We test that in public, with dated scores, in [investing-benchmark](https://github.com/tradingtransformer/investing-benchmark).

**Read next:** [AI stock pickers: what they can and can't do](https://www.tradingtransformer.com/blog/ai-stock-pickers.html) · [Trading agents explained](https://github.com/tradingtransformer/trading-agents-guide)

## Try Charlie on your iPhone

Search for **Charlie AI** in the App Store, or open it here:

**[Get Charlie AI on the App Store](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-benchmark&mt=8)**

Then ask about a company you already know. You'll see how it makes money, what could go wrong, and whether the price makes sense. No sign-in needed.

## Who wrote this

We are TradingTransformer Technologies. It began with an idea in New York City in 2019, and we started by scaling transformers on trading. Now we are scaling RSI (recursive self-improvement, AI that helps improve itself) on trading and investing. To us, they are two sides of the same coin: trading is about the price, investing is about the business, and good decisions need both.

We make [Charlie](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-benchmark&mt=8), an iPhone AI app that puts investing first. You ask about a company, and Charlie gives you the case for it, the case against it, and a score out of 100 with the reasons. So we have a side, and we have tried to be fair to everyone else on this page. Nobody paid to be here.

Found a mistake, or a project we should add? Please open an issue.

*For education, not financial advice. Investing involves risk, and AI can make mistakes.*

**More from us:** [Vibe trading](https://github.com/tradingtransformer/vibe-trading-guide) · [Trading agents](https://github.com/tradingtransformer/trading-agents-guide) · [Value investing agents](https://github.com/tradingtransformer/value-investing-agents) · [Investing benchmark](https://github.com/tradingtransformer/investing-benchmark) · [AI stocks 2027](https://github.com/tradingtransformer/ai-stocks-2027) · [Cybersecurity stocks 2027](https://github.com/tradingtransformer/cybersecurity-stocks-2027) · [Our blog](https://www.tradingtransformer.com/blog/)
