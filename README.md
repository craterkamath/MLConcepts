<p align="center">
  <img src="https://img.shields.io/badge/Topics-38-58a6ff?style=for-the-badge&logo=bookstack&logoColor=white" alt="Topics">
  <img src="https://img.shields.io/badge/Sections-13-3fb950?style=for-the-badge&logo=files&logoColor=white" alt="Sections">
  <img src="https://img.shields.io/badge/Equations-500+-bc8cff?style=for-the-badge&logo=latex&logoColor=white" alt="Equations">
  <img src="https://img.shields.io/badge/Interactive-Plotly%20%2B%20KaTeX-d29922?style=for-the-badge&logo=plotly&logoColor=white" alt="Interactive">
</p>

<h1 align="center">
  <br>
  🧠 MLConcepts
  <br>
  <sub><sup>Interactive ML Interview Knowledge Base</sup></sub>
</h1>

<p align="center">
  <strong>38 interactive HTML guides</strong> covering everything from linear algebra to system design — <br>
  with <strong>KaTeX equations</strong>, <strong>Plotly visualizations</strong>, <strong>architecture diagrams</strong>, <strong>mnemonics</strong>, and <strong>interview tips</strong>.
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#%EF%B8%8F-topic-map">Topic Map</a> •
  <a href="#-whats-inside">What's Inside</a> •
  <a href="#-topic-coverage">Full Index</a> •
  <a href="#-features">Features</a>
</p>

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/craterkamath/MLConcepts.git
cd MLConcepts

# Open in your browser — no build step needed!
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Everything runs client-side. No server, no dependencies, no build tools. Just HTML + JS.

---

## 🗺️ Topic Map

```
MLConcepts
│
├─ 📐 Mathematical Foundations
│  ├── Linear Algebra         (vectors, matrices, eigendecomposition, SVD)
│  ├── Calculus                (gradients, Jacobians, Hessians, chain rule)
│  ├── Probability & Stats    (distributions, Bayes, MLE/MAP, hypothesis testing)
│  └── Information Theory     (entropy, KL divergence, mutual information)
│
├─ 💻 Programming & CS
│  ├── Python Proficiency      (generators, concurrency, data structures)
│  └── Data Structures & Algo  (trees, graphs, DP, sorting, complexity)
│
├─ ⚙️ Core Machine Learning
│  ├── Foundational Concepts   (bias-variance, cross-validation, VC dimension)
│  ├── Regression              (linear, Ridge, Lasso, Elastic Net)
│  ├── Classification          (logistic, SVM, Naive Bayes, KNN)
│  ├── Trees & Ensembles       (decision trees, RF, XGBoost, LightGBM)
│  ├── Unsupervised Learning   (K-Means, DBSCAN, GMM, PCA, t-SNE)
│  ├── Loss Functions & Metrics(MSE, cross-entropy, AUC-ROC, F1)
│  ├── Regularization          (L1/L2, dropout, early stopping)
│  └── Feature Engineering     (scaling, encoding, selection, imputation)
│
├─ 🧠 Deep Learning
│  ├── Neural Net Fundamentals (MLP, backprop, weight init, normalization)
│  ├── CNNs                    (convolutions, ResNet, EfficientNet)
│  ├── RNNs                    (LSTM, GRU, seq2seq, BPTT)
│  ├── Attention & Transformers(self-attention, multi-head, positional encoding)
│  ├── Generative Models       (VAE, GAN, diffusion models)
│  └── Training at Scale       (data/model parallelism, FSDP, mixed precision)
│
├─ 💬 Natural Language Processing
│  ├── Text Preprocessing      (tokenization, BPE, Word2Vec, GloVe)
│  ├── Language Models          (BERT, GPT, T5, encoder vs decoder)
│  ├── NLP Tasks               (NER, QA, summarization, translation)
│  └── Large Language Models   (scaling laws, RLHF, DPO, RAG, agents)
│
├─ 👁️ Computer Vision
│  ├── Image Processing        (color spaces, filtering, edge detection)
│  ├── CV Tasks                (YOLO, DETR, U-Net, Mask R-CNN)
│  └── Modern CV               (ViT, Swin, CLIP, SAM, DINOv2, MAE)
│
├─ ⭐ Recommender Systems      (collaborative filtering, MF, two-tower, DeepFM)
│
├─ 🎮 Reinforcement Learning   (MDPs, Q-learning, DQN, PPO, RLHF, DPO)
│
├─ 🚀 ML System Design & MLOps
│  ├── ML System Design        (problem framing, retrieval & ranking)
│  ├── ML Infrastructure       (feature stores, GPU comparison, distributed training)
│  ├── Model Serving           (quantization, distillation, latency budgets)
│  ├── Monitoring & Testing    (data drift, A/B testing, shadow deployments)
│  └── Data Engineering        (batch/streaming pipelines, data quality)
│
├─ ⚖️ Responsible AI
│  ├── Fairness                (bias metrics, impossibility theorem, mitigation)
│  ├── Interpretability        (SHAP, LIME, Grad-CAM, attention != explanation)
│  └── Safety & Privacy        (differential privacy, federated learning, adversarial)
│
├─ 🔬 Specialized Topics
│  ├── Time Series             (ARIMA, Prophet, Temporal Fusion Transformer)
│  ├── Graph ML                (GCN, GAT, GraphSAGE, message passing)
│  ├── Self-Supervised         (SimCLR, MoCo, BYOL, DINO, InfoNCE)
│  ├── Transfer Learning       (fine-tuning, LoRA, adapters, domain adaptation)
│  ├── Multimodal              (early/late fusion, BLIP-2, cross-attention)
│  ├── Speech & Audio          (mel spectrograms, CTC, Whisper)
│  └── Retrieval & Search      (BM25, dense retrieval, RAG, ANN/HNSW)
│
├─ 🧪 ML Coding & Design Patterns
│  ├── ML Coding               (NumPy, gradient descent, K-means from scratch)
│  └── System Design Patterns  (feature stores, A/B testing, circuit breakers)
│
└─ 🎯 Behavioral Interview     (STAR method, ML-specific questions, 5F framework)
```

---

## 📦 What's Inside

Each guide is a **self-contained interactive HTML page** with:

<table>
<tr>
<td width="50%">

### 📊 Interactive Visualizations
Every concept comes with **Plotly.js charts** you can manipulate — adjust parameters with sliders and watch distributions, loss surfaces, and architectures change in real-time.

### 📐 Rigorous Equations
**500+ KaTeX-rendered equations** with derivations, from the chain rule to the ELBO to the DPO loss function. No hand-waving.

</td>
<td width="50%">

### 🧩 Architecture Diagrams
CSS-based architecture diagrams for every major model — Transformers, U-Net, Faster R-CNN, CLIP, and more. No external image dependencies.

### 💡 Mnemonics & Interview Tips
Memorable mnemonics for tricky concepts:
- **SPLAT-C** for ViT pipeline
- **GGNNH** for Canny edge detection
- **FRAME-D** for system design interviews
- **5F Framework** for behavioral stories

</td>
</tr>
</table>

---

## 🎯 Features

| Feature | Description |
|---------|-------------|
| 🔍 **Searchable Index** | Full-text search across all 38 topics from `index.html` |
| 📑 **Tabbed Navigation** | Each guide organized into logical tabs (theory, methods, comparison) |
| 📖 **Expandable Details** | Click to reveal deep dives — keeps the overview clean |
| 🎛️ **Interactive Controls** | Sliders, dropdowns, and buttons to explore parameter effects |
| 🌙 **Dark Theme** | GitHub-inspired dark theme — easy on the eyes for long study sessions |
| 📱 **Responsive** | Works on desktop, tablet, and mobile |
| 🔌 **Zero Dependencies** | No npm, no build tools — just open in a browser |

---

## 📊 Topic Coverage

```
 Mathematical Foundations  ████████████████████  4 guides
 Programming & CS         ████████████          2 guides
 Core Machine Learning    ████████████████████████████████████████  8 guides
 Deep Learning            ██████████████████████████████  6 guides
 NLP                      ████████████████████  4 guides
 Computer Vision          ███████████████       3 guides
 Recommender Systems      █████                 1 guide
 Reinforcement Learning   █████                 1 guide
 ML Systems & MLOps       █████████████████████████  5 guides
 Responsible AI           ███████████████       3 guides
 Specialized Topics       ███████████████████████████████████  7 guides
 Coding & Design          ██████████            2 guides
 Behavioral               █████                 1 guide
                                          Total: 38 guides
```

---

## 🏗️ How It's Structured

```
index.html                    ← Landing page with search + card grid
01_01_linear_algebra.html     ← Section.Topic naming convention
01_02_calculus.html
...
13_01_behavioral.html
```

**Naming Convention:** `{section}_{topic}_{name}.html`

| Section | Domain |
|---------|--------|
| `01_xx` | Math Foundations |
| `02_xx` | Programming & CS |
| `03_xx` | Core ML |
| `04_xx` | Deep Learning |
| `05_xx` | NLP |
| `06_xx` | Computer Vision |
| `07_xx` | Recommender Systems |
| `08_xx` | Reinforcement Learning |
| `09_xx` | ML Systems & MLOps |
| `10_xx` | Responsible AI |
| `11_xx` | Specialized Topics |
| `12_xx` | Coding & Design Patterns |
| `13_xx` | Behavioral |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **HTML/CSS/JS** | Self-contained pages, no frameworks |
| [**KaTeX**](https://katex.org/) | Fast LaTeX math rendering |
| [**Plotly.js**](https://plotly.com/javascript/) | Interactive charts and 3D visualizations |
| **CSS Grid/Flexbox** | Responsive layouts and architecture diagrams |

All libraries loaded from CDN — no local dependencies to install.

---

## 📝 Sample Topics & Key Equations

<details>
<summary><strong>Click to expand equation highlights</strong></summary>

### Attention Mechanism
$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

### ELBO (Variational Inference)
$$\log p(x) \geq \mathbb{E}_{q(z|x)}[\log p(x|z)] - D_{KL}(q(z|x) \| p(z))$$

### Policy Gradient (REINFORCE)
$$\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^T \nabla_\theta \log \pi_\theta(a_t|s_t) G_t\right]$$

### DPO Loss
$$\mathcal{L}_{\text{DPO}} = -\mathbb{E}\left[\log\sigma\left(\beta\log\frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta\log\frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)}\right)\right]$$

### NDCG
$$\text{NDCG@K} = \frac{\text{DCG@K}}{\text{IDCG@K}}, \quad \text{DCG@K} = \sum_{i=1}^K \frac{2^{rel_i} - 1}{\log_2(i+1)}$$

### Differential Privacy
$$P(\mathcal{M}(D) \in S) \leq e^\epsilon \cdot P(\mathcal{M}(D') \in S) + \delta$$

</details>

---

## 🤝 Contributing

Found a typo, missing concept, or want to add a visualization? Contributions welcome!

1. Fork the repo
2. Create a branch (`git checkout -b add-new-topic`)
3. Follow the existing HTML template style (dark theme, KaTeX, Plotly, tabbed cards)
4. Submit a PR

---

## 📄 License

This project is for educational and personal use. Feel free to learn, share, and build upon it.

---

<p align="center">
  <sub>Built for ML interview prep. Open a browser, start studying. 🎓</sub>
</p>
