# LangChain: a small comparison

## What I tried
A small chain (prompt, model, parser) that rates one job, using LangChain 1.7.0 with a fake model, so no real model calls. The goal was to understand the structure, not to measure quality.

## Comparison with my Job Search Agent
- LangChain connects the steps in one line, and switching model providers is easy.
- My agent does the same three steps in plain code. My scoring rules (score caps, deal breakers) are my own logic, so a library would not replace them.
- The LangChain Anthropic integration I used needs an API key (billed by usage). My agent signs in through Claude Code instead.

## Failure handling
A model can return text the parser cannot read. In my agent the job is not lost: it stays unscored, still shows in the daily digest, and is retried on the next scan.

## Decision
Keep the agent without LangChain. Revisit if it grows to many steps or needs several model providers.