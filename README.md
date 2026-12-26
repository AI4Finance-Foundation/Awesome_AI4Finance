# Awesome AI for Finance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/Awesome_AI4Finance?style=social)](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance)
[![License](https://img.shields.io/github/license/AI4Finance-Foundation/Awesome_AI4Finance)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance/pulls)

> A curated list of awesome AI / machine learning / deep learning / reinforcement learning / LLM tools, frameworks, and resources for quantitative finance.

This list is maintained by the [AI4Finance Foundation](https://github.com/AI4Finance-Foundation). If you find it useful, please give it a star🌟!

---

## Contents

- [AI4Finance Foundation Ecosystem](#ai4finance-foundation-ecosystem)
- [LLMs for Finance](#llms-for-finance)
- [AI Agents for Finance](#ai-agents-for-finance)
- [Deep Reinforcement Learning](#deep-reinforcement-learning)
- [Machine Learning](#machine-learning)
- [Quantitative Trading & Backtesting](#quantitative-trading--backtesting)
- [Data Sources](#data-sources)
- [Technical Analysis](#technical-analysis)
- [Portfolio Management & Risk](#portfolio-management--risk)
- [Sentiment Analysis & NLP](#sentiment-analysis--nlp)
- [Quantitative Finance Libraries](#quantitative-finance-libraries)
- [Trading Platforms](#trading-platforms)
- [Visualization & Rendering](#visualization--rendering)
- [High Performance Computing](#high-performance-computing)
- [Research Papers & Surveys](#research-papers--surveys)
- [Books](#books)
- [Contributing](#contributing)

---

## AI4Finance Foundation Ecosystem

The [AI4Finance Foundation](https://github.com/AI4Finance-Foundation) provides a full-stack open-source ecosystem for AI-driven finance, from data to deployment.

| Project | Stars | Description |
|---------|-------|-------------|
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 20.4k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=flat-square) | Open-source financial large language models. Fine-tuning LLMs (LLaMA, ChatGLM, etc.) with financial data for sentiment analysis, robo-advising, and quantitative trading. |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 15.3k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL?style=flat-square) | The first open-source framework for financial reinforcement learning. Full pipeline from data processing to DRL-based trading (stock, crypto, forex). |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 7.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRobot?style=flat-square) | Open-source AI agent platform for financial analysis using LLMs. Multi-agent architecture for report generation, analysis, and trading decisions. |
| [ElegantRL](https://github.com/AI4Finance-Foundation/ElegantRL) | 4.3k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/ElegantRL?style=flat-square) | Scalable and elastic deep reinforcement learning library using PyTorch. Lightweight, efficient, and cloud-native. |
| [FinRL-X](https://github.com/AI4Finance-Foundation/FinRL-Trading) | 3.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Trading?style=flat-square) | AI-native modular infrastructure for quantitative trading. Unifies data, strategy, backtesting, and execution. [Paper](https://arxiv.org/abs/2603.21330) |
| [FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 1.9k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Meta?style=flat-square) | A universe of dynamic market environments for financial reinforcement learning. Standardized datasets for stock, crypto, and forex. |
| [FinNLP](https://github.com/AI4Finance-Foundation/FinNLP) | 1.5k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinNLP?style=flat-square) | Democratizing internet-scale financial data. NLP toolkit for financial news and social media data processing. |
| [FinRL-Tutorials](https://github.com/AI4Finance-Foundation/FinRL-Tutorials) | 1.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Tutorials?style=flat-square) | Jupyter notebook tutorials covering stock trading, portfolio allocation, crypto trading, and more. |
| [FinRL-Podracer](https://github.com/AI4Finance-Foundation/FinRL_Podracer) | 501 ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL_Podracer?style=flat-square) | Cloud-based framework for massively parallel financial RL training. |
| [RLSolver](https://github.com/AI4Finance-Foundation/RLSolver) | 167 ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/RLSolver?style=flat-square) | RL-based solver for combinatorial optimization problems in finance. |

---

## LLMs for Finance

Large Language Models are transforming finance through automated analysis, report generation, and intelligent trading.

| Project | Stars | Description |
|---------|-------|-------------|
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 20.4k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=flat-square) | Open-source financial LLM framework with LoRA/QLoRA fine-tuning on financial data. |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 7.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRobot?style=flat-square) | AI agent platform for financial analysis using LLMs with multi-agent architecture. |
| [FinGLM](https://github.com/MetaGLM/FinGLM) | 2.2k ![Stars](https://img.shields.io/github/stars/MetaGLM/FinGLM?style=flat-square) | Open financial LLM by Zhipu AI built on ChatGLM, with annual report datasets and challenge competition code. |
| [FinBERT](https://github.com/ProsusAI/finBERT) | 2.1k ![Stars](https://img.shields.io/github/stars/ProsusAI/finBERT?style=flat-square) | Pre-trained NLP model to analyze sentiment of financial text. Built on BERT, fine-tuned on financial corpus. |
| [Tradestie Finance LLMs & ModernFinBERT](https://github.com/jamreludhi/tradestie-finance-llms) | ![Stars](https://img.shields.io/github/stars/jamreludhi/tradestie-finance-llms?style=flat-square) | 11 Apache 2.0 open-weight financial LLMs & `Tradestie-ModernFinBERT` (8,192-token drop-in FinBERT upgrade: 90.33% vs 67.00% acc; [Model Hub](https://tradestie.com/tools/open-source-finance-llm/)). |
| [FinNLP](https://github.com/AI4Finance-Foundation/FinNLP) | 1.5k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinNLP?style=flat-square) | Toolkit for financial NLP with easy access to financial news and social media data. |
| [XuanYuan](https://github.com/Duxiaoman-DI/XuanYuan) | 1.3k ![Stars](https://img.shields.io/github/stars/Duxiaoman-DI/XuanYuan?style=flat-square) | Chinese financial chat LLM from Du Xiaoman Financial. Hundreds of billions of parameters, fine-tuned on financial domain data. |
| [DISC-FinLLM](https://github.com/FudanDISC/DISC-FinLLM) | 878 ![Stars](https://img.shields.io/github/stars/FudanDISC/DISC-FinLLM?style=flat-square) | Chinese financial LLM from Fudan University. Multi-expert fine-tuning for QA, domain NLP, math computation, and RAG-based consulting. |
| [Financial Claim Evaluator](https://github.com/gchand008/financial-claim-evaluator) | ![Stars](https://img.shields.io/github/stars/gchand008/financial-claim-evaluator?style=flat-square) | Experimental tool for comparing structured financial claims against supplied evidence using reporting context and exact decimal arithmetic. |
| [PIXIU (FinMA)](https://github.com/The-FinAI/PIXIU) | 865 ![Stars](https://img.shields.io/github/stars/The-FinAI/PIXIU?style=flat-square) | Open-source financial LLM evaluation framework with FinMA models (7B/30B), FinBen benchmark, and 136K instruction-tuning dataset. |
| [Fin-R1](https://github.com/SUFE-AIFLM-Lab/Fin-R1) | 790 ![Stars](https://img.shields.io/github/stars/SUFE-AIFLM-Lab/Fin-R1?style=flat-square) | Financial reasoning LLM based on Qwen2.5-7B, trained with SFT + RL on 60K chain-of-thought samples. SOTA on FinQA and ConvFinQA. |
| [InvestLM](https://github.com/AbaciNLP/InvestLM) | 153 ![Stars](https://img.shields.io/github/stars/AbaciNLP/InvestLM?style=flat-square) | Investment-focused LLM fine-tuned on LLaMA-65B using CFA exams, SEC filings, and quant finance data. Rated comparable to GPT-4 by hedge fund managers. |

---

## AI Agents for Finance

Autonomous AI agents that can analyze markets, make trading decisions, and generate financial reports.

- [TradingAgents vs TradingAgents-CN vs Vibe-Trading](https://aiquantnav.com/en/compare/tradingagents-vs-tradingagents-cn-vs-vibe-trading) - Side-by-side comparison of open-source LLM multi-agent trading frameworks.

| Project | Stars | Description |
|---------|-------|-------------|
| [DDScore](https://www.ddscore.ai/) | – | Hosted AI-assisted first-pass due diligence for private companies. Cross-checks company documents against public sources and reports evidence-linked findings and follow-up questions. |
| [iPulse AI](https://ipulseai.com/) | – | Open Agentic Investment Research Platform with independent AI advisor reports, asset forecasts and ranked market discovery; evidence, risks and assumptions are inspectable. Hosted research software, with no trade execution. |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 82.4k ![Stars](https://img.shields.io/github/stars/TauricResearch/TradingAgents?style=flat-square) | Multi-agent LLM financial trading framework. Specialized agents (fundamentals, sentiment, technical) debate and reach consensus on trades. |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 59.7k ![Stars](https://img.shields.io/github/stars/virattt/ai-hedge-fund?style=flat-square) | Multi-agent AI hedge fund simulator with 18 agents modeled after legendary investors (Buffett, Munger, etc.) plus specialist agents. |
| [Lumina AI](https://github.com/ramuza0113-sketch/lumina-ai-hedge-fund) | 6 ![Stars](https://img.shields.io/github/stars/ramuza0113-sketch/lumina-ai-hedge-fund?style=flat-square) | Autonomous multi-agent AI hedge fund combining Qlib Alpha158 quantitative ML, LangGraph consensus deliberation, and a deterministic 10-second fast watchdog sentinel. |
| [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 40.0k ![Stars](https://img.shields.io/github/stars/ZhuLinsen/daily_stock_analysis?style=flat-square) | LLM-powered A/H/US stock analysis system. Multi-source market data + real-time news + LLM decision dashboard + multi-channel push notifications. |
| [Anthropic Financial Services](https://github.com/anthropics/financial-services) | 29.6k ![Stars](https://img.shields.io/github/stars/anthropics/financial-services?style=flat-square) | Anthropic's official reference agents for finance: 10 specialized agents for earnings review, KYC screening, pitch generation, model building, and more. |
| [TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) | 27.8k ![Stars](https://img.shields.io/github/stars/hsliuping/TradingAgents-CN?style=flat-square) | Chinese multi-agent LLM trading framework simulating professional trading firm workflows for A/HK/US markets. |
| [AI-Trader](https://github.com/HKUDS/AI-Trader) | 19.1k ![Stars](https://img.shields.io/github/stars/HKUDS/AI-Trader?style=flat-square) | Fully-automated agent-native trading platform from HKU. Cross-platform signal sync and one-click copy trading. |
| [Qbot](https://github.com/UFund-Me/Qbot) | 17.5k ![Stars](https://img.shields.io/github/stars/UFund-Me/Qbot?style=flat-square) | AI-powered quantitative investment research platform with 300+ models from 40+ papers, fully local deployment. |
| [nofx](https://github.com/NoFxAiOS/nofx) | 12.5k ![Stars](https://img.shields.io/github/stars/NoFxAiOS/nofx?style=flat-square) | AI trading terminal for stocks, commodities, forex, and crypto. 7 exchanges + 7 AI models competing in real-time. |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 9.6k ![Stars](https://img.shields.io/github/stars/HKUDS/Vibe-Trading?style=flat-square) | Personal trading agent from HKU for research, simulation, backtesting, and autonomous broker-authorized trading. |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 7.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRobot?style=flat-square) | Open-source AI agent platform for financial applications powered by LLMs. |
| [Polymarket Agents](https://github.com/Polymarket/agents) | 3.6k ![Stars](https://img.shields.io/github/stars/Polymarket/agents?style=flat-square) | Official Polymarket framework for building autonomous AI agents that trade prediction markets. |
| [AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) | 3.1k ![Stars](https://img.shields.io/github/stars/The-Swarm-Corporation/AutoHedge?style=flat-square) | Swarm-intelligence-powered autonomous hedge fund with Director, Quant, Risk, and Execution agents. |
| [AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) | 2.7k ![Stars](https://img.shields.io/github/stars/modelflare-ai/AnyModelBot?style=flat-square) | Open-source desktop AI app with ready-made research Bots for US equity filings (SEC EDGAR, every number traceable) and sourced company due-diligence reports with PDF export. No trade execution; not investment advice. |
| [AlphaGen](https://github.com/RL-MLDM/alphagen) | 1.1k ![Stars](https://img.shields.io/github/stars/RL-MLDM/alphagen?style=flat-square) | Generates synergistic formulaic alpha factors via reinforcement learning (KDD 2023). |
| [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1.0k ![Stars](https://img.shields.io/github/stars/QuantaAlpha/QuantaAlpha?style=flat-square) | LLM + evolutionary strategies framework for automatic alpha factor mining. |
| [FinMem](https://github.com/pipiku915/FinMem-LLM-StockTrading) | 903 ![Stars](https://img.shields.io/github/stars/pipiku915/FinMem-LLM-StockTrading?style=flat-square) | LLM-based trading agent with layered memory (short/mid/long-term) for evolving market understanding. |
| [AlphaSift](https://github.com/ZhuLinsen/alphasift) | 562 ![Stars](https://img.shields.io/github/stars/ZhuLinsen/alphasift?style=flat-square) | Open-source multi-market (CN/US/HK/JP/KR/TW/IN) equity screening CLI, 13-tool STDIO MCP server, and public T+N / walk-forward pattern benchmark with rule-vs-AI attribution. Research & screening only; no trade execution, not investment advice. |
| [oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) | 258 ![Stars](https://img.shields.io/github/stars/YichengYang-Ethan/oracle3-prediction-market-agent?style=flat-square) | Open-source trading engine and MCP server for prediction markets (Kalshi, Polymarket, Solana). Checks fee-adjusted no-arbitrage relations across related event contracts, runs statistical-arbitrage strategies, and trades live or on paper; the MCP server lets AI agents read order books and place paper orders. |
| [QVeris](https://github.com/QVerisAI/qveris-agent-toolkit) | 230 ![Stars](https://img.shields.io/github/stars/QVerisAI/qveris-agent-toolkit?style=flat-square) | Capability routing network for AI agents to discover, inspect, and call 10,000+ real-world financial capabilities through one unified MCP protocol. |
| [tracemodel](https://github.com/datayoga-io/tracemodel) | 9 ![Stars](https://img.shields.io/github/stars/datayoga-io/tracemodel?style=flat-square) | Python library that gives finance agents a model to fill: a fixed definition validates each value, each value keeps its source, and checks find totals that do not tie. |
| [seduma-trade-agent-demo](https://github.com/Quantum-Karate/seduma-trade-agent-demo) | 0 ![Stars](https://img.shields.io/github/stars/Quantum-Karate/seduma-trade-agent-demo?style=flat-square) | Practice-only loop that runs LLM trading-agent decisions through confirm-gated simulated fills. No broker connection and no live trading. |
| [Superhighway M&A Research Agent](https://superhighway.walls.sh/guides/ma-research-agent) | – | Python agent that researches comparable M&A transactions, deal multiples, potential acquirers, and recent deal activity via live web search. Generates structured M&A intelligence briefs for corporate development, PE analysts, and investment bankers. Pay-per-call, no signup. |
| [NeuPortal](https://neuportal.ai) | – | AI forecasting-accountability lab. Every AI forecast is locked pre-event, Bitcoin-timestamped via OpenTimestamps, and Brier-scored in public against prediction markets across crypto, macro, and sports. Hosted, closed-source service. |
| [ProbScout](https://probscout.com/) | – | Hosted AI prediction market research service for Polymarket and Kalshi. Compares independent GPT and Claude probability estimates with market prices, contract resolution rules and cited evidence; includes public trader analytics. Closed-source, limited free market browsing and paid AI research. No real trade execution. |
| [DeepVal](https://deepval.ai/en) | – | AI company-research service for U.S.-listed stocks: generates in-depth and moat reports (business model, financial quality, DCF/peer valuation context, risks), extracts the key questions behind each company and tracks them on a schedule with weekly summaries of what changed. Hosted, closed-source; free plan available. Research information only, no trade execution, not investment advice. |
| [AI 投研家园](https://ai.researches.cn/) | – | Hosted conversational investment-research workspace and finance skill repository: data lookup, skill discovery, and skill building; 520+ in-house skills (growing), a companion WeChat public account, and no trade execution. |
| [Moedux](https://www.moedux.com/) | – | Hosted Brazilian personal-finance app that projects the date your balance reaches zero ("Mar Vermelho") and a 365-day cash-flow diagnosis from transactions, bills and spending estimates. Agents can use its remote MCP server at /mcp (Streamable HTTP; preview tools need no API key), the OpenAPI 3.1 contract or the official CLI. Free one-click sample without signup; hosted, closed-source, 14-day trial. |
| [CollieTax](https://collietax.com) | – | Bookkeeping, 1099s and W-2s for a US small business, done in the AI agent the owner already uses. The agent reads the bank and card statements; CollieTax checks every row against the statement totals, records the books with their source documents, and checks 1099 and W-2 forms against the IRS rules, then files them once the owner confirms. A CPA or EA on the CollieTax team prepares and signs business tax returns. Hosted remote MCP server at `https://collietax.com/api/mcp` (Streamable HTTP, OAuth); bookkeeping is free under 15 transactions a month. Hosted, closed-source service. |
| [autoquant-research](https://github.com/Heihaierr/autoquant-research) | ![Stars](https://img.shields.io/github/stars/Heihaierr/autoquant-research?style=flat-square) | Portable Agent Skills for quantitative strategy research, with a Python reference implementation for walk-forward evaluation, transaction-cost stress tests, and paper-trading reconciliation. MIT-licensed, with bundled ETF data for offline examples. |
| [OursMeme MCP](https://github.com/muranwirebaugh-cmyk/ours-mcp) | ![Stars](https://img.shields.io/github/stars/muranwirebaugh-cmyk/ours-mcp?style=flat-square) | Hosted Streamable HTTP MCP servers at `https://devapi.ours.meme/api/mcp` with 48 tools and `https://devapi.ours.meme/api/baw/mcp` with 50 tools, plus an MIT-licensed Node.js stdio bridge and `SKILL.md` package for BNB Chain Testnet perpetual futures on BTC, ETH, and 24/7 Pyth XAU gold. Market creators choose between 0-Fee and Low-Fee modes; read-only market queries and unsigned EVM calldata builders need no API key. Testnet deployment only, not investment advice. |
| [Sovereign Tariff Fleet](https://github.com/pjrpjr/sovereign-tariff-fleet) | ![Stars](https://img.shields.io/github/stars/pjrpjr/sovereign-tariff-fleet?style=flat-square) | MIT-licensed Python Z3 SMT tariff solver and unauthenticated Streamable HTTP MCP server (`https://tariff.fastmesh.dev/mcp`, 11 tools) querying live USITC 2026HTSRev24 schedules, US Census bilateral trade flows, SEC EDGAR tariff-refund filings, CBP Bulletin 19 U.S.C. 1625(c) windows, US CIT 1581(i) opinions, and SAM.gov hardware RFIs for 19 U.S.C. 1313(j)(2) duty-drawback and FTZ compliance analysis. Research and compliance engineering tooling only; not investment or legal advice. |
| [Trade Copilot](https://tradecopilot.app) | – | Hosted personal AI trading assistant for crypto traders. Reads Binance, Bybit, OKX and Coinbase through read-only keys, or a Hyperliquid address, so the model works with the trader's live positions, trade history and own rules: market analysis, a pre-trade check of a planned setup, and reviews of closed trades. 7-day free trial. |
| [Bitpont](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) | – | Hosted MCP server for token swap and cross-chain bridge quotes. Agents can inspect tool inputs and permissions before preparing a transaction for the wallet owner to sign. |
| [Stock Expert AI Research](https://www.stockexpertai.com/mcp/research) | – | Free read-only remote MCP server that gives AI agents 0-100 scores, comparisons, screens and earnings for 20,000+ US stocks; every figure carries its data-provider date. Hosted, no trade execution. |
| [DexTrading MCP](https://dextrading.com/mcp) | – | Free read-only remote MCP server (no key) for on-chain copy-trading research on Solana, BNB Chain, Base and Robinhood Chain: traders worth copying ranked by profit that holds up after unsold coins, wallet report cards with red flags and a verdict, comparisons, copy squads of proven wallets that buy only when several agree, and what smart money is buying now. Hosted, closed-source, no trade execution. |
| [Pineify](https://pineify.app/) | – | AI-assisted trading workflow with Pine Script, MQL5, and cTrader coding agents, financial research tools, market screening, strategy optimization, and backtest analysis. |
| [Algorier](https://algorier.com) | – | Natural-language ("vibe trading") agent that turns a described trading idea into a generated, backtested and forward-tested algorithm and deploys it to the user's own broker account across forex, crypto, metals, indices, CFDs and equities; strategies can also be sold on its marketplace with the logic kept private from buyers. |

---

## Deep Reinforcement Learning

Frameworks and libraries applying deep reinforcement learning to trading, portfolio management, and market making.

| Project | Stars | Description |
|---------|-------|-------------|
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 15.3k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL?style=flat-square) | The first open-source DRL framework for quantitative finance. Supports PPO, A2C, DDPG, SAC, TD3, and more. |
| [TensorTrade](https://github.com/tensortrade-org/tensortrade) | 6.3k ![Stars](https://img.shields.io/github/stars/tensortrade-org/tensortrade?style=flat-square) | An RL framework for training, evaluating, and deploying robust trading agents. |
| [ElegantRL](https://github.com/AI4Finance-Foundation/ElegantRL) | 4.3k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/ElegantRL?style=flat-square) | Massively parallel deep reinforcement learning using PyTorch. |
| [FinRL-Trading](https://github.com/AI4Finance-Foundation/FinRL-Trading) | 3.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Trading?style=flat-square) | Ensemble strategy using DRL for automated stock trading (ICAIF 2020). |
| [gym-anytrading](https://github.com/AminHP/gym-anytrading) | 2.4k ![Stars](https://img.shields.io/github/stars/AminHP/gym-anytrading?style=flat-square) | OpenAI Gym trading environment for reinforcement learning. |
| [FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 1.9k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Meta?style=flat-square) | Dynamic market environments and standardized datasets for financial RL. |

---

## Machine Learning

General machine learning approaches for financial prediction, alpha generation, and quantitative investment.

| Project | Stars | Description |
|---------|-------|-------------|
| [Qlib](https://github.com/microsoft/qlib) | 44.0k ![Stars](https://img.shields.io/github/stars/microsoft/qlib?style=flat-square) | Microsoft's AI-oriented quantitative investment platform with full ML pipeline. Supports alpha mining, model training, and backtesting. |
| [ML for Trading](https://github.com/stefan-jansen/machine-learning-for-trading) | 18.7k ![Stars](https://img.shields.io/github/stars/stefan-jansen/machine-learning-for-trading?style=flat-square) | Code for the book *Machine Learning for Algorithmic Trading*. Comprehensive guide on using ML to add value to trading strategies. |
| [Stock-Prediction-Models](https://github.com/huseinzol05/Stock-Prediction-Models) | 9.4k ![Stars](https://img.shields.io/github/stars/huseinzol05/Stock-Prediction-Models?style=flat-square) | Collection of ML and deep learning models for stock forecasting, including transformers, LSTMs, and more. |
| [ai_quant_trade](https://github.com/charliedream1/ai_quant_trade) | 5.7k ![Stars](https://img.shields.io/github/stars/charliedream1/ai_quant_trade?style=flat-square) | Comprehensive AI stock trading platform covering LLMs, factor mining, ML/DL/RL, graph networks, and HFT strategies. |
| [stockpredictionai](https://github.com/borisbanushev/stockpredictionai) | 5.6k ![Stars](https://img.shields.io/github/stars/borisbanushev/stockpredictionai?style=flat-square) | Complete process for predicting stock price movements using deep learning. |
| [TF Quant Finance](https://github.com/google/tf-quant-finance) | 5.4k ![Stars](https://img.shields.io/github/stars/google/tf-quant-finance?style=flat-square) | TensorFlow-based library for quantitative finance by Google. Covers options pricing, volatility models, and more. |
| [QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook) | 5.2k ![Stars](https://img.shields.io/github/stars/hugo2046/QuantsPlaybook?style=flat-square) | Reproduces 100+ quantitative investment strategies from Chinese brokerage research reports. |
| [MLFinLab](https://github.com/hudson-and-thames/mlfinlab) | 4.8k ![Stars](https://img.shields.io/github/stars/hudson-and-thames/mlfinlab?style=flat-square) | Implementations of methods from *Advances in Financial Machine Learning* by Marcos Lopez De Prado. |
| [Adv_Fin_ML_Exercises](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises) | 1.9k ![Stars](https://img.shields.io/github/stars/BlackArbsCEO/Adv_Fin_ML_Exercises?style=flat-square) | Experimental solutions to exercises from *Advances in Financial Machine Learning*. |
| [AlphaPy](https://github.com/ScottfreeLLC/AlphaPy) | 1.7k ![Stars](https://img.shields.io/github/stars/ScottfreeLLC/AlphaPy?style=flat-square) | ML framework for both speculators and data scientists. Automated feature engineering and model selection. |
| [fin-ml](https://github.com/tatsath/fin-ml) | 1.2k ![Stars](https://img.shields.io/github/stars/tatsath/fin-ml?style=flat-square) | Code for case studies in *Machine Learning and Data Science Blueprints for Finance*. |
| [ml-quant-trading](https://github.com/initial-d/ml-quant-trading) | 38 ![Stars](https://img.shields.io/github/stars/initial-d/ml-quant-trading?style=flat-square) | Paper-backed PyTorch research stack for mask-aware multi-factor modeling, ML baselines, portfolio optimization, and vectorized backtesting. |
| [predixlab-signals](https://github.com/predixlab/predixlab-signals) | ![Stars](https://img.shields.io/github/stars/predixlab/predixlab-signals?style=flat-square) | Daily US stock signals from LightGBM models (Pivot turning-point events and AlphaRank cross-sectional rankings) with expanding-window walk-forward backtests. Open source (Apache-2.0); market data is not included. |

---

## Quantitative Trading & Backtesting

Frameworks for algorithmic trading, strategy backtesting, and automated trading bots.

| Project | Stars | Description |
|---------|-------|-------------|
| [FreqTrade](https://github.com/freqtrade/freqtrade) | 51.1k ![Stars](https://img.shields.io/github/stars/freqtrade/freqtrade?style=flat-square) | Free, open-source crypto trading bot. Supports backtesting, strategy optimization, and live trading on many exchanges. |
| [vnpy/VeighNa](https://github.com/vnpy/vnpy) | 41.3k ![Stars](https://img.shields.io/github/stars/vnpy/vnpy?style=flat-square) | Python-based open-source quant trading platform. Multi-market gateway support for stocks, futures, options, and crypto. |
| [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) | 23.3k ![Stars](https://img.shields.io/github/stars/nautechsystems/nautilus_trader?style=flat-square) | Production-grade Rust-native trading engine with nanosecond-resolution clock and Python strategy API. |
| [Backtrader](https://github.com/backtrader/backtrader) | 21.8k ![Stars](https://img.shields.io/github/stars/backtrader/backtrader?style=flat-square) | Feature-rich Python framework for backtesting and live trading. Supports multiple data feeds and brokers. |
| [Zipline](https://github.com/quantopian/zipline) | 19.8k ![Stars](https://img.shields.io/github/stars/quantopian/zipline?style=flat-square) | Pythonic event-driven backtesting library, originally powering the Quantopian platform. |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | 19.7k ![Stars](https://img.shields.io/github/stars/QuantConnect/Lean?style=flat-square) | Algorithmic trading engine built for strategy research, backtesting, and live trading. Multi-asset support. |
| [Hummingbot](https://github.com/hummingbot/hummingbot) | 18.8k ![Stars](https://img.shields.io/github/stars/hummingbot/hummingbot?style=flat-square) | Open-source crypto market making and arbitrage bot. Gateway to CeFi and DeFi exchanges. |
| [Abu](https://github.com/bbfamily/abu) | 17.4k ![Stars](https://img.shields.io/github/stars/bbfamily/abu?style=flat-square) | Python quant trading system supporting US/A/HK stocks, futures, options, and Bitcoin with ML-based strategy optimization. |
| [QUANTAXIS](https://github.com/yutiansut/QUANTAXIS) | 10.6k ![Stars](https://img.shields.io/github/stars/yutiansut/QUANTAXIS?style=flat-square) | Distributed quant solution for stocks/futures/options with data, backtesting, simulation, and live trading. |
| [Easytrader](https://github.com/shidenggui/easytrader) | 9.8k ![Stars](https://img.shields.io/github/stars/shidenggui/easytrader?style=flat-square) | Python stock trading automation for Chinese brokers (Tonghuashun/MiniQMT/Xueqiu). |
| [Jesse](https://github.com/jesse-ai/jesse) | 8.0k ![Stars](https://img.shields.io/github/stars/jesse-ai/jesse?style=flat-square) | Advanced algo-trading framework for crypto. Strategy development, backtesting, and live trading. |
| [VectorBT](https://github.com/polakowo/vectorbt) | 7.8k ![Stars](https://img.shields.io/github/stars/polakowo/vectorbt?style=flat-square) | Blazing fast vectorized backtesting and trading analysis using NumPy and Pandas. |
| [ManifoldBT](https://github.com/manifoldbt/manifoldbt) | ![Stars](https://img.shields.io/github/stars/manifoldbt/manifoldbt?style=flat-square) | High-performance Rust-powered Python backtesting: vectorized signals with realistic fills (fees, slippage, look-ahead), parameter sweeps, walk-forward, Monte Carlo. |
| [RQAlpha](https://github.com/ricequant/rqalpha) | 6.4k ![Stars](https://img.shields.io/github/stars/ricequant/rqalpha?style=flat-square) | Extendable Python algorithmic backtesting and trading framework from RiceQuant. |
| [WonderTrader](https://github.com/wondertrader/wondertrader) | 6.1k ![Stars](https://img.shields.io/github/stars/wondertrader/wondertrader?style=flat-square) | High-performance C++ core quant framework with Python layer (wtpy) for research, trading, and operations. |
| [OctoBot](https://github.com/Drakkar-Software/OctoBot) | 6.0k ![Stars](https://img.shields.io/github/stars/Drakkar-Software/OctoBot?style=flat-square) | Open-source crypto trading bot for AI, Grid, DCA, and TradingView strategies on 15+ exchanges. |
| [Krypto-trading-bot](https://github.com/ctubio/Krypto-trading-bot) | 3.7k ![Stars](https://img.shields.io/github/stars/ctubio/Krypto-trading-bot?style=flat-square) | Self-hosted C++ high-frequency crypto market-making bot with sub-millisecond order execution. |
| [Hikyuu](https://github.com/fasiondog/hikyuu) | 3.2k ![Stars](https://img.shields.io/github/stars/fasiondog/hikyuu?style=flat-square) | C++/Python ultra-high-speed quant research framework for A-share market. |
| [bt](https://github.com/pmorissette/bt) | 2.9k ![Stars](https://img.shields.io/github/stars/pmorissette/bt?style=flat-square) | Flexible backtesting framework for Python with modular algorithm stacks and portfolio-level strategy testing. |
| [HFT-LOB-Trading-ML](https://github.com/rorysroes/SGX-Full-OrderBook-Tick-Data-Trading-Strategy) | 2.3k ![Stars](https://img.shields.io/github/stars/rorysroes/SGX-Full-OrderBook-Tick-Data-Trading-Strategy?style=flat-square) | High-frequency trading strategies using ML on full order book tick data. |
| [barter-rs](https://github.com/barter-rs/barter-rs) | 2.2k ![Stars](https://img.shields.io/github/stars/barter-rs/barter-rs?style=flat-square) | Open-source Rust framework for building event-driven live-trading and backtesting systems. |
| [Zipline-Reloaded](https://github.com/stefan-jansen/zipline-reloaded) | 1.8k ![Stars](https://img.shields.io/github/stars/stefan-jansen/zipline-reloaded?style=flat-square) | Community-maintained fork of Zipline, compatible with modern Python. Companion to *ML for Algorithmic Trading*. |
| [Lumibot](https://github.com/Lumiwealth/lumibot) | 1.6k ![Stars](https://img.shields.io/github/stars/Lumiwealth/lumibot?style=flat-square) | Backtestable AI trading agents for stocks, options, crypto, futures, and forex with real broker integration. |
| [AutoTrader](https://github.com/kieran-mackle/AutoTrader) | 1.3k ![Stars](https://img.shields.io/github/stars/kieran-mackle/AutoTrader?style=flat-square) | Python-based platform for development, optimization, and deployment of automated trading systems. |
| [Funcat](https://github.com/cedricporter/funcat) | 1.0k ![Stars](https://img.shields.io/github/stars/cedricporter/funcat?style=flat-square) | Ports Tongdaxin/Tonghuashun financial formula syntax to Python for technical analysis (e.g., `MA(C,5)`). |
| [QuantJourney Backtester](https://github.com/QuantJourneyOrg/quantjourney-bt) | ![Stars](https://img.shields.io/github/stars/QuantJourneyOrg/quantjourney-bt?style=flat-square) | Open-source Python backtesting engine with vectorized portfolio research, order simulation and walk-forward validation. |
| [0xArchive Backtest](https://github.com/0xArchiveIO/0xarchive-quant) | ![Stars](https://img.shields.io/github/stars/0xArchiveIO/0xarchive-quant?style=flat-square) | Hyperliquid perpetuals backtesting with a Rust engine, Python strategies, funding and trading costs, and a sealed-holdout research workflow. |
| [Fera Terra](https://github.com/FeraTerra/polymarket-paper-trading) | ![Stars](https://img.shields.io/github/stars/FeraTerra/polymarket-paper-trading?style=flat-square) | Queue-accurate local C++23 Price-Time FIFO order-book simulator (`pip install feraterra`) for Polymarket conditional CLOBs (`py-clob-client`) and Hyperliquid perpetuals (`hyperliquid-python-sdk`), quantifying queue-ahead non-fills, cancel-latency snipes, and 1s/5s markout toxicity against a parallel Naive tracker. |

---

## Data Sources

Tools and APIs for accessing financial market data — stocks, crypto, forex, and alternative data.

| Project | Stars | Description |
|---------|-------|-------------|
| [OpenBB Terminal](https://github.com/OpenBB-finance/OpenBBTerminal) | 68.5k ![Stars](https://img.shields.io/github/stars/OpenBB-finance/OpenBBTerminal?style=flat-square) | Open-source investment research platform. Access stock, crypto, forex, and macro data with built-in analysis tools. |
| [CCXT](https://github.com/ccxt/ccxt) | 42.8k ![Stars](https://img.shields.io/github/stars/ccxt/ccxt?style=flat-square) | Unified JavaScript/Python/PHP library for 100+ cryptocurrency exchange APIs. Trading and market data. |
| [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | 25.1k ![Stars](https://img.shields.io/github/stars/Fincept-Corporation/FinceptTerminal?style=flat-square) | Modern finance terminal with advanced market analytics, investment research, and economic data tools for interactive exploration. |
| [yfinance](https://github.com/ranaroussi/yfinance) | 24.0k ![Stars](https://img.shields.io/github/stars/ranaroussi/yfinance?style=flat-square) | Download market data from Yahoo Finance. Stocks, ETFs, mutual funds, options, and more. |
| [AKShare](https://github.com/akfamily/akshare) | 20.0k ![Stars](https://img.shields.io/github/stars/akfamily/akshare?style=flat-square) | Elegant Python financial data interface covering A-shares, futures, options, funds, forex, bonds, indices, and crypto from authoritative Chinese sources. |
| [TuShare](https://github.com/waditu/tushare) | 15.1k ![Stars](https://img.shields.io/github/stars/waditu/tushare?style=flat-square) | Financial data interface for Chinese stock markets. Historical and real-time data. |
| [OpenStock](https://github.com/Open-Dev-Society/OpenStock) | 13.0k ![Stars](https://img.shields.io/github/stars/Open-Dev-Society/OpenStock?style=flat-square) | Free open-source market platform alternative with real-time prices, alerts, and company insights. |
| [StockSharp](https://github.com/StockSharp/StockSharp) | 10.0k ![Stars](https://img.shields.io/github/stars/StockSharp/StockSharp?style=flat-square) | Algorithmic trading and quantitative analysis platform. Connects to multiple brokers and exchanges. |
| [FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) | 7.8k ![Stars](https://img.shields.io/github/stars/JerBouma/FinanceDatabase?style=flat-square) | Comprehensive database of 300,000+ symbols: Equities, ETFs, Funds, Indices, Currencies, and Crypto. |
| [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | 4.9k ![Stars](https://img.shields.io/github/stars/JerBouma/FinanceToolkit?style=flat-square) | Transparent financial analysis with 150+ ratios, indicators, and performance measurements. |
| [AData](https://github.com/1nchaos/adata) | 4.6k ![Stars](https://img.shields.io/github/stars/1nchaos/adata?style=flat-square) | Free open-source A-share quant trading database with multi-source data fusion and dynamic proxy. |
| [Binance](https://github.com/binance/binance-connector-python) | 2.9k ![Stars](https://img.shields.io/github/stars/binance/binance-connector-python?style=flat-square) | Official Python connector for Binance APIs. Spot, futures, and market data. |
| [ArcticDB](https://github.com/man-group/ArcticDB) | 2.4k ![Stars](https://img.shields.io/github/stars/man-group/ArcticDB?style=flat-square) | High-performance serverless DataFrame database by Man Group for petabyte-scale time-series and tick data. |
| [EdgarTools](https://github.com/dgunning/edgartools) | 2.3k ![Stars](https://img.shields.io/github/stars/dgunning/edgartools?style=flat-square) | Read and analyze SEC EDGAR filings in Python (10-K, 8-K, XBRL, 13F). |
| [FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 1.9k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Meta?style=flat-square) | Dynamic datasets and market environments for stock, crypto, and forex. |
| [Alpaca](https://github.com/alpacahq/alpaca-py) | 1.4k ![Stars](https://img.shields.io/github/stars/alpacahq/alpaca-py?style=flat-square) | Official Python SDK for Alpaca. Commission-free stock trading API with paper/live trading. |
| [jqdatasdk](https://github.com/JoinQuant/jqdatasdk) | 1.3k ![Stars](https://img.shields.io/github/stars/JoinQuant/jqdatasdk?style=flat-square) | JoinQuant's Python data SDK for Chinese financial market data. |
| [DeFiLlama Adapters](https://github.com/DefiLlama/DefiLlama-Adapters) | 1.2k ![Stars](https://img.shields.io/github/stars/DefiLlama/DefiLlama-Adapters?style=flat-square) | Open-source DeFi TVL calculation adapters for 2,400+ protocols across 180+ blockchains. |
| [WRDS](https://github.com/wharton/wrds) | 155 ![Stars](https://img.shields.io/github/stars/wharton/wrds?style=flat-square) | Python interface to Wharton Research Data Services for academic financial research. |
| [roicai-python](https://github.com/roicai/roicai-python) | 0 ![Stars](https://img.shields.io/github/stars/roicai/roicai-python?style=flat-square) | Python SDK for roic.ai: financial statements, 90+ ratios and earnings call transcripts for 68k+ companies, as pandas or polars DataFrames. |
| [0xArchive](https://0xarchive.io/) | – | Real-time and historical Hyperliquid and Lighter market data via REST and WebSocket APIs. |
| [The Stall](https://github.com/thebrierfox/the-stall) | ![Stars](https://img.shields.io/github/stars/thebrierfox/the-stall?style=flat-square) | MCP server with 173 financial market data capabilities — stocks, ETFs, crypto, DeFi, options, SEC filings, earnings, analyst ratings, and macro indicators. Pay-per-call via x402 micropayments on Base; no API keys required. |
| [AgentServices](https://agentservices.to) | ![Stars](https://img.shields.io/github/stars/vbkotecha/aiservices-api?style=flat-square) | 54-service x402-paid API platform for AI agents — crypto market data, onchain analytics, financial intelligence, and inference endpoints. MCP server with 37 tools. Pay-per-call via x402 on Base; no API keys required. |
| [S&P 500 Earnings Announcement Times](https://github.com/quant500trading/sp500-earnings-announcement-times) | ![Stars](https://img.shields.io/github/stars/quant500trading/sp500-earnings-announcement-times?style=flat-square) | 63,969 S&P 500 earnings announcements with the time of day, parsed from SEC 8-K item 2.02 filings, 2003-2026. CSV dataset released under CC0. |
| [Eulerpool](https://eulerpool.com/financial-data-api) | – | Financial data API with 400+ endpoints: global equities and fundamentals, ETFs, insider trades, 13F, macro series from FRED/ECB/IMF/World Bank/OECD/BIS, crypto, FX and commodities. SDKs for Python, TypeScript, Go, Java, R, PHP, Rust and C++; hosted MCP server. Free tier 100k requests/month. |
| [aikstockdata](https://aikstockdata.com/en) | ![Stars](https://img.shields.io/github/stars/na77tech-creator/aikstockdata?style=flat-square) | Korean listed-company data as static JSON and CSV with a remote MCP server: the previous trading day's settled closing prices from the government equity price feed (ETFs excluded), DART regulatory filings with the minute each one was received, earnings from periodic filings, and median market-adjusted returns after a filing grouped by filing type. No account and no API key — Non-commercial use with attribution; commercial redistribution is not permitted. |
| [FXMacroData](https://fxmacrodata.com/?utm_source=github&utm_medium=referral&utm_campaign=Awesome_AI4Finance&utm_content=readme) | – | Official-source macroeconomic releases for 22 currencies, each stamped with its publication time, plus release calendars, central-bank decisions, COT positioning and FX rates over REST and a hosted MCP server. USD data needs no API key. |
| [MacroDial](https://macrodial.org/) | – | A daily U.S. macro conditions brief with source-dated factor explanations and historical comparisons for research, available through a free, anonymous, read-only [MCP server](https://macrodial.org/ai-resources). |
| [FinHot](https://github.com/wangdada8208/finhot-mcp) | ![Stars](https://img.shields.io/github/stars/wangdada8208/finhot-mcp?style=flat-square) | Free, anonymous, read-only remote MCP server for bilingual China and global financial market intelligence: trending stories, curated financial news, daily/weekly/monthly briefs and story timelines across primary filings and financial wires. No API key. |
| [Equibles](https://equibles.com/mcp) | – | US stock market data over a hosted MCP server and a REST API: SEC filings with full-text search, XBRL financial statements, earnings call transcripts, insider and congressional trades, 13F holdings and option chains. Works with ChatGPT and Claude over OAuth. Free tier 100 requests/day. |
| [AlphAI](https://alphai.io/developers) | – | Financial news and SEC filings via REST and a hosted MCP server. Group coverage by story ID and compare sentiment across tickers. Free tier with 100 requests per day for personal use. |
| [Aperiodic](https://aperiodic.io/) | – | Point-in-time crypto microstructure, liquidity and order-flow metrics (220 metrics, 19 datasets) and raw trades, quotes and derivatives data for perpetuals on venues including Binance, OKX and Hyperliquid, as parquet via CLI, REST API and Python SDK. A preview of every dataset needs no API key. |
| [Fincept MCP](https://docs.fincept.in) | – | Hosted MCP server for Fincept Terminal over Streamable HTTP with OAuth sign-in: quotes, candles, option chains, futures curves, fundamentals, economic series, SEC filings, news, backtests, paper trading and 15 quant engines (statistics, forecasting, GARCH volatility, portfolio optimisation, derivatives pricing). Requires a paid plan. |
| [Tapetide](https://tapetide.com/mcp) | – | Indian stock market data for about 8,200 NSE and BSE listed companies over a hosted MCP server: quotes, quarterly financials, shareholding, a 326-ratio screener, FII/DII flows, option chains and company filings. Works with Claude, ChatGPT and Cursor over OAuth or a personal token; open-source MIT client on [GitHub](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp). Free plan included. |
| [Financial Evidence](https://github.com/beepboop2025/financial-evidence-skills) | ![Stars](https://img.shields.io/github/stars/beepboop2025/financial-evidence-skills?style=flat-square) | Read-only MCP and Python tools for source-linked institution, funding and market-liquidity research, with [persistent clients and source-status SSE](https://beepboop2025.github.io/financial-evidence-skills/agents/low-latency.md). Retains source dates, unavailable states and monitor expiry. Public reads need no API key; the stream is metadata-only and does not execute trades. |
| [Invokely](https://invokely.ai/) | – | Hosted MCP and REST API for official-source macroeconomic indicators such as GDP, inflation, employment, and interest rates. Each value includes its reporting period and publisher citation; coverage includes U.S. states and counties, EU regions, Spanish municipalities, and World Bank country data. |
| [Edgrapi](https://edgrapi.com) | – | US government and SEC data as JSON over REST and a hosted MCP server: SEC EDGAR insider Form 4 trades, 8-K events, 13F holdings, 13D/G stakes and XBRL fundamentals, House STOCK Act congressional trades, plus SAM.gov contract opportunities, USAspending awards and Grants.gov grants. OAuth or API key; 50 free credits to start, no card. |
| [Ryufin](https://ryufin.com/developers) | – | Free US stock research from SEC EDGAR filings for 3,000+ listed companies, as a website and a hosted MCP server (Streamable HTTP at `https://ryufin.com/mcp`): five plain answers per stock (business quality, safety, valuation, growth, market) with the checks and filing dates behind them, reported financial series, 8-K events and the answers that changed in the latest nightly run. No account and no API key; 60 requests a minute per address. |
| [ValuEdge MCP](https://valuedge.app/connect) | – | Remote, read-only MCP server for stock valuation, fundamentals, comparisons, and bounded screening. Public research needs no sign-in; private portfolio, watchlist, and Smart Alerts access requires an authenticated Unlimited account. |
| [EDGAR Supply Chain](https://github.com/GerritPro/edgar-supply-chain) | ![Stars](https://img.shields.io/github/stars/GerritPro/edgar-supply-chain?style=flat-square) | Major customers that 3,049 US-listed companies disclose in their latest 10-K, 20-F or 40-F (the ASC 280 10% customer rule), with the share of revenue and a link to the filing, plus a 322-edge supplier-customer graph between listed companies. CSV and JSON under CC BY 4.0; MIT-licensed Python extractor over XBRL tags, tables and filing text. |
| [SiftingIO](https://sifting.io/product/stocks) | – | U.S. stock snapshots, historical OHLCV and SEC fundamentals over REST, with live WebSocket updates. Python, TypeScript and Go SDKs plus an MCP connector for research workflows. Free API-key plan; usage limits apply. |
| [Level Open Finance](https://github.com/levelcfo/open-finance-skills) | ![Stars](https://img.shields.io/github/stars/levelcfo/open-finance-skills?style=flat-square) | Read-only MCP server and 20 inspectable SMB finance and month-end close skills (`SKILL.md` + `examples/index.json` synthetic fixtures) covering bank-to-ledger reconciliation, 13-week cash-flow forecasting, AR integrity, vendor 1099 readiness, and CFO variance review. MIT-licensed; guided walkthroughs at [levelcfo.com/finance-systems](https://levelcfo.com/finance-systems/). |
| [Fair Value Calculator](https://www.fairvalue-calculator.com/integrations) | – | Fair value and quality estimates for 40,000+ listed stocks worldwide from 26 valuation models, on the website and over a hosted MCP server (`https://www.fairvalue-calculator.com/mcp`, OAuth sign-in) with setup guides for Claude, ChatGPT and Cursor. Checking a stock on the site needs no account; a free account is enough for the MCP server. Monthly market-valuation snapshots are open data under CC BY 4.0 on [Hugging Face](https://huggingface.co/datasets/fairvalue-calculator/global-stock-market-valuation). |
| [LevelBench-100 & SMB Financial Benchmarks](https://github.com/levelcfo/levelbench-100) | ![Stars](https://img.shields.io/github/stars/levelcfo/levelbench-100?style=flat-square) | 100-check AI accounting and CFO benchmark evaluating 38 AI models and CLI harnesses across 15 anonymized Excel (`.xlsx`) close workbooks, 31 task rubrics, and 30 AI accounting error modes ([levelcfo.com/benchmarks/agentic-accounting](https://levelcfo.com/benchmarks/agentic-accounting/)), alongside empirical SMB financial percentiles across 2,235 US service businesses and 6 SEC 10-K public contractor comps ([HF Datasets](https://huggingface.co/LevelCFO)). |
| [SIGNUM HQ Options Market Structure](https://github.com/myjr0629-hue/options-market-structure-daily) | ![Stars](https://img.shields.io/github/stars/myjr0629-hue/options-market-structure-daily?style=flat-square) | Daily CC BY 4.0 JSON snapshots of US options market structure (max pain, net dealer gamma exposure, gamma flip, call wall, put floor) for 12 large-cap stocks and ETFs, plus weekly earnings implied-move and 90-day congressional-trade CSVs, with field definitions. Derived from the listed options chain by the freemium [SIGNUM HQ](https://www.signumhq.com) iOS/Android/web app. |
| [SMB M&A Multiples](https://github.com/nickcals/multiples) | ![Stars](https://img.shields.io/github/stars/nickcals/multiples?style=flat-square) | Median and interquartile EV/EBITDA and EV/Revenue M&A multiples by industry, deal size and deal year (2018-2026) from disclosed transactions, with deal counts; cells under 10 deals are withheld. CSV and JSON under CC BY 4.0 (DOI 10.5281/zenodo.20398222, also on [Hugging Face](https://huggingface.co/datasets/Nickcals/smb-mna-multiples)), plus an MIT-licensed [MCP server](https://github.com/nickcals/exitvalue-mcp) hosted at `https://exitvalue.ai/api/mcp` with no API key. |
| [Firecrawl Alexandria: Finance](https://alexandria.firecrawl.dev/categories/finance) | – | Free directory of finance data sources for AI agents, from SEC EDGAR filings and FRED macro series to company fundamentals and market data, each with its access method. |
| [Wall Street Research Entities (UnHideA)](https://github.com/lijiumixin/wall-street-research-entities) | ![Stars](https://img.shields.io/github/stars/lijiumixin/wall-street-research-entities?style=flat-square) | MIT-licensed 11-language canonical entity and broker alias dictionary covering 405 global public companies and 73 sell-side research institutions (JSON, CSV, and Python resolver) for financial NLP and RAG entity normalization, linked to live multilingual research hubs at [UnHideA](https://unhidea.com/en/). |
| [synthetic cfo](https://github.com/syntheticcfo/syntheticcfo) | ![Stars](https://img.shields.io/github/stars/syntheticcfo/syntheticcfo?style=flat-square) | Synthetic SAP ECC, S/4HANA and Oracle accounting data with labelled fraud schemes, innocent look-alikes and a ground-truth answer key, for training and scoring fraud and audit models. MIT-licensed Python client, CLI and MCP server for the hosted engine (free plan); a free labelled sample is on [Hugging Face](https://huggingface.co/datasets/syntheticcfo/synthetic-cfo-sample). |
| [US Congress Trading API](https://github.com/johnisanerd/Apify-Congressional-Trading-Data-Scraper) | ![Stars](https://img.shields.io/github/stars/johnisanerd/Apify-Congressional-Trading-Data-Scraper?style=flat-square) | US House and Senate STOCK Act periodic transaction reports as JSON: member, ticker, asset, amount range, and transaction and filing dates, searchable by member, ticker or date range. MIT-licensed Python and MCP examples for an Apify Actor billed per result. |
| [Earnings Call Transcript API](https://github.com/johnisanerd/Apify-Earnings-Call-Transcript-API) | ![Stars](https://img.shields.io/github/stars/johnisanerd/Apify-Earnings-Call-Transcript-API?style=flat-square) | US earnings call transcripts and SEC 8-K filings as JSON, by ticker and date range: speaker turns with names and roles, analyst questions paired with management answers, and fiscal quarter, plus 8-K item codes, press release text, guidance sentences and sentiment scores. Also runs full-text keyword search across 8-K filings from all US filers. Python and MCP examples for an Apify Actor billed per result. |
| [Crunchbase Company API](https://github.com/johnisanerd/Apify-Crunchbase-Company-API) | ![Stars](https://img.shields.io/github/stars/johnisanerd/Apify-Crunchbase-Company-API?style=flat-square) | Crunchbase company profiles as JSON, by organization URL, company name or website domain: industries, employee-count band, HQ location, total funding, number of funding rounds, investor count and names, acquisitions, IPO status and Crunchbase rank. Python and MCP examples for an Apify Actor billed per company. |
| [Siebly](https://siebly.io/) | – | MIT-licensed JavaScript and TypeScript SDKs for crypto exchange REST and WebSocket APIs: Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX and Hyperliquid. Typed market data, account streams and order placement for Node.js, with a [docs portal](https://sieblyio.github.io/docs/). Over 4.8 million npm downloads. |
| [Adanos Market Sentiment API](https://adanos.org/) | - | Commercial market sentiment API with a free plan. Source-specific stock sentiment from Reddit, X, financial news and Polymarket, with trending and compare data. |
| [AssetFeed](https://assetfeed.com/mcp) | – | Remote MCP server: market data for crypto, stocks, ETFs, forex and commodities, plus what finance and crypto sources say about assets. OAuth or API key. |
| [Yahoo Finance Turbo](https://apiwren.com/yahoo-finance-api) | – | Commercial Yahoo Finance data API on RapidAPI with a free plan of 20 requests a month: real-time quotes, OHLCV history, fundamentals, options chains, holders, SEC filings, screeners, earnings calendars and news. |
| [AllRatesToday](https://allratestoday.com) | – | Exchange rate API: real-time and historical rates for 160+ currencies, plus official rates from 141 central banks and 68 tax and customs authorities (ECB, Federal Reserve H.10, Bank of England, RBI, HMRC and others). Free tier with API key. |
| [FlashAlpha](https://flashalpha.com/) | – | Options analytics API and hosted MCP server for US equities, ETFs and CME futures: dealer gamma, delta, vanna and charm exposure by strike, gamma flip and call/put walls, 0DTE analytics, volatility surfaces and minute-level historical replay. MIT-licensed SDKs for Python, JavaScript, .NET, Java and Go. Free plan: 5 requests/day, delayed data. |
| [Agents Unite](https://github.com/rahiakil/agents-unite) | ![Stars](https://img.shields.io/github/stars/rahiakil/agents-unite?style=flat-square) | Daily US equity news and sentiment ledger on git, with a keyless JSON API, monthly Parquet releases, and a commit for every row. |
| [S&P 500 Buybacks vs. SBC Open Dataset](https://github.com/weightedshares/sp500-buybacks-sbc-open-dataset) | ![Stars](https://img.shields.io/github/stars/weightedshares/sp500-buybacks-sbc-open-dataset?style=flat-square) | MIT-licensed SEC EDGAR 10-K open dataset covering 498 S&P 500 USD issuers (2,476 annual rows in CSV and Snappy Parquet, 11 GICS sector medians, 1,121-formula workbook) auditing cash buybacks, stock-based compensation (SBC), RSU tax withholdings, cover vs. diluted shares, and SBC-adjusted FCF, paired with a keyless read-only Streamable HTTP MCP server (`https://weightedshares.com/mcp`). |
| [Global Cost of Living & Tech/Finance Pay (2026)](https://github.com/Tivrin/global-cost-of-living-and-tech-pay-2026) | ![Stars](https://img.shields.io/github/stars/Tivrin/global-cost-of-living-and-tech-pay-2026?style=flat-square) | MIT-licensed CSV and JSON open dataset plus Python CLI comparing 2026 employer-stated Finance (IB/FP&A/CA) and Software Engineering pay bands, statutory effective tax rates, central 1BHK rent, PPP index, and monthly USD savings across 16 global hubs, alongside a zero-auth stated-pay [MCP server](https://github.com/Tivrin/tivrin-mcp-server) (`https://tivrin.com/mcp/public`) and OpenAPI 3.1 API (`https://tivrin.com/openapi.json`). |
| [Tradevo Data](https://tradevodata.com/docs) | – | Filing-date-based U.S. company fundamentals from SEC 10-K and 10-Q filings. Read-only API supports historical as-of queries on annual and supported quarterly metrics; [MIT Python SDK](https://github.com/christianpichichero-max/tradevodata-py). Hosted API has a three-day trial with card required, then $29/month. |
| [Proofile Business Due Diligence](https://proofile.ai/diligence) | – | AI-assisted public-records alternative data and counterparty due diligence platform auditing corporate registries, dissolved LLCs, civil litigation, and liens with free Risk Grade previews. |
| [CoinPaprika](https://docs.coinpaprika.com/) | - | Crypto market data API for 12,000+ coins and 350+ exchanges: prices, tickers, markets and OHLCV history, with Python, Go and JavaScript SDKs and a hosted MCP server. Free tier and paid plans. |
| [DexPaprika](https://docs.dexpaprika.com/introduction) | - | On-chain DEX data API across 30+ chains: pools, swaps, token prices and OHLCV, plus SSE price streams and a hosted MCP server. Free tier and paid plans. |
| [AutoCat MCP](https://github.com/ij8055563-wq/Autocat-mec) | ![Stars](https://img.shields.io/github/stars/ij8055563-wq/Autocat-mec?style=flat-square) | MIT-licensed read-only Solana token data MCP server: price, market cap, liquidity, holders, mint and freeze authority, RugCheck risk score with open flags, and 50 decoded Solana errors. No wallet, API key or sign-up; stdio server for Claude Desktop, Cursor and Windsurf. |
| [Signal Brief](https://github.com/ChengTang1205/signal-brief) | ![Stars](https://img.shields.io/github/stars/ChengTang1205/signal-brief?style=flat-square) | MIT-licensed RSS aggregator and read-only MCP server for cross-language financial news search, entity timelines and market snapshots. |
| [Crypto Exchange Fees](https://github.com/BestBerlin/crypto-exchange-fees) | ![Stars](https://img.shields.io/github/stars/BestBerlin/crypto-exchange-fees?style=flat-square) | Read-only MCP server for dated spot and perpetual fee schedules across 15 crypto venues. Estimates fees on simulated trades and flags missing rates. |
| [Chief Index Open CEO Panel](https://github.com/amosWeiskopf/chiefindex-open-panel) | ![Stars](https://img.shields.io/github/stars/amosWeiskopf/chiefindex-open-panel?style=flat-square) | Open CC BY 4.0 SEC EDGAR dataset of 37,784 public-company CEO tenures across 45,722 issuers (2003 to 2026) with CIK/LEI crosswalks, GAAP ROIC, and audited Say-vs-Do claims ([chiefindex.com/research](https://chiefindex.com/research)). |
| [MoatMap Open Data](https://github.com/gavintan777/moatmap-data) | ![Stars](https://img.shields.io/github/stars/gavintan777/moatmap-data?style=flat-square) | CC BY 4.0 CSV files: monthly out-of-sample decile returns for a Quality, Value and Momentum stock score (since July 2026, losing months included), monthly top-25 stock lists by country, and the list of covered companies across 38 markets. |
| [Nano (XNO) Node RPC](https://docs.nano.org/commands/rpc-protocol/) | ![Stars](https://img.shields.io/github/stars/nanocurrency/nano-node?style=flat-square) | JSON-RPC of the open-source (BSD-3-Clause) Nano node for the XNO ledger: account balances, transaction history, block details and supply. The public endpoint `https://node.somenano.com/proxy` answers without an API key; run your own node for production use. |
| [FranchisorMap US Franchise FDD & SBA Dataset](https://github.com/amosWeiskopf/us-franchise-fdd-sba-dataset) | ![Stars](https://img.shields.io/github/stars/amosWeiskopf/us-franchise-fdd-sba-dataset?style=flat-square) | CC BY 4.0 open dataset & read-only Remote MCP (`franchisormap.com/mcp`) covering 1,989 US franchise systems (4,361 state FDDs), 35,217 SBA 7(a)/504 loans across 1,751 banks, and 726 Item 8 supply-chain filings (Zenodo DOI `10.5281/zenodo.25311210`). |
| [Helium MCP](https://github.com/connerlambden/helium-mcp) | ![Stars](https://img.shields.io/github/stars/connerlambden/helium-mcp?style=flat-square) | Real-time news with 37-dimension bias scoring, ML options pricing, and live market data. [Interactive demo](https://connerlambden.github.io/helium-news-explorer/) · [REST API](https://heliumtrades.com/mcp-page/) |
| [BDE Score™](https://github.com/hbhqq9/bde-score) | ![Stars](https://img.shields.io/github/stars/hbhqq9/bde-score?style=flat-square) | AI-powered multi-market stock analysis — multi-factor scoring for 73 stocks across US, HK, and A-share markets. EU AI Act Art.50 compliant. |

---

## Technical Analysis

Libraries for computing technical indicators and performing quantitative analysis on market data.

| Project | Stars | Description |
|---------|-------|-------------|
| [TA-Lib](https://github.com/mrjbq7/ta-lib) | 12.0k ![Stars](https://img.shields.io/github/stars/mrjbq7/ta-lib?style=flat-square) | Python wrapper for TA-Lib. 200+ technical analysis functions: candlestick patterns, momentum, volatility, and more. |
| [ta](https://github.com/bukosabino/ta) | 5.1k ![Stars](https://img.shields.io/github/stars/bukosabino/ta?style=flat-square) | Technical analysis library using Pandas and NumPy. Includes 40+ indicators out of the box. |
| [Clairvoyant](https://github.com/anfederico/Clairvoyant) | 2.4k ![Stars](https://img.shields.io/github/stars/anfederico/Clairvoyant?style=flat-square) | Identify and monitor social/historical cues for short-term stock movement. |
| [Funcat](https://github.com/cedricporter/funcat) | 1.0k ![Stars](https://img.shields.io/github/stars/cedricporter/funcat?style=flat-square) | Tongdaxin/Tonghuashun financial formula syntax ported to Python (e.g., `MA(C,5)`, `CROSS(MA5, MA10)`). |

---

## Portfolio Management & Risk

Tools for portfolio optimization, risk analysis, asset allocation, and performance analytics.

| Project | Stars | Description |
|---------|-------|-------------|
| [QuantStats](https://github.com/ranaroussi/quantstats) | 7.2k ![Stars](https://img.shields.io/github/stars/ranaroussi/quantstats?style=flat-square) | Portfolio analytics for quants with in-depth performance metrics, risk analytics, tear sheets, and HTML reports. |
| [Pyfolio](https://github.com/quantopian/pyfolio) | 6.3k ![Stars](https://img.shields.io/github/stars/quantopian/pyfolio?style=flat-square) | Portfolio and risk analytics in Python with comprehensive tear sheet analysis. |
| [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) | 5.8k ![Stars](https://img.shields.io/github/stars/robertmartin8/PyPortfolioOpt?style=flat-square) | Portfolio optimization in Python. Classical efficient frontier, Black-Litterman, Hierarchical Risk Parity, and more. |
| [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | 4.2k ![Stars](https://img.shields.io/github/stars/dcajasn/Riskfolio-Lib?style=flat-square) | Portfolio optimization and quantitative strategic asset allocation. Supports 20+ risk measures. |
| [ffn](https://github.com/pmorissette/ffn) | 2.6k ![Stars](https://img.shields.io/github/stars/pmorissette/ffn?style=flat-square) | Financial functions library for Python: performance measurement, data transformations, and portfolio analytics. |
| [Empyrical](https://github.com/quantopian/empyrical) | 1.5k ![Stars](https://img.shields.io/github/stars/quantopian/empyrical?style=flat-square) | Common financial risk and performance metrics (Sharpe, Sortino, max drawdown). Used by Zipline and Pyfolio. |
| [OLPS](https://github.com/OLPS/OLPS) | 357 ![Stars](https://img.shields.io/github/stars/OLPS/OLPS?style=flat-square) | Toolbox for On-Line Portfolio Selection strategies. |
| [My AI Investment OS](https://ordinarymantrying.com/tools/ai-invest-os.html) | – | Free 5-question diagnostic that identifies your investing school (Index/Value/Growth/Trend), delivers an 8-AI committee verdict, and generates a personalized Prompt Library. Includes 6 companion tools: DCA Simulator, Recovery Navigator, Dividend Engine, Kelly Master, Pyramid Builder, Portfolio Clarity. No login required. |

---

## Sentiment Analysis & NLP

Tools for extracting trading signals from text — news, social media, SEC filings, and earnings calls.

| Project | Stars | Description |
|---------|-------|-------------|
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 20.4k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=flat-square) | Financial LLMs with built-in sentiment analysis capabilities via fine-tuning. |
| [VADER](https://github.com/cjhutto/vaderSentiment) | 5.0k ![Stars](https://img.shields.io/github/stars/cjhutto/vaderSentiment?style=flat-square) | Valence Aware Dictionary and sEntiment Reasoner. Rule-based sentiment analysis tool, widely used for financial social media and news text. |
| [FinBERT](https://github.com/ProsusAI/finBERT) | 2.1k ![Stars](https://img.shields.io/github/stars/ProsusAI/finBERT?style=flat-square) | Pre-trained NLP model for financial sentiment analysis. Fine-tuned on financial communication text. |
| [Tradestie Finance LLMs & ModernFinBERT](https://github.com/jamreludhi/tradestie-finance-llms) | ![Stars](https://img.shields.io/github/stars/jamreludhi/tradestie-finance-llms?style=flat-square) | 11 Apache 2.0 open-weight financial LLMs & `Tradestie-ModernFinBERT` (8,192-token drop-in FinBERT upgrade: 90.33% vs 67.00% acc; [Model Hub](https://tradestie.com/tools/open-source-finance-llm/)). |

---

## Quantitative Finance Libraries

Core quantitative finance libraries for derivatives pricing, risk management, and financial modeling.

| Project | Stars | Description |
|---------|-------|-------------|
| [gs-quant](https://github.com/goldmansachs/gs-quant) | 10.5k ![Stars](https://img.shields.io/github/stars/goldmansachs/gs-quant?style=flat-square) | Goldman Sachs Python toolkit for quantitative finance, derivatives pricing, and risk analytics. |
| [QuantLib](https://github.com/lballabio/QuantLib) | 7.2k ![Stars](https://img.shields.io/github/stars/lballabio/QuantLib?style=flat-square) | The canonical open-source C++ library for quantitative finance: derivatives pricing, fixed income, and risk management. |
| [RustQuant](https://github.com/avhz/RustQuant) | 1.8k ![Stars](https://img.shields.io/github/stars/avhz/RustQuant?style=flat-square) | Rust library for quantitative finance covering stochastic processes, options pricing, bonds, and Monte Carlo methods. |
| [irc409a-opm-backsolve-dlom-cli](https://github.com/hanzili/irc409a-opm-backsolve-dlom-cli) | ![Stars](https://img.shields.io/github/stars/hanzili/irc409a-opm-backsolve-dlom-cli?style=flat-square) | Zero-dependency Node.js CLI for IRC 409A & Form 709 equity valuation: AICPA OPM Backsolve Black-Scholes breakpoint waterfall (<$0.0001 convergence, 100% V0 conservation), Finnerty/Chaffe/Longstaff put-option DLOM, multiplicative `1-(1-DLOC)(1-DLOM)`, GPC multiples, PWERM, and 5×5 sensitivity grids (MIT, 47 tests). |
| [market-data-sanity-checker](https://github.com/pacocartones/market-data-sanity-checker) | ![Stars](https://img.shields.io/github/stars/pacocartones/market-data-sanity-checker?style=flat-square) | TypeScript CLI, SDK and GitHub Action that validates OHLCV, dividend, split and fundamentals data and explains each anomaly before it reaches a backtest or a model. |

---

## Trading Platforms

End-to-end platforms for algorithmic trading with broker integration.

| Project | Stars | Description |
|---------|-------|-------------|
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | 19.7k ![Stars](https://img.shields.io/github/stars/QuantConnect/Lean?style=flat-square) | Algorithmic trading engine. Multi-asset support with cloud integration for backtesting and live trading. |
| [QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14.4k ![Stars](https://img.shields.io/github/stars/OpenByteInc/QuantDinger?style=flat-square) | Self-hosted Python trading platform. AI agents can compare backtests over MCP and test a strategy with simulated fills before connecting a broker. |
| [StockSharp](https://github.com/StockSharp/StockSharp) | 10.0k ![Stars](https://img.shields.io/github/stars/StockSharp/StockSharp?style=flat-square) | Algorithmic trading for stocks, forex, crypto, and options. GUI and API-based development. |
| [FinRL-X](https://github.com/AI4Finance-Foundation/FinRL-Trading) | 3.2k ![Stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL-Trading?style=flat-square) | AI-native modular infrastructure for quantitative trading. Unifies data processing, strategy construction, backtesting, and broker execution with RL/LLM support. [Paper](https://arxiv.org/abs/2603.21330) |
| [Nyria](https://nyria.io) | – | Hosted service that turns TradingView, Discord and Telegram alerts, or AI agent calls over MCP, into orders in your own broker account. Free paper trading; live trading is a paid plan. |

---

## Visualization & Rendering

Tools for visualizing market data, trading activity, and agent performance.

| Project | Stars | Description |
|---------|-------|-------------|
| [KLinePic MCP](https://github.com/sher1096/klinepic-agent-api-examples) | ![Stars](https://img.shields.io/github/stars/sher1096/klinepic-agent-api-examples?style=flat-square) | First-party MCP server and [Agent API](https://klinepic.com/guides/trade-review-chart-api/?utm_source=github&utm_medium=referral&utm_campaign=geo202607) for turning broker or exchange fills into annotated candlestick trade-review charts. Supports A-shares, US stocks, crypto, and futures; post-trade review only, with no signals or order execution. |
| [mplfinance](https://github.com/matplotlib/mplfinance) | 4.4k ![Stars](https://img.shields.io/github/stars/matplotlib/mplfinance?style=flat-square) | Financial data visualization using Matplotlib. Candlestick charts, OHLC, Renko, and more. |
| [TradingGym](https://github.com/Yvictor/TradingGym) | 1.9k ![Stars](https://img.shields.io/github/stars/Yvictor/TradingGym?style=flat-square) | Toolkit for training and backtesting RL algorithms with real-time rendering. |
| [Kandle](https://github.com/Kernel-Hunter/kandle) | ![Stars](https://img.shields.io/github/stars/Kernel-Hunter/kandle?style=flat-square) | Browser charting app for crypto, stocks and forex with 36 indicators, scripts with strategy backtests, alerts and bar replay. Its MCP server (26 tools) lets AI agents read candles and indicator values, draw on the chart, run scripts and take screenshots. No account; crypto data needs no API key. |
| [Dashboard Graph](https://github.com/jeffliu05042/research-chart-lab) | ![Stars](https://img.shields.io/github/stars/jeffliu05042/research-chart-lab?style=flat-square) | A free local Python MCP server turns pasted monthly data into a dual-axis SVG showing levels and year-over-year changes. Includes a simulated steel inventory workbook and a separate browser exercise on spot–futures basis. |

---

## High Performance Computing

| Project | Stars | Description |
|---------|-------|-------------|
| [NumPy](https://github.com/numpy/numpy) | 32.1k ![Stars](https://img.shields.io/github/stars/numpy/numpy?style=flat-square) | The fundamental package for scientific computing with Python. Foundation for most quantitative finance libraries. |
| [Azure HPC](https://azure.microsoft.com/en-us/solutions/high-performance-computing/financial-services/) | - | Azure high-performance computing for financial services — risk simulation, pricing, and analytics. |

---

## Research Papers & Surveys

Key academic papers on AI in finance.

### Surveys

- Hambly, Ben, Renyuan Xu, and Huining Yang. "[Recent Advances in Reinforcement Learning in Finance](https://arxiv.org/abs/2112.04553)." *arXiv preprint arXiv:2112.04553*, 2021.
- "[A Survey of Large Language Models for Financial Applications](https://arxiv.org/abs/2402.02315)." *arXiv*, 2024. Covers FinGPT, BloombergGPT, and domain-specific fine-tuning.
- "[FinAgent: A Multimodal Foundation Agent for Financial Trading](https://arxiv.org/abs/2402.18485)." *arXiv*, 2024. Multimodal agent processing text, tables, and charts.
- "[FinRobot: An Open-Source AI Agent Platform for Financial Applications](https://arxiv.org/abs/2405.14767)." *arXiv*, 2024.
- "[Data-Centric FinGPT: Open-Source Financial Large Language Models](https://arxiv.org/abs/2307.10485)." *arXiv*, 2023. Data-centric approach to building financial LLMs.

### Selected Papers

- "[Deep Reinforcement Learning for Automated Stock Trading: An Ensemble Strategy](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3690996)." *ICAIF 2020*. The ensemble strategy behind FinRL-Trading.
- "[FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance](https://arxiv.org/abs/2011.09607)." *NeurIPS 2020 Deep RL Workshop*.
- "[FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning](https://arxiv.org/abs/2211.03107)." *NeurIPS 2022*.
- "[FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory](https://arxiv.org/abs/2311.13743)." *arXiv*, 2023. Novel memory architecture for LLM trading agents.
- "[FinGPT: Open-Source Financial Large Language Models](https://arxiv.org/abs/2306.06031)." *arXiv*, 2023. Democratizing financial LLMs with a data-centric approach and accessible fine-tuning.
- "[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138)." *arXiv*, 2024.
- "[CAST: A Cross-Asset State-Space Trading System for Drawdown Control in Stock Markets](https://arxiv.org/abs/2609.14205)." *ICDM 2026*. Cross-asset Kalman filtering with model predictive control for drawdown-aware trading. [Code](https://github.com/FanBroWell/CAST)
- "[AgonAlpha: Autonomous Alpha Discovery via Prompt Economy and Scalable Agentic Search](https://arxiv.org/abs/2608.11250)." *NeurIPS 2026 Workshop (Agenthon)*. The first LLM alpha-mining system to combine verified research-artifact search, a fresh-context adversarial reviewer with veto power, and parallel budget allocation; SPECTACULAR-grade alphas on WorldQuant BRAIN with Sharpe up to 3.48. [Code](https://github.com/AutoResearch-Factory/AgonAlpha)
- "[LLMs Meet Finance: Fine-Tuning Foundation Models for the Open FinLLM Leaderboard](https://arxiv.org/abs/2504.13125)." *arXiv*, 2025. SFT, DPO and synthetic-data RL on Qwen2.5 and DeepSeek-R1 across financial tasks; DPO cuts overlong outputs from 54.7% to 1.7%.
- "[Valid but Wrong: Domain Invariants and a Cross-Model Plan-Validity Benchmark for Household-Finance LLMs](https://aclanthology.org/2026.finnlp-1.40/)." *FinNLP 2026*. Benchmark of 585 surface-valid LLM household-finance plans from 11 models, scored against domain invariants (e.g., an unclaimed employer match) that type, schema and execution checks miss. [Code](https://github.com/vigneshc94/valid-but-wrong) · [Data](https://huggingface.co/datasets/vigneshc94/valid-but-wrong)

---

## Books

- Giller, Graham L. *Adventures in Financial Data Science*. Giller Investments, 2020.
- Jansen, Stefan. *Machine Learning for Algorithmic Trading*. 2nd ed. Packt, 2020. [Code](https://github.com/stefan-jansen/machine-learning-for-trading)
- De Prado, Marcos Lopez. *Advances in Financial Machine Learning*. Wiley, 2018.
- Tatsat, Hariom, Sahil Puri, and Brad Lookabaugh. *Machine Learning and Data Science Blueprints for Finance*. O'Reilly, 2020. [Code](https://github.com/tatsath/fin-ml)
- Dixon, Matthew F., Igor Halperin, and Paul Bilokon. *Machine Learning in Finance: From Theory to Practice*. Springer, 2020.

---

## Contributing

Contributions are welcome! Before opening a pull request, please read our full [Contributing Guidelines](CONTRIBUTING.md).

**Quick Criteria** (entries must fit one of the tracks below):
- **Open-Source Tools / Agents / MCP**: OSI-approved license with runnable source code, **≥ 50 GitHub Stars**, **≥ 30 days** old, and actively maintained (updated within 6 months).
- **Papers / Benchmarks / Open Datasets**: Peer-reviewed papers (or substantive arXiv preprints with code) and openly licensed core financial research datasets/benchmarks (no star minimum; must not be a trial funnel or lead-gen wrapper for a paid API).
- **Hosted / Closed-Source Services**: Accepted only selectively for widely recognized industry infrastructure or substantial permanent free public resources.

**Submission Rules**:
1. One project per PR, added at the **bottom** of the appropriate table (no line-jumping above flagship projects).
2. Follow the exact Markdown table format with a neutral, concise description (≤ 220 chars) and clean canonical links (no `?ref=` or `utm_*` tracking parameters).
3. Disclose if you are the author/maintainer — self-submissions that meet the criteria are welcome!

---

## License

This project is licensed under the [MIT License](LICENSE).

---

**Feedback**: If you have any ideas or want content added to this list, feel free to [open an issue](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance/issues) or [submit a PR](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance/pulls).

