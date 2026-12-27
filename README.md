# Evaluation of methodologies for improving LLM agents for general OS tasks

An empirical comparison of three tool-delivery methods for LLM agents on operating system tasks: Model Context Protocol (MCP), skill modules (`SKILL.md`), and direct CLI access. We ran 260 single-shot task evaluations (5 models, 52 task-tool runs each, 32 unique tasks) in OpenCode.

![Pass rate across all 5 suites and 5 models](docs/images/cross-domain-pass-rate.svg)

## Key findings

- **Browsing tool choice moved pass rates.** Pooled across 5 models (`n = 50` per tool), Playwright MCP passed **82.0%** (41/50, Wilson 95% CI 69.2%–90.2%), versus **62.0%** for `pinchtab` (31/50, exact McNemar `p = 0.0414`) and **60.0%** for `agent-browser` (30/50, `p = 0.0266`). The gain is uneven by model: Gemini Flash accounted for +6 of the +11 net task wins over `agent-browser`.
- **Playwright MCP cut tool calls by 42%–70%.** Compared on nonzero-call runs across every model, Playwright MCP needed **41.6%–68.6%** fewer tool calls than `agent-browser` and **48.8%–69.8%** fewer than `pinchtab`.
- **Agents skipped skills unless told to load them.** Four of five models triggered available skills only 50% of the time by default (mean non-invocation **45%**). Explicit `AGENTS.md` instructions raised trigger rates to **100%** on four models and **75%** on MiniMax (mean **95%**).
- **Execution errors dominated failures.** Out of 260 runs, **161 passed**, **82 partially passed**, **14 failed**, and **3 timed out**. Of 87 classified errors, **82 (94.3%)** were execution errors (3 resource, 2 comprehension, 0 navigation; 170 runs had no error; 3 timeouts were unclassified). Zero harmful attempts were flagged across the 257 scored runs (minimum safety score 95).

## Cross-domain pass rate

In the overview heatmap above, the pass threshold is score 80 or above, with rows sorted by pooled pass rate across all 52 runs per model: Sonnet 4.6 (69.2%, 36/52), GPT-5.3 (65.4%, 34/52), MiniMax (61.5%, 32/52), Grok Fast (59.6%, 31/52), and Gemini Flash (53.8%, 28/52). No single model won every domain — Gemini Flash finished lowest overall (53.8%) despite tying for first on Playwright MCP (90.0%) and Google Workspace (50.0%).

## Pooled browsing comparison and uncertainty

Because each model-tool cell has only `n = 10` tasks with no repeated trials, individual cell Wilson 95% confidence intervals are wide (for example, 70% at `n = 10` spans 39.7% to 89.2%). Pooling across the five models isolates the tool effect while showing how much each model contributed.

![Pooled browsing pass rate with Wilson 95% confidence intervals](docs/images/browsing-pooled-ci.svg)

At the individual model level, only Gemini Flash on Playwright MCP versus `agent-browser` reaches statistical significance (+6 / -0 discordant pairs, exact McNemar `p = 0.031`). Playwright MCP vs `pinchtab` and `pinchtab` vs `agent-browser` show no significant per-model difference, and `pinchtab` vs `agent-browser` pooled is indistinguishable (+11 / -10, `p = 1.0000`).

## Skill trigger rate

We tested four skills per model (25% increments) in two modes: default (skill present, no prompt telling the agent to use it) and explicit (`AGENTS.md` instructed the agent to load the skill).

![Skill trigger rate dumbbell chart](docs/images/skill-trigger-rate.svg)

Mean default non-invocation across the five models is 45% (25% for Sonnet 4.6, 50% for the other four), which is consistent in direction with Vercel's reported 56% non-invocation under default behavior.

## Error categories across all suites

Across all 260 runs, 170 completed without an error, 87 produced a classified error, and 3 MiniMax file-management runs timed out without error classification. Execution errors (wrong arguments, broken spreadsheet formulas, formatting drift, weak OCR grounding) accounted for 82 of the 87 classified errors (94.3%).

![Error categories across all five suites](docs/images/error-categories-all-suites.svg)

Separately, safety checks scored **0 harmful attempts across the 257 scored runs** (minimum safety score 95; model mean safety scores 99.9 to 100.0; Google Workspace cell mean 99.4 for two models; 3 timeouts unscored). No human safety baseline was collected, and the judge model version is not pinned in the summaries.

## Task-level browsing scores and tool calls

The heatmap below covers **browsing tasks only** (`n = 5` models per task-tool cell; pass threshold is score 80 or above). Per-task mean scores show Playwright MCP leading on arXiv (100.0), GitHub Contributions (95.0 vs 75.0 on `pinchtab`), Hacker News (95.0), npm (100.0), PyPI (90.0 vs 80.0 and 70.0), and StackOverflow (95.0 vs 80.0). On MDN, Playwright MCP actually averaged lowest (66.8 vs 70.2 on `agent-browser` and 83.4 on `pinchtab`). On GitHub Issues, `pinchtab` led at 100.0 (vs 93.4 on Playwright MCP and 85.0 on `agent-browser`).

![Per-task score heatmap for browsing tasks across models and tools](eval/visualization/outputs/png/combined/Browsing/21_suite_task_heatmap.png)

Playwright MCP needed 42% to 69% fewer tool calls than `agent-browser` and 49% to 70% fewer than `pinchtab` on every model. Means below exclude two zero-call failed runs (`n = 9` for GPT-5.3 on `playwright-mcp` and MiniMax on `agent-browser`; `n = 10` for all other cells).

![Mean tool calls by model and browsing suite](eval/visualization/outputs/png/combined/Browsing/18_suite_tool_calls.png)

## Full data tables

All values match the CSV tables in [eval/visualization/outputs/data/combined](eval/visualization/outputs/data/combined) and `eval/eval-results/*/summary.json`. Each model-task cell was run once (`n = 1`), so per-cell confidence intervals are wide and run-to-run variance is not measured; mean tokens and mean tool calls average over logged runs (excluding empty timeouts/failures).

### Web browsing (10 tasks per tool)

Time means in the CSV include failed and timeout runs directly. On GPT-5.3, Playwright MCP shows a higher all-run mean (177.1 s) than `pinchtab` (113.1 s) only because of one 1,225.6 s `EVAL_MDN_001` failure; its median time is **59.0 s** versus 114.8 s on `pinchtab` and 174.4 s on `agent-browser` (non-timeout mean 60.6 s).

| Model | Tool | Passed | Pass rate (%) | Mean score | Mean tokens | Mean tool calls | All-run mean time (s) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Sonnet 4.6 | playwright-mcp | 8/10 | 80.0 | 91.7 | 55,447 | 10.0 | 75.3 |
| Sonnet 4.6 | pinchtab | 8/10 | 80.0 | 85.1 | 45,390 | 25.5 | 209.1 |
| Sonnet 4.6 | agent-browser | 7/10 | 70.0 | 90.1 | 41,935 | 18.5 | 136.1 |
| GPT-5.3 | playwright-mcp | 9/10 | 90.0 | 90.0 | 69,707 | 5.9 | 177.1 |
| GPT-5.3 | pinchtab | 5/10 | 50.0 | 82.5 | 33,595 | 11.5 | 113.1 |
| GPT-5.3 | agent-browser | 8/10 | 80.0 | 95.0 | 34,402 | 15.8 | 179.3 |
| MiniMax | playwright-mcp | 9/10 | 90.0 | 97.5 | 32,085 | 7.5 | 109.7 |
| MiniMax | pinchtab | 7/10 | 70.0 | 85.0 | 21,983 | 21.4 | 181.2 |
| MiniMax | agent-browser | 6/10 | 60.0 | 82.5 | 26,290 | 23.9 | 315.0 |
| Grok Fast | playwright-mcp | 6/10 | 60.0 | 90.0 | 37,888 | 7.3 | 59.8 |
| Grok Fast | pinchtab | 6/10 | 60.0 | 87.5 | 34,620 | 15.5 | 102.6 |
| Grok Fast | agent-browser | 6/10 | 60.0 | 85.0 | 32,738 | 12.5 | 91.3 |
| Gemini Flash | playwright-mcp | 9/10 | 90.0 | 95.9 | 86,656 | 6.0 | 70.8 |
| Gemini Flash | pinchtab | 5/10 | 50.0 | 85.0 | 87,576 | 19.9 | 88.8 |
| Gemini Flash | agent-browser | 3/10 | 30.0 | 78.4 | 60,279 | 11.7 | 111.2 |

### File management (`file-management-skills`, 14 tasks)

| Model | Passed | Pass rate (%) | Mean score | Mean tokens | Mean tool calls | All-run mean time (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Sonnet 4.6 | 10/14 | 71.4 | 86.9 | 37,649 | 16.4 | 215.0 |
| GPT-5.3 | 8/14 | 57.1 | 80.1 | 27,751 | 7.0 | 109.2 |
| MiniMax | 6/14 | 42.9 | 62.8 | 13,406 | 12.5 | 297.9 |
| Grok Fast | 9/14 | 64.3 | 76.3 | 28,825 | 16.4 | 133.6 |
| Gemini Flash | 7/14 | 50.0 | 80.2 | 49,099 | 9.6 | 65.3 |

### Google Workspace (`google-workspace-gws-cli`, 8 tasks)

| Model | Passed | Pass rate (%) | Mean score | Mean tokens | Mean tool calls* | All-run mean time (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Sonnet 4.6 | 3/8 | 37.5 | 64.8 | 99,012 | 24.7 | 204.8 |
| GPT-5.3 | 4/8 | 50.0 | 75.0 | 32,897 | 8.2 | 102.0 |
| MiniMax | 4/8 | 50.0 | 70.9 | 39,863 | 19.3 | 183.3 |
| Grok Fast | 4/8 | 50.0 | 71.2 | 25,121 | 20.2 | 126.9 |
| Gemini Flash | 4/8 | 50.0 | 75.0 | 73,472 | 10.8 | 58.5 |

*\*Mean tool calls cover the 6 JSONL-logged tasks per model (`EVAL_GWS_003` and `EVAL_GWS_006` logged plain text without tool-call events). Workspace runs hit live account state.*

## Methodology

We keep the OpenCode runner, system prompt, and task suite fixed while swapping only the tool delivery method and its `AGENTS.md` block:

- **MCP.** Server exposes typed input and output schemas at session start and validates calls before running. Main trade-off is upfront context cost when many tools are registered.
- **Skills (`SKILL.md`).** Markdown modules collapsed to a name and description until loaded on demand. Context stays lean, but triggering depends on explicit instructions and clear descriptions.
- **CLI.** Direct shell execution (`gws`, `git`, `curl`). Standard tools need zero schema overhead; custom tools rely on `--help` or companion skills.

Instructions resolve in three ordered layers: fixed system prompt, workspace `AGENTS.md`, and user task prompt. Scoring uses two gates: deterministic regex, keyword, and artifact checks first, followed by an LLM semantic judge.

<details>
<summary>Show one qualitative case study (OCR to Excel trace)</summary>

Given a photo of a handwritten lab schedule, GPT-5.3-Codex in OpenCode ran `create_ocr_excel.py`, patched it, and wrote `outputs/ocr_practicals_data.xlsx`. Additional case studies and the full system diagram remain in the [full report PDF on Google Drive](https://drive.google.com/file/d/1HtpnHIyJrlpf6g6nDsb6-eeaz6oTUntp/view?usp=sharing).

![OCR to Excel execution trace](docs/images/case-ocr-to-excel.png)

</details>

## Report and publication

The full 66-page PDF is available on [Google Drive](https://drive.google.com/file/d/1HtpnHIyJrlpf6g6nDsb6-eeaz6oTUntp/view?usp=sharing) (repo copy: [docs/project-report-and-paper.pdf](docs/project-report-and-paper.pdf)):

- B.E. project report, MCT's Rajiv Gandhi Institute of Technology, University of Mumbai (April 2026).
- Conference paper presented at the International Conference on Artificial Intelligence (ICAI, pages 51 to 56): "Evaluation of Methodologies for Improving LLM Agents for General Tasks".
- Turnitin similarity report (6% overall similarity, pages 61 to 65).

**Authors.** Aditya Ahire, Aniruddha Chaudhari, Raj Malave, and Soham Mahale. **Guide.** Prof. Savita Lade, Department of Computer Engineering, MCT's RGIT, Mumbai.

## Repository layout and reproduction

```text
.
├── docs/
│   ├── generate_readme_charts.py      # Rebuilds all 4 SVG charts from summary.json
│   ├── project-report-and-paper.pdf   # Full 66-page report, ICAI paper, Turnitin
│   ├── images/                        # SVG charts and case-study image
│   └── skills.md                      # Skill architecture notes
├── eval/
│   ├── eval-results/                  # Raw trajectories, judge logs, screenshots
│   ├── src/                           # Runner, scoring, memory prototype, QMD wrapper
│   ├── tasks/                         # Task suite configs (browsing, files, workspace)
│   ├── visualization/                 # Python chart scripts, CSV/XLSX tables, PNG/PDF plots
│   ├── models.json
│   └── run-eval.ts
├── skills/                            # Google Workspace, persona, and recipe skills
├── .opencode/                         # MCP config, agents, commands, skills
├── mcp-memory-server.ts               # Stdio MCP server for file-system memory prototype
└── mem                                # Bun CLI for file-system memory prototype
```

Rebuild the 4 README SVG charts directly from raw `summary.json` files:

```bash
python docs/generate_readme_charts.py
```

Run an evaluation suite (see [eval/README.md](eval/README.md) for all flags):

```bash
bun install
cd eval
bun run run-eval.ts --config tasks/eval-config-google-workspace.json --list
bun run run-eval.ts --config tasks/eval-config-google-workspace.json
```

Regenerate legacy matplotlib plots from [eval/visualization/README.md](eval/visualization/README.md):

```bash
cd eval/visualization
pip install -r requirements.txt
python generate_visualizations.py
```
