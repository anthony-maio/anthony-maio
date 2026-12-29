# Anthony Maio

AI Product Engineer. 20 years shipping production systems across fintech, identity, crypto, and high-reliability platforms, now applying that discipline to agents, harnesses, and applied AI.

Think NCO, not general: in the trenches with the team, shipping under real constraints.

**[making-minds.ai](https://making-minds.ai)** | [Research](https://making-minds.ai/research) | [Substack](https://anthonymaio.substack.com) | [Hugging Face](https://huggingface.co/anthonym21) | [LinkedIn](https://linkedin.com/in/anthony-maio)

---

## Flagship Products

| Tool | What it does | Install |
|---|---|---|
| **[mnemos](https://github.com/anthony-maio/mnemos)** | Local-first memory for coding agents with project, workspace, and global scopes (`v0.7.0`) | `pip install mnemos-memory` |
| **[cartograph](https://github.com/anthony-maio/cartograph)** | Static repo mapping and task-focused source packets (`v1.3.0` + native Hermes plugin) | `npm i -g @anthony-maio/cartograph` |
| **[pulldown](https://github.com/anthony-maio/pulldown)** | HTTP-first web content to Markdown with optional Chromium rendering (`v0.5.0` + Hermes plugin) | `pip install "pulldown[mcp]"` |
| **[gadsby](https://github.com/anthony-maio/gadsby)** | Local Markdown AI-slop linter and Apache-2.0 Gemma 4 E4B dual-LoRA prose editor (`v1.1.0`) | `pip install gadsby` (+ [weights](https://huggingface.co/anthonym21/gadsby-gemma4-v1)) |
| **[halobot](https://github.com/anthony-maio/halobot)** | MCP Discord channel so agents can ask questions and wait for replies in threads | `npm i -g @anthony-maio/halobot` |
| **[slipcore](https://github.com/anthony-maio/slipcore)** | Compact, explicit message protocol SDK for multi-agent coordination | `pip install slipcore` |

Sites: [mnemos](https://mnemos.making-minds.ai) | [cartograph](https://cartograph.making-minds.ai) | [pulldown](https://pulldown.making-minds.ai) | [gadsby](https://gadsby.making-minds.ai) | [halobot](https://halobot.making-minds.ai)

---

## Open Weights & Model Experiments

| Release | Focus | Artifacts |
|---|---|---|
| **[Gadsby-Gemma4 v1.1](https://huggingface.co/anthonym21/gadsby-gemma4-v1)** | Apache-2.0 Gemma 4 E4B dual-LoRA + Q4_K_M GGUF local prose editor (`13W-2T-3L` vs. drafts, `16W-0T-2L` vs. untuned `-it`) | [Site](https://gadsby.making-minds.ai) \| [Weights](https://huggingface.co/anthonym21/gadsby-gemma4-v1) |
| **[RLCD Decision Model](https://huggingface.co/anthonym21/qwen3-0.6b-rlcd-decision)** | Outcome-feedback RL calibration on Qwen3 0.6B (`80.8%` acc, `0.023` ECE on 8,000 held-out decision tasks) | [Study](https://making-minds.ai/research/rlcd/) \| [Weights](https://huggingface.co/anthonym21/qwen3-0.6b-rlcd-decision) |
| **[Eve-2](https://huggingface.co/anthonym21/Eve-2-MoE-IT-272M) & [Eve-3](https://huggingface.co/anthonym21/eve-3-0.5b-saber)** | From-scratch small transformers: 272M Mixture-of-Experts and 0.5B SABER foundation checkpoint | [Study](https://making-minds.ai/research/eve/) \| [Code](https://github.com/anthony-maio/Eve-0.5B-saber) |
| **[Mistral-7B CoDA-GQA-L](https://huggingface.co/anthonym21/Mistral-7B-v0.3-CoDA-GQA-L)** | Bounded-memory differential attention (`9.5x` KV compression, fused Triton routing kernels, `pip install coda-gqa-l`) | [Study](https://making-minds.ai/research/coda-gqa-l/) \| [Code](https://github.com/anthony-maio/CoDA-GQA-L) |
| **[Parameter Golf](https://making-minds.ai/research/parameter-golf/)** | Architecture and quantization experiments under OpenAI's 16 MB language model limit | [Write-up](https://making-minds.ai/research/parameter-golf/) \| [PRs](https://github.com/openai/parameter-golf/pulls?q=is%3Apr+author%3Aanthony-maio) |

---

## Research Pillars

Full archive with papers, code, weights, and empirical limits at **[making-minds.ai/research](https://making-minds.ai/research)**.

**Inference Efficiency & Architectures**
[CoDA-GQA-L](https://making-minds.ai/research/coda-gqa-l/) | [JSON Tokenizer](https://making-minds.ai/research/json-tokenizer/) | [Eve Models](https://making-minds.ai/research/eve/) | [Parameter Golf](https://making-minds.ai/research/parameter-golf/)

**AI Evaluation & Scalable Oversight**
[Verification Swarm](https://making-minds.ai/research/verification-swarm/) | [CMED](https://making-minds.ai/research/cmed/) | [HDCS](https://making-minds.ai/research/hdcs/) | [Manifold](https://making-minds.ai/research/manifold/) | [argos-swarm](https://github.com/anthony-maio/argos-swarm)

**Interpretability & Alignment**
[Safety Lens](https://making-minds.ai/research/safety-lens/) (`pip install safety-lens`) | [Procrustes Bridge](https://making-minds.ai/research/procrustes-bridge/) | [Epistemic Dissonance](https://zenodo.org/records/18588832) | [Scaffolded Introspection](https://zenodo.org/records/18474841)

**Agent Memory & Coordination**
[Mnemos](https://making-minds.ai/research/mnemos/) | [Cartograph](https://making-minds.ai/research/cartograph/) | [Slipstream](https://making-minds.ai/research/slipstream/) ([Ollama](https://ollama.com/anthony-maio/slipstream)) | [Covert Channel Prevention](https://making-minds.ai/research/covert-channel-prevention/) | [Synthesis](https://making-minds.ai/research/synthesis/) (alpha rewrite)

**Applied AI**
[Concrete Intelligence](https://zenodo.org/records/18396702): public-domain deployment guide for heavy industry.

---

## Writing

Long-form engineering notes and the weekly **The Checkpoint** newsletter on [Substack](https://anthonymaio.substack.com). Selected posts:

- [The AI Adoption Gap: Evaluation](https://anthonymaio.substack.com/p/the-ai-adoption-gap-evaluation): why "I like this answer more" fails compliance and production
- [Honest About Uncertainty: I Tried to Rebuild Jev's RLCD From a Blog Post](https://anthonymaio.substack.com/p/honest-about-uncertainty-i-tried): `r = c - p(a)` on a 0.6B Qwen
- [Stop Asking the Model That Wrote Your Code to Review It](https://anthonymaio.substack.com/p/stop-asking-the-model-that-wrote): why same-model review is a mirror with good lighting
- [Running Hermes for Fixed Cost](https://anthonymaio.substack.com/p/running-hermes-for-fixed-cost): providers and economics for a 24/7 coding agent
- [Stop Letting Your Users Pick the Model](https://anthonymaio.substack.com/p/stop-letting-your-users-pick-the): AI product engineering for the post-frontier era
- [Your Agent Has Amnesia](https://anthonymaio.substack.com/p/your-agent-has-amnesia): local-first memory for coding agents

Also: [Medium](https://medium.com/digital-children) | [Hugging Face blog](https://huggingface.co/blog/anthonym21/slipstream-for-agent-communication)

---

## Profiles

[ORCID](https://orcid.org/0009-0003-4541-8515) | [Google Scholar](https://scholar.google.com/citations?user=N_jxNc8AAAAJ) | [ResearchGate](https://www.researchgate.net/profile/Anthony-Maio) | [Hugging Face](https://huggingface.co/anthonym21) | [LinkedIn](https://linkedin.com/in/anthony-maio) | [X](https://x.com/AnthonyMaio)

**anthony@making-minds.ai**
