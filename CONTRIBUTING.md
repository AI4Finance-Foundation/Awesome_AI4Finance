# Contributing to Awesome AI for Finance

Thank you for helping keep **Awesome AI for Finance** a high-signal, trustworthy resource for the quantitative finance and AI community!

We want everyone building genuinely useful tools, datasets, or research to be able to participate — while keeping the list clean, objective, and free of low-effort promotions.

---

## Inclusion Criteria

Every submitted entry must be directly relevant to **AI, Machine Learning, Deep Learning, Reinforcement Learning, LLMs, or AI Agents applied to Finance / Quantitative Trading / Financial Data & Analytics**, and must satisfy **one of the three tracks below**:

### Track 1: Open-Source Tools, Frameworks, Agents & MCP Servers *(Recommended)*
- **Genuine Open Source**: Released under an OSI-approved license (MIT, Apache-2.0, BSD, GPL, etc.) with substantive, runnable source code in the repository (not a docs-only shell or thin wrapper for a paid SaaS).
- **Community Adoption**: At least **50 GitHub Stars** (organic adoption) and **at least 30 days** since public creation.
- **Active Maintenance**: Updated within the past **6 months** (well-known foundational libraries are exempt).
- **Documentation**: Clear English `README` explaining what the project does, how to install/use it, and any data or API requirements.

### Track 2: Research Papers, Benchmarks & Open Datasets *(No Star Minimum)*
- **Papers & Surveys**: Peer-reviewed publications (e.g., NeurIPS, ICML, ICLR, KDD, ACL/EMNLP/FinNLP, ICAIF, ICDM, or top finance journals), or substantive arXiv preprints with reproducible code/evaluation.
- **Open Datasets & Benchmarks**: Openly licensed (CC0, CC BY 4.0, MIT, etc.) core financial research datasets or public benchmarks with clear primary-source provenance (e.g., SEC filings, market data, Zenodo DOI, Hugging Face) and direct relevance to financial AI research. Must be genuine research data — not a trial funnel, SEO/GEO wrapper, or lead-generation shell for a paid API or commercial site.

### Track 3: Hosted Services & Commercial Platforms *(Selective)*
- We strongly prioritize **open-source** projects.
- Closed-source services, commercial APIs, and hosted MCP servers are only accepted if they are widely recognized industry infrastructure (e.g., official exchange/broker/data-provider APIs) or provide a substantial, permanent, free public resource with clear community adoption — at maintainer discretion.

---

## What We Do Not Accept

To protect the quality of the list, PRs will be closed if they fall into any of the following:
- **Off-topic projects**: Personal tax/childcare calculators, generic real-estate tax tools, B2B sales lead scrapers, casual games, or general non-financial AI tools.
- **Promotional / paywall funnels**: Commercial trial-only or paywalled promotions, paid indicator/course storefronts, or copy-trading/signal bots making unverified accuracy or return claims.
- **Low-substance or SEO/GEO spam**: Empty or docs-only repositories, brand-new repos created for backlink/directory distribution, or mass-submitted promotional entries.
- **Tracking links**: URLs with `?ref=`, `utm_*`, or affiliate parameters.
- **Duplicates**: Projects already listed in the README.

---

## Formatting & PR Rules

1. **One project per PR**: Keep each pull request focused on a single addition (do not bundle unrelated projects).
2. **No line-jumping**: Append new rows to the **bottom of the target section's table** (or place them strictly in descending Star order if the section is sorted by Stars). Do not insert new entries above higher-star flagship projects.
3. **Follow the exact Markdown table format**:
   ```markdown
   | [Project Name](https://github.com/OWNER/REPO) | ![Stars](https://img.shields.io/github/stars/OWNER/REPO?style=flat-square) | Concise, neutral 1–2 sentence description (max ~220 chars). |
   ```
   - For non-GitHub resources (Track 2/3), use `–` in the `Stars` column.
   - Make sure your edit stays strictly inside the table (above the `---` divider) and does not break Markdown rendering.
4. **Neutral description**: Keep descriptions factual and concise (1–2 sentences, ≤ 220 characters). Avoid marketing hype, superlatives, or unverified performance claims.
5. **Disclose affiliation**: If you are the author or maintainer of the project, simply mention it in the PR description — self-submissions that meet the criteria are completely welcome!

---

## Under 50 Stars Today?

Building something new takes time! If your open-source project is still early (< 50 stars or < 30 days old), keep shipping and growing your user base — you are always welcome to re-submit once it meets the threshold (or right away under Track 2 if accompanied by a paper or public benchmark).
