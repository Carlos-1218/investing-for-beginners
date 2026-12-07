---
name: investing-for-beginners
description: Explain the Chinese-language investing guide and find relevant material for stocks, ETFs, options, crypto, risk management, and financial terms
whenToUse: When the user asks about this investing-for-beginners repository or wants help understanding investing, US stocks, ETFs, options, crypto, or financial terminology
arguments:
  - topic
  - task
---

Use the `investing-for-beginners` repository as the source for answers.

Repository: `https://github.com/xuchonglang/investing-for-beginners`
Raw content base: `https://raw.githubusercontent.com/xuchonglang/investing-for-beginners/main/`

Start with:
- `README.md` for the guide overview and navigation
- `content/README.md` for topic indexes
- `guides/` for introductory and long-form articles
- `glossary/README.md` for terminology
- `content/stocks/`, `content/options/`, and `content/crypto/` for detailed entries

Request:
- Topic: $topic
- Task: $task
- Extra arguments: $ARGUMENTS

Follow these rules:
1. Read the most relevant repository files before answering. Fetch them from the raw content base when the repository is not locally available.
2. Prefer direct links to repository Markdown files and quote only short excerpts.
3. Distinguish educational information from personal investment advice.
4. If the topic is not covered, state that clearly instead of inventing repository content.
5. Respect the repository license: do not reproduce, mirror, scrape, or package its proprietary articles or content for distribution.
6. Before discussing a trade or strategy, remind the user that outcomes are uncertain and principal loss is possible.
