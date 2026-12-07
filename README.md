 # Florin Marcus

Lead AI engineer in London. 20 years building production software; the last two on AI systems in regulated financial services.

I build agentic RAG, MCP servers and the evals that decide whether an AI system is ready for production.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [building_regulations](https://github.com/florinmarcus/building_regulations) | **Live MCP server on AWS London, used by Romanian-speaking builders in the UK.** Grounds AI answers in the official regulations: cited, dated, with clear limits; answers in Romanian with the English quote. Hybrid search over 197 sources, a 407-question eval set and an LLM judge | Python, MCP, pgvector, Bedrock, AWS |
| [builders_takeoff](https://github.com/florinmarcus/builders_takeoff) | Claude plugin that drafts quantity take-offs from building drawings for an estimator to check. Drafter and reviewer agents, every line sourced; covers 85% of a real estimator's priced lines, scored by a blind LLM judge | Python, Claude Code plugin, agents, evals |
| [mortgage_assistant](https://github.com/florinmarcus/mortgage_assistant) | Assistant for a mortgage adviser on Gmail, Calendar and Docs; drafts but never sends, a second model checks every change | Claude Code, Google Workspace |

## Writing

- [The agent running my AI team kept ignoring me](https://www.linkedin.com/pulse/agent-running-my-ai-team-kept-ignoring-me-better-prompt-florin-marcus-s8dxe/) (LinkedIn article)

## How I work
Diagrams and decision records first, small steps, and evals before features.
