# Sidney Scott

I build the systems that let autonomous AI agents sense and bound their own spend: live cost accounting, deterministic loop breakers, and cost-aware routing. More at [sidney.fyi](https://www.sidney.fyi/).

### Open source

- **[reckon-mcp](https://github.com/SidScott1410/reckon-mcp)** · `pip install reckon-runtime`<br>Economic proprioception for Claude Code. Sending 30 SWE-bench tasks to cheaper models cost **89.4% less** than Opus alone, with 30 of 30 solved both ways. Opus delegates bounded work unprompted (**14 of 15** tasks, net saving 14–22%). `reckon heal` cut cost per solved task by **51.5%** (p < 0.0001). The loop breaker cut the spread in session cost by **over 50%** (p = 0.03); average cost didn't change significantly.
- **[berth](https://github.com/reckonresearch/reckon)** · `pip install berth-placement`<br>Predicts what an inference workload costs on a GPU before you rent it: a closed-form roofline plus M/M/c queueing, with priors for MI300X, H100, A100 and L40S. Worst error on an accelerator it had never seen: **9.5%**.
- **[tokenprice](https://github.com/SidScott1410/tokenprice)**<br>LLM prices across **80+ providers**, refreshed hourly, with a source URL and timestamp on every number.
- **[agent-cost](https://github.com/SidScott1410/agent-cost)**<br>Sorts every token an agent spends into served, retried, discarded, late or error, and prices the waste.

### Research

- [Why Autonomous Agents Need Economic Proprioception](https://github.com/SidScott1410/reckon-mcp/blob/main/THESIS.md) · [raw evaluation data](https://github.com/SidScott1410/reckon-mcp/tree/main/evals/results), including the misses
- [The Missing Meter](https://themissingmeter.org/), on measuring AI's useful output · [all publications](https://www.sidney.fyi/publications/)
