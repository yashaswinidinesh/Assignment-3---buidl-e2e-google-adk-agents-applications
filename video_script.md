# Assignment 3 — Video Walkthrough Script
Repo: `yashaswinidinesh/Assignment-3---buidl-e2e-google-adk-agents-applications`
Notebook to record from: **`Assignment3_ADK_Agents_Demo.ipynb`** (open in Google Colab — see note at the end on why there's no "original" Colab in the repo).

Target length: ~8-10 minutes. Record your screen with the notebook running live; narrate using the lines below as a guide, not a word-for-word script.

---

## 0. Intro (30 sec)
"Hi, I'm Yashaswini Dinesh. This is Assignment 3 for CMPE-297 — five end-to-end agents built with Google's Agent Development Kit, ADK. Each one targets a different ADK pattern: sequential pipelines, CLI-as-tool, MCP toolsets, and multi-tool conversational agents. I'll run all five live from one Colab notebook and walk through the architecture of each."

Show the repo README table of 5 agents on screen for a few seconds.

---

## 1. Agent (a) — Deep Research Agent for Lead Generation (~2 min)
**Show:** `a-lead-generation-agent/src/agent.py`

Say:
"This one is a `SequentialAgent` with three `LlmAgent` stages that run in order and pass state forward through `output_key`:
1. The **planner** takes a company/persona brief and breaks it into 4-6 concrete research sub-questions.
2. The **researcher** takes that plan and calls ADK's built-in `google_search` tool once per sub-question, citing sources.
3. The **synthesizer** turns all those findings into a structured markdown lead-qualification report — company snapshot, ICP fit signals, buying triggers, likely decision-maker, outreach angle, and a confidence/gaps section."

Run the notebook cell. While it runs:
"Notice the prompt I'm giving it — 'Research Acme Robotics as a lead for our DevOps platform.' Watch the planner's sub-questions appear first, then the researcher's cited findings, then the final report."

Point at the final markdown report once it prints: "That's a real, usable lead brief an account executive could act on, generated end-to-end."

---

## 2. Agent (b) — Gemini CLI as a Tool inside an ADK Pipeline (~1.5 min)
**Show:** `b-gemini-cli-tool-agent/src/agent.py`

Say:
"This agent is a single orchestrator `LlmAgent` that wraps the `gemini` command-line tool as an ADK `FunctionTool`. The function shells out via `subprocess`, passing `-p <prompt>` to the CLI, so whenever the request needs filesystem-grounded reasoning — summarizing a repo, explaining a diff, drafting a commit message — the orchestrator delegates to the CLI, which has direct file access. For everything else, it just answers directly instead of calling the tool."

Run the cell:
"I'm asking it to summarize this repo and draft a commit message. If the Gemini CLI isn't installed in this environment, you'll see the tool return a clean, structured error instead of crashing — that error-handling path is tested and documented in the agent's `artifacts/local_tool_test_run.txt`."

---

## 3. Agent (c) — MCP Tools-based Bug Assistant (~2 min)
**Show:** `c-mcp-bug-assistant/src/agent.py`

Say:
"This is the MCP-based agent. It spins up the official `@modelcontextprotocol/server-filesystem` MCP server over stdio, scoped to a target codebase path, and wraps it as an ADK `MCPToolset` — so the agent gets real list/read file tools for that repo. I also gave it two local tools, `file_bug_ticket` and `list_bug_tickets`, that act as a lightweight in-memory issue tracker."

Run the cell:
"Here I'm pointing it at the e-commerce agent's code and giving it a bug report about checkout() crashing on an empty cart. Watch it use the MCP filesystem tools to actually open the file, explain its root-cause hypothesis citing the real file and function, propose a fix, and then call `file_bug_ticket` to log a structured ticket."

---

## 4. Agent (d) — Production-Quality Code Review Assistant (~2 min)
**Show:** `d-code-review-assistant/src/agent.py`

Say:
"This is a three-stage `SequentialAgent`: a static-analysis stage that runs `ruff` — a real Python linter — as a `FunctionTool` and returns structured JSON findings; an LLM reviewer stage that does the things static analysis can't — correctness, security, design, performance — using those findings as context; and a reporter stage that merges both into one PR-ready review comment with Summary, Must-Fix, Suggestions, and Nice-Work sections."

Run the cell:
"I'm having it review the e-commerce agent's own source file. You can see the ruff findings come back first — I've also verified this tool separately against deliberately broken code, where it correctly caught unused imports and an unused variable — and then the LLM review layers on top."

---

## 5. Agent (e) — Production-Quality E-Commerce Agent (~2 min)
**Show:** `e-ecommerce-agent/src/agent.py`

Say:
"The last one is a conversational shopping agent with five tools over an in-memory product catalog and cart: `search_products`, `get_product_details`, `add_to_cart`, `view_cart`, and `checkout`. It's a stand-in for the AlloyDB-backed catalog in the reference codelab — in production you'd swap the in-memory `_CATALOG` and `_CART` for a real database-backed MCP toolset, same pattern as agent (c)."

Run the cell:
"I'm giving it a short conversation: 'I need running shoes', then adding two pairs to the cart, viewing the cart, and checking out. Watch it call the right tool at each step, confirm price and quantity back to me, and generate a final confirmed order with an order ID."

---

## 6. Wrap-up (30 sec)
"All five agents are implemented end-to-end with real ADK code, not stubs — sequential pipelines, CLI tools, MCP toolsets, and multi-tool conversational agents. The repo has each agent's source, docs, and test artifacts in its own folder. Thanks for watching."

---

## Note on "the Colab" (read before recording)
Your GitHub repo has **no `.ipynb` / Colab notebook in it** — the five agents are plain Python packages meant to be run from a terminal with `adk run src` (or `adk web` for the dev UI), per each agent's `docs/README.md`. There was nothing for you to "open and explain" because it didn't exist yet.

I built you one: **`Assignment3_ADK_Agents_Demo.ipynb`** (sent alongside this script). Open it directly in Google Colab (colab.research.google.com → File → Upload notebook), run the cells top to bottom, paste a free Gemini API key from https://aistudio.google.com/apikey when prompted, and it will clone your repo and run all five agents live with real output — that's what to record for the video.

After recording:
1. Paste the real outputs into each agent's `docs/README.md` checklist (replacing the `[ ]` TODO lines) and into `artifacts/`.
2. Commit and push those updates to your repo.
3. Upload the video to YouTube (unlisted is fine) and put the link in the root `README.md` where it says `TODO`.
4. Confirm the assignment-3 website-URL field in Canvas points at your repo URL (it already does, per the assignment page).
