<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Bozhu Zheng — LLM Post-training · Agents · ML Infrastructure">
</p>

I work on **LLM post-training**, **LLM agents**, and **ML infrastructure**: helping models learn more after pre-training, act more capably as agents, and train and serve more efficiently.

- **Post-training**: preference and on-policy distillation, alignment of LLMs and VLMs
- **Agent**: multi-agent collaboration, tool use, agentic retrieval
- **Infra**: efficient training and inference (vLLM, speculative decoding, GPU memory management)

---

### 📝 Publications

**OCTOPUS: Multi-Agentic Universal Compositional Visual Retrieval**<br>
Zhangtao Cheng, **Bozhu Zheng**, Ting Zhong, Fan Zhou<br>
*ECCV 2026* &nbsp;·&nbsp; [[Paper]](https://link.springer.com/chapter/10.1007/978-3-032-37023-5_29) [[Code]](https://github.com/zbzzbzzbz/OCTOPUS)

A training-free, multi-agent assistant for composed image and video retrieval. A *perceiver*, a *creator*, and a *retriever* agent work together to interpret user intent, generate visual and textual proxies, and retrieve and rerank results in both directions.

<p align="center">
  <img src="assets/octopus_framework.png" width="95%" alt="OCTOPUS framework">
</p>

**Evidential Matching, Uncertainty Calibration: Towards Robust Composed Video Retrieval with Noisy Triplets**<br>
Zhangtao Cheng, **Bozhu Zheng**, Ting Zhong, Fan Zhou<br>
*WWW 2026* &nbsp;·&nbsp; [[Paper]](https://dl.acm.org/doi/10.1145/3774904.3792641) [[Code]](https://github.com/zbzzbzzbz/CURE)

CURE models cross-modal alignment uncertainty with evidential learning. It filters noisy training triplets, calibrates soft margins, and strengthens multi-level semantic alignment.

<p align="center">
  <img src="assets/cure_framework.png" width="95%" alt="CURE framework">
</p>

---

### 🛠️ Projects

| Project | Description | Focus |
| :-- | :-- | :-- |
| [FastOpd](https://github.com/zbzzbzzbz/FastOpd) | Online preference distillation from a Qwen3-VL teacher into a BLIP-2 student. The student and teacher share one GPU through vLLM sleep/wake and optimizer offloading, and teacher ranking is accelerated with speculative decoding. | Post-training · Infra |
| [MultiAgentPoker](https://github.com/zbzzbzzbz/MultiAgentPoker) | A multi-agent Texas Hold'em environment powered by LLMs, where humans play against AI players in real time. | Agent |

### 🧰 Toolbox

Python · PyTorch · Transformers · vLLM · FastAPI
