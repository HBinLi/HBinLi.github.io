---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi, My name is Haobin Li. I'm a Ph.D. student from College of Computer Science, Sichuan Univerisity, fortunately advised by Prof. [Xi Peng](https://xlearning-lab.com/).

My research interests mainly focus on achieving robustness against open-world challenges in Multi-modal Learning and Agentic LLM.


# 🔥 News
- *2026.08*: One paper was accepted by IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI 2026).
- *2026.05*: One paper was accepted by International Conference on Machine Learning (ICML 2026).
- *2026.01*: One paper was accepted by International Conference on Learning Representations (ICLR 2026).

# 📝 Publications 

<sup>*</sup> Equal contribution <sup>†</sup> Corresponding author


<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">arXiv</div>
<img src='images/foamrsi.png' alt="FoamRSI hierarchical skill induction and dual-level recursive evolution" width="100%" style="object-fit: contain; background: white;"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**arXiv'26**</em>] [FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](https://arxiv.org/abs/2612.23954) \\
**Haobin Li**, Zhichao Huang, Liang Jiang, Zhenyu Huang, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/FoamRSI"><strong>Code</strong></a >
\|
<a href="https://arxiv.org/pdf/2612.23954"><strong>Paper</strong></a >


- Distills OpenFOAM reference cases into general and domain-specific skills.
- Jointly evolves skills and tools using feedback from CFD simulation runs.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">arXiv</div>
<img src='images/hero.png' alt="HERO efficiency credit assignment and hierarchical policy optimization" width="100%" style="object-fit: contain; background: white;"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**arXiv'26**</em>] [Doing More with Less Tokens: Hierarchical Reinforcement Learning for Efficient Coding Agents](https://arxiv.org/abs/2609.38885) \\
**Haobin Li**, Liang Jiang, Zhenyu Huang, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/HERO"><strong>Code</strong></a >
\|
<a href="https://arxiv.org/pdf/2609.38885"><strong>Paper</strong></a >
\|
<a href="https://huggingface.co/collections/XLearning-SCU/hero"><strong>Model</strong></a >
\|
<a href="https://huggingface.co/datasets/XLearning-SCU/HERO-Trajectories"><strong>Trajectories</strong></a >
\|
[![](https://img.shields.io/github/stars/XLearning-SCU/HERO?style=social&label=Stars)](https://github.com/XLearning-SCU/HERO)


- Trains coding agents to use fewer tokens while prioritizing issue resolution.
- Assigns credit for efficiency across entire trajectories and individual turns.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">arXiv</div>
<img src='images/active-swe.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**arXiv'26**</em>] [Active-SWE: Benchmarking Coding Agents for Proactive Bug Fixing without Issue Reports](https://arxiv.org/abs/2608.04682) \\
**Haobin Li**, Ping Deng, Weizhong Qian, Liang Jiang, Zhenyu Huang, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/Active-SWE"><strong>Code</strong></a >
\|
<a href="https://huggingface.co/datasets/XLearning-SCU/Active-SWE"><strong>Hugging Face</strong></a >
\|
<a href="https://hbinli.github.io/Active-SWE/"><strong>Homepage / Leaderboard</strong></a >
\|
<a href="https://app.notion.com/p/3b4ca29afea580f2b818db15433a672a?source=copy_link"><strong>中文简介</strong></a >
\|
[![](https://img.shields.io/github/stars/XLearning-SCU/Active-SWE?style=social&label=Stars)](https://github.com/XLearning-SCU/Active-SWE)


- The first benchmark that evaluates coding agents in proactive bug fixing.
- 1,663 high-quality tasks across six bug categories and eight languages.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">ICML</div>
<img src='images/rtwi.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**ICML’26**</em>] [Reliable Thinking with Images](https://arxiv.org/abs/2602.12916) \\
**Haobin Li**, Yutong Yang, Yijie Lin, Xiang Dai, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/Reliable_TWI"><strong>Code</strong></a >
\|
<a href="https://mp.weixin.qq.com/s/v9Y-EUGT-PXkp96A3hV4Bg"><strong>PaperWeekly 报道</strong></a >
\|
<a href="https://mp.weixin.qq.com/s/6GdTKV11lJSfH25AQFz1mA"><strong>AI TIME 报道</strong></a >
\|


- First reveal and study noisy mining and reasoning in thinking with images.
- Pioneering exploration of reliable multimodal reasoning.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">IEEE TPAMI</div>
<img src='images/rest.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**TPAMI'26**</em>] [Toward Robust and Harmonious Adaptation for Cross-modal Retrieval](https://arxiv.org/pdf/2511.14416) \\
**Haobin Li**, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/REST"><strong>Code</strong></a >
\|


- Extend query shift and tackle more challenging diverse shift scenarios.
- Establish more benchmarks across image-text, video–audio and composed image retrieval.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">ICLR Oral</div>
<img src='images/rule.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**ICLR’26 Oral**</em>] [Learning with Dual-level Noisy Correspondence for Multi-modal Entity Alignment](https://openreview.net/pdf?id=mytIKuRsSE) \\
**Haobin Li**, Yijie Lin, Peng Hu, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/RULE"><strong>Code</strong></a >
\|
<a href="https://mp.weixin.qq.com/s/bGGYLuhKqJjX1qrCfuKLdw"><strong>机器之心报道</strong></a >
\|


- First reveal and study noisy and underlying correspondence in multi-modal knowledge graph.
- Pioneering exploration of test-time robustness.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">IEEE TPAMI</div>
<img src='images/camera.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**TPAMI'26**</em>] [Community-aware Multi-view Representation Learning with Incomplete Information](https://pengxi.me/wp-content/uploads/2025/11/Community-aware-Multi-view-Representation-Learning-with-Incomplete-Information.pdf) \\
**Haobin Li**, Yijie Lin, Peng Hu, Mouxing Yang, Xi Peng

<a href="https://github.com/XLearning-SCU/2025-TPAMI-CAMERA"><strong>Code</strong></a >
\|


- Leveraging sociological concepts to address missing modalities and correspondences.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">ICLR Spotlight</div>
<img src='images/tcr.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**ICLR’25 Spotlight**</em>] [Test-time Adaptation for Cross-modal Retrieval with Query Shift](https://openreview.net/pdf?id=BmG88rONaU) \\
**Haobin Li**, Peng Hu, Qianjun Zhang, Xi Peng, Xiting Liu, Mouxing Yang

<a href="https://github.com/XLearning-SCU/2025-ICLR-TCR"><strong>Code</strong></a >
\|
<a href="https://mp.weixin.qq.com/s/w3mp7j6_7ZIfcmNFAUJDRA"><strong>机器之心报道</strong></a >
\|


- First study the query shift problem in cross-modal retrieval.
- Reveal the underlying impacts of query shift on cross-modal retrieval

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">IJCAI</div>
<img src='images/proimp.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**IJCAI'23**</em>] [Incomplete Multi-view Clustering via Prototype-based Imputation](https://www.ijcai.org/proceedings/2023/0435.pdf) \\
**Haobin Li**, Yunfan Li, Mouxing Yang, Peng Hu, Dezhong Peng, Xi Peng

<a href="https://github.com/XLearning-SCU/2023-IJCAI-ProImp"><strong>Code</strong></a >
\|


- Leveraging sample-prototype relationship to impute missing modality.

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'><div>
<div class="badge">Vicinage Earth 2024</div>
<img src='images/clustering.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[<em>**Vicinagearth'24**</em>] [A survey on deep clustering: from the prior perspective](https://link.springer.com/content/pdf/10.1007/s44336-024-00001-w.pdf) \\
Yiding Lu<sup>*</sup>, **Haobin Li**<sup>*</sup>, Yunfan Li, Yijie Lin, Xi Peng

<a href="https://zhuanlan.zhihu.com/p/12059278751"><strong>中文简介</strong></a >
\|


- A survey of deep clustering from a prior perspective.

</div>
</div>

# 📖 Service
- Journal Reviewer: IEEE TPAMI, IEEE TIP, and more.
- Conference Reviewer: ICLR, NeurIPS, ICML, CVPR, AAAI, and more.

# 💻 Internships
  - 2026.01 - Now, Ant Group, Ling Team: Post Training.

<!-- <div class='paper-box'>
<div class='paper-box-image'><div> -->
<!-- <div class="badge">ICLR 2024</div> -->
<!-- < img src='assets/papers/llava-reid.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1"> -->


<!-- [<em>**ICML’25**</em>] [LLaVA-ReID: Selective Multi-image Questioner
for Interactive Person Re-Identification](https://arxiv.org/pdf/2504.10174) \\
Yiding Lu, Mouxing Yang, Dezhong Peng, Peng Hu, **Yijie Lin**<sup>†</sup>, Xi Peng<sup>†</sup> -->


<!-- <a href="https://mp.weixin.qq.com/s/j3VRGEH6nztfz-wpB8Z5tA?scene=1&click_id=35"><strong>中文简介</strong></a >
\|
<a href="https://github.com/XLearning-SCU/LLaVA-ReID"><strong>Code</strong></a > -->
<!-- \| -->
<!-- <a href="https://github.com/XLearning-SCU/2024-ICLR-Norton"><strong>Code</strong></a > -->
<!-- [![](https://img.shields.io/github/stars/XLearning-SCU/LLaVA-ReID?style=social&label=Stars)](https://github.com/XLearning-SCU/LLaVA-ReID)
\|
<a href="https://raw.githubusercontent.com/XLearning-SCU/LLaVA-ReID/main/img/poster-wo-wechat.png"><strong>Poster</strong></a > -->


<!-- <a href="https://mp.weixin.qq.com/s/yGieWt0s9jPPRX6sG03KDw"><strong>中文简介</strong></a > -->
<!-- \| -->
<!-- <a href="https://github.com/Lin-Yijie/Graph-Matching-Networks/tree/main/COMMON"><strong>Code</strong></a > -->
<!-- [![](https://img.shields.io/github/stars/Lin-Yijie/Graph-Matching-Networks?style=social&label=Stars)](https://github.com/Lin-Yijie/Graph-Matching-Networks/tree/main/COMMON) -->
<!-- <strong><span class='show_paper_citations' data='KXKVYHsAAAAJ:Y0pCki6q_DkC'></span></strong> -->


<!-- - Introduce the first dialogue-based person re-identification task.

</div>
</div> -->

<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

# 📖 Educations
- *2019.06 - 2022.04 (now)*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2015.09 - 2019.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)

# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
