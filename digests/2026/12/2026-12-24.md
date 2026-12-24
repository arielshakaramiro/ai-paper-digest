# AI Paper Digest — 2026-12-24

🇬🇧 English · [🇮🇩 Bahasa Indonesia](2026-12-24.id.md)

Top 10 of 150 new papers in cs.AI, cs.LG, cs.CL, cs.CV, ranked by relevance.

## 1. [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625)

**Authors:** Venus Team, Weizhi Chen, Sunhao Dai, Yong Deng +51 more  
**Categories:** cs.AI, cs.CL · **Published:** 2026-12-23 · **Relevance:** 12

TL;DR: Agent‑Venus builds small, safe LLM agents that can handle long‑horizon tasks without sacrificing performance. It uses a recursive self‑improvement loop, safety‑aware training, and a 256K‑token multimodal context to stay both competent and aligned, beating larger baselines on most benchmarks.  
Why it matters: It shows that compact models can be both powerful and reliably safe, reducing the “safety tax” that usually comes with alignment.

[Abstract](https://arxiv.org/abs/2612.39625) · [PDF](https://arxiv.org/pdf/2612.39625)

---

## 2. [Learning Efficient Linguistic Protocols for Agent Communication](https://arxiv.org/abs/2612.39676)

**Authors:** Zheng Wei Lim, Ivan Titov  
**Categories:** cs.CL, cs.MA · **Published:** 2026-12-23 · **Relevance:** 10

TL;DR: ELPAC trains agents to use shorter, clearer messages that save 64% of tokens while keeping performance. It does this by teaching a lightweight protocol without changing the model weights.  
Why it matters: It cuts communication cost and speeds up inference for multi‑agent systems that rely on language.

[Abstract](https://arxiv.org/abs/2612.39676) · [PDF](https://arxiv.org/pdf/2612.39676)

---

## 3. [A harness for evaluating coding agents that build surrogate models](https://arxiv.org/abs/2612.39727)

**Authors:** Maxwell Bolt, Maurice Reimer, Ilias Bilionis  
**Categories:** cs.CE, cs.LG · **Published:** 2026-12-23 · **Relevance:** 9

TL;DR: Coding agents can automatically build fast surrogate models for expensive simulations, achieving correct results in 94% of test runs across diverse problems.  
Why it matters: This shows that AI agents can replace manual surrogate modeling, saving time and computational resources in engineering workflows.

[Abstract](https://arxiv.org/abs/2612.39727) · [PDF](https://arxiv.org/pdf/2612.39727)

---

## 4. [BioBot: An AI-Powered, Retrieval-Augmented Question-Answering System for Evidence-Grounded Biomedical Learning](https://arxiv.org/abs/2612.39217)

**Authors:** Withanage Bhagya Madushani Perera, Smitha Devidas Kumar  
**Categories:** cs.AI · **Published:** 2026-12-23 · **Relevance:** 9

TL;DR: BioBot is an AI system that uses GPT‑4o mini plus retrieval‑augmented generation to answer biomedical questions with evidence from the literature. In tests on 340 questions, the RAG version matched or outperformed the LLM‑only version, achieving a 77.9% win rate and high evidence‑retrieval scores.  
Why it matters: It gives medical learners a transparent, evidence‑grounded way to verify answers, improving the reliability of self‑directed biomedical education.

[Abstract](https://arxiv.org/abs/2612.39217) · [PDF](https://arxiv.org/pdf/2612.39217)

---

## 5. [The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains](https://arxiv.org/abs/2612.39507)

**Authors:** Fidian Team, Ahmad Beirami, Mert Cemri, Hubert Chen +4 more  
**Categories:** cs.AI, cs.LG, stat.ME · **Published:** 2026-12-23 · **Relevance:** 8

TL;DR: Official benchmark verifiers for frontier AI agents are unreliable—about a third of correct solutions are rejected and a fifth of accepted ones are wrong. This mis‑grading flips model rankings, masks real performance gaps, and creates a misleading “Goodhart mirage” where apparent gains from scaling are actually artifacts of noisy evaluation.  
Why it matters: Engineers must audit and improve benchmark verifiers to avoid chasing false optimization gains and to ensure that leaderboard rankings reflect true model capabilities.

[Abstract](https://arxiv.org/abs/2612.39507) · [PDF](https://arxiv.org/pdf/2612.39507)

---

## 6. [Glassmaker: Reconstructing Complex Transparent Objects From Images](https://arxiv.org/abs/2612.39476)

**Authors:** Yue Yin, Dylan Campbell  
**Categories:** cs.CV, cs.GR, cs.RO · **Published:** 2026-12-23 · **Relevance:** 8

TL;DR: Glassmaker reconstructs complex transparent objects by first building a rough shape from silhouettes, then using a vision‑language agent to guess internal structure and materials, and finally refining the mesh with photometric feedback. This staged, agent‑guided approach avoids local minima and yields high‑quality 3D models of objects like wine glasses that previous methods struggle with.  
Why it matters: The method delivers editable 3D assets with accurate geometry and materials for transparent objects, improving reconstruction quality by over 2 dB PSNR and cutting error by 5.7× compared to state‑of‑the‑art techniques.

[Abstract](https://arxiv.org/abs/2612.39476) · [PDF](https://arxiv.org/pdf/2612.39476)

---

## 7. [Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems](https://arxiv.org/abs/2612.39325)

**Authors:** Kashyap Manjusha, Murali Emani  
**Categories:** cs.AR, cs.AI, cs.DC · **Published:** 2026-12-23 · **Relevance:** 8

TL;DR: The paper shows that realistic, constraint‑aware modeling can drastically reduce the perceived benefit of mixing different accelerators in AI‑HPC systems—what looked like a 34% win with a simple model drops to about 1% when all vendor‑specific links, transfer costs, and latency limits are considered. In practice, heterogeneity helps only for specific workloads (e.g., pairing GPUs with wafer‑scale engines for coupled AI+HPC or LLM serving), while training or pure FP64 tasks still favor a single, well‑matched accelerator.  
Why it matters: Engineers need accurate, workload‑aware models to decide whether adding diverse accelerators actually improves performance under a fixed power budget.

[Abstract](https://arxiv.org/abs/2612.39325) · [PDF](https://arxiv.org/pdf/2612.39325)

---

## 8. [Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos](https://arxiv.org/abs/2612.39166)

**Authors:** Junlin He, Zikang Wang, Delin Zhao, Zhengrong Yue +3 more  
**Categories:** cs.CV · **Published:** 2026-12-23 · **Relevance:** 8

TL;DR: Re3D is a training‑free system that iteratively refines a 3D map of a scene by selecting and adding new video frames, enabling accurate spatial reasoning without any learned parameters. It outperforms existing models on multiple benchmarks, achieving the best open‑weight scores on VSI‑Bench, STI‑Bench, UCS‑Bench, and OVO‑S‑Bench.  
Why it matters: The method shows that careful, recursive exploration of video frames can replace expensive training, offering a practical, efficient approach for embodied AI that needs reliable spatial understanding.

[Abstract](https://arxiv.org/abs/2612.39166) · [PDF](https://arxiv.org/pdf/2612.39166)

---

## 9. [Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604)

**Authors:** Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo +4 more  
**Categories:** cs.CV · **Published:** 2026-12-23 · **Relevance:** 7

TL;DR: The paper proposes turning video editing into a programming task by converting a video into a 3D scene script that can be edited with code. This approach lets AI agents plan, compute geometry, and simulate physics without training on video edits, achieving top results on several benchmarks.  
Why it matters: It offers a transparent, physics‑aware, and scalable way to edit videos that works well under viewpoint changes and complex instructions.

[Abstract](https://arxiv.org/abs/2612.39604) · [PDF](https://arxiv.org/pdf/2612.39604)

---

## 10. [Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](https://arxiv.org/abs/2612.39594)

**Authors:** Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety +16 more  
**Categories:** cs.LG, cs.DC · **Published:** 2026-12-23 · **Relevance:** 7

TL;DR: The paper shows that in asynchronous reinforcement learning for large language models, the key to high throughput and stable training is to first balance the number of GPU nodes used for training versus rollout generation, rather than tightening the maximum staleness bound. By doing so, they achieve up to 2× faster training, reduce wall‑clock time by up to 2×, and reach target accuracy faster, all while keeping data staleness low.  
Why it matters: Engineers can boost RL training speed and stability on LLMs by prioritizing node‑ratio balance and then applying a simple staleness upper bound.

[Abstract](https://arxiv.org/abs/2612.39594) · [PDF](https://arxiv.org/pdf/2612.39594)

---
