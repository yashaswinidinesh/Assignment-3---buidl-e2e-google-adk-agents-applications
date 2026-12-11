# Assignment 3 — End-to-End Google ADK Agent Applications

**Due:** Thursday, Oct 29, 2026, 11:59 PM
**Submission:** GitHub repo URL (website URL field)
**Author:** Yashaswini Dinesh — yashaswini.dinesh@sjsu.edu

## Overview

Five Google Agent Development Kit (ADK) agents, each built end-to-end with code, documentation, and a walkthrough video.

| # | Agent | Run in Colab | Reference |
|---|-------|--------------|-----------|
| a | Deep Research Agent for Lead Generation | [`a-lead-generation-agent/`](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb) | [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/build-a-deep-research-agent-with-google-adk) · [sample repo](https://github.com/MagnIeeT/leadGenerationAgentADK) |
| b | Advanced Tool Agent using Gemini CLI inside an ADK pipeline | [`b-gemini-cli-tool-agent/`](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb) | [Medium article](https://medium.com/@derrickchwong/combine-adk-gemini-cli-and-cloud-run-c5dea5118853) · [sample repo](https://github.com/derrickchwong/gemini-cli-on-adk) |
| c | MCP Tools-based Agent for Bug Assistance | [`c-mcp-bug-assistant/`](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb) | [Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/tools-make-an-agent-from-zero-to-assistant-with-adk) · [sample code](https://github.com/google/adk-samples/tree/main/python/agents/software-bug-assistant) |
| d | Production-Quality Code Review Assistant | [`d-code-review-assistant/`](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb) | [Codelab](https://codelabs.developers.google.com/adk-code-reviewer-assistant/instructions?hl=en#0) · [sample repo](https://github.com/ayoisio/adk-code-review-assistant) |
| e | Production-Quality E-Commerce Agent | [`e-ecommerce-agent/`](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb) | [Codelab](https://codelabs.developers.google.com/codelabs/sports-agent-adk-mcp-alloydb?hl=en#8) · [sample repo](https://github.com/mtoscano84/sports-agent-adk-mcp-alloydb) |

All five link to the same notebook — it's one combined Colab that runs all 5 agents in sequence. The actual source code for each is still browsable in its folder (e.g. [`a-lead-generation-agent/`](./a-lead-generation-agent)).

## Repository Structure

Each agent folder follows the same layout:

```
<agent-folder>/
├── src/        # agent source code
├── docs/       # setup notes, architecture, execution walkthrough
└── artifacts/  # screenshots, logs, sample outputs, test runs
```

## Video Walkthrough

🎥 **Video:** [Watch the demo](https://drive.google.com/file/d/1Am5AG88WE4PLPihkWQrffqpgYrlS2_we/view?usp=share_link)

One combined recording covering all 5 agents, run live from the Colab
notebook below.

## Run It Yourself

**[Open the demo notebook in Google Colab](https://colab.research.google.com/github/yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications/blob/main/Assignment3_ADK_Agents_Demo.ipynb)**

Paste a free Gemini API key ([get one here](https://aistudio.google.com/apikey))
when prompted, then run all cells top to bottom to execute all 5 agents
end-to-end.

## Status

All 5 agents have real, working `google-adk` code in `src/agent.py` — not stubs:

| Agent | Code | Import-tested | Tool logic verified locally |
|---|---|---|---|
| a — Lead Gen | 3-stage `SequentialAgent` (plan → research → synthesize) | ✅ | search tool needs live API key |
| b — Gemini CLI | `LlmAgent` + CLI-as-tool via subprocess | ✅ | ✅ (error-handling path confirmed) |
| c — MCP Bug Assistant | `LlmAgent` + `MCPToolset` (filesystem) + ticket tools | ✅ | ✅ (ticket-store tools) |
| d — Code Review | 3-stage pipeline (ruff → LLM review → report) | ✅ | ✅ (ruff run against real + flawed code) |
| e — E-Commerce | `LlmAgent` + 5 tools (search/cart/checkout) | ✅ | ✅ (full search→cart→checkout flow) |

**What's still needed before final submission:** a Gemini API key to run the
LLM-level conversations end-to-end (none was available in the build
environment), the YouTube walkthrough video(s), and a push to your own GitHub
account. See each agent's `docs/README.md` for exact setup/run commands and
its specific checklist.

## Setup (per agent)

```bash
cd <agent-folder>
pip install -r requirements.txt
export GOOGLE_API_KEY=<your Gemini API key>
adk run src
```

Each `docs/README.md` has agent-specific prerequisites (e.g. Node/npx for
the MCP agent, the `gemini` CLI for agent b, `ruff` for agent d) and example
prompts to try.
