# AlignLab — Build Report
**Date:** 2026-06-06  
**Builder:** Claude Code (Autonomous Scheduled Task)  
**Duration:** ~15 minutes  

## Project Selection

### Research Phase
- Scanned 70+ existing repos on github.com/middesurya
- Identified 37+ daily-webapp projects covering: protein evolution, memristive computing, geometric algebra, thermodynamic computing, KAN networks, theorem proving, Mamba/SSMs, photonic NNs, renormalization group, hyperdimensional computing, information geometry, Koopman operators, liquid NNs, symbolic regression, causal inference, conformal prediction, QEC, flow matching, TDA, active inference, PINNs, mechanistic interpretability, chaos/dynamics, MoE, speculative decoding, grokking, and more
- Researched current AI trends from X, Hacker News, Reddit, Product Hunt
- Key finding: AI alignment & reward hacking is THE Bay Area topic of June 2026:
  - Landmark impossibility result on proxy rewards
  - Anthropic Constitutional AI 2.0 with meta-feedback
  - OpenAI/DeepMind/Anthropic scalable oversight advances
  - AI debate gaining practical traction

### Scoring
| Criterion (weight) | Score |
|---|---|
| Novelty (3x) | 9/10 — No existing alignment/reward hacking lab in portfolio |
| Feasibility (3x) | 8/10 — Complex but all simulatable in-browser |
| Wow Factor (2x) | 9/10 — Deeply interactive with real AI safety concepts |
| Learning Value (2x) | 10/10 — Teaches core alignment theory |
| Utility (1x) | 7/10 — Educational tool for AI safety |
| **Weighted Total** | **94/110** |

## Architecture

Single-file HTML application (75KB), zero dependencies, vanilla JS + Canvas.

### 6 Modules
1. **Goodhart's Law Engine** — 4 variants with animated optimization trajectory
2. **Reward Hacking Arena** — Gridworld with Q-learning agent, 4 reward types, exploit detection
3. **RLHF Pipeline Simulator** — 4-stage walkthrough (SFT → Preferences → RM → PPO)
4. **Proxy Reward Impossibility** — Interactive proof visualization with parameter exploration
5. **Constitutional AI Engine** — 4 presets, critique-revision cycles, alignment/helpfulness tradeoff
6. **AI Debate Colosseum** — 5 debate topics, multi-round arguments, judge evaluation, protocol comparison

## Deployment
- **GitHub:** https://github.com/middesurya/daily-webapp-2026-06-06-alignlab
- **Vercel:** https://alignlab-three.vercel.app
- **HTTP Status:** 200 ✓
- **Load Time:** <0.5s

## Build Lessons
1. JS syntax validation before commit prevented deployment issues
2. Canvas-based visualizations keep the file self-contained without D3/Chart.js
3. Simulated debate content must be factually grounded to be educational
4. The Goodhart's Law visualization effectively communicates the concept through animation
5. Q-learning in gridworld is a great medium for demonstrating reward hacking intuitively

## Topics Covered (Unique to Portfolio)
- Goodhart's Law (4 variants)
- Reward hacking & specification gaming
- RLHF pipeline mechanics (SFT → RM → PPO)
- Overoptimization / reward model collapse
- Bradley-Terry preference model
- Proxy reward impossibility theorem (Skalse et al.)
- Constitutional AI (Anthropic)
- AI Safety via Debate (Irving et al.)
- Scalable oversight comparison (Debate vs RLHF vs IDA vs Recursive RM)
- KL divergence penalty in PPO
