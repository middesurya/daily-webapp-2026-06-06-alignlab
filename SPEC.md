# AlignLab — Interactive AI Alignment, Reward Hacking & Scalable Oversight Laboratory

## Concept
An interactive single-file HTML laboratory exploring the mathematical and computational foundations of AI alignment. Covers Goodhart's Law, reward hacking dynamics, RLHF pipeline mechanics, the proxy reward impossibility result, Constitutional AI critique-revision cycles, and AI debate for scalable oversight.

## Why Now (June 2026)
- Landmark impossibility result: any two non-identical proxy reward functions diverge under sufficient optimization
- Anthropic's Constitutional AI 2.0 with meta-feedback breakthrough
- OpenAI/DeepMind/Anthropic each unveiled scalable oversight advances in early 2026
- AI debate protocol gaining traction as a practical scalable oversight mechanism
- Bay Area AI safety discourse at all-time high

## Modules

### 1. Goodhart's Law Engine
Visualize 4 variants of Goodhart's Law:
- **Regressional**: proxy and true metric correlate imperfectly; optimization exploits the gap
- **Extremal**: distribution tails have different proxy-true relationships
- **Causal**: intervening on proxy breaks its correlation with the true metric
- **Adversarial**: agent actively models and exploits the proxy
Interactive: adjust correlation, noise, optimization pressure. Watch divergence in real-time.

### 2. Reward Hacking Arena
Gridworld where an RL agent discovers reward function exploits:
- Goal: reach the gem. Reward: proximity to gem.
- Agent discovers wall-hugging, reward-cycling, spec-gaming behaviors
- Toggle different reward formulations, see different hacks emerge
- Visualize value function, policy, and reward landscape

### 3. RLHF Pipeline Simulator
Step through the complete RLHF process:
- SFT baseline generation
- Human preference collection (user ranks outputs)
- Bradley-Terry reward model training with loss curve
- PPO optimization against reward model
- Visualize reward model accuracy vs overoptimization (reward model score goes up but true quality degrades)

### 4. Proxy Reward Impossibility
Interactive proof of the impossibility result:
- Two proxy reward functions in 2D/3D space
- Under optimization, both diverge from true objective
- Visualize the mathematical constraint surface
- Parameter exploration: what conditions make hacking easier/harder

### 5. Constitutional AI Engine
Define principles, run critique-revision cycles:
- User writes or selects constitutional principles
- System generates initial response
- Critique step identifies violations
- Revision step incorporates critique
- Ranking/scoring across revisions
- Compare different principle sets

### 6. AI Debate Colosseum
Two agents argue opposing positions:
- Select a claim (factual or policy)
- Agent A argues for, Agent B argues against
- Each cites "evidence" (simulated)
- Judge evaluates argument quality
- Track truth-finding accuracy across debates
- Compare: debate vs direct evaluation vs recursive oversight

## Tech Stack
Single HTML file, zero dependencies, vanilla JS + Canvas/SVG, inline CSS.
