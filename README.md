# Abigail Muthoni Wagura

Mathematics & Computer Science at JKUAT, Nairobi. I like building autonomous systems and then trying to break them: finding where they fail, bounding what they're allowed to do, and checking that a learned policy does what I think it does.

## Research

### M-Pesa agent liquidity: stochastic analysis and RL

How should a mobile-money agent rebalance cash and float without hitting ruin? I built a simulator for 10,000 heterogeneous agents, calibrated to Central Bank of Kenya payments statistics, and attacked the question from several directions:

- **Debugging my own model:** found a discretization bias (105% error in mean transaction size, reduced to ~10%) and a degenerate homogeneous-agent design before trusting any result.
- **Markov chain analysis:** showed that total holdings are conserved, so the 441-state chain is reducible. On the reachable 21-state diagonal, the spectral gap is 0.035 (mixing time ~132 transactions, about 10 simulated days).
- **SVD and clustering:** the leading component explains 54.1% of variance across a 10,000 × 30 cash matrix. k-means found three archetypes: deposit-heavy, balanced, withdrawal-heavy.
- **DQN vs. exact dynamic programming:** value iteration recovers the optimal policy (rebalance only at ruin boundaries). My PyTorch DQN matches the best heuristic on reward (−52.12 vs −52.10) and agrees with the optimum on 76.2% of reachable states. Every disagreement is earlier, more conservative rebalancing.

**Limitations:** results use simulated data. Multi-seed robustness checks are in progress.

## Systems I've built

**[AfyaBuddy]**: guardrailed multi-agent first-aid and triage assistant (LangGraph, custom MCP servers). Tool-call boundaries are enforced outside the agent, and it escalates when it's uncertain. *Most Outstanding Project and Best Presentation, GDG JKUAT Hacktoberfest 2026.*

**AfyaFlow AI**: agentic queue-prioritization pipeline for clinical triage (FastAPI). *Top 40, Wakala Hackathon (Gates Foundation & Linux Foundation).*

**Katch**: logistics platform with live map tracking and automated M-Pesa STK Push payments (React, Supabase, Daraja API).

<details>
<summary>More projects</summary>

- **SceneSpeak**: multimodal scene narration (Amazon Build, Ship, Shape hackathon)
- **Remindly**: agentic scheduled-messaging and workflow automation
- Edu-Learn, lead-tracker, water-meter: earlier full-stack work

</details>

## Talks and recognition

- Speaker, DevFest Nairobi 2026: 45-minute talk on designing agentic AI interfaces, covering edge-case proofing and accessibility
- Top 40 of 350+ teams, Qhala Agentic AI Design Challenge 2026
- UI/UX Co-Lead, GDG JKUAT

## Stack

Python, PyTorch, NumPy/SciPy, LangGraph, MCP, TypeScript, React, FastAPI, PostgreSQL, Docker

## Contact

abigailwagura1@gmail.com · [LinkedIn](https://linkedin.com/in/abigail-wagura-2708a12a5) · [Portfolio](https://my-portfolio-rho-five-94.vercel.app/)
