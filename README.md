<!-- Header Banner -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:0ea5e9&height=190&section=header&text=Shubham%20Anil%20Varma&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=M.S.%20CS%20(ML)%20%40%20Columbia%20%E2%80%A2%20ML%20Engineer%20%E2%80%A2%20AI%20Systems%20Researcher&descSize=16&descAlignY=62&animation=fadeIn" alt="Header Banner" />

  <!-- Typing Tagline -->
  <a href="https://github.com/shubham17varma">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&lines=Building+safe%2C+low-latency+LLM+%26+RAG+systems;Researching+foundation+models+%26+AI+agent+benchmarks;Shipping+production+ML+%26+data+pipelines+at+scale;3%C3%97+National+%26+International+Hackathon+Podium" alt="Typing SVG" />
  </a>

  <br />

  <!-- Social & Profile Badges -->
  <p>
    <a href="https://www.linkedin.com/in/shubham17varma/">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://scholar.google.com/citations?user=tfDAcTIAAAAJ&hl=en">
      <img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar" />
    </a>
    <a href="https://leetcode.com/u/shubham17varma/">
      <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
    </a>
    <a href="mailto:sv2918@columbia.edu">
      <img src="https://img.shields.io/badge/Email-sv2918%40columbia.edu-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://shubham17varma.netlify.app/">
      <img src="https://img.shields.io/badge/Portfolio-Visit-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Portfolio" />
    </a>
  </p>

  <p>
    <img src="https://komarev.com/ghpvc/?username=shubham17varma&label=Profile%20Views&color=0ea5e9&style=flat-square" alt="Profile views" />
    <img src="https://img.shields.io/badge/Columbia%20University-MS%20CS%20'27-B9D9EB?style=flat-square&logo=academia&logoColor=003366" alt="Columbia University" />
  </p>
</div>

---

### 👨‍💻 About Me

I'm a **Graduate Student in Computer Science (Machine Learning)** at **Columbia University** and a **Graduate Research Assistant** working with **Prof. Hongseok Namkoong** on **uncertainty quantification in tabular foundation models** and **AI agent evaluation**.

Before Columbia, I spent 2+ years as a **Manager, Risk Analytics & Decision Science (ML Engineering)** at **InCred Finance**, building production credit underwriting scorecards, banking intelligence pipelines, and fraud detection systems at scale.

- 🔭 **Current focus:** LLM post-training (`DPO` / `GRPO` / `LoRA`), semantic caching for enterprise RAG, and high-performance inference (`vLLM`, `FAISS`).
- 🧪 **Research interests:** Machine Learning, NLP, Computer Vision, RL, Continual Learning, and Reliable AI Agents.
- 🎓 **Education:** M.S. CS @ Columbia University (*Expected Dec 2027*) · B.Tech IT (Honours in AI), K. J. Somaiya College of Engineering (*GPA 3.98/4, Rank 3/180*).
- 🤝 **Open to collaborating on:** AI/ML systems, LLM inference & evals, applied NLP/CV, and backend/data engineering.
- 📫 **Reach me:** [sv2918@columbia.edu](mailto:sv2918@columbia.edu)

---

### 💼 Experience Highlights

| Role | Organization | Period | Key Impact |
| :--- | :--- | :--- | :--- |
| **Graduate Research Assistant** | Columbia University *(Prof. Hongseok Namkoong)* | Aug 2026 – Present | Benchmarked uncertainty quantification across 3 tabular foundation models (360 GPU jobs), lifting 90% interval coverage from **46–55% → 60–73%** with 10K-row rollouts. |
| **Manager, ML Engineering** | InCred Finance | Jul 2024 – Aug 2026 | Behavioral scorecards across **300K+** records (**11× → 32×** risk separation, **+25%** disbursal) · LightGBM underwriting (**400K+** customers, **+10%** approval, **+30 bps** yield) · Migrated Pandas → Databricks SQL (**1.5 days → 15 min**) · Forged-PDF detection (**15K/mo**, catching **1 in 3** missed fraud cases). |
| **AI Trainee Intern** | Fulcrum Digital | Aug 2023 – Jun 2024 | Multimodal RAG for **Ryze.ai** (**10K+** files, `FastAPI` + `pgvector` + HNSW) · Vision Transformer prototype (**95–96%** chart, **90%** OCR accuracy) · `LangChain` / `AutoGen` NL2SQL workflows for **1,000+** users. |

---

### 🚀 Featured Projects

> **Note: Most of my production ML, enterprise, and active research work lives in private/organization repositories—happy to walk through architecture and code during conversations.**

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/ramyapalti/Safe-Semantic-Caching-for-Enterprise-RAG">SafeCache: Semantic Caching for RAG</a></h4>
      <p><i>with Sentarian.ai · Python, PyTorch, vLLM, FAISS, HF Transformers</i></p>
      <ul>
        <li>Boosted correct cache hits <b>29.3% → 86.2%</b> at a 2% wrong-answer limit using rule-based slot checks & a Qwen3-8B LLM judge.</li>
        <li>Cut wrong answers <b>13.3% → 3.7%</b> and mean response time <b>11.9s → 4.9s</b>; reduced median Qwen3-4B judge latency by <b>64%</b> on an H200 GPU.</li>
        <li>Implemented eviction policies (LRU, LFU, group-aware GDSF), lifting hits <b>33.0% → 42.3%</b> under tight capacity.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🧠 LLM Post-Training for Factual QA</h4>
      <p><i>Python, Qwen3, DPO, GRPO, LoRA, TRL, vLLM, scikit-learn</i></p>
      <ul>
        <li>Built a <b>DPO + LoRA</b> fine-tuning pipeline for Qwen3-4B, gaining <b>+2.1 pts</b> accuracy across 9,310 test questions.</li>
        <li>Matched gold-label DPO performance on equal training pairs using <b>83% fewer labels</b>.</li>
        <li>Benchmarked SFT, DPO, and RL (GRPO), diagnosing GRPO's 15.5-point accuracy drop due to skipped reasoning.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>🕵️ Dark Web Intelligence Platform — KAVACH 2023 Winner</h4>
      <p><i>Python, Django, FastAPI, MongoDB, Neo4j, AWS S3, Selenium</i></p>
      <ul>
        <li>Engineered a 24/7 crawler indexing <b>5K+</b> sites with automated CAPTCHA solving via a transfer-learned CNN (<b>80–90%</b> solve rate).</li>
        <li>Built semantic search & graph analytics services over <b>10K+</b> records to trace Bitcoin addresses, usernames, and marketplace relationships for cybercrime investigations.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 📚 Research & Publications

- **[MBABench-2.0: Evaluating AI Agents on Constructing Financial Spreadsheets Beyond Simple Verifiability](https://arxiv.org/abs/2610.31711)** *(2026)*  
  J. Poeltl, T. Yen, P. Shea, **S. A. Varma**, D. Rastogi, Z. Chen, M. Zhang, H. Namkoong · [`arXiv:2610.31711`](https://arxiv.org/abs/2610.31711) · [`Website`](https://mbabench.org) · [`Code`](https://github.com/namkoong-lab/MBABench-2.0)
- **[A Comprehensive Framework for Efficient Court Case Management and Prioritization](https://arxiv.org/abs/2510.14892)** *(2025)*  
  **S. Varma**, A. Warior, A. Sakhapara, D. Pawade · [`arXiv:2510.14892`](https://arxiv.org/abs/2510.14892)
- **[Auto Lead Extraction and Digitization of ECG Paper Records using cGAN](https://arxiv.org/abs/2211.06720)** *(2022)*  
  R. Patil, B. Narkhede, **S. Varma**, S. Suraliya, N. Mehendale · [`arXiv:2211.06720`](https://arxiv.org/abs/2211.06720)

> View full citation metrics on **[Google Scholar →](https://scholar.google.com/citations?user=tfDAcTIAAAAJ&hl=en)**

---

### 🛠️ Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C%2F%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)

**AI / ML & GenAI**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-0F172A?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost%20%2F%20LightGBM-189AB4?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![AutoGen](https://img.shields.io/badge/AutoGen-2563EB?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20APIs-412991?style=flat-square)

**Backend & Data Engineering**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Cloud, Distributed Systems & DevOps**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Databases & Vector Stores**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square)

---

### 🏆 Honors & Achievements

<!--
- 🎓 **J.N. Tata Scholar '26** — Prestigious merit scholarship for higher studies at Columbia University.
- ⚔️ **LeetCode Knight** — Competitive problem solver on [LeetCode](https://leetcode.com/u/shubham17varma/).
-->
- 🥇 **1st Place — Smart India Hackathon '22** (led 6-member team).
- 🥇 **Winner — KAVACH '23** Cybersecurity Hackathon (led 6-member team).
- 🥈 **2nd Place — UNESCO Hackathon '22** (led 6-member team).

<!--
---

### 📊 Stats & Activity

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=shubham17varma&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=38bdf8&icon_color=38bdf8&text_color=e2e8f0" alt="Shubham's GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shubham17varma&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=38bdf8&text_color=e2e8f0" alt="Top Languages" />
</div>

<br />

<div align="center">
  <img width="49%" src="https://github-readme-streak-stats.herokuapp.com/?user=shubham17varma&theme=tokyonight&hide_border=true&background=0f172a&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8" alt="GitHub Streak" />
  <img width="49%" src="https://leetcard.jacoblin.cool/shubham17varma?theme=dark&font=JetBrains%20Mono&ext=contest" alt="LeetCode Stats" />
</div>
-->

---

<!-- Footer -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e293b,100:0f172a&height=100&section=footer" alt="Footer Banner" />
</div>
