# Sidney Scott

**Deep tech builder and AI researcher**

I lead technical AI products from research to working systems, and I've shipped both kinds: physical (robot fleets, sensor networks) and digital (software platforms, AI agent infrastructure). Today I build tools that let AI agents sense what they spend, and measure what intelligence costs to run. More at [sidney.fyi](https://www.sidney.fyi/).

### The reckon runtime: one system, two tiers

An autonomous agent needs a signal it can use and a limit it can't argue with. I build both, in the open.

![Two-tier architecture: reckon-mcp watches every tool call inside a Claude Code session and answers with a brief or a stop; reckon-proxy stands between any agent and its MCP servers and model APIs, and refuses the calls that break a rule](https://raw.githubusercontent.com/SidScott1410/SidScott1410/main/assets/two-tier.svg)

- **Tier 1, in the loop: [reckon-mcp](https://github.com/SidScott1410/reckon-mcp)** · `pip install reckon-runtime` · [PyPI](https://pypi.org/project/reckon-runtime/)<br>Economic proprioception for coding agents. They sense their own spend, break their own loops, remember past traps, and hand bounded work to cheaper models. Opus delegated **14 of 15** bounded tasks unprompted, for a **14–22% net saving**.
- **Tier 2, on the wire: [reckon-proxy](https://github.com/SidScott1410/reckon-proxy)** · `pip install reckon-proxy` · [PyPI](https://pypi.org/project/reckon-proxy/)<br>Hard budgets, loop limits, key vaulting and secret blocking for any MCP client or model API. Twelve processes raced for one $1.00 budget 20 times, and it was never exceeded.

![Scorecard. reckon-mcp: 89.4% lower cost on workers with 30 of 30 SWE-bench tasks solved, 51.5% lower cost per solved task with reckon heal, 23 of 28 risky changes caught with 0 of 28 false alarms, 3 of 3 runaway sessions ended in offline replay. reckon-proxy: 0.05 ms per atomic charge, 82,500 fuzz cases with 0 crashes, 125 of 125 rule-breaking calls refused, 0 runtime dependencies](https://raw.githubusercontent.com/SidScott1410/SidScott1410/main/assets/scorecard.svg)

**Read the papers:** [The Oversight Tax](https://github.com/SidScott1410/reckon-mcp/blob/main/papers/01-the-oversight-tax-positioning.md), on why agents need both tiers, and [The Meter and the Brake](https://github.com/SidScott1410/reckon-mcp/blob/main/papers/02-reckon-methodology-and-results.md), with the specification, 442 live runs and $0.00 reproduction steps.

### Also building

- **[berth](https://github.com/reckonresearch/reckon)** · `pip install berth-placement`<br>Predicts what an inference workload costs on a GPU before you rent it. Worst error on an accelerator it had never seen: **9.5%**.
- **[tokenprice](https://github.com/SidScott1410/tokenprice)** and **[agent-cost](https://github.com/SidScott1410/agent-cost)**<br>Hourly LLM prices from 80+ providers, and what your agent's wasted tokens cost in dollars.

### Products I've built

**Physical**
- **Amazon Robotics.** On the first team to deploy Kiva robots inside Amazon. Grew AGV/AMR fleets from 25 to 100 robots per building across 10 sites, on the queueing, optimization and physical-world models that scaled them: a world model in practice, before the term was common.
- **Fridgio, co-founder and CTO.** Sensor networks, edge computing and live telemetry for cold-chain freight. $100M in freight GMV.

**Digital**
- **Apple.** Product manager on the launch of the Mac App Store, Apple's digital distribution platform for the Mac: 1M downloads in 24 hours, 100M in the first year.
- **GoCrazy, founder and CEO.** Offline-first commerce for unreliable networks in Pakistan. 1M monthly users.
- **GroomGraph, founder and CEO.** Marketplace, business software and point of sale. 500K users, acquired in 2019.

### Research

I run [Reckon Research](https://www.reckonresearch.com/), an independent lab on the cost and physics of AI compute. I publish the raw data, including the misses.

[The Oversight Tax](https://github.com/SidScott1410/reckon-mcp/blob/main/papers/01-the-oversight-tax-positioning.md) · [Economic proprioception](https://github.com/SidScott1410/reckon-mcp/blob/main/THESIS.md) · [Pre-flight enforcement](https://github.com/SidScott1410/reckon-proxy/blob/main/THESIS.md) · [The Missing Meter](https://themissingmeter.org/) · [Mastery Models](https://www.sidney.fyi/papers/mastery-models-developmental-intelligence.pdf) · [Mind Meets Matter](https://www.mindmeetsmatter.com) · [All publications](https://www.sidney.fyi/publications/)

Earlier, I founded [Driving Forces](https://techcrunch.com/2024/07/03/deep-tech-venture-capital-sidney-scott/), a deep tech fund that backed 25 companies, including SpaceX, xAI and Figure AI.
