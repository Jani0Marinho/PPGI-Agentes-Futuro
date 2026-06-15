# Agentes Inteligentes no Futuro

Knowledge base of the **Futuro** team — the future of intelligent agents: world models, latent planning, and the path from Generative AI → Agentic AI → **Physical AI**.

Built from the team's two presentations and the LeCun-lineage research papers they cite (JEPA → V-JEPA 2 → LeWorldModel → HWM), plus the broader agentic-AI landscape. Structured to mirror the *present* team's Notion (Articles / Best Practices / Experiments / Costs).

> **Team:** Athus Vasconcellos · José Janio de Castro Junior · Aylla de Melo Lino

---

## From Present Agents to Future Agents

Present intelligent agents are primarily language-based, tool-using, and software-centered.  
Future agents are expected to become multimodal, world-grounded, and capable of planning under real-world constraints.

This section extends the *present agents* guideline by describing that transition: from digital agents that use tools to future agents that perceive, model, and plan in the world.

---

## Pages

| Page | What's inside | Mirrors (present team) |
| --- | --- | --- |
| [Foundations - From Present to Future Agents](Foundations%20-%20From%20Present%20to%20Future%20Agents.md) | Conceptual bridge from present-day software agents to future multimodal, world-grounded agents; includes core principles, conceptual shift, and open challenges | *Bridge between present and future sections* |
| [Articles - World Models & Agentic AI](Articles%20-%20World%20Models%20%26%20Agentic%20AI.md) | One summary block per paper — title, source PDF, key findings | *Articles - Skills* |
| [Best Practices - Future Agents & World Models](Best%20Practices%20-%20Future%20Agents%20%26%20World%20Models.md) | Guideline from the two decks: 3 eras of AI, autonomy levels, world-model architecture, planning, risks & governance, checklist | *Best Practices - Subagents / SDD* |
| [Experiments - World Model Benchmarks](Experiments%20-%20World%20Model%20Benchmarks.md) | Digest of benchmark 
results reported in the papers (HWM, Temporal Straightening, LeWorldModel, V-JEPA 2.1, ablations) | *Experiments - Sub-Agents* |
| [Costs - Compute & Efficiency](Costs%20-%20Compute%20%26%20Efficiency.md) | "Cost" as compute/energy: latent planning 48× faster, model sizes, training/data cost, edge energy | *Tokens & IA 2026* |



> **Sourcing note:** every number is quoted from its source PDF. The *Experiments* and *Costs* pages carry no native team data, so they are grounded in figures the papers themselves report (flagged at the top of each page). Nothing was estimated by hand — in line with the project's "zero mocks / no guessing" rule.

---

## Source material (`pdfs/`)

**Team presentations**
- 📄 [1_Agentes Inteligentes no Futuro.pdf](pdfs/1_Agentes%20Inteligentes%20no%20Futuro.pdf) — overview, autonomy levels, digital→physical, world foundation models (37 slides)
- 📄 [2_Agentes Inteligentes no Futuro - 2 Apresentação.pdf](pdfs/2_Agentes%20Inteligentes%20no%20Futuro%20-%202%20Apresenta%C3%A7%C3%A3o.pdf) — deep dive on LeCun's JEPA program (26 slides)

**Research papers**
| File | Paper | arXiv / venue |
| --- | --- | --- |
| [LeCun_Path_Towards_Autonomous_Machine_Intelligence.pdf](pdfs/LeCun_Path_Towards_Autonomous_Machine_Intelligence.pdf) | A Path Towards Autonomous Machine Intelligence | OpenReview, 2022 |
| [Tong_Beyond_Language_Modeling_Multimodal.pdf](pdfs/Tong_Beyond_Language_Modeling_Multimodal.pdf) | Beyond Language Modeling: An Exploration of Multimodal Pretraining | arXiv:2603.03276 |
| [MurLabadia_V-JEPA_2.1.pdf](pdfs/MurLabadia_V-JEPA_2.1.pdf) | V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning | arXiv:2603.14482 |
| [Maes_LeWorldModel_JEPA.pdf](pdfs/Maes_LeWorldModel_JEPA.pdf) | LeWorldModel: Stable End-to-End JEPA from Pixels | arXiv:2603.19312 |
| [Wang_Temporal_Straightening_Latent_Planning.pdf](pdfs/Wang_Temporal_Straightening_Latent_Planning.pdf) | Temporal Straightening for Latent Planning | arXiv:2603.12231 |
| [Zhang_Hierarchical_Planning_Latent_World_Models.pdf](pdfs/Zhang_Hierarchical_Planning_Latent_World_Models.pdf) | Hierarchical Planning with Latent World Models (HWM) | arXiv:2604.03208 |
| [Molinari_Pervasive_Distributed_Agentic_GenAI.pdf](pdfs/Molinari_Pervasive_Distributed_Agentic_GenAI.pdf) | Towards Pervasive Distributed Agentic Generative AI | arXiv:2506.13324 |

---

## The thread tying it together

> "LLMs predict the next word; World Models predict the next state of the world."

The central argument: **LLMs alone are insufficient for agents that act in the physical world**. The path forward runs through **world models** that predict in latent space, plan via model-predictive control, and scale through hierarchy. The recurring open problem across every paper is **long-horizon error accumulation** — and the two complementary fixes are improving the **geometry** of the latent space (Temporal Straightening) and imposing **structure** on the search (Hierarchical Planning / HWM).
