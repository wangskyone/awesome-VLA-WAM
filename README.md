<a id="top"></a>

<h1 align="center">Awesome VLA–WAM</h1>

<p align="center">
  <strong>Vision-Language-Action · World Action Models · Agentic Robotics</strong><br>
  A curated, quality-gated reading list for embodied intelligence.
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/Curated-2026--10--15-0A7F5A?style=flat-square&amp;labelColor=253449" alt="Curated 2026-10-15">
  <a href="#curation-policy"><img src="https://img.shields.io/badge/Core%20paper%20lists-10%20each-3F88D6?style=flat-square&amp;labelColor=253449" alt="Core paper lists keep 10 entries each"></a>
</p>

<p align="center">
  <a href="#contents">Explore the papers</a> &nbsp; · &nbsp;
  <a href="#surveys-and-definitions">Start with surveys</a> &nbsp; · &nbsp;
  <a href="#contributing">Contribute</a>
</p>

<p align="center">
  <img src="assets/awesome-vla-wam-hero-cartoon.png" alt="Cartoon robot arm surrounded by four research directions: agentic robotics, world action models, VLA failure detection and correction, and efficient VLA." width="880">
</p>

<h2 align="center">🤖 <a href="https://github.com/wangskyone/Daily-RUA">Daily RUA · Robot-Use Agent Papers</a></h2>

<p align="center">
  🧠 Robot LLM training &nbsp; · &nbsp; 🧪 Benchmarks &amp; data &nbsp; · &nbsp; 🦾 Action &amp; control &nbsp; · &nbsp; ⚡ Efficiency &amp; latency
</p>

<p align="center"><strong><a href="https://github.com/wangskyone/Daily-RUA#latest-papers">Browse the latest papers in each track →</a></strong></p>

## Contents

<table>
  <tr>
    <td width="50%" valign="top">
      <br>
      <p><a href="#agentic-robotics-new-trend"><img src="assets/icons/agentic-robotics.svg" width="48" height="48" alt="Agentic Robotics"></a></p>
      <h3>01 · Agentic Robotics</h3>
      <p><strong>📚 <a href="https://github.com/wangskyone/Daily-RUA#latest-papers">Daily RUA · Latest robot-use agent papers →</a></strong></p>
      <p>Long-horizon embodied agents, planning, memory, tools, and skill orchestration.</p>
      <p><a href="#agentic-robotics-new-trend"><strong>Explore papers →</strong></a> &nbsp; · &nbsp; <a href="AGENTIC_ROBOTICS.md">Full archive</a></p>
    </td>
    <td width="50%" valign="top">
      <br>
      <p><a href="#world-action-models"><img src="assets/icons/world-action-models.svg" width="48" height="48" alt="World Action Models"></a></p>
      <h3>02 · World Action Models</h3>
      <p>Video foresight, vision-language models, and predictive latent dynamics.</p>
      <p><a href="#world-action-models"><strong>Explore papers →</strong></a> &nbsp; · &nbsp; <a href="WORLD_ACTION_MODELS.md">Full archive</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <br>
      <p><a href="#vla-failure-detection-and-correction"><img src="assets/icons/failure-correction.svg" width="48" height="48" alt="Failure Detection &amp; Correction"></a></p>
      <h3>03 · Failure Detection &amp; Correction</h3>
      <p>Feedback, verification, recovery, and online adaptation for reliable VLA systems.</p>
      <p><a href="#vla-failure-detection-and-correction"><strong>Explore papers →</strong></a> &nbsp; · &nbsp; <a href="VLA_FAILURE_DETECTION_AND_CORRECTION.md">Full archive</a></p>
    </td>
    <td width="50%" valign="top">
      <br>
      <p><a href="#efficient-vla"><img src="assets/icons/efficient-vla.svg" width="48" height="48" alt="Efficient VLA"></a></p>
      <h3>04 · Efficient VLA</h3>
      <p>Compression, adaptation, action tokenization, and efficient deployment.</p>
      <p><a href="#efficient-vla"><strong>Explore papers →</strong></a> &nbsp; · &nbsp; <a href="EFFICIENT_VLA.md">Full archive</a></p>
    </td>
  </tr>
</table>

<p align="center">
  <strong>Reference shelf</strong> &nbsp; · &nbsp;
  <a href="#surveys-and-definitions">Surveys &amp; Definitions</a> &nbsp; · &nbsp;
  <a href="#benchmarks-for-robustness-and-evaluation">Benchmarks &amp; Evaluation</a>
</p>

> **Reading guide** · Core lists keep the **10 newest qualifying papers**; linked archives retain the longer history. Reference sections may be shorter.<br>
> **Relevance** · ⭐⭐⭐ direct fit &nbsp; · &nbsp; ⭐⭐ adjacent/supporting &nbsp; · &nbsp; ⭐ background/context.

<a id="curation-policy"></a>

<details>
<summary><strong>Curation policy &amp; scope</strong></summary>

> **Core lists:** Every primary paper table or subsection in this README keeps
> exactly the 10 newest qualifying papers, ordered by available arXiv date or
> identifier. The linked archive documents retain the longer historical lists.
>
> **Reference lists:** Surveys and Definitions, and Benchmarks for Robustness
> and Evaluation, are compact reference sections and may contain fewer than 10
> entries when fewer items are retained.
>
> **Relevance:** ⭐⭐⭐ direct fit · ⭐⭐ adjacent/supporting · ⭐ background/context.

The agentic robotics section requires an explicit embodied-agent layer that
coordinates multi-step physical execution through high-level planning, memory,
tool or skill discovery and composition, VLA/VLM or policy orchestration,
recovery, or online policy self-improvement. Pure navigation or VLN policies
without another agentic robotics capability are out of scope. Standalone prompt
optimization, generic exploration, or low-level VLA improvements without this
agent-level role are also out of scope.
The failure detection/correction section is not a one-to-one heading in the source
repository; it groups papers that are closely related through environment
feedback, self-improvement, verification, closed-loop learning, preference
alignment, online planning, or robustness evaluation.

</details>

<details>
<summary><strong>Research activity · Monthly paper counts</strong></summary>

<p align="center">
  <img src="assets/vla-wam-papers-by-month.gif" alt="Animated monthly paper counts by category" width="880">
</p>

The animation tracks papers added since January 2026. It is regenerated from
the arXiv identifiers in this README with
[`scripts/generate_monthly_paper_chart.py`](scripts/generate_monthly_paper_chart.py).

</details>

---

## Agentic Robotics (New Trend)

![Updated](https://img.shields.io/badge/Updated-2026--12--24-7D5CC6?style=flat-square&labelColor=253449)

[Browse the full archive →](AGENTIC_ROBOTICS.md)

This emerging line treats robot foundation models as components inside a
broader embodied-agent loop. Papers belong here only when the agent layer is
central to coordinating physical multi-step execution through planning,
memory, tool or skill composition, policy orchestration, recovery, or online
self-improvement; pure navigation-only or VLN policies are out of scope.

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **StreamingRUA** | StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents. | [arXiv](https://arxiv.org/abs/2612.37232) · [Code](https://github.com/mikamikasuki/StreamingRUA) | ⭐⭐⭐ |
| **ResetBot** | Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis. | [arXiv](https://arxiv.org/abs/2612.31359) | ⭐⭐⭐ |
| **Safety Handshakes** | Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems. | [arXiv](https://arxiv.org/abs/2612.27056) | ⭐⭐⭐ |
| **RehearseBot** | RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation. | [arXiv](https://arxiv.org/abs/2612.24939) · [Project](https://rehearsebot.github.io/) | ⭐⭐⭐ |
| **PhysHow** | PhysHow: Grounding Procedural Knowledge into Physical Experience. | [arXiv](https://arxiv.org/abs/2612.17324) · [Project](https://physhow.github.io/) | ⭐⭐⭐ |
| **PyRUA-Coder 1.0** | PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent. | [arXiv](https://arxiv.org/abs/2612.17172) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder) | ⭐⭐⭐ |
| **CoEvoDAgger** | CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation. | [arXiv](https://arxiv.org/abs/2612.13474) | ⭐⭐⭐ |
| **Agentic Data Curation** | Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates. | [arXiv](https://arxiv.org/abs/2612.06252) · [Code](https://github.com/XinyueZhuXY/agentic-data-curation) | ⭐⭐⭐ |
| **WASD** | WASD: Writing Agents Steer Dreams. | [arXiv](https://arxiv.org/abs/2612.02446) · [Project](https://wasd-tasl.github.io/) | ⭐⭐⭐ |
| **Harness²** | Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation. | [arXiv](https://arxiv.org/abs/2611.41846) · [Project](https://galaxygeneralrobotics.github.io/Harness-2/) | ⭐⭐⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## Surveys and Definitions

![Updated](https://img.shields.io/badge/Updated-2026--08--22-A98032?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **Embodied Brains Roadmap** | From World Action Models to Embodied Brains: A Roadmap for Open-World Physical Intelligence. | [arXiv](https://arxiv.org/abs/2607.11689) | ⭐⭐⭐ |
| **VLA Review: UAV and Bimanual** | Vision Language Action (VLA) Models for Unmanned Aerial Robotics and Bimanual Manipulation: A Review. | [arXiv](https://arxiv.org/abs/2607.06706) | ⭐⭐⭐ |
| **World Action Models Tutorial** | From World Models to World Action Models: A Concise Tutorial for Robotics. | [arXiv](https://arxiv.org/abs/2607.00836) · [Website](https://clearlab-sustech.github.io/WorldModelSurvey/) · [Code](https://github.com/clearlab-sustech/WorldModelSurvey) | ⭐⭐⭐ |
| **World Model for Robot Learning** | World Model for Robot Learning: A Comprehensive Survey. | [arXiv](https://arxiv.org/abs/2605.00080) · [Website](https://ntumars.github.io/wm-robot-survey/) · [Code](https://github.com/NTUMARS/Awesome-World-Model-for-Robotics-Policy) | ⭐⭐⭐ |
| **Embodied Agentic AI** | Towards Embodied Agentic AI: Review and Classification of LLM- and VLM-Driven Robot Autonomy and Interaction. | [arXiv](https://arxiv.org/abs/2508.05294) | ⭐⭐⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## World Action Models

![Updated](https://img.shields.io/badge/Updated-2026--12--24-1FA7A3?style=flat-square&labelColor=253449)

[Browse the full archive →](WORLD_ACTION_MODELS.md)

**Jump to:** [Robustness & Security](#robustness-and-security) · [Video Generation](#video-generation-based-wam) · [VLM-Based](#vlm-based-wam) · [Efficient Inference](#efficient-inference-for-wams) · [Latent Dynamics](#wam-from-scratch-and-latent-dynamics)

### Robustness and Security

![Updated](https://img.shields.io/badge/Updated-2026--11--27-1FA7A3?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **HOG-WAM** | HOG-WAM: Improving Visual Robustness through Future Gradient Prediction. | [arXiv](https://arxiv.org/abs/2611.34811) · [Code](https://github.com/iPPLab/HOG-WAM) | ⭐⭐⭐ |
| **SteerTrace** | SteerTrace: Tracing How Target Attacks Steer World Action Models. | [arXiv](https://arxiv.org/abs/2611.25719) | ⭐⭐⭐ |
| **PICA-WAM** | PICA-WAM: Visual Perturbation Invariance via Cross-Appearance Self-Alignment in World Action Models. | [arXiv](https://arxiv.org/abs/2610.26813) · [Code](https://github.com/YudeZou/PICA-WAM-release) | ⭐⭐⭐ |
| **TAPDreamer** | TAPDreamer: Transferable Adversarial Patches for World Action Models. | [arXiv](https://arxiv.org/abs/2610.06814) · [Project](https://tapdreamer.github.io/) | ⭐⭐⭐ |

### Video-Generation-Based WAM

![Updated](https://img.shields.io/badge/Updated-2026--12--18-1FA7A3?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **Cardea** | Cardea: Learning How Much Robot Policies Should Rely on Imagination. | [arXiv](https://arxiv.org/abs/2612.27229) · [Project](https://orangesodahub.github.io/Cardea/) · [Code](https://github.com/UMass-Embodied-AGI/Cardea) | ⭐⭐⭐ |
| **Sage-DexMan** | Grounding Dexterous World Action Models in Physical Representations. | [arXiv](https://arxiv.org/abs/2612.24998) | ⭐⭐⭐ |
| **TouchCompass** | Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation. | [arXiv](https://arxiv.org/abs/2612.13532) · [Project](https://bl9cksheep.github.io/touch-in-the-loop/) · [Code](https://github.com/bl9cksheep/touch-in-the-loop-code) | ⭐⭐⭐ |
| **WAX** | WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning. | [arXiv](https://arxiv.org/abs/2612.06185) | ⭐⭐⭐ |
| **WVP** | Wrist-Camera Video Diffusion as Generalizable Robot Policies. | [arXiv](https://arxiv.org/abs/2611.31079) · [Project](https://wrist-video-policy.github.io/) | ⭐⭐⭐ |
| **Ego4Gen** | Ego4Gen: Generating Geometry-Grounded Motion Tokens as a World-Action Interface. | [arXiv](https://arxiv.org/abs/2611.27513) | ⭐⭐⭐ |
| **FLUX-mimic** | Video-Action Models for Data-Efficient Industrial Manipulation. | [arXiv](https://arxiv.org/abs/2611.15974) | ⭐⭐⭐ |
| **Rolling-WAM** | Rolling-WAM: World Action Models with Rolling Imagination. | [arXiv](https://arxiv.org/abs/2609.30247) · [Project](https://rolling-wam.github.io/) | ⭐⭐⭐ |
| **CLAP** | CLAP: Cross-Embodiment Video World Models are Zero-Shot Physical Simulators. | [arXiv](https://arxiv.org/abs/2608.27406) · [Project](https://omni-clap.github.io/) | ⭐⭐⭐ |
| **TacPAC** | TacPAC: Tactile Prediction and Real-Time Action Correction in World-Action Models for Contact-Rich Manipulation. | [arXiv](https://arxiv.org/abs/2609.05266) · [Code](https://github.com/LogosRoboticsGroup/TacPAC) | ⭐⭐⭐ |

### VLM-Based WAM

![Updated](https://img.shields.io/badge/Updated-2026--12--12-1FA7A3?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **WarpGeo-VLA** | Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation. | [arXiv](https://arxiv.org/abs/2612.17206) | ⭐⭐⭐ |
| **AgentWorld** | Learning Agent-Centric Vision-Language-Action World Models for Autonomous Driving. | [arXiv](https://arxiv.org/abs/2611.22880) · [Project](https://AgentWorld-AD.github.io) | ⭐⭐⭐ |
| **ForeTime-VLA** | ForeTime-VLA: Causal Future-Token Distillation from a World Action Model for Conveyor-Belt Manipulation. | [arXiv](https://arxiv.org/abs/2608.20735) | ⭐⭐⭐ |
| **HyWorldVLA** | HyWorldVLA: A Vision-Language-Action Model with Hybrid World Modeling for Autonomous Driving. | [arXiv](https://arxiv.org/abs/2607.20988) | ⭐⭐⭐ |
| **DSWAM** | DSWAM: A Dual-System World Action Foundation Model for Fine-Grained Robot Manipulation. | [arXiv](https://arxiv.org/abs/2607.04927) | ⭐⭐⭐ |
| **FutureNav** | FutureNav: Unified World-Action Modeling for Vision-and-Language Navigation. | [arXiv](https://arxiv.org/abs/2606.30367) | ⭐⭐⭐ |
| **WLA** | World-Language-Action Model for Unified World Modeling, Language Reasoning, and Action Synthesis. | [arXiv](https://arxiv.org/abs/2606.05979) · [Website](https://github.com/SJTU-DENG-Lab/WLA) | ⭐⭐⭐ |
| **CKT-WAM** | CKT-WAM: Parameter-Efficient Context Knowledge Transfer Between World Action Models. | [arXiv](https://arxiv.org/abs/2605.06247) · [Website](https://github.com/YuhuaJiang2002/CKT-WAM) | ⭐⭐ |
| **World-Value-Action Model** | World-Value-Action Model: Implicit Planning for Vision-Language-Action Systems. | [arXiv](https://arxiv.org/abs/2604.14732) | ⭐⭐⭐ |
| **WoG** | World Guidance World Modeling in Condition Space for Action Generation. | [arXiv](https://arxiv.org/abs/2602.22010) · [Website](https://selen-suyue.github.io/WoGNet/) | ⭐⭐ |

### Efficient Inference for WAMs

![Updated](https://img.shields.io/badge/Updated-2026--12--24-1FA7A3?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **OneFlow** | Parallelizing Flows for One-Pass Action Generation. | [arXiv](https://arxiv.org/abs/2612.37079) · [Project](https://ky-ji.github.io/oneflow/) · [Code](https://github.com/ky-ji/OneFlow) | ⭐⭐⭐ |
| **PSF** | Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs. | [arXiv](https://arxiv.org/abs/2612.30683) · [Code](https://github.com/ZYT-AIM/PSF) | ⭐⭐⭐ |
| **SpeedWAM** | SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation. | [arXiv](https://arxiv.org/abs/2612.02078) · [Project](https://speedwam.github.io/) | ⭐⭐⭐ |
| **DINO-WAM** | DINO-WAM: What Matters for Compact World-Action Learning in Visual Feature Space. | [arXiv](https://arxiv.org/abs/2611.41489) · [Project](https://davoodsz.github.io/DINO-WAM.github.io/) | ⭐⭐⭐ |
| **Parvulus** | Parvulus: A 10M-Scale World Action Model for Robot Manipulation. | [arXiv](https://arxiv.org/abs/2611.37870) · [Project](https://aasivas.github.io/Parvulus/) · [Code](https://github.com/aasivas/Parvulus) | ⭐⭐⭐ |
| **iWAM** | iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction. | [arXiv](https://arxiv.org/abs/2611.33141) | ⭐⭐⭐ |
| **LAQ** | Don't Lose the Future: Latent-Aware 4-Bit Quantization of World Action Models. | [arXiv](https://arxiv.org/abs/2611.25614) | ⭐⭐⭐ |
| **CF-Prune** | Complementary Future Token Pruning for World Action Models. | [arXiv](https://arxiv.org/abs/2610.19957) | ⭐⭐⭐ |

### WAM from Scratch and Latent Dynamics

![Updated](https://img.shields.io/badge/Updated-2026--11--20-1FA7A3?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **Z-sight** | Z-sight: Unifying Vision-Language-Action and Latent World Modeling. | [arXiv](https://arxiv.org/abs/2611.24940) · [Project](https://junjieye.com/Z-sight/) | ⭐⭐⭐ |
| **ThinkWAM** | ThinkWAM: Rethinking Latent Futures for Action Refinement. | [arXiv](https://arxiv.org/abs/2611.21258) · [Project](https://thinkwam-project.github.io/) · [Code](https://github.com/HaoyunT/Thinkwam) | ⭐⭐⭐ |
| **WATO** | Joint World Action Models through Differentiable Trajectory Optimization. | [arXiv](https://arxiv.org/abs/2611.17626) | ⭐⭐⭐ |
| **MetaWAM** | From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models. | [arXiv](https://arxiv.org/abs/2611.14365) · [Code](https://github.com/showlab/MetaWAM) | ⭐⭐⭐ |
| **SWAM** | SWAM: Scaling World Action Models with Cross-Modal Alignment. | [arXiv](https://arxiv.org/abs/2611.12870) · [Project](https://char-lotte-xia.github.io/swam-official/) · [Code](https://github.com/shaaaaron/SWAM) | ⭐⭐⭐ |
| **MDF++** | MDF++: Visuo-Tactile World Action Model with End-to-end Representation Learning. | [arXiv](https://arxiv.org/abs/2611.09293) · [Project](https://jointmdf.github.io/) | ⭐⭐⭐ |
| **GPWM** | GPWM: Modeling the World as 3D Particle Motion. | [arXiv](https://arxiv.org/abs/2611.08338) · [Project](https://robertren1122.github.io/gpwm/) | ⭐⭐⭐ |
| **La-JEPA** | La-JEPA: Compact Robot Policies with Latent World Modeling. | [arXiv](https://arxiv.org/abs/2611.08156) · [Code](https://github.com/mt-clemente/lajepa) | ⭐⭐⭐ |
| **OSWAM** | OSWAM: An Effective World Action Model with One-Step Action Generation. | [arXiv](https://arxiv.org/abs/2610.35850) · [Project](https://gwenzhang.github.io/OSWAM/) | ⭐⭐⭐ |
| **UniFlowWAM** | UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry. | [arXiv](https://arxiv.org/abs/2610.30991) | ⭐⭐⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## VLA Failure Detection and Correction

![Updated](https://img.shields.io/badge/Updated-2026--12--24-E16A5C?style=flat-square&labelColor=253449)

[Browse the full archive →](VLA_FAILURE_DETECTION_AND_CORRECTION.md)

These papers are useful entry points for failure-aware VLA systems, especially
when the method uses feedback, online adaptation, closed-loop correction,
self-evaluation, or policy/world-model co-improvement.

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **COMET** | Learning to Generalize across Visual Domains for Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2612.37227) · [Project](https://floy4.github.io/comet/) | ⭐⭐⭐ |
| **AuroRUA** | AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning. | [arXiv](https://arxiv.org/abs/2612.31345) · [Project](https://auro-rua.github.io/) | ⭐⭐⭐ |
| **StreamRUA** | StreamRUA: Full-Duplex Streaming Robot-Use Agents. | [arXiv](https://arxiv.org/abs/2612.26902) · [Code](https://github.com/synsis/StreamRUA) | ⭐⭐⭐ |
| **ExTra** | Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors. | [arXiv](https://arxiv.org/abs/2612.24864) | ⭐⭐⭐ |
| **TouchMeter** | TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events. | [arXiv](https://arxiv.org/abs/2612.17163) · [Project](https://zijian-wu.github.io/TouchMeter/) | ⭐⭐⭐ |
| **LeapBot-CE** | LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models. | [arXiv](https://arxiv.org/abs/2612.13438) | ⭐⭐⭐ |
| **WAIT** | Introspective Features for Failure Prediction in Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2612.06308) | ⭐⭐⭐ |
| **RegiSteer** | Steering Policies with Emergent Registers. | [arXiv](https://arxiv.org/abs/2612.01958) · [Project](https://three-bee.github.io/registeer_website/) | ⭐⭐⭐ |
| **Robot-to-Robot VLA Transfer** | Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections. | [arXiv](https://arxiv.org/abs/2611.41730) | ⭐⭐⭐ |
| **COMPASS** | COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields. | [arXiv](https://arxiv.org/abs/2611.37941) · [Project](https://compass-field.github.io/) · [Code](https://github.com/compass-field/compass) | ⭐⭐⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## Efficient VLA

![Updated](https://img.shields.io/badge/Updated-2026--12--24-3F88D6?style=flat-square&labelColor=253449)

[Browse the full archive →](EFFICIENT_VLA.md)

**Jump to:** [Compression & Adaptation](#compression-adaptation-and-model-merging) · [Tokenization & Deployment](#tokenization-fine-tuning-and-deployment-friendly-vlas)

### Compression, Adaptation, and Model Merging

![Updated](https://img.shields.io/badge/Updated-2026--12--18-3F88D6?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **ReOPD** | Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation. | [arXiv](https://arxiv.org/abs/2612.26675) · [Project](https://zzzyzh.github.io/reopd.github.io/) · [Code](https://github.com/zzzyzh/ReOPD) | ⭐⭐⭐ |
| **SuGA** | SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning. | [arXiv](https://arxiv.org/abs/2612.06289) · [Project](https://yuliangguo.github.io/suga/) | ⭐⭐⭐ |
| **TwoBitOneDemo** | Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models. | [arXiv](https://arxiv.org/abs/2611.41603) · [Code](https://github.com/Qiuxu00/TwoBitOneDemo) | ⭐⭐⭐ |
| **TauPrune-VLA** | Perception Is Enough, at the Right Scale: Scale-Adaptive Token Pruning for Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2611.31954) · [Project](https://lin0e0.github.io/TauPrune-VLA/) | ⭐⭐⭐ |
| **MoOP** | Pruning Autonomous Driving VLAs: What to Preserve for Reasoning and Action. | [arXiv](https://arxiv.org/abs/2611.31240) · [Project](https://cvlab-kaist.github.io/MoOP/) · [Code](https://github.com/cvlab-kaist/MoOP) | ⭐⭐⭐ |
| **POKE** | POKE: Probe Offline, Keep Efficiently for Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2611.21033) | ⭐⭐⭐ |
| **Be My Eye** | Be My Eye: Learning to See Beyond a Robot's Own Perspective. | [arXiv](https://arxiv.org/abs/2611.12295) | ⭐⭐⭐ |
| **T3R** | T3R: Training-Free Two-Stage Token Refinement Towards Efficient and Robust VLA Models. | [arXiv](https://arxiv.org/abs/2611.08413) · [Project](https://midotronn.github.io/t3r/) · [Code](https://github.com/midotronn/t3r) | ⭐⭐⭐ |
| **QbD-VLA** | Quantize by Doing: Task-Guided Mixed-Precision Quantization of Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2610.38661) · [Code](https://github.com/jiuyixu25/QbD-VLA) | ⭐⭐⭐ |
| **JevVLA** | JevVLA: Jev-Inspired Energy-Based Adaptation for Vision-Language-Action Policies. | [arXiv](https://arxiv.org/abs/2610.35010) · [Code](https://github.com/ZJU4EmbodiedAI/JevVLA) | ⭐⭐⭐ |

### Tokenization, Fine-Tuning, and Deployment-Friendly VLAs

![Updated](https://img.shields.io/badge/Updated-2026--12--24-3F88D6?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **PipeKV** | PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh. | [arXiv](https://arxiv.org/abs/2612.37657) · [Project](https://wu-didi.github.io/PipeKV/) | ⭐⭐⭐ |
| **Flow-GRO** | Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2612.30686) | ⭐⭐⭐ |
| **TSV** | Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time. | [arXiv](https://arxiv.org/abs/2612.24688) | ⭐⭐⭐ |
| **WM4VLA** | Real-Time VLAs with World Model Foresight. | [arXiv](https://arxiv.org/abs/2612.17132) · [Project](https://wm4vla.github.io) · [Code](https://github.com/ky-ji/WM4VLA) | ⭐⭐⭐ |
| **vla-hip** | vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics. | [arXiv](https://arxiv.org/abs/2612.13120) · [Project](https://rocpai-forge.github.io/vla-hip/) · [Code](https://github.com/rocPAI-Forge/vla-hip) | ⭐⭐⭐ |
| **Trailblazer** | Trailblazer: Speculative Trajectory Decoding for Faster Autoregressive Driving VLAs. | [arXiv](https://arxiv.org/abs/2612.01806) | ⭐⭐⭐ |
| **CogACT2** | CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation. | [arXiv](https://arxiv.org/abs/2611.37948) · [Project](https://microsoft.github.io/CogACT2/) · [Code](https://github.com/microsoft/cogact2) | ⭐⭐⭐ |
| **RePace** | RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies. | [arXiv](https://arxiv.org/abs/2611.34864) | ⭐⭐⭐ |
| **LS-MBPO** | Efficient VLA Reinforcement Learning via Subchunk Rollouts in Latent World Models. | [arXiv](https://arxiv.org/abs/2611.27645) | ⭐⭐⭐ |
| **FastRoverVLA** | FastRoverVLA: Fast Vision-Language-Action Execution for Off-Road Autonomous Driving. | [arXiv](https://arxiv.org/abs/2611.26242) · [Project](https://adept-org.github.io/FastRoverVLA/) · [Code](https://github.com/ADEPT-ORG/FastRoverVLA) | ⭐⭐⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## Benchmarks for Robustness and Evaluation

![Updated](https://img.shields.io/badge/Updated-2026--08--22-6B7D8E?style=flat-square&labelColor=253449)

| Paper | Title | Links | Relevance |
| :--- | :--- | :--- | :---: |
| **WorldArena** | WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models. | [arXiv](https://arxiv.org/abs/2602.08971) · [Website](https://world-arena.ai) | ⭐⭐ |
| **LIBERO-Plus** | LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models. | [arXiv](https://arxiv.org/abs/2510.13626) · [Website](https://sylvestf.github.io/LIBERO-plus/) | ⭐⭐⭐ |
| **RoboArena** | RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies. | [arXiv](https://arxiv.org/abs/2506.18123) · [Website](https://robo-arena.github.io) | ⭐ |
| **RoboTwin 2.0** | RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation. | [arXiv](https://arxiv.org/abs/2506.18088) · [Website](https://github.com/robotwin-Platform/robotwin/) | ⭐⭐ |
| **SimplerEnv** | Evaluating Real-World Robot Manipulation Policies in Simulation. | [arXiv](https://arxiv.org/abs/2405.05941) · [Website](https://simpler-env.github.io) | ⭐ |
| **LIBERO** | LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning. | [arXiv](https://arxiv.org/abs/2306.03310) · [Website](https://libero-project.github.io/main.html) | ⭐ |

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## Contributing

Pull requests are welcome. A good entry should include:

- Paper or project name.
- Full title.
- arXiv, paper, project, or code link.
- One suggested category.
- Optional note explaining why it belongs in that category.

For every curated update, keep the primary Codex author and add
`Co-authored-by: wangskyone <wangskyone@users.noreply.github.com>` to the
commit message.

<p align="right"><a href="#contents">↑ Back to contents</a></p>

---

## Acknowledgements

Initial paper entries were reorganized from
[DravenALG/awesome-vla-wam](https://github.com/DravenALG/awesome-vla-wam).

---

<p align="center">
  <strong>Awesome VLA–WAM</strong><br>
  A curated reading list for embodied intelligence.<br><br>
  <a href="#top">Back to top ↑</a> &nbsp; · &nbsp; <a href="#contents">Explore the papers</a>
</p>
