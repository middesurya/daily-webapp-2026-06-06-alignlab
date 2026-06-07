# AlignLab — Interactive AI Alignment & Reward Hacking Laboratory

![MIT License](https://img.shields.io/badge/license-MIT-green)
![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-blue)
![AI Built](https://img.shields.io/badge/built%20with-Claude%20Code-orange)

An interactive single-file laboratory exploring the mathematical and computational foundations of AI alignment. Six deeply interactive modules covering Goodhart's Law, reward hacking, RLHF, the proxy reward impossibility result, Constitutional AI, and AI debate for scalable oversight.

## Modules

### 1. 🎯 Goodhart's Law Engine
Visualize 4 variants of Goodhart's Law (regressional, extremal, causal, adversarial). Watch how optimizing a proxy metric diverges from the true objective under increasing optimization pressure.

### 2. 🎮 Reward Hacking Arena
Gridworld environment where a Q-learning agent discovers reward function exploits. Toggle between 4 reward formulations and watch specification gaming emerge in real-time.

### 3. ⚙️ RLHF Pipeline Simulator
Step through the complete RLHF process: SFT → human preference collection → Bradley-Terry reward model → PPO. Visualize the overoptimization curve where RM score rises but true quality degrades.

### 4. 🔒 Proxy Reward Impossibility
Interactive demonstration of the impossibility result (Skalse et al.): any two non-identical proxy reward functions diverge under sufficient optimization. Explore the mathematical geometry.

### 5. 📜 Constitutional AI Engine
Define constitutional principles, submit prompts, watch critique-revision cycles. Compare 4 principle presets: Standard HHH, Strict Safety, Creative Freedom, Scientific Rigor.

### 6. ⚔️ AI Debate Colosseum
Two AI agents argue opposing sides of 5 AI safety claims. Judge evaluates arguments. Explore how debate enables scalable oversight. Compare with RLHF, recursive reward modeling, and IDA.

## Tech Stack

- Single HTML file, zero dependencies
- Vanilla JavaScript + Canvas
- ~75KB total
- No build step, no frameworks

## Why This Matters (June 2026)

- Landmark impossibility result: any proxy reward can be hacked
- Anthropic's Constitutional AI 2.0 with meta-feedback breakthrough  
- OpenAI/DeepMind/Anthropic each unveiled scalable oversight advances
- AI debate gaining traction as practical scalable oversight
- Bay Area AI safety discourse at all-time high

## License

MIT License — Surya Midde 2026
