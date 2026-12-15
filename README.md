<!-- ===================== HEADER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,45:00D9F5,100:6366F1&height=220&section=header&text=Yashit%20Kumar&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=IIT%20Bombay%20%C2%B7%20ML%20Systems%20%C2%B7%20Low-Latency%20C%2B%2B17%20%C2%B7%20Quant%20%C2%B7%20GenAI&descAlignY=57&descSize=17&animation=fadeIn" width="100%" alt="Yashit Kumar" />
</p>

<p align="center">
  <a href="https://yashit2005.github.io/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=850&color=00D9F5&center=true&vCenter=true&width=760&lines=From-scratch+PyTorch+LoRA%3A+50.2%25+EM+using+0.715%25+params;C%2B%2B17+LSM-Tree%3A+153.5k+puts%2Fs+%C2%B7+42.1x+Bloom+speedup;C%2B%2B17+Order+Book%3A+5.05M+ops%2Fs+steady+%C2%B7+12.37M+burst;RAG+Eval+Harness%3A+70.4%25+%E2%86%92+90.4%25+ceiling+across+640+configs;IIT+Bombay+(2023%E2%80%932027)+%C2%B7+ML%2C+Quant+%26+Systems+Engineering" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yashit-kumar-47b068285"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://yashit2005.github.io/"><img src="https://img.shields.io/badge/Portfolio_%26_15_Live_Demos-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:yashitkumar180@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Yashit2005"><img src="https://komarev.com/ghpvc/?username=Yashit2005&style=for-the-badge&color=00D9F5&label=PROFILE+VIEWS" alt="Profile views"/></a>
</p>

---

<!-- ===================== ABOUT ===================== -->
<img align="right" width="290" src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" alt="coding"/>

### 🧠 About me

```python
class Yashit:
    education = "B.Tech Mechanical Engineering, IIT Bombay (2023 – 2027)"
    location  = "Mumbai / Gurgaon, India"
    tracks    = ["ML & GenAI Systems", "Low-Latency C++17", "Quant & Causal ML", "Data / MLOps"]
    ml_core   = ["From-scratch LoRA", "RAG attribution", "XGBoost MLOps", "Bandits", "Uplift"]
    sys_core  = ["LSM-Tree storage", "Limit Order Book", "Segment Trees", "SQL DAGs"]
    demos     = "15/15 repositories ship zero-backend interactive browser demos"

    def philosophy(self) -> str:
        return "Build from first principles, prove every claim with invariants, and ship live."
```

<br clear="right"/>

---

<!-- ===================== FEATURED WORK ===================== -->
### 🚀 Flagship Systems &nbsp;<sub><sup>(every card ships an interactive browser demo)</sup></sub>

<table>
<tr>
<td width="50%" valign="top">

#### 🧬 [LoRA Fine-Tune & Eval](https://github.com/Yashit2005/lora-finetune-eval)
From-scratch PyTorch LoRA (**zero `peft`**) handling GPT-2 `Conv1D` transposes & fused-QKV slicing, benchmarked on leak-free compositional splits with paired bootstrap tests & forward-KL forgetting probes.

`50.2% EM vs 48.7% full FT` `0.715% params` `65/65 tests`

<a href="https://yashit2005.github.io/lora-finetune-eval/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Transformers"/>

</td>
<td width="50%" valign="top">

#### 🔍 [RAG Evaluation Harness](https://github.com/Yashit2005/rag-eval-harness)
NumPy-only RAG evaluator attributing every failure across 7 outcome classes, measuring multi-hop retrieval ceilings, abstention safety curves, and mutation-tested groundedness judges.

`70.4% → 90.4% ceiling` `κ 0.809 judge` `640 configs` `85/85 tests`

<a href="https://yashit2005.github.io/rag-eval-harness/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/Hybrid_BM25_+_RRF-6366F1?style=flat-square" alt="Hybrid BM25"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌲 [LSM-Tree Key-Value Store](https://github.com/Yashit2005/lsm-kv-store)
Zero-dependency **C++17** storage engine built from the byte layout up — arena skiplist, CRC-32 WAL, prefix-compressed SSTables, Bloom filters, 8 MB LRU block cache, leveled compaction & atomic `MANIFEST`.

`153.5k puts/s` `42.1x Bloom speedup` `4.55x WA` `188,904 checks`

<a href="https://yashit2005.github.io/lsm-kv-store/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17"/>
<img src="https://img.shields.io/badge/Storage_Engine-111827?style=flat-square" alt="Storage Engine"/>

</td>
<td width="50%" valign="top">

#### 🛡️ [Fraud Detection MLOps](https://github.com/Yashit2005/fraud-detection-MLOps)
End-to-end imbalanced fraud pipeline on 284,807 txns (`0.173%` fraud) — Optuna XGBoost/LightGBM, nested MLflow registry, TreeSHAP, FastAPI, Evidently drift checks & float32-verified browser trees.

`0.8802 test PR-AUC` `1.6e-8 browser parity` `13/13 tests`

<a href="https://yashit2005.github.io/fraud-detection-MLOps/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square" alt="XGBoost"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🗄️ [SQL Product Analytics Warehouse](https://github.com/Yashit2005/sql-prod-analytics)
Zero-dependency 21-model SQL warehouse with a Kahn-DAG orchestrator, BLAKE2b-proved incremental loads, SCD Type 2, sessionization, 0-cent MRR waterfall, SRM-gated A/B readout & index query-plan benchmarks.

`31/31 SQL assertions` `334x index speedup` `612k events`

<a href="https://yashit2005.github.io/sql-prod-analytics/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
<img src="https://img.shields.io/badge/Python_DAG-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python DAG"/>

</td>
<td width="50%" valign="top">

#### 🧭 [COMPASS — AI Model Recommender](https://github.com/Yashit2005/ai-model-recommender)
LangGraph multi-agent LLM router pairing a GradientBoosting meta-learner with warm-started Bayesian **Thompson Sampling** and a 3D Quality–Cost–Latency Pareto optimizer, distilled to vanilla JS.

`R² 0.878` `ECE 0.0199` `5.90x lower shift regret` `30/30 tests`

<a href="https://yashit2005.github.io/ai-model-recommender/"><img src="https://img.shields.io/badge/Live_Demo-00D9F5?style=flat-square&logo=googlechrome&logoColor=black" alt="Live Demo"/></a>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Bandits-6366F1?style=flat-square" alt="Bandits"/>

</td>
</tr>
</table>

<details>
<summary><b>📂 Explore all 9 additional systems & live browser demos (Quant Validation, C++17 Order Book, Causal Uplift, CLIP+FAISS, Multi-Agent & more)</b></summary>
<br/>

| Project | Domain | Key Highlight | Live Demo |
|---|---|---|---|
| **[StatValid Backtester](https://github.com/Yashit2005/statvalid-backtester)** | Quant / Stats | Block bootstrap, permutation & **Deflated Sharpe Ratio** catches 188-trial GBM noise (`DSR = 0.359`) | [Demo](https://yashit2005.github.io/statvalid-backtester/) |
| **[Mini Order Matching Engine](https://github.com/Yashit2005/order-engine)** | C++17 / HFT | Price-time priority LOB at **5.05M ops/s** steady (**12.37M/s** burst), `int64` paise + RFC 6455 WS | [Demo](https://yashit2005.github.io/order-engine/) |
| **[Causal Uplift Modeling](https://github.com/Yashit2005/uplift-modelling)** | Causal ML | S/T/X-Learner CATE estimation; S-Learner **96.33 Qini** (93% oracle) + distilled depth-5 CART UI | [Demo](https://yashit2005.github.io/uplift-modelling/) |
| **[Multimodal Image Search](https://github.com/Yashit2005/multimodal-search)** | CV / Retrieval | OpenCLIP ViT-B/32 + FAISS + FastAPI + zero-backend Transformers.js WASM search & zero-shot | [Demo](https://yashit2005.github.io/multimodal-search/) |
| **[Agentic AI Chatbots](https://github.com/Yashit2005/agentic-ai-chatbots)** | Conversational AI | Jatayu (3.37 ms TF-IDF+LogReg + Whisper + triage net) & LawGPT (MiniLM + FAISS + MMR) · 36 tests | [Demo](https://yashit2005.github.io/agentic-ai-chatbots/) |
| **[Multi-Agent Stock Research](https://github.com/Yashit2005/stock-research-engine)** | Full-Stack AI | FastAPI `asyncio.gather` + WebSocket streaming 4-agent pipeline + React 19 / TypeScript dashboard | [Demo](https://yashit2005.github.io/stock-research-engine/) |
| **[Tweet Sentiment Classifier](https://github.com/Yashit2005/tweet-sentiment-analysis)** | NLP / Stacking | 45,389-dim word+char TF-IDF + MiniLM + VADER (`0.8119 F1`) + 2.25 MB browser demo (`0.8065 F1`) | [Demo](https://yashit2005.github.io/tweet-sentiment-analysis/) |
| **[Real-Time Analytics Dashboard](https://github.com/Yashit2005/analytics-dashboard)** | C++ / DSA | 3,600-bucket circular Segment Tree monoid (`<= 48` node ops/query) + raw POSIX TCP + React | [Demo](https://yashit2005.github.io/analytics-dashboard/) |
| **[CineAI Recommender](https://github.com/Yashit2005/cineai)** | RecSys | Two-stage TruncatedSVD candidate retrieval + 17-feature LightGBM pointwise ranker | [Demo](https://yashit2005.github.io/cineai/) |

</details>

---

<!-- ===================== TECH STACK ===================== -->
### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,pytorch,fastapi,docker,sqlite,postgres,react,ts,js,git,github,linux,vscode&perline=14" alt="Tech stack"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge" alt="LightGBM"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=00D9F5" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow"/>
  <img src="https://img.shields.io/badge/Optuna-3B82F6?style=for-the-badge" alt="Optuna"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="FAISS"/>
  <img src="https://img.shields.io/badge/OpenCLIP-111827?style=for-the-badge" alt="OpenCLIP"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
</p>

---

<!-- ===================== STATS ===================== -->
### 📊 GitHub activity

<p align="center">
  <img width="100%" src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile details"/>
</p>

<p align="center">
  <img width="49%" src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="Stats"/>
  <img width="49%" src="./profile-summary-card-output/tokyonight/4-productive-time.svg" alt="Productive time"/>
</p>

<p align="center">
  <img width="49%" src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Repos per language"/>
  <img width="49%" src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Commits per language"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Yashit2005&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yashit2005/Yashit2005/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Yashit2005/Yashit2005/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/Yashit2005/Yashit2005/output/github-snake.svg" />
  </picture>
</p>

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,55:00D9F5,100:0F172A&height=120&section=footer" width="100%" alt="footer"/>
</p>
