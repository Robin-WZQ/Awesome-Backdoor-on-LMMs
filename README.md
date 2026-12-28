<h1 align="center">🤗 Awesome-Backdoor-on-LMMs 🤗</h1>

<div align=center>
<img src='https://github.com/Robin-WZQ/Awesome-Backdoor-on-LMMs/blob/main/Survey_2026.png' width=500>
</div>

<p align="center"><em>Curated list of backdoor attacks and defenses on Large Multimodal Models (LMMs), aligned with our work:</em><br><strong>Backdoor Attacks and Defenses on Large
Multimodal Models: A Survey</strong></p>

<p align="center">
    <a href="https://www.techrxiv.org/doi/full/10.36227/techrxiv.176618816.64264497/v3"><img src="https://img.shields.io/badge/TechRxiv-10.36227-b31b1b.svg" alt="arXiv Badge"></a>
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome Badge"></a>
    <img src="https://visitor-badge.laobi.icu/badge?page_id=robin-wzq.awesome-backdoor-on-lmms" alt="visitors"/>
    <a href="https://creativecommons.org/licenses/by-nc/4.0/"><img src="https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg" alt="License Badge"></a>
    <a href="https://github.com/Robin-WZQ/Awesome-Backdoor-on-LMMs"><img src="https://img.shields.io/github/stars/Robin-WZQ/Awesome-Backdoor-on-LMMs?style=social" alt="GitHub stars"></a>
</p>


 Any additional things regarding backdoor, PRs, issues are welcome. Any problems, please contact wangzhongqi23s@ict.ac.cn. If you find this repository useful to your research or work, it is really appreciated to star this repository and cite our papers [here](#Reference). :sparkles:

## 📜 Table of Contents

- [Vision Language Pretrained Models (VLPs)](#Vision-Language-Pretrained-Models)
- [Text Conditioned Diffusion Models (TDMs)](#Text-Conditioned-Diffusion-Models)
- [Large Vision Language Models (LVLMs)](#Large-Vision-Language-Models)
- [VLM-based Embodied AI](#VLM-based-Embodied-AI)

## 👑 Awesome Papers

### Vision Language Pretrained Models

#### Backdoor Attack

| Time | Title | Venue |  Paper   |   Code   |
| ----------- | ----- | :---: | :------: | :------: |
|  2021.06    | POISONING AND BACKDOORING CONTRASTIVE LEARNING  |  arXiv     | [link](https://arxiv.org/abs/2106.09667v2) | - |
| 2021.07     |   BadEncoder: Backdoor Attacks to Pre-trained  Encoders in Self-Supervised Learning    |    SSP'22   | [link](https://ieeexplore.ieee.org/document/9833644) | [code](https://github.com/jinyuan-jia/BadEncoder) |
|  2022.09  |    Data Poisoning Attacks Against Multimodal Encoders   | ICML'23     | [link](https://proceedings.mlr.press/v202/yang23f.html) | [code](https://github.com/zqypku/mm_poison/) |
| 2023.10     |    GhostEncoder: Stealthy backdoor attacks with dynamic triggers to pre-trained encoders in self-supervised learning   |  CS'24     | [link](https://www.sciencedirect.com/science/article/abs/pii/S0167404824001561) | - |
| 2023.11     |   BadCLIP: Dual-Embedding Guided Backdoor Attack on  Multimodal Contrastive Learning    | CVPR'24      | [link](https://openaccess.thecvf.com/content/CVPR2024/html/Liang_BadCLIP_Dual-Embedding_Guided_Backdoor_Attack_on_Multimodal_Contrastive_Learning_CVPR_2024_paper.html) | [code](https://github.com/LiangSiyuan21/BadCLIP) |
| 2024.05     |  Distribution Preserving Backdoor Attack in Self-supervised Learning     |  SSP'24     |[link](https://ieeexplore.ieee.org/abstract/document/10646825) |-|
|  2024.08   |   BAPLe: Backdoor Attacks on Medical  Foundational Models using Prompt Learning    |   MICCAI'24    | [link](https://papers.miccai.org/miccai-2024/094-Paper3117.html) | [code](https://github.com/asif-hanif/baple) |
|  2025.03   | MP-Nav: Enhancing Data Poisoning Attacks against Multimodal Learning      |  ICML'25     | [link](https://openreview.net/forum?id=zy7VeNtSLM) | - |
| 2025.03     |   Backdooring CLIP through Concept Confusion    |    arXiv   |[link](https://arxiv.org/abs/2503.09095)  | - |
| 2025.10 | Invisible Backdoor Attack against Self-supervised Learning | CVPR'25 | [link](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_Invisible_Backdoor_Attack_against_Self-supervised_Learning_CVPR_2025_paper.pdf) | [code](https://github.com/Zhang-Henry/INACTIVE) |
| 2025.11 | Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing | CIKM'25 | [link](https://dl.acm.org/doi/10.1145/3746252.3761408) | [code](https://github.com/donglgcn/Editing/) |
| 2025.11 | ToxicTextCLIP: Text-Based Poisoning and Backdoor Attacks on CLIP Pre-training | NeurIPS'25 | [link](https://arxiv.org/pdf/2511.00446) | [code](https://github.com/xinyaocse/ToxicTextCLIP/) | 
| 2026.01    |Backdoor Attacks on Multi-modal Contrastive Learning |arXiv| [link](https://www.arxiv.org/abs/2601.11006) | - |
| 2026.01    | Stealthy Backdoor Carriers: The Threat of Visual Prompts to CLIP | IOTJ | [link](https://ieeexplore.ieee.org/abstract/document/11328089) | [code](https://github.com/Maozhen-Zhang/sbc) |
| 2026.02    | BadCLIP++: Stealthy and Persistent Backdoors in Multimodal Contrastive Learning | arXiv | [link](https://arxiv.org/pdf/2602.17168) | - |
| 2026.03 | Dormant Backdoor: Weaponizing Model Finetuning for Feasible Backdoor Attacks against Pretrained Models | AAAI'26 | [link](https://ojs.aaai.org/index.php/AAAI/article/view/39480) | [code](https://github.com/Blury233/FinetuningBackdoor/) |
| 2026.04 | TEALTHY AND ADJUSTABLE TEXT-GUIDED BACKDOOR ATTACKS ON MULTIMODAL PRETRAINED MODELS |  arXiv | [link](https://arxiv.org/pdf/2604.05809) | [code](https://github.com/feng07zyy/TGB) | 
| 2026.05 | Rapid Switchable Backdoor Attack on Any CLIP Model with Multiple Target Classes | TMM'25 | [link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11552011) | = |
| 2026.06 | BadPromptFL: Parameters-Free Backdoor Attack on Vision-Language Federated Learning | TCSVT'26 | [link](https://ieeexplore.ieee.org/document/11569791/) | - |
| 2026.08 | Backdoor Attacks on CLIP via Prompt Learning | TPAMI'26 | [link](https://pubmed.ncbi.nlm.nih.gov/42647717/) | [code](https://github.com/jiawangbai/BadCLIP) |
| 2026.10 | Clean Data Can Still Carry Backdoors: Support-Persistent Backdoors for Model Reuse | NeurIPS'26 | [link](https://arxiv.org/abs/2610.21208) | - |



#### Backdoor Defense

| Time | Title | Venue |  Paper   |   Code   |
| ---- | ----- | :---: | :------: | :------: |
|  2023.02    |ASSET: Robust Backdoor Data Detection Across a Multiplicity of Deep Learning Paradigms |USENIX'23| [link](https://www.usenix.org/conference/usenixsecurity23/presentation/pan) | [code](https://github.com/ruoxi-jia-group/ASSET) |
|  2023.03    |   CleanCLIP: Mitigating Data Poisoning Attacks in  Multimodal Contrastive Learning    |   ICCV'23    | [link](https://openaccess.thecvf.com/content/ICCV2023/html/Bansal_CleanCLIP_Mitigating_Data_Poisoning_Attacks_in_Multimodal_Contrastive_Learning_ICCV_2023_paper.html) | [code](https://github.com/nishadsinghi/CleanCLIP) |
| 2023.03     |   Robust Contrastive Language-Image Pre-training against Data Poisoning and Backdoor Attacks    |   NeurIPS'23     | [link](https://proceedings.neurips.cc/paper_files/paper/2023/hash/2232e8fee69b150005ac420bfa83d705-Abstract-Conference.html) | - |
| 2023.03    |  Detecting Backdoors in Pre-trained Encoders  |  CVPR'23    | [link](https://openaccess.thecvf.com/content/CVPR2023/html/Feng_Detecting_Backdoors_in_Pre-Trained_Encoders_CVPR_2023_paper.html) | [code](https://github.com/GiantSeaweed/DECREE) |
| 2023.10   |  Better Safe than Sorry: Pre-training CLIP against Targeted Data Poisoning and Backdoor Attacks   | ICML'24   | [link](https://arxiv.org/abs/2310.05862) | [code](https://github.com/BigML-CS-UCLA/SafeCLIP)|
| 2023.11 | Effective Backdoor Mitigation in Vision-Language Models Depends on the Pre-training Objective | TMLR'25 | [link](https://arxiv.org/abs/2311.14948) | - |
 | 2024.03    | Unlearning Backdoor Threats: Enhancing Backdoor Defense in Multimodal Contrastive Learning via Local Token Unlearning      |   CVPRW'24    | [link](https://arxiv.org/abs/2403.16257) | - |
| 2024.09     | Adversarial Backdoor Defense in CLIP      |  arXiv     | [link](https://arxiv.org/abs/2409.15968) | - |
| 2024.09     | CleanerCLIP: Fine-grained Counterfactual Semantic Augmentation for Backdoor| arXiv | [link](https://arxiv.org/abs/2409.17601) | - |
|2024.11     |Semantic Shield: Defending Vision-Language Models Against Backdooring and Poisoning via Fine-grained Knowledge Alignment| CVPR'24| [link](https://openaccess.thecvf.com/content/CVPR2024/html/Ishmam_Semantic_Shield_Defending_Vision-Language_Models_Against_Backdooring_and_Poisoning_via_CVPR_2024_paper.html) | [code](https://github.com/IshmamAlvi/Semantic-Shield) |
|2024.11     | DeDe: Detecting Backdoor Samples for SSL Encoders via Decoders| CVPR'25| [link](https://openaccess.thecvf.com/content/CVPR2025/html/Hou_DeDe_Detecting_Backdoor_Samples_for_SSL_Encoders_via_Decoders_CVPR_2025_paper.html) | [code](https://github.com/tardisblue9/DeDe)|
|2024.12     |Defending Multimodal Backdoored Models by Repulsive Visual Prompt Tuning| arXiv| [link](https://arxiv.org/abs/2412.20392)| - |
|2024.12     | DETECTING BACKDOOR SAMPLES IN CONTRASTIVE LANGUAGE IMAGE PRETRAINING| ICLR'25|[link](https://iclr.cc/virtual/2025/poster/30032) | [code](https://github.com/HanxunH/Detect-CLIP-Backdoor-Samples) |
|2024.12     |Perturb and Recover: Fine-tuning for Effective Backdoor Removal from CLIP|arXiv| [link](https://arxiv.org/abs/2412.00727) | [code](https://github.com/nmndeep/PerturbAndRecover) |
| 2025.02    | A Closer Look at Backdoor Attacks on CLIP | ICML'25 | [link](https://personal.ntu.edu.sg/boan/papers/ICML25_CLIP.pdf) | - |
| 2025.02    |Neural Antidote: Class-Wise Prompt Tuning for Purifying Backdoors in CLIP|arXiv| [link](https://arxiv.org/abs/2502.19269) |-|
| 2025.12    |Assimilation Matters: Model-level Backdoor Detection in Vision-Language Pretrained Models|arXiv| [link](https://www.arxiv.org/abs/2512.00343) |[code](https://github.com/Robin-WZQ/AMDET)|
| 2026.01    |Robust defense strategies for multimodal contrastive learning: efficient fine-tuning against backdoor attacks | Multimedia Tools and Applications | [link](https://link.springer.com/article/10.1007/s11042-026-21339-x) | - |
| 2026.02    |InverTune: A Backdoor Defense Method for Multimodal Contrastive Learning via Backdoor-Adversarial Correlation Analysis | NDSS'26 | [link](https://www.ndss-symposium.org/wp-content/uploads/2026-f1666-paper.pdf) | - |
| 2026.03 | DIFT: Protecting Contrastive Learning Against Data Poisoning Backdoor Attacks | AAAI'26 | [link](https://ojs.aaai.org/index.php/AAAI/article/view/37141) | - |
| 2026.03 | BackdoorIDS: Zero-shot Backdoor Detection for Pretrained Vision Encoder | arXiv | [link](https://arxiv.org/pdf/2603.11664) | [code](https://github.com/siquanhuang/BackdoorIDS) |
| 2026.04 | CLIP-Inspector: Model-Level Backdoor Detection for Prompt-Tuned CLIP via OOD Trigger Inversion | arXiv | [link](https://arxiv.org/pdf/2604.09101) | - |
| 2026.06 | Beyond Native Success: Auditing Deployment-Interface Exposure of CLIP Backdoors | arXiv | [link](https://arxiv.org/pdf/2606.17815) | - |
| 2026.06 | Region-Level Black-Box Defense Against Stealthy Embedding-Space Backdoors in CLIP | PAKDD'26 | [link](https://link.springer.com/chapter/10.1007/978-981-92-1947-6_20) | [code](https://github.com/wsu-cyber-security-lab-ai/CLIPGuard) |
| 2026.08 | When Modalities Fail to Tango: Conformal Backdoor Detection in Multimodal Contrastive Learning | arXiv | [link](https://arxiv.org/abs/2608.04052) | - |
| 2026.11 | BAPLe++: Cross-Model Transferability and Prompt-Level Defense of Backdoors in Medical Foundation Models | arXiv | [link](https://arxiv.org/abs/2611.10764) | [code](https://github.com/Ufaqkhan/Baple-Plus-Plus) |
| 2026.11 | GARD: Gradient-Guided Adversarial Representation Defense against Backdoors in Multimodal Contrastive Learning Models | arXiv | [link](https://arxiv.org/abs/2611.14143) | - |
| 2026.11 | DetectViT: Test-time Backdoor Detection for Vision Transformers via Inter-Head Attention Discrepancy | arXiv | [link](https://arxiv.org/abs/2611.23770) | [code](https://github.com/siquanhuang/DetectViT) |
| 2026.12 | Can JPEG Suppress Prompt Backdoors in Medical Vision-Language Classifiers? | arXiv | [link](https://arxiv.org/abs/2612.30024) | - |

### Text Conditioned Diffusion Models

#### Backdoor Attack

| Time | Title | Venue |  Paper   |   Code   |
| ---- | ----- | :---: | :------: | :------: |
| 2022.11 | Rickrolling the Artist: Injecting Backdoors into Text Encoders for Text-to-Image Synthesis | ICCV'23 | [link](https://arxiv.org/abs/2211.02408) | [code](https://github.com/LukasStruppek/Rickrolling-the-Artist) |
| 2023.05 | Personalization as a Shortcut for Few-Shot Backdoor Attack against Text-to-Image Diffusion Models | AAAI'24 | [link](https://arxiv.org/abs/2305.10701) | [code](https://github.com/Huang-yihao/Personalization-based_backdoor) |
| 2023.05 | Text-to-Image Diffusion Models can be Easily Backdoored through Multimodal Data Poisoning | ACM MM'23 | [link](https://arxiv.org/abs/2305.04175) | [code](https://github.com/zhaisf/BadT2I) |
| 2023.06 | VillanDiffusion: A Unified Backdoor Attack Framework for Diffusion Models | NeurIPS'23 | [link](https://arxiv.org/abs/2306.06874) | [code](https://github.com/IBM/VillanDiffusion) |
| 2023.07 | BAGM: A Backdoor Attack for Manipulating Text-to-Image Generative Models | TIFS'24 | [link](https://arxiv.org/abs/2307.16489) | [code](https://github.com/JJ-Vice/BAGM) |
| 2023.08 | Backdooring Textual Inversion for Concept Censorship         | arXiv      | [link](https://arxiv.org/abs/2308.10718)                 | [code](https://github.com/concept-censorship/concept-censorship.github.io) |
| 2023.10 | Nightshade: Prompt-Specific Poisoning Attacks on Text-to-Image Generative Models | S&P'24     | [link](https://arxiv.org/abs/2310.13828)                 | [code](https://github.com/Shawn-Shan/nightshade-release)     |
| 2024.01 | The Stronger the Diffusion Model, the Easier the Backdoor: Data Poisoning to Induce Copyright Breaches Without Adjusting Finetuning Pipeline | ICML'24    | [link](https://arxiv.org/abs/2401.04136)                 | [code](https://github.com/haonan3/SilentBadDiffusion)        |
| 2024.06 | Injecting Bias in Text-To-Image Models via Composite-Trigger Backdoors | arXiv      | [link](https://arxiv.org/abs/2406.15213)                 | -                                                            |
| 2024.07 | Control ControlNet: Multidimensional Backdoor Attack Based on ControlNet | ICONIP'24  | [link](https://easychair.org/publications/preprint/L1B4) | [code](https://github.com/paoche11/ControlNetBackdoor)       |
| 2024.10 | EvilEdit: Backdooring Text-to-Image Diffusion Models in One Second | ACM MM'24  | [link](https://dl.acm.org/doi/10.1145/3664647.3680689)   | [code](https://github.com/haowang-cqu/EvilEdit)              |
| 2024.11 | Combinational Backdoor Attack against Customized Text-to-Image Models | arXiv      | [link](https://arxiv.org/abs/2411.12389)                 | -                                                            |
| 2024.11 | TrojanEdit: Backdooring Text-Based Image Editing Models      | arXiv      | [link](https://arxiv.org/abs/2411.14681)                 | -                                                            |
| 2025.02 | Imperceptible Backdoor Attacks on Text-Guided 3D Scene Grounding | TMM'25     | [link](https://dblp.org/rec/journals/tmm/LiuH25)         | -                                                            |
| 2025.03 | Trigger without Trace: Towards Stealthy Backdoor Attack on Text-to-Image Diffusion Models | TIFS'26     | [link](https://ieeexplore.ieee.org/document/11527385/)                 | [code](https://github.com/Robin-WZQ/IBA)                     |
| 2025.03 | Silent Branding Attack: Trigger-free Data Poisoning Attack on Text-to-Image Diffusion Models | CVPR'25    | [link](https://arxiv.org/abs/2503.09669)                 | [code](https://github.com/agwmon/silent-branding-attack)     |
| 2025.04 | BadVideo: Stealthy Backdoor Attack against Text-to-Video Generation | ICCV'25    | [link](https://arxiv.org/abs/2504.16907)                 | [code](https://wrt2000.github.io/BadVideo2025/)              |
| 2025.04 | Erased but Not Forgotten: How Backdoors Compromise Concept Erasure | arXiv      | [link](https://arxiv.org/abs/2504.21072)                 | [code](https://github.com/jonasgrebe/erased-but-not-forgotten) |
| 2025.04 | REDEditing: Relationship-Driven Precise Backdoor Poisoning on Text-to-Image Diffusion Models | arXiv      | [link](https://arxiv.org/abs/2504.14554)                 | -                                                            |
| 2025.06 | TWIST: Text-encoder Weight-editing for Inserting Secret Trojans in Text-to-Image Models | ACL'25     | [link](https://aclanthology.org/2025.acl-long.541/)      | -                                                            |
| 2025.08 | Practical, Generalizable and Robust Backdoor Attacks on Text-to-Image Diffusion Models | arXiv      | [link](https://arxiv.org/abs/2508.01605)                 | -                                                            |
| 2025.08 | BadBlocks: Low-Cost and Stealthy Backdoor Attacks Tailored for Text-to-Image Diffusion Models | arXiv      | [link](https://arxiv.org/abs/2508.03221)                 | -                                                            |
| 2026.01 | Key-Value Mapping-Based Text-to-Image Diffusion Model Backdoor Attacks | Algorithms | [link](https://www.mdpi.com/1999-4893/19/1/74) | [code](https://github.com/wenkfjsf/key_to_value) |
| 2026.02 | Bad-PoseDiff: Pose-Guided Backdoor Triggering in Diffusion Models | TrustCom'25 | [link](https://ieeexplore.ieee.org/abstract/document/11354876) | - |
| 2026.02 | Semantic-level Backdoor Attack against Text-to-Image Diffusion Models | arXiv'26 | [link](https://arxiv.org/pdf/2602.04898) | - |
| 2026.02 | When Backdoors Go Beyond Triggers: Semantic Drift in Diffusion Models Under Encoder Attacks | arXiv'26 | [link](https://arxiv.org/pdf/2602.20193) | - |
| 2026.02 | When LoRA Betrays: Backdooring Text-to-Image Models by Masquerading as Benign Adapters | CVPR'26 | [link](https://arxiv.org/pdf/2602.21977) | [code](https://github.com/spectre-init/MasqLora) |
| 2026.03 | Tuning Just Enough: Lightweight Backdoor Attacks on Multi-Encoder Diffusion Models | ICLRW'26 | [link](https://arxiv.org/pdf/2603.04064) | - |
| 2026.03 | When One Modality Rules Them All: Backdoor Modality Collapse in Multimodal Diffusion Models | ICLRW'26 | [link](https://arxiv.org/abs/2603.06508) | - |
| 2026.05 | PersGuard: Preventing Malicious Personalization in Text-to-Image Diffusion Models via Model Backdoors | TDSC'26 | [link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11523584) | - |
| 2026.05 | DiffusionHijack: Supply-Chain PRNG Backdoor Attack on Diffusion Models and Quantum Random Number Defense | arXiv | [link](https://arxiv.org/pdf/2605.13115) | - |
| 2026.05 | Awakening the Hydra: Stabilizing Multi-Concept Backdoor Injection in Text-to-Image Diffusion Models | arXiv | [link](https://arxiv.org/abs/2605.19698) | - |
| 2026.05 | Beyond the False Trade-off: Adaptive EWC for Stealthy and Generalizable T2I Backdoors | arXiv | [link](https://arxiv.org/pdf/2605.08280) | - |
| 2026.06 | Inference-Configuration Robust Backdoor Attacks on Diffusion Models via Cross-Timestep Consistent Trigger | IEEE Access | [link](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11559595) | - |
| 2026.06 | GoodDiffusion: Proactive Copyright Protection for Diffusion Bridge Models via Learnable Sample-specific Signatures | arXiv | [link](https://arxiv.org/pdf/2606.29759) | [code](https://github.com/qsx830/GoodDiffusion) |
| 2026.06 | Retrievals Can Be Detrimental: Unveiling the Backdoor Vulnerability of Retrieval-Augmented Diffusion Models | ACL'26 | [link](https://aclanthology.org/2026.acl-long.242.pdf) | [code](https://github.com/ffhibnese/BadRDM_Backdoor_RAG_diffusion_models) |
| 2026.06 | Customization under Fire: Plugin Poisoning in Text-to-Image Ecosystem | CCS'26 | [link](https://arxiv.org/pdf/2606.09151) | - |
| 2026.06 | Towards Human-Imperceptible Backdoor Attacks on Text-to-Image Diffusion Models | CVPR'26 | [link](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_Towards_Human-Imperceptible_Backdoor_Attacks_on_Text-to-Image_Diffusion_Models_CVPR_2026_paper.html) | - |
| 2026.07 | Reducing Semantic Trigger Leakage in Backdoored Text-to-Image Diffusion Models | ICME'26 | [link](https://ieeexplore.ieee.org/document/11605619) | - |
| 2026.07 | Cross-Lingual Vulnerabilities of Text-to-Image Models: Evaluating Data Poisoning Attacks Across Ten Languages | ICPR'26 | [link](https://link.springer.com/chapter/10.1007/978-3-032-31441-3_7) | - |
| 2026.12 | Covert Visual Data Exfiltration via Trigger Embeddings in Diffusion Models | ACCV'26 | [link](https://openaccess.thecvf.com/content/ACCV2026/papers/Yeo_Covert_Visual_Data_Exfiltration_via_Trigger_Embeddings_in_Diffusion_Models_ACCV_2026_paper.pdf) | - |


#### Backdoor Defense

| Time | Title | Venue |  Paper   |   Code   |
| ---- | ----- | :---: | :------: | :------: |
| 2024.04 | UFID: A Unified Framework for Black-box Input-level Backdoor Detection on Diffusion Models       | AAAI'25    | [link](https://arxiv.org/abs/2404.01101)                                                                                    | [code](https://github.com/GuanZihan/official_UFID)           |
| 2024.07 | T2IShield: Defending Against Backdoors on Text-to-Image Diffusion Models                         | ECCV'24    | [link](https://arxiv.org/abs/2407.04215)                                                                                    | [code](https://github.com/Robin-WZQ/T2IShield)               |
| 2024.08 | Defending Text-to-image Diffusion Models: Surprising Efficacy of Textual Perturbations Against Backdoor Attacks | ECCVW'24      | [link](https://arxiv.org/abs/2408.15721)                                                                                    | [code](https://github.com/oscarchew/t2i-backdoor-defense)    |
| 2024.11 | Fine-grained Prompt Screening: Defending Against Backdoor Attack on Text-to-Image Diffusion Models | IJCAI'25 | [link](https://www.ijcai.org/proceedings/2025/0068.pdf)                                                                     | -                                                            |
| 2025.01 | Backdoor Defense for Text Encoders in Text-to-Image Generative Models                      | IEEE TDSC'25 | [link](https://www.computer.org/csdl/journal/tq/2025/06/11112743/28UtsBBMwZa)                                              | [code](https://github.com/Wu-sm/Defense-against-backdoor-attacks-in-text-to-image) |
| 2025.02 | BackdoorDM: A Comprehensive Benchmark for Backdoor Learning in Diffusion Model                   | NeurIPS'25 | [link](https://arxiv.org/abs/2502.11798)                                                                                    | [code](https://github.com/linweiii/BackdoorDM)               |
| 2025.03 | Efficient Input-level Backdoor Detection on Text-to-Image Synthesis via Neuron Activation Variation | arXiv    | [link](https://arxiv.org/abs/2503.06453)                                                                                    | -                                                            |
| 2025.04 | Backdoor Defense in Diffusion Models via Spatial Attention Unlearning                            | arXiv      | [link](https://arxiv.org/abs/2504.18563)                                                                                    | -                                                            |
| 2025.04 | Dynamic Attention Analysis for Backdoor Detection in Text-to-Image Diffusion Models              | TPAMI'25      | [link](https://arxiv.org/abs/2504.20518)                                                                                    | [code](https://github.com/Robin-WZQ/DAA)                     |
| 2025.11 | PEPPER: Perception-Guided Perturbation for Robust Backdoor Defense in Text-to-Image Diffusion Models | Findings of EMNLP'26 | [link](https://aclanthology.org/2026.findings-emnlp.548/) | [code](https://github.com/oscarchew/t2i-backdoor-defense) |
| 2026.01 | On the Fairness, Diversity and Reliability of Text-to-Image Generative Models |  Artificial Intelligence Review | [link](https://link.springer.com/article/10.1007/s10462-025-11424-2) | [code](https://github.com/JJ-Vice/T2I_Fairness_Diversity_Reliability) |
| 2026.02 | Backdoor Sentinel: Detecting and Detoxifying Backdoors in Diffusion Models via Temporal Noise Consistency | arXiv | [link](https://arxiv.org/pdf/2602.01765) | - |
| 2026.03 | BlackMirror: Black-Box Backdoor Detection for Text-to-Image Models via Instruction-Response Deviation | CVPR'26 | [link](https://arxiv.org/html/2603.05921v1) | [code](https://github.com/Ferry-Li/BlackMirror) |
| 2026.03 | A Dual-Purpose Framework for Backdoor Defense and Backdoor Amplification in Diffusion Models | TIFS'26 | [link](https://ieeexplore.ieee.org/document/11442803) | - |
| 2026.04 | Scaling Exposes the Trigger: Input-Level Backdoor Detection in Text-to-Image Diffusion Models via Cross-Attention Scaling | arXiv | [link](https://arxiv.org/pdf/2604.12446) | - |
| 2026.09 | TokenScanner: Detecting Backdoors and Discovering Triggers in Text-to-Image LoRAs via Full Vocabulary Scanning | arXiv | [link](https://arxiv.org/abs/2609.31878) | - |
| 2026.09 | Learning Normal Diffusion Dynamics for Backdoor Defense in Text-to-Image Models | arXiv | [link](https://arxiv.org/abs/2609.39548) | - |
| 2026.12 | PNRG: Black-Box Backdoor Detection for Text-to-Image Diffusion Models via Prompt-Null Reconstruction Gap | arXiv | [link](https://arxiv.org/abs/2612.01062) | - |
| 2026.12 | S²TA: Semantic-Structural Topology Alignment for Backdoor Detection in Text-to-Image Diffusion Models | arXiv | [link](https://arxiv.org/abs/2612.10542) | [code](https://github.com/zhangwancheng18/S2TA) |
| 2026.12 | Complementary Internal Responses for Input-Level Backdoor Detection in Text-to-Image Diffusion Models | arXiv | [link](https://arxiv.org/abs/2612.25377) | - |

### Large Vision Language Models

#### Backdoor Attack

| Time    | Title                                                        |   Venue    |                            Paper                             |                           Code                           |
| ------- | ------------------------------------------------------------ | :--------: | :----------------------------------------------------------: | :------------------------------------------------------: |
| 2024.02 | Shadowcast: Stealthy Data Poisoning Attacks against Vision-Language Models | NeurIPS'24 |      [link](https://openreview.net/forum?id=JhqyeppMiD)      |          [code](https://vlm-poison.github.io/)           |
| 2024.02 | VL-Trojan: Multimodal Instruction Backdoor Attacks against Autoregressive Visual Language Models |  IJCV'25   | [link](https://link.springer.com/article/10.1007/s11263-025-02368-9) |     [code](https://github.com/JWLiang007/VL-Trojan)      |
| 2024.02 | Test-Time BACKDOOR ATTACKS ON MULTIMODAL LARGE LANGUAGE MODELS |   arXiv    |          [link](https://github.com/sail-sg/AnyDoor)          |        [code](https://github.com/sail-sg/AnyDoor)        |
| 2024.03 | ImgTrojan: Jailbreaking Vision-Language Models with ONE Image |  NAACL'25  |    [link](https://aclanthology.org/2025.naacl-long.360/)     |      [code](https://github.com/xijia-tao/ImgTrojan)      |
| 2024.03 | TrojVLM: Backdoor Attack Against Vision Language Models  |  ECCV'24   | [link](https://link.springer.com/chapter/10.1007/978-3-031-73650-6_27) |                            -                             |
| 2024.04 | PHYSICAL BACKDOOR ATTACK CAN JEOPARDIZE DRIVING WITH VISION-LARGE-LANGUAGE MODELS |  ICMLW'24  |          [link](https://icml.cc/virtual/2024/38112)          |                            -                             |
| 2024.06 | Revisiting Backdoor Attacks against Large Vision-Language Models from Domain Shift |  CVPR'25   | [link](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400j477/2999SblAZlC) |      [code](https://github.com/LiangSiyuan21/MABA)       |
| 2024.10 | BACKDOORING VISION-LANGUAGE MODELS WITH OUT-OF-DISTRIBUTION DATA |  ICLR'25   |      [link](https://openreview.net/forum?id=tZozeR3VV7)      |                            -                             |
| 2025.02 | Stealthy Backdoor Attack in Self-Supervised Learning Vision Encoders for Large Vision Language Models |  CVPR'25   |    [link](https://ieeexplore.ieee.org/document/11092582)     |       [code](https://github.com/6zHAOyi/BadVision)       |
| 2025.03 | BadToken: Token-level Backdoor Attacks to Multi-modal Large Language Models |  CVPR'25   | [link](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400ae927/299buyfnYBy) |                            -                             |
| 2025.05 | Natural Reflection Backdoor Attack on Vision Language Model for Autonomous Driving |   arXiv    |           [link](https://arxiv.org/abs/2505.06413)           |                            -                             |
| 2025.06 | Backdoor Attack on Vision Language Models with Stealthy Semantic Manipulation |   arXiv    |           [link](https://arxiv.org/abs/2506.07214)           |                                                          |
| 2025.07 | Shadow-Activated Backdoor Attacks on Multimodal Large Language Models |   ACL'25   |   [link](https://aclanthology.org/2025.findings-acl.248/)    |      [code](https://github.com/ericyinyzy/BadMLLM)       |
| 2025.08 | IAG: Input-aware Backdoor Attack on VLMs for Visual Grounding |   arXiv    |           [link](https://arxiv.org/abs/2508.09456)           |                            -                             |
| 2025.09 | TokenSwap: Backdoor Attack on the Compositional Understanding of Large Vision-Language Models |   arXiv    |           [link](https://arxiv.org/abs/2509.24566)           | [code](https://anonymous.4open.science/r/tokenswap-341F) |
| 2025.11 | MTAttack: Multi-Target Backdoor Attacks against Large Vision-LanguageModels | arXiv | [link](https://arxiv.org/abs/2511.10098) | [code](https://github.com/mala-lab/MTAttack) |
| 2025.11 | BackdoorVLM: A Benchmark for Backdoor Attacks on Vision-Language Models | arXiv | [link](https://arxiv.org/abs/2511.18921) | [code](https://github.com/bin015/BackdoorVLM)|
| 2025.12 | Concept-Guided Backdoor Attack on Vision Language Models | arXiv | [link](https://arxiv.org/abs/2512.00713) | - |
| 2025.12 | BadVLM: Towards Efficient and Resilient Backdoor Attacks on Large Vision-Language Models | CVPR'26 | [link](https://openaccess.thecvf.com/content/CVPR2026F/papers/Dang_BadVLM_Towards_Efficient_and_Resilient_Backdoor_Attacks_on_Large_Vision-Language_CVPRF_2026_paper.pdf) | - | 
| 2026.04 | HIDDEN ADS: Behavior-Triggered Semantic Backdoors for Advertisement Injection in Vision–Language Models | arXiv | [link](https://arxiv.org/pdf/2603.27522) | - |
| 2026.04 | Multimodal Backdoor Attack on VLMs for Autonomous Driving via Graffiti and Cross-Lingual Triggers | arXiv | [link](https://arxiv.org/pdf/2604.04630) | - |
| 2026.04 | Follow My Eyes: Backdoor Attacks on VLM-based Scanpath Prediction | arXiv | [link](https://arxiv.org/pdf/2604.08766) | - |
| 2026.04 | Phantasia: Context-Adaptive Backdoors in Vision Language Models | arXiv | [link](https://arxiv.org/pdf/2604.08395) | [code](https://github.com/nduongw/Phantasia) | 
| 2026.05 | Cross-Modal Backdoors in Multimodal Large Language Models | arXiv | [link](https://arxiv.org/pdf/2605.07490) | - |
| 2026.05 | CBV: Clean-label Backdoor Attacks on Vision Language Models via Diffusion Models | ICML'26 | [link](https://arxiv.org/pdf/2605.02202) | - |
| 2026.05 | BADBONE: Backdoor Attacks Against Backbone Models in Visual Prompt Learning | arXiv | [link](https://arxiv.org/pdf/2605.31246) | [code](https://github.com/TrustAIRLab/BadBone) |
| 2026.05 | BadTail: Exploiting Rationale Tails for Stealthy Multimodal Backdoor Attacks | ICASSP'26 | [link](https://ieeexplore.ieee.org/document/11462625) | - |
| 2026.07 | ReShift: Aha-Moment-Driven Reasoning-Level Backdoor Attacks on Vision–Language Models | arXiv | [link](https://arxiv.org/pdf/2607.00361) | [code](https://github.com/AlbertZhaoCA/ReShift) |
| 2026.07 | Architectural Backdoors in Vision-Language Model Supply Chains via Representation Steering | arXiv | [link](https://arxiv.org/abs/2607.25479) | - |
| 2026.08 | Once Poisoned, Arbitrarily Controlled: A Programmable Backdoor in VLMs | arXiv | [link](https://arxiv.org/abs/2608.10959) | - |
| 2026.08 | Anchoring Bias: A Persistent Fairness Backdoor Attack against MLLMs under Continual Learning | CIKM'26 | [link](https://arxiv.org/abs/2608.21577) | [code](https://github.com/lyygua/PFBA) |
| 2026.09 | FreqDoor: A Hidden Trojan in the Frequency Domain for Backdoor Attacks on Vision-Language Models | arXiv | [link](https://arxiv.org/abs/2609.07048) | - |
| 2026.09 | Unveiling Trojan Vulnerability in Multimodal Large Language Models with Chain-of-Thought Reasoning | TDSC'26 | [link](https://ieeexplore.ieee.org/document/11701518) | - |
| 2026.10 | Under the Skin: Backdoor Infection in Multimodal Large Language Models | arXiv | [link](https://arxiv.org/abs/2610.24058) | - |
| 2026.10 | Context-Shielded Backdoor Attack against Large Vision-Language Models | arXiv | [link](https://arxiv.org/abs/2611.01252) | - |
| 2026.12 | BadRoute: Content-Agnostic Backdoor Attacks on Vision-Language Retrieval-Augmented Generation | arXiv | [link](https://arxiv.org/abs/2612.16247) | [code](https://github.com/SiSL-URI/BadRoute) |
| 2026.12 | When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs | ICLR'27 | [link](https://arxiv.org/abs/2612.34403) | - |


#### Backdoor Defense

| Time    | Title                                                        |   Venue    |                       Paper                        |                    Code                    |
| ------- | ------------------------------------------------------------ | :--------: | :------------------------------------------------: | :----------------------------------------: |
| 2025.05 | Backdoor Cleaning without External Guidance in MLLM Fine-tuning | NeurIPS'25 | [link](https://openreview.net/forum?id=os4QYDf3Ms) | [code](https://github.com/XuankunRong/BYE) |
| 2025.06 | ROBUST ANTI-BACKDOOR INSTRUCTION TUNING IN LVLMS         |   arXiv    |      [link](https://arxiv.org/abs/2506.05401)      |                     -                      |
| 2025.06 | SRD: Reinforcement-Learned Semantic Perturbation         |  AAAI'26   |    [link](https://www.arxiv.org/abs/2506.04743)    |   [code](https://github.com/Ciconey/SRD)   |
| 2026.01 | From Internal Diagnosis to External Auditing: A VLM-Driven Paradigm for Online Test-Time Backdoor Defense   | arXiv | [link](https://arxiv.org/pdf/2601.19448) | - |
| 2026.01 | TCAP: Tri-Component Attention Profiling for Unsupervised Backdoor Detection in MLLM Fine-Tuning | arXiv | [link](https://arxiv.org/pdf/2601.21692) | [code](https://github.com/m1ng2u/TCAP) |
| 2026.03 | Probing Semantic Insensitivity for Inference-Time Backdoor Defense in Multimodal Large Language Model | AAAI'26 | [link](https://ojs.aaai.org/index.php/AAAI/article/view/40891) |- |
| 2026.03 | PurMM: Attention-Guided Test-Time Backdoor Purification in Multimodal Large Language Models | AAAI'26 | [link](https://ojs.aaai.org/index.php/AAAI/article/view/40867) | - |
| 2026.03 | Test-Time Attention Purification for Backdoored Large Vision Language Models | arXiv | [link](https://arxiv.org/pdf/2603.12989) | - |
| 2026.03 | Self-Purification Mitigates Backdoors in Multimodal Diffusion Language Models | arXiv | [link](https://arxiv.org/pdf/2602.22246) | [code](https://arxiv.org/pdf/2602.22246) |
| 2026.04 | A Patch-based Cross-view Regularized Framework for Backdoor Defense in Multimodal Large Language Models | arXiv | [link](https://arxiv.org/pdf/2604.04488) | - |
| 2026.04 | Meta-Research on Backdoors: Dataset and Threat Model Shifts in Multimodal Backdoor Attacks | arXiv | [link](https://www.preprints.org/frontend/manuscript/e479c748fb4a67ec823add139acb1909/download_pub) | - |
| 2026.06 | BYORn: Bootstrap Your Own Responses to Defend Large Vision-Language Models Against Backdoor Attacks | ICML'26 | [link](https://proceedings.mlr.press/v306/sabolic26a.html) | [code](https://github.com/ivansabolic/BYORn) |
| 2026.08 | Not All Tokens Are Equal: Region-Aware Consistency Repair of Backdoors in MLLMs | arXiv | [link](https://arxiv.org/abs/2608.24354) | - |
| 2026.09 | Selective Channel Restoration for Backdoored Vision-Language Models | arXiv | [link](https://arxiv.org/abs/2609.37759) | - |
| 2026.10 | Purifying Backdoored Large Vision-Language Models by Removing Hijacked Directions | arXiv | [link](https://arxiv.org/abs/2610.09941) | [code](https://github.com/womeimingzi/OrthoPurify) |
| 2026.10 | Detecting Chain-of-Thought Hijacking in Backdoored Multimodal Large Reasoning Models | arXiv | [link](https://arxiv.org/abs/2610.16598) | - |
| 2026.10 | Beyond Static Cues: Unified Dynamic Detection of MLLM Backdoors via Dual-Flow Trajectory Analysis | ACM MM'26 | [link](https://arxiv.org/abs/2610.20319) | [code](https://github.com/kaoru0822-kitauji/EVO_Detect) |
| 2026.12 | Tri-Component Attention Profiling for Training-Time Backdoor Defense in Multimodal Large Language Models | arXiv | [link](https://arxiv.org/abs/2612.13048) | [code](https://github.com/fanghaook/TCAP++) |

### VLM-based Embodied AI

#### Backdoor Attack

- Embodied Agents

| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2024.11 | TrojanRobot: Physical-World Backdoor Attacks Against VLM-based Robotic Manipulation | arXiv | [link](https://arxiv.org/abs/2411.11683) | [code](https://github.com/TrojanRobot/TrojanRobot.github.io) |
| 2025.10 | BEAT: Visual Backdoor Attacks on VLM-based Embodied Agents via Contrastive Trigger Learning | ICLR'26 | [link](https://arxiv.org/abs/2510.27623) | - |

- VLA

| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2026.04 | FlowHijack: A Dynamics-Aware Backdoor Attack on Flow-Matching Vision-Language-Action Models | CVPR'26 | [link](https://openaccess.thecvf.com/content/CVPR2026/html/An_FlowHijack_A_Dynamics-Aware_Backdoor_Attack_on_Flow-Matching_Vision-Language-Action_Models_CVPR_2026_paper.html) | - |
| 2025.05 | BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization |  arXiv   |           [link](https://arxiv.org/abs/2505.16640)           |     [code](https://github.com/Zxy-MLlab/BadVLA)     |
| 2025.10 | TabVLA: Targeted Backdoor Attacks on Vision-Language-Action Models |  arXiv   |           [link](https://arxiv.org/abs/2510.10932)           |   [code](https://github.com/megaknight114/TabVLA)   |
| 2025.10 | Goal-oriented Backdoor Attack against Vision-Language-Action Models via Physical Objects | arXiv | [link](https://arxiv.org/abs/2510.09269) | [code](https://github.com/trustmlyoungscientist/GoBA_attack) |
| 2025.11 | AttackVLA: Benchmarking Adversarial and Backdoor Attacks on Vision-Language-Action Models |  arXiv   |           [link](https://arxiv.org/abs/2511.12149)           |                          -                          |
| 2026.01 | State Backdoor: Towards Stealthy Real-world Poisoning Attack on Vision-Language-Action Model in State Space | arXiv | [link](https://www.arxiv.org/abs/2601.04266) |                      -                      |
| 2026.01 | SilentDrift: Exploiting Action Chunking for Stealthy Backdoor Attacks on Vision-Language-Action Models | Findings of ACL'26 | [link](https://aclanthology.org/2026.findings-acl.1725/) | - |
| 2026.02 | Inject Once Survive Later: Backdooring Vision-Language-Action Models to Persist Through Downstream Fine-tuning | arXiv |[link](https://arxiv.org/pdf/2602.00500) | [code](https://jianyi2004.github.io/infuse-vla-backdoor/) |
| 2026.05 | Towards Backdoor-Based Ownership Verification for Vision-Language-Action Models | arXiv | [link](https://arxiv.org/pdf/2605.09005) | - |
| 2026.05 | ATAAT: Adaptive Threat-Aware Adversarial Tuning Framework against Backdoor Attacks on Vision-Language-Action Models | Findings of ACL'26 | [link](https://aclanthology.org/2026.findings-acl.1077/) | - |
| 2026.07 | !Imperio, smolVLA: The Implications of Data Poisoning on Open Source Robotics | KI'26 | [link](https://arxiv.org/abs/2607.04146) | [code](https://github.com/StefanBuhler/ImperioVLAPoisoning) |
| 2026.11 | When Backdoors Can Be Switched Off: Suppression-Aware Backdoor Attacks on Vision-Language-Action Models | arXiv | [link](https://arxiv.org/abs/2611.19774) | - |
| 2026.11 | Sparse Poison, Strong Hijack: Efficient Trajectory-Level Backdoors in Vision-Language-Action Models with Only 1% Poisoning | arXiv | [link](https://arxiv.org/abs/2611.32304) | [code](https://github.com/vla-attack/Sparse_Poison_Strong_Hijack) |
| 2026.11 | FlipVLA: Backdoor Attacks on Vision-Language-Action(VLA) Models Only Through Bit Flips | arXiv | [link](https://arxiv.org/abs/2611.33810) | - |
| 2026.12 | InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems | arXiv | [link](https://arxiv.org/abs/2612.03110) | - |

- GUI Agents
  
| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2025.05 | Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents | EMNLP’25 |  [link](https://aclanthology.org/2025.findings-emnlp.411/)   |  [code](https://github.com/CTZhou-byte/AgentGhost)  |
| 2025.06 | Poison Once, Control Anywhere: Clean-Text Visual Backdoors in VLM-based Mobile Agents |  arXiv   |           [link](https://arxiv.org/abs/2506.13205)           |  - |
| 2025.07 | VisualTrap: A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation | COLM‘25  | [link](https://openreview.net/forum?id=7HPuAkgdVm#discussion) |    [code](https://github.com/whi497/VisualTrap)     |
| 2025.09 | Realistic Environmental Injection Attacks on GUI Agents  |  arXiv   |           [link](https://arxiv.org/abs/2509.11250)           | [code](https://github.com/zhangyitonggg/attack2gui) |
| 2025.12 | AdapAction: Adaptive Target Action Backdoor Attack against GUI Agents | CVPR'26 | [link](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_AdapAction_Adaptive_Target_Action_Backdoor_Attack_against_GUI_Agents_CVPR_2026_paper.pdf) | - |
| 2026.03 | SlowBA: An efficiency backdoor attack towards VLM-based GUI agents | arXiv | [link](https://arxiv.org/pdf/2603.08316) | [code](https://github.com/tu-tuing/SlowBA) |
| 2026.10 | EvolvAttack: Backdooring self Evolving VLM Agents | arXiv | [link](https://arxiv.org/abs/2610.15244) | - | 

- Web Agents
  
| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2026.06 | MemVenom: Triggered Poisoning of Multimodal Memories in Web Agents | arXiv | [link](https://arxiv.org/pdf/2606.10742) | 


#### Backdoor Defense
| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2026.02 | When Attention Betrays: Erasing Backdoor Attacks in Robotic Policies by Reconstructing Visual Tokens | ICRA'26 | [link](https://arxiv.org/abs/2602.03153) | - |
| 2026.07 | TrustVLA: Mechanism-Guided Inference-Time Defense Against Vision-Language-Action Backdoors | arXiv | [link](https://arxiv.org/abs/2607.12571) | - |
| 2026.10 | TMT: Runtime Backdoor Detection for Vision-Language-Action Policies on Unseen Tasks | arXiv | [link](https://arxiv.org/abs/2610.09462) | [code](https://zzr42.github.io/tmt/) |
| 2026.11 | IDEA: Intent-Dominance Evidence Audit for Inference-Time Backdoor Detection in GUI Agents | arXiv | [link](https://arxiv.org/abs/2611.24102) | - |
| 2026.11 | Detecting Backdoor Inputs in Vision-Language-Action Models for Robotic Systems | CoRLW'26 | [link](https://openreview.net/pdf?id=NDL57w9VOI) | - |
| 2026.12 | One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses | arXiv | [link](https://arxiv.org/abs/2612.28459) | - |

### Others
| Time    | Title                                                        |  Venue   |                            Paper                             |                        Code                         |
| ------- | ------------------------------------------------------------ | :------: | :----------------------------------------------------------: | :-------------------------------------------------: |
| 2026.03 | Self-Purification Mitigates Backdoors in Multimodal Diffusion Language Models | arXiv | [link](https://arxiv.org/pdf/2602.22246) | [code](https://github.com/bigglesworthnotacat/Diffusion_Self_Purification) |
| 2026.05 | BadDLM: Backdooring Diffusion Language Models with Diverse Targets | arXiv | [link](https://arxiv.org/pdf/2605.09397) | - |
| 2026.05 | Token by Token, Compromised: Backdoor Vulnerabilities in Unified Autoregressive Models | NeurIPS'26 | [link](https://arxiv.org/abs/2605.19227) | [code](https://github.com/multimodal-ai-lab/ToBAC) |
| 2026.06 | BadDreamer: Transferable Backdoor Attacks against Video World Models for Autonomous Driving | arXiv | [link](https://arxiv.org/abs/2606.21172) | - |
| 2026.07 | EmoAttack: Leveraging Adaptive Prompt Optimization for Multimodal Emotion Backdoor Attacks | IPM'26 | [link](https://www.sciencedirect.com/science/article/pii/S0306457326004358) | - |
| 2026.12 | ScaleTrojan: Uncovering Backdoor Vulnerability in Visual Autoregressive Text-to-Image Generation | arXiv | [link](https://arxiv.org/abs/2612.01780) | - |

## Other Related Awesome Repository

- [Awesome Data Poisoning and Backdoor Attacks](https://github.com/penghui-yang/awesome-data-poisoning-and-backdoor-attacks)
- [Awesome-Backdoor-in-Deep-Learning](https://github.com/zihao-ai/Awesome-Backdoor-in-Deep-Learning)
- [Backdoor Learning Resources](https://github.com/THUYimingLi/backdoor-learning-resources)
- [Awesome-LVLM-Attack](https://github.com/liudaizong/Awesome-LVLM-Attack/tree/main)
- [Awesome-Large-Model-Safety](https://github.com/xingjunm/Awesome-Large-Model-Safety)


## 🥳 Reference

If you find this repository helpful for your research, we would greatly appreciate it if you could cite our papers. :sparkles:

```
@article{Wang_2025,
title={Backdoor Attacks and Defenses on Large Multimodal Models: A Survey},
author={Wang, Zhongqi and Zhang, Jie and Bao, Kexin and Liang, Yifei and Shan, Shiguang and Chen, Xilin},
year={2025},
month=dec }

@article{wang2025amdet,
  title={Assimilation Matters: Model-level Backdoor Detection in Vision-Language Pretrained Models}, 
  author={Zhongqi Wang and Jie Zhang and Shiguang Shan and Xilin Chen},
  journal={arXiv preprint arXiv:2512.00343},
  year={2025},
}

@article{wang2025dynamicattentionanalysisbackdoor,
  title={Dynamic Attention Analysis for Backdoor Detection in Text-to-Image Diffusion Models}, 
  author={Zhongqi Wang and Jie Zhang and Shiguang Shan and Xilin Chen},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)},
  year={2025},
}

@ARTICLE{11527385,
  author={Zhang, Jie and Wang, Zhongqi and Shan, Shiguang and Chen, Xilin},
  journal={IEEE Transactions on Information Forensics and Security (TIFS)}, 
  title={Trigger without Trace: Towards Stealthy Backdoor Attack on Text-to-Image Diffusion Models}, 
  year={2026},
  volume={},
  number={},
  pages={1-1},
  keywords={Modeling;Diffusion models;Text to image;Syntactics;Training;Automatic speech recognition;Conferences;Computers;Toxicology;Computer vision;Backdoor Attack;Text-to-Image Diffusion Models;Syntactic Trigger},
  doi={10.1109/TIFS.2026.3695430}}

@InProceedings{10.1007/978-3-031-73013-9_7,
  author="Wang, Zhongqi
  and Zhang, Jie
  and Shan, Shiguang
  and Chen, Xilin",
  title="T2IShield: Defending Against Backdoors on Text-to-Image Diffusion Models",
  booktitle="Computer Vision -- ECCV 2024",
  year="2025",
  publisher="Springer Nature Switzerland",
  address="Cham",
  pages="107--124",
  isbn="978-3-031-73013-9"
}
```
