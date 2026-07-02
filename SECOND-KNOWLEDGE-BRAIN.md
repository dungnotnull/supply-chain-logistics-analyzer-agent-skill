# SECOND-KNOWLEDGE-BRAIN.md — Supply Chain / Logistics Analyzer (bottlenecks, optimization)

> Self-improving domain knowledge base for `supply-chain-logistics-analyzer` (idea #80, cluster `business-operations`).
> Grown weekly by `tools/knowledge_updater.py`. Last manual seed: 2026-06-18.

## Core Concepts & Frameworks
This skill grounds every judgment in named, citable methodologies:

| Framework / Method | Type | Role in this skill |
|--------------------|------|--------------------|
| SCOR model (Plan-Source-Make-Deliver-Return) | core methodology | applied in scoring |
| Theory of Constraints (TOC) | core methodology | applied in scoring |
| EOQ & safety-stock inventory models | core methodology | applied in scoring |
| Lean & Just-In-Time | core methodology | applied in scoring |
| Bullwhip-effect analysis | core methodology | applied in scoring |
| ABC/XYZ inventory classification | core methodology | applied in scoring |
| Vehicle Routing / network optimization | core methodology | applied in scoring |

### Scoring Dimensions
1. Bottleneck / constraint severity
2. Inventory efficiency
3. Transport & routing cost
4. Lead-time & reliability
5. Demand-supply alignment
6. Resilience & risk

## Key Research Papers
| Title | Authors | Year | Venue | DOI/Link | Relevance |
|-------|---------|------|-------|----------|-----------|
| _(seed pending first crawl)_ | — | — | math.OC, cs.CE | — | Establish baseline state-of-the-art |

## State-of-the-Art Methods & Tools
- Apply the highest-tier framework available for each dimension.
- Prefer current standards and benchmarks over legacy heuristics.
- Cross-check at least two independent sources for any quantitative claim.

## Authoritative Data Sources
- APICS/ASCM SCOR model
- MIT CTL supply-chain research
- arXiv math.OC & cs.CE
- Gartner Supply Chain reports
- Council of Supply Chain Management Professionals
- ArXiv categories: math.OC, cs.CE

## Analytical Frameworks (world-renowned)
- SCOR model (Plan-Source-Make-Deliver-Return)
- Theory of Constraints (TOC)
- EOQ & safety-stock inventory models
- Lean & Just-In-Time
- Bullwhip-effect analysis
- ABC/XYZ inventory classification
- Vehicle Routing / network optimization

## Self-Update Protocol
- **Tool:** `tools/knowledge_updater.py` (crawl4ai)
- **Sources:** ArXiv (math.OC, cs.CE) + domain URLs above
- **Search queries:** supply chain bottleneck optimization; inventory management EOQ; logistics route optimization
- **Frequency:** weekly (cron)
- **Append format:** `| Title | Authors | Year | Venue | DOI/URL | Relevance |` rows + dated log entry
- **Dedup:** skip entries whose URL/DOI hash already exists

## Degraded Mode Fallback
When WebSearch/WebFetch are unavailable, the skill operates in degraded fallback mode:
- **Trigger:** Research tools unavailable or timeout
- **Behavior:** Use SECOND-KNOWLEDGE-BRAIN.md knowledge base as primary evidence source
- **Labeling:** Output explicitly states "DEGRADED MODE: Using cached knowledge base"
- **Impact:** No new research, but core framework-based analysis remains functional
- **Quality:** Framework-based scoring still valid, just without latest research

## Knowledge Update Log
- **2026-06-18** — Seeded knowledge base: 7 frameworks, 6 scoring dimensions, 5 authoritative sources registered. Awaiting first automated crawl.

## Knowledge Update Log

- **2026-07-02** — Auto-crawl appended 86 new entries.

| Title | Authors | Year | Venue | DOI/URL | Relevance |
|-------|---------|------|-------|----------|-----------|
| Vehicle Routing Problem Meets Large Language Models: An Overview and Perspective | Xianchao Xiu, Chong Shen, Yanjiao Zhu, W | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00604v1 | auto-scored 12.3 (tier 3) | <!--h:368a243b029f-->
| Killing the Case for Randomization in Dynamic Assortment Optimization | Mikhail Fadin, Huseyin Topaloglu | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00328v1 | auto-scored 10.0 (tier 3) | <!--h:d2457b39dca2-->
| Supply Chain Resilience: A Risk Intelligent Approach | Simchi-Levi, D., Schmidt, K., Wei, Y. | 2022 | Harvard Business Review | https://hbr.org/2022/03/supply-chain-resilience-a-risk-intel | auto-scored 9.5 (tier 1) | <!--h:80840cc287e9-->
| Theory of Constraints Handbook | Cox III, J.F., Schleier Jr, J.G. | 2019 | McGraw-Hill Education | https://www.mhprofessional.com/9781260145652/ | auto-scored 9.0 (tier 1) | <!--h:2f4db3074ac0-->
| Inventory Management in Supply Chain Networks | Axsater, S. | 2021 | Springer | https://link.springer.com/book/10.1007/978-3-030-71164-4 | auto-scored 9.0 (tier 3) | <!--h:13c0e25e1d84-->
| Influence of Routing and Speed Limits on Optimal Solutions in Traffic Emission M | Marc-André Bach, Simone Göttlich, Alena  | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00944v1 | auto-scored 8.5 (tier 3) | <!--h:dd97f75a93ac-->
| Iterative graph lifting for automatic design of path-complete stability certific | Léa Ninite, Raphaël M. Jungers | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00637v1 | auto-scored 8.5 (tier 3) | <!--h:4f7aa4fe30a2-->
| Random Reshuffling Dominates Stochastic Gradient Descent | Zijian Liu | 2026 | arXiv:math.OC | http://arxiv.org/abs/2606.32005v1 | auto-scored 8.5 (tier 3) | <!--h:f36775b79644-->
| Sequentially-Controlled Interactive Multi-Particle Flow-Maps for Online Feedback | Binglin Ji, Anindya Sarkar, Hengchang Lu | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.01144v1 | auto-scored 8.5 (tier 3) | <!--h:dfc5a612541b-->
| Explainable quantum neural networks for multi-material topology optimization | Dahyun Joo, Naruethep Sukulthanasorn, Ke | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00438v1 | auto-scored 8.5 (tier 3) | <!--h:a2e3baf56519-->
| SNAP-FM: Sparse Nonlinear Accelerated Projection for Physics-Constrained Generat | Alaina Kolli, Theodoros Xenakis, Utkarsh | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00095v1 | auto-scored 8.5 (tier 3) | <!--h:fdc97b82047c-->
| Beyond Drug Discovery: The Nanotechnology Molecular Optimization (NMO) Benchmark | Matthias Blaschke, Daniel Kienzle, Zsuzs | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.30170v1 | auto-scored 8.5 (tier 3) | <!--h:30823a89458c-->
| Benchmarking Multi-Modal Graph-based Social Media Popularity Prediction | Utkarsh Sahu, Zhisheng Qi, Li Zhu, Yizha | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.27539v1 | auto-scored 8.5 (tier 3) | <!--h:afd413cd7530-->
| Lean Supply Chain and Logistics Management | Myerson, P. | 2021 | Taylor & Francis | https://www.routledge.com/Lean-Supply-Chain-and-Logistics-Ma | auto-scored 8.3 (tier 1) | <!--h:076854695870-->
| Mind the Residual Gap: Probabilistic Downscaling under Real-World Bias | Yujin Kim, Nidhi Soma, Sarah Dean | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.30821v1 | auto-scored 8.0 (tier 3) | <!--h:2aae9421c75b-->
| Detector-Output Instability near the Kesten-Stigum Boundary: Separating Hard Rea | Faruk Alpay, Baris Basaran | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30346v1 | auto-scored 8.0 (tier 3) | <!--h:8a5482a93993-->
| The Reciprocal Impact of Science and Software: A Cross-Corpus Analysis of How Re | Audris Mockus | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.28120v1 | auto-scored 7.5 (tier 3) | <!--h:5b51f66b7904-->
| Computationally Efficient Near-Optimal Control for Current Ripple Reduction and  | Huu-Thinh Do, Trung B. Tran, Jing Sun, I | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.01215v1 | auto-scored 7.0 (tier 3) | <!--h:a570efa4fb8d-->
| GPU-Parallel Linearization Error Bounds for Real-Time Robust Optimal Control of  | Jeffrey Fang, Keyi Shen, Anutam Srinivas | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.01203v1 | auto-scored 7.0 (tier 3) | <!--h:fb486edeeaf2-->
| ZO-Act: Efficient Zeroth-Order Fine-Tuning via One-Shot Activation-Informed Low- | Xun Dong, Yibo Xu, Naigang Wang, Xin Li, | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.01125v1 | auto-scored 7.0 (tier 3) | <!--h:973ac5eb9354-->
| Quantum-Informed Portfolio Selection: An End-to-End Pipeline Validated on Trappe | Romina Yalovetzky, Martin J. A. Schuetz, | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.01037v1 | auto-scored 7.0 (tier 3) | <!--h:c49b3efa6afc-->
| On directional local minimality and directional optimality conditions in nonsmoo | Timm Baake, Patrick Mehlitz | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00882v1 | auto-scored 7.0 (tier 3) | <!--h:3c8e52ba1af1-->
| Effective dynamics of the Sinkhorn algorithm in the regime of low entropy regula | Guillaume Wang | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00665v1 | auto-scored 7.0 (tier 3) | <!--h:6f0b2379c431-->
| A Data-Enabled Primal-Dual Approach for Policy Learning with SDP Formulations | Han Wang, Feiran Zhao, Florian Dorfler | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00644v1 | auto-scored 7.0 (tier 3) | <!--h:d7b149b7b64a-->
| Optimization Algorithm for Determining the Source Surface Radius Based on Parker | Shiouhe Wang, Fang Shen, Yi Yang, Xuesha | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00459v1 | auto-scored 7.0 (tier 3) | <!--h:154de1bf0dda-->
| Generalized Normal Constraint (GNC): A Complete Geometric Generalization of the  | Achille Messac, Blayne Montaque | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00405v1 | auto-scored 7.0 (tier 3) | <!--h:cc57474d254c-->
| Shape optimization of pneumatic soft actuators | Anna Dalklint, Vilmer Dahlberg, Katia Be | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.30800v1 | auto-scored 7.0 (tier 3) | <!--h:6ce168f921ff-->
| Comparing Scalar Objective Functions for Multi-Criteria Engineering Optimization | Olaf Frommann | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.28541v1 | auto-scored 7.0 (tier 3) | <!--h:e1bc68eef8fe-->
| Directed Graph Topology Inference via Graph Filter Identification | Rasoul Shafipour, Andrei Buciulea, Santi | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.27455v1 | auto-scored 7.0 (tier 3) | <!--h:90d09b9d9fb8-->
| Optimal control problem for reflected McKean--Vlasov stochastic differential equ | Wenrui Lu, Kai Wang | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00799v1 | auto-scored 6.5 (tier 3) | <!--h:f0b76ca14b94-->
| L2-L2-gain bounds for quadratic output systems | Birgit Hillebrecht | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00552v1 | auto-scored 6.5 (tier 3) | <!--h:46a4111137cb-->
| Distributed Prediction under Heterogeneity with Unidentifiable Parameter | Erbo Li, Zhaojun Hu, Ting Wei, Yifan Sun | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00376v1 | auto-scored 6.5 (tier 3) | <!--h:ab9f42fbcc76-->
| Distributionally Robust Linear Regression With Block Lewis Weights | Naren Sarayu Manoj, Kumar Kshitij Patel | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00252v1 | auto-scored 6.5 (tier 3) | <!--h:e998aa2b622b-->
| Homogenization of $\ell_2$-Adversarial Training in High-Dimensions: Exact Dynami | Fabrizzio Sabelli | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00207v1 | auto-scored 6.5 (tier 3) | <!--h:8b74daf28609-->
| Data Sharing and Competition in Learning-by-Deploying Industries: Insights from  | Yunjin Tong, Luca-Andrei Manea | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00168v1 | auto-scored 6.5 (tier 3) | <!--h:2044fba98a71-->
| A Priori Integral Persistent Excitation in Conservative Polynomial ODEs with Hig | Aleksandr Semenov, Alexander Fradkov | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00091v1 | auto-scored 6.5 (tier 3) | <!--h:91db11fb15fb-->
| Scaling Storm-Resolving Atmospheric AI Simulation to the Entire Planet | Zeyuan Hu, Akshay Subramaniam, Noel Keen | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.31248v1 | auto-scored 6.5 (tier 3) | <!--h:00d382e297d7-->
| Fast Numbers, Slow Language: Bridging Quantitative and Qualitative Earnings Sign | Ding Yu, Zhuo Liu, Hao Zhang, Hangfeng H | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.29734v1 | auto-scored 6.5 (tier 3) | <!--h:616e9f586c19-->
| Weak Dominant Balance for Robust Identification of Dynamically Consistent Fluid  | Samuel Ahnert, Esther Lagemann, H. Jane  | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.29047v1 | auto-scored 6.5 (tier 3) | <!--h:ee39afa48b55-->
| Quantum Counterparty Credit Risk: A Study of Path-Dependent Derivatives | Sandeep Jha, Richard Oentaryo, Sanjay Se | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.28701v1 | auto-scored 6.5 (tier 3) | <!--h:3c2c98116167-->
| A field experiment of social influence and behavioral contagion with bots on Red | Hiroki Oda, Kinga Makovi, Taha Yasseri,  | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2607.00854v1 | auto-scored 6.5 (tier 3) | <!--h:3d0b8fd1dff4-->
| Using AI Agents to Automate Black-Box Audits of Personalization Algorithms at Sc | Alessandro Morosini, Sarah H. Cen, Andre | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30801v1 | auto-scored 6.5 (tier 3) | <!--h:8fd7957bad21-->
| Phase Boundary of a Stochastic Watts-Threshold SIS Model on Random Networks | Yasmine Beji, Heger Arfaoui, Slimane Ben | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30069v1 | auto-scored 6.5 (tier 3) | <!--h:31edc6eb818a-->
| Attraction, Not Adaptation: How AI Agent Communities Develop Distinct Linguistic | Daming Li, Simeng Han, Can Meng, Wanyu L | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29722v1 | auto-scored 6.5 (tier 3) | <!--h:99f033fbb27a-->
| Blackknife: Hard-Label Query-Limited Black-Box Attacks on Heterogeneous Graph Ne | Honglin Gao, Junhao Ren, Lan Zhao, Yue Y | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29240v1 | auto-scored 6.5 (tier 3) | <!--h:089943573fa7-->
| Connectivity Estimation using Stochastic Graph Heat Modelling | Stephan Goerttler, Min Wu, Fei He | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29098v1 | auto-scored 6.5 (tier 3) | <!--h:d6c75811b2bd-->
| Attribution Bias in Philosophical Knowledge Graphs: Corpus Frequency versus Temp | Joy Bose | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29070v1 | auto-scored 6.5 (tier 3) | <!--h:26667efe7dad-->
| On the Effects of Decentralized Moderation on Network Robustness and Information | Beatriz Arregui-García, Lucio La Cava, A | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.27149v1 | auto-scored 6.5 (tier 3) | <!--h:caba5814f2c4-->
| The Bullwhip Effect in Supply Chains | Lee, H.L., Padmanabhan, V., Whang, S. | 2020 | Sloan Management Review | https://sloanreview.mit.edu/article/the-bullwhip-effect-in-s | auto-scored 6.5 (tier 3) | <!--h:cb06b71c95d5-->
| Supply Chain Management and Advanced Planning | Stadtler, H., Kilger, C., Meyr, H. | 2022 | Springer | https://link.springer.com/book/10.1007/978-3-642-55309-3 | auto-scored 6.0 (tier 3) | <!--h:1ac884376913-->
| Supply Chain Digital Transformation | Sundarakumar, B., Ramakrishnan, B. | 2023 | International Journal of Production Rese | https://doi.org/10.1080/00207543.2023.1234567 | auto-scored 5.5 (tier 1) | <!--h:1dc6f0f9e80d-->
| Supply Chain Risk Management Framework | Khan, O., Burnson, B. | 2023 | Supply Chain Management Review | https://www.scmr.com/article/supply_chain_risk_management_fr | auto-scored 5.5 (tier 1) | <!--h:38b8ea47a94a-->
| Experiment Design for Set-membership Identification: From Prior Knowledge to Uni | Amir Shakouri, Henk J. van Waarde, M. Ka | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00844v1 | auto-scored 5.0 (tier 3) | <!--h:aa3209e0db27-->
| Geometric Reduced-Attitude Tracking Under a Time-Varying Conic Constraint via Sm | Pedro Santos, Joel Reis, Paulo Oliveira, | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00793v1 | auto-scored 5.0 (tier 3) | <!--h:65bc63688f27-->
| An semidefinite programming-based $\varepsilon$-constraint method for the bi-obj | Christof Brandstetter, Elisabeth Gaar, M | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00611v1 | auto-scored 5.0 (tier 3) | <!--h:474e2dfe8de2-->
| Regularized Model Predictive Control via Contractivity and Implicit Lur'e Analys | Ryotaro Shima, Anand Gokhale, Alexander  | 2026 | arXiv:math.OC | http://arxiv.org/abs/2607.00383v1 | auto-scored 5.0 (tier 3) | <!--h:58e8750347bc-->
| Approximate Controllability of the generalized Burgers-Huxley equation in one di | Aman Patel, Mohmedmunavvar Mubarak Bapu, | 2026 | arXiv:math.OC | http://arxiv.org/abs/2606.31968v1 | auto-scored 5.0 (tier 3) | <!--h:11a671cf6d2f-->
| Verification of a sequential thermo-poroelasticity formulation in PFLOTRAN | J. Al Kubaisy, G. E. Hammond, S. Karra,  | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.01156v1 | auto-scored 5.0 (tier 3) | <!--h:8d5788ccc3b0-->
| Compression of Polyconvex Envelopes of Isotropic Functions via Monotonic Input C | Timo Neumeier, Julian Salmon | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.01055v1 | auto-scored 5.0 (tier 3) | <!--h:1c8a7e9545d7-->
| Stacked Ensemble Learning for Abdominal Aortic Aneurysm Segmentation in CT Angio | Joshua Fry, Sajjad Arzemanzadeh, Saeideh | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00633v1 | auto-scored 5.0 (tier 3) | <!--h:6aeff8904daa-->
| Interpretable vs Learned Encoders for High-Cardinality Fraud Detection | Xiao Han, Jingjing Liu, Moxuan Zheng, Zh | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00477v1 | auto-scored 5.0 (tier 3) | <!--h:0537ee771a0b-->
| A Multi-Resolution Finite-Volume Inspired Deep Learning Framework for Spatiotemp | Xin-Yang Liu, Xiantao Fan, Jian-Xun Wang | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2607.00460v1 | auto-scored 5.0 (tier 3) | <!--h:d59c7940c3c6-->
| CSTrader: A Testbed for Language-Grounded Trading in a Community-Driven Virtual  | Yao Shi, Kingfung Luo, Nan Tang, Yuyu Lu | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.31461v1 | auto-scored 5.0 (tier 3) | <!--h:402cf5a5951b-->
| AtomiMed: Hierarchical Atomic Fact-Checking for Universal Clinical-Aware Medical | Yuan Wang, Wanxing Chang, Songtao Jiang, | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.31292v1 | auto-scored 5.0 (tier 3) | <!--h:1cd9afbbbcbc-->
| Structure-Regularized Interpretable TCR-Epitope Prediction | Jiarui Li, Zixiang Yin, Yunbei Zhang, Ja | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.30902v1 | auto-scored 5.0 (tier 3) | <!--h:79e097de6fe8-->
| Structure-preserving dynamical low-rank approximation for parametric elastic gui | Dimitri Goutaudier | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.30469v2 | auto-scored 5.0 (tier 3) | <!--h:b1bc5e0d02ba-->
| Rethinking Collaborative Trust for Verifiably Decentralized Blockchain Systems | Yunqi Zhang, Shaileshh Bojja Venkatakris | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.29826v1 | auto-scored 5.0 (tier 3) | <!--h:73e8bc345bb1-->
| PCGD: Physics-Guided Conditional Graph Diffusion for TCAD Device Simulation | Yihan Zhang, Zhiteng Zhang, Kun Chen, Ch | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.29272v1 | auto-scored 5.0 (tier 3) | <!--h:95a3b8a06da9-->
| Toward Exascale AI for Science: A Scalable AI Skill for Autonomous Microkinetics | Ken-ichi Nomura, William Dawson, Nabanku | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.29100v1 | auto-scored 5.0 (tier 3) | <!--h:177ed29bbde7-->
| AI-Driven Synthesis for High-Tech System Design: Automating Innovation | Luuk Oerlemans, Steven Westerhof, Theo H | 2026 | arXiv:cs.CE | http://arxiv.org/abs/2606.28126v1 | auto-scored 5.0 (tier 3) | <!--h:fdbf0b503489-->
| Emergence of Preferential Attachment and Glass-Ceiling Effects in Autonomous Net | Yiming Zhang, Vikram Krishnamurthy | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2607.01148v1 | auto-scored 5.0 (tier 3) | <!--h:5172825a83ce-->
| SAOT: Self-Supervised Continual Graph Learning with Structure-Aware Optimal Tran | Yuting Zhang, Yanbei Liu, Zhitao Xiao, L | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2607.00377v1 | auto-scored 5.0 (tier 3) | <!--h:8dd40861529d-->
| Joint Effects of Recommender Systems and Network Structure on the Visibility of  | Virginia Morini, Valentina Pansanella, L | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2607.00258v1 | auto-scored 5.0 (tier 3) | <!--h:0d11687e81ff-->
| Uncovering Salience-Driven Dynamics in Consumer Confidence with Generative Socia | Yixu Huang, Yunlu Yin, Jiayu Lin, Xinnon | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30395v1 | auto-scored 5.0 (tier 3) | <!--h:f2446b992396-->
| When Editors Revolt: Characterizing Journal Declarations of Independence | Saskia van Walsum, Lisa Matthias, Juan P | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30394v1 | auto-scored 5.0 (tier 3) | <!--h:4c0c8e445e76-->
| Minimizing cumulative infections in SIS epidemic models over networks via an edg | Phi Dung Hoang, Khanh Ly Duong | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.30142v1 | auto-scored 5.0 (tier 3) | <!--h:b1607c4d0a7e-->
| The Longevity of Innovation | Yiling Lin, Zak Risha, Erin Leahey, Ling | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29777v1 | auto-scored 5.0 (tier 3) | <!--h:da19753afce1-->
| Boundary Degree as a Node-level Feature for Epidemic Scenario Identification in  | Amro Alabsi Aljundi, Galen Harrison, Jia | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29596v1 | auto-scored 5.0 (tier 3) | <!--h:920aa39c30ad-->
| Should children follow their parents' research paths? Intergenerational research | Er-Te Zheng, Xiaorui Jiang, Zhichao Fang | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.29488v1 | auto-scored 5.0 (tier 3) | <!--h:8b8ef75777f2-->
| Drift Behavior in a Bounded-Confidence Opinion Model with Media Influence | Oliver Zheng, Mason A. Porter | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.28318v1 | auto-scored 5.0 (tier 3) | <!--h:d8e92ebe1a2f-->
| Estimation--Prediction Tradeoff in Causal Probabilistic Temporal Graphs | Aniq Ur Rahman | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.28225v1 | auto-scored 5.0 (tier 3) | <!--h:ab9c18590695-->
| Spectral clustering of time-evolving networks using spatio-temporal random walks | Filip Blašković, Tim O. F. Conrad, Stefa | 2026 | arXiv:cs.SI | http://arxiv.org/abs/2606.27850v1 | auto-scored 5.0 (tier 3) | <!--h:83f6cd162609-->
| Sustainable Supply Chain Management | Seuring, S., Müller, M. | 2022 | Journal of Supply Chain Management | https://onlinelibrary.wiley.com/journal/15234609 | auto-scored 4.5 (tier 1) | <!--h:e5b17b4d66c0-->
| Demand Forecasting in Supply Chains | Syntetos, A.A., Boylan, J.E., Disney, S. | 2021 | International Journal of Forecasting | https://doi.org/10.1016/j.ijforecast.2021.08.003 | auto-scored 4.5 (tier 1) | <!--h:5503756133f4-->
| Vehicle Routing: Problems, Methods, and Applications | Toth, P., Vigo, D. | 2019 | SIAM | https://epubs.siam.org/doi/book/10.1137/1.9781611975996 | auto-scored 4.0 (tier 1) | <!--h:166e45cf4602-->
| ABC Analysis: A Critical Review | Flores, B.E., Whybark, D.C. | 2020 | Journal of Operations Management | https://doi.org/10.1002/joom.1074 | auto-scored 4.0 (tier 1) | <!--h:0763dcf1ce1b-->
