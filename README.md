# Awesome Explainable Graph Neural Networks for Alzheimer’s Disease

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-success.svg)](https://creativecommons.org/licenses/by/4.0/) ![Studies](https://img.shields.io/badge/Included%20studies-85-1f77b4) ![Reporting](https://img.shields.io/badge/Reporting-PRISMA--ScR-2F5597)

> A curated, continuously updated collection of peer-reviewed studies applying **explainable graph neural networks (GNNs)** to **Alzheimer’s disease and mild cognitive impairment** neuroimaging — charting the explainability methods used, the brain biomarkers they surface, and their clinical interpretability.

This repository accompanies our PRISMA-ScR scoping review:

**What Do Graph Neural Networks See in the Alzheimer’s Brain? A Scoping Review of Explainability, Biomarkers, and Clinical Translation** \
*Medical Image Analysis* (under review), 2026

Contributions are welcome — please open a pull request when new relevant work appears.

## Citation
```bibtex
@article{ali2026xgnn_ad,
  title   = {What do graph neural networks see in the {Alzheimer's} brain? {A} scoping review of explainability, biomarkers, and clinical translation},
  author  = {Ali, Shahzad and Garbarino, Sara and Rosso, Nicola and Piana, Michele and Pardini, Matteo},
  journal = {Medical Image Analysis},
  year    = {2026},
  note    = {Under review}
}
```

## Contents
- [Papers by explainability method](#papers-by-explainability-method)
  - [Attention-based](#attention-based)
  - [Interpretable pooling / readout](#interpretable-pooling--readout)
  - [Gradient-based (Grad-CAM / saliency)](#gradient-based-grad-cam--saliency)
  - [GNNExplainer / SubgraphX](#gnnexplainer--subgraphx)
  - [Perturbation / masking](#perturbation--masking)
  - [SHAP / surrogate](#shap--surrogate)
  - [Counterfactual / causal](#counterfactual--causal)
  - [Other / unspecified](#other--unspecified)
- [Datasets](#datasets)
- [How studies are organized](#how-studies-are-organized)

## Papers by explainability method

Each of the **85 included studies** is listed once, under the primary explainability method it uses. `[[Code]]` links are shown for the **27 studies** that released source code.

### Attention-based
*34 studies*

**A multimodal Alzheimer's disease diagnosis model with fusion of cross-modal attention and graph attention** \
*Shengbin Liang, Yuting Chen, Yitong Zhang, Weiwei Liu, Yunhui Li, Canyu Liang, Chenxi Ma, Feng Gu* \
[Applied Soft Computing 2026] \
[[Paper](https://doi.org/10.1016/j.asoc.2026.114739)]

**Classification of Alzheimer's Disease by Modeling Brain Networks as Signed Networks under Deep Learning Frameworks** \
*Chenfei Wang, Yunping Wang, Qinghan Xue, Zhiheng Zhou, Guiying Yan, Xingqin Qi* \
[IEEE Transactions on Computational Biology and Bioinformatics 2026] \
[[Paper](https://doi.org/10.1109/TCBBIO.2026.3655150)]

**Cross-graph Attention Neural Network for disease diagnosis in Alzheimer’s disease** \
*Min Zhu, Xianhua Zeng, Jianhua Gong, Yixin Xiang* \
[Biomedical Signal Processing and Control 2026] \
[[Paper](https://doi.org/10.1016/j.bspc.2025.109105)] [[Code](https://github.com/zm-123-DEL/main)]

**Early Alzheimer’s disease classification via structure and feature-based graph attention network from multi-center data** \
*Nina Cheng, Gai Li, Yu Liang, Yali Qiu, Xuegang Song, Huoyou Hu, Ee-Leng Tan, Tianfu Wang, Shuqiang Wang, Xiaohua Xiao, Shijie Zhao, Baiying Lei* \
[Neural Networks 2026] \
[[Paper](https://doi.org/10.1016/j.neunet.2025.108530)] [[Code](https://github.com/nina-0420/SFGAN)]

**Neuro-SpikeNet: Optimized Spiking Graph and Knowledge-Aware Networks for High-Precision EEG-Based Alzheimer’s Diagnosis** \
*T. Rajesh Kumar, Krishna Prakash Arunachalam, V. Deepak, Elangovan Muniyandy* \
[Biomedical Materials \& Devices 2026] \
[[Paper](https://doi.org/10.1007/s44174-025-00631-8)]

**Regularized spatio-temporal weighted graph convolution network based on multimodal fusion for mild cognitive impairment detection** \
*Yanan Wu, Yihong Dong, Yuehan Wu* \
[Expert Systems with Applications 2026] \
[[Paper](https://doi.org/10.1016/j.eswa.2025.131003)]

**A Sequential Framework of Graph Neural Networks and Swin Transformers for Alzheimer’s Disease Stage Detection from 3D MRI Images** \
*Aishee Dutta, Subhayu Ghosh, Nanda Dulal Jana* \
[2025 IEEE 9th International Conference on Information and Communication Technology (CICT) 2025] \
[[Paper](https://doi.org/10.1109/CICT67193.2025.11399018)]

**Connectome graph attention network (CGAT): A multimodal approach for enhanced classification of Alzheimer's disease** \
*Udayakumar P, R. Subhashini* \
[Results in Engineering 2025] \
[[Paper](https://doi.org/10.1016/j.rineng.2025.105200)]

**Dynamic Adjacency Matrix Learning and Multi-Order Random Walk Aggregation for Alzheimer's Disease Diagnosis From Resting-State fMRI** \
*Zhaoyang Guan, Jierui Li, Yuxin Liu, Xianrui Shan* \
[Ieee Access 2025] \
[[Paper](https://doi.org/10.1109/ACCESS.2025.3587286)]

**Exploring Multiconnectivity and Subdivision Functions of Brain Network via Heterogeneous Graph Network for Cognitive Disorder Identification** \
*Dongdong Chen, Mengjun Liu, Zhenrong Shen, Linlin Yao, Xiangyu Zhao, Zhiyun Song, Haolei Yuan, Qian Wang, Lichi Zhang* \
[IEEE Transactions on Neural Networks and Learning Systems 2025] \
[[Paper](https://doi.org/10.1109/TNNLS.2024.3481667)]

**Fusion of brain imaging genetic data for alzheimer’s disease diagnosis and causal factors identification using multi-stream attention mechanisms and graph convolutional networks** \
*Wei Peng, Yanhan Ma, Chunshan Li, Wei Dai, Xiaodong Fu, Li Liu, Lijun Liu, Jin Liu* \
[Neural Networks 2025] \
[[Paper](https://doi.org/10.1016/j.neunet.2024.107020)] [[Code](https://github.com/weiba/MCAGCN)]

**GCTN: A Novel Graph Convolutional and Transformer-based Network for Multimodal Neuroimaging Analysis and Neurodegenerative Disease Classification** \
*Hao Shang, Wenlong Xu, Houyuan Zhu, Xuefeng Zang, Jianping Qiao* \
[Proceedings of the 2024 5th International Symposium on Artificial Intelligence for Medicine Science 2025] \
[[Paper](https://doi.org/10.1145/3706890.3707004)]

**Harmonic Wavelet Neural Network for Discovering Neuropathological Propagation Patterns in Alzheimer's Disease** \
*Hongmin Cai, Ranran Deng, Defu Yang, Fa Zhang, Guorong Wu, Jiazhou Chen* \
[IEEE Journal of Biomedical and Health Informatics 2025] \
[[Paper](https://doi.org/10.1109/JBHI.2024.3434394)]

**MFIFN: A multimodal feature interaction fusion network-based model for Alzheimer’s disease classification** \
*Yibo Huang, Jie Liu, Zhiyong Li, Qiuyu Zhang* \
[Biomedical Signal Processing and Control 2025] \
[[Paper](https://doi.org/10.1016/j.bspc.2025.107857)]

**Modality-Aware Discriminative Fusion Network for Integrated Analysis of Brain Imaging Genomics** \
*Xiaoqi Sheng, Hongmin Cai, Yongwei Nie, Shengfeng He, Yiu-Ming Cheung, Jiazhou Chen* \
[IEEE Transactions on Neural Networks and Learning Systems 2025] \
[[Paper](https://doi.org/10.1109/TNNLS.2024.3439530)]

**Multi-Modal Diagnosis of Alzheimer’s Disease Using Interpretable Graph Convolutional Networks** \
*Houliang Zhou, Lifang He, Brian Y. Chen, Li Shen, Yu Zhang* \
[IEEE Transactions on Medical Imaging 2025] \
[[Paper](https://doi.org/10.1109/TMI.2024.3432531)] [[Code](https://github.com/Houliang-Zhou/SGCN)]

**Multi-modal dynamic brain graph representation learning for brain disorder diagnosis via temporal sequence model** \
*Jinwei Lang, Li-Zhuang Yang, Hai Li* \
[Neurocomputing 2025] \
[[Paper](https://doi.org/10.1016/j.neucom.2025.131509)] [[Code](https://github.com/BrainFC/ET_MGNN)]

**Multimodal data fusion for Alzheimer's disease based on dynamic heterogeneous graph convolutional neural network and generative adversarial network** \
*Xiaoyu Chen, Shuaiqun Wang, Wei Kong* \
[Array 2025] \
[[Paper](https://doi.org/10.1016/j.array.2025.100415)]

**Multimodal Deep Learning-Based EEG Health Scoring Model for Mild Cognitive Impairment** \
*X. Wu, others* \
[MCI EEG Study 2025] \
[Paper link n/a]

**RRAECL: A Riemannian manifold graph representation and enhanced contrastive learning framework for label-efficient Alzheimer’s disease diagnosis** \
*Xuanqi Wang, Yihao Guo, Feng Chen, Tao Liu, Xiaofeng Xie* \
[Neurocomputing 2025] \
[[Paper](https://doi.org/10.1016/j.neucom.2025.130409)]

**Two-Dimensional Latent Space Manifold of Brain Connectomes Across the Spectrum of Clinical Cognitive Decline** \
*Gunes Bayir, Demet Yuksel Dal, Emre Hari, Ulas Ay, Hakan Gurvit, Alkan Kabakcioglu, Burak Acar* \
[Bioengineering-Basel 2025] \
[[Paper](https://doi.org/10.3390/bioengineering12080819)]

**Contrastive Graph Pooling for Explainable Classification of Brain Networks** \
*Jiaxing Xu, Qingtian Bian, Xinhang Li, Aihu Zhang, Yiping Ke, Miao Qiao, Wei Zhang, Wei Khang Jeremy Sim, Balázs Gulyás* \
[IEEE Transactions on Medical Imaging 2024] \
[[Paper](https://doi.org/10.1109/TMI.2024.3392988)] [[Code](https://github.com/AngusMonroe/ContrastPool)]

**Disentangled Attention Graph Neural Network for Alzheimer’s Disease Diagnosis** \
*Gurur Gamgam, Alkan Kabakcioglu, Demet Yüksel Dal, Burak Acar* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2024 2024] \
[[Paper](https://doi.org/10.1007/978-3-031-72117-5_21)] [[Code](https://github.com/gururgg/DAGNN)]

**Graph Convolutional Network With Self-Supervised Learning for Brain Disease Classification** \
*Guangyu Wang, Ying Chu, Qianqian Wang, Limei Zhang, Lishan Qiao, Mingxia Liu* \
[IEEE/ACM Transactions on Computational Biology and Bioinformatics 2024] \
[[Paper](https://doi.org/10.1109/TCBB.2024.3422152)]

**Interpretable medical deep framework by logits-constraint attention guiding graph-based multi-scale fusion for Alzheimer’s disease analysis** \
*Jinghao Xu, Chenxi Yuan, Xiaochuan Ma, Huifang Shang, Xiaoshuang Shi, Xiaofeng Zhu* \
[Pattern Recognition 2024] \
[[Paper](https://doi.org/10.1016/j.patcog.2024.110450)] [[Code](https://github.com/nollexu/LA-GMF)]

**A Graph Convolutional Network Based on Univariate Neurodegeneration Biomarker for Alzheimer's Disease Diagnosis** \
*Zongshuai Qu, Tao Yao, Xinghui Liu, Gang Wang* \
[IEEE journal of translational engineering in health and medicine 2023] \
[[Paper](https://doi.org/10.1109/JTEHM.2023.3285723)] [[Code](https://github.com/Zongshuaiqu/UNB-GCN.git)]

**Adaptive Gated Graph Convolutional Network for Explainable Diagnosis of Alzheimer’s Disease Using EEG Data** \
*Dominik Klepl, Fei He, Min Wu, Daniel J. Blackburn, Ptolemaios Sarrigiannis* \
[IEEE Transactions on Neural Systems and Rehabilitation Engineering 2023] \
[[Paper](https://doi.org/10.1109/TNSRE.2023.3321634)]

**An extensible hierarchical graph convolutional network for early Alzheimer’s disease identification** \
*Xu Tian, Yan Liu, Ling Wang, Xiangzhu Zeng, Yulang Huang, Zeng Wang* \
[Computer Methods and Programs in Biomedicine 2023] \
[[Paper](https://doi.org/10.1016/j.cmpb.2023.107597)]

**Classification of Brain Disorders in rs-fMRI via Local-to-Global Graph Neural Networks** \
*Hao Zhang, Ran Song, Liping Wang, Lin Zhang, Dawei Wang, Cong Wang, Wei Zhang* \
[IEEE Transactions on Medical Imaging 2023] \
[[Paper](https://doi.org/10.1109/TMI.2022.3219260)]

**Dynamic Structural Brain Network Construction by Hierarchical Prototype Embedding GCN Using T1-MRI** \
*Yilin Leng, Wenju Cui, Chen Bai, Zirui Chen, Yanyan Zheng, Jian Zheng* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2023 2023] \
[[Paper](https://doi.org/10.1007/978-3-031-43993-3_12)] [[Code](https://github.com/Leng-10/DH-ProGCN)]

**Mining Fmri Dynamics with Parcellation Prior for Brain Disease Diagnosis** \
*Xiaozhao Liu, Mianxin Liu, Lang Mei, Yuyao Zhang, Feng Shi, Han Zhang, Dinggang Shen* \
[2023 Ieee 20th International Symposium on Biomedical Imaging, Isbi 2023] \
[[Paper](https://doi.org/10.1109/ISBI53787.2023.10230391)]

**Multicenter and Multichannel Pooling GCN for Early AD Diagnosis Based on Dual-Modality Fused Brain Network** \
*Xuegang Song, Feng Zhou, Alejandro F. Frangi, Jiuwen Cao, Xiaohua Xiao, Yi Lei, Tianfu Wang, Baiying Lei* \
[IEEE Transactions on Medical Imaging 2023] \
[[Paper](https://doi.org/10.1109/TMI.2022.3187141)] [[Code](https://github.com/Xuegang-S)]

**Sparse Interpretation of Graph Convolutional Networks for Multi-modal Diagnosis of Alzheimer’s Disease** \
*Houliang Zhou, Yu Zhang, Brian Y. Chen, Li Shen, Lifang He* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2022 2022] \
[[Paper](https://doi.org/10.1007/978-3-031-16452-1_45)]

**Attention-Guided Deep Graph Neural Network for Longitudinal Alzheimer’s Disease Analysis** \
*Junbo Ma, Xiaofeng Zhu, Defu Yang, Jiazhou Chen, Guorong Wu* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2020 2020] \
[[Paper](https://doi.org/10.1007/978-3-030-59728-3_38)]

---

### Interpretable pooling / readout
*4 studies*

**Diagnosis of Alzheimer’s disease using FusionNet with improved secretary bird optimization algorithm for optimal MK-SVM based on imaging genetic data** \
*Luyun Wang, Jinhua Sheng, Qiao Zhang, Yan Song, Qian Zhang, Binbing Wang, Rong Zhang* \
[Cerebral Cortex 2025] \
[[Paper](https://doi.org/10.1093/cercor/bhae498)] [[Code](https://github.com/Soft1319/Algorithm.git)]

**MR-guided graph learning of 18F-florbetapir PET enables accurate and interpretable Alzheimer’s disease staging** \
*Xinyi Chen, Lijuan Chen, Weiheng Yao, Qiankun Zuo, Ye Li, Dong Liang, Shuqiang Wang, Meiyun Wang, Tao Sun* \
[NeuroImage 2025] \
[[Paper](https://doi.org/10.1016/j.neuroimage.2025.121510)]

**IG-GCN: Empowering e-Health Services for Alzheimer’s Disease Prediction** \
*Xinyi Chen, Weiheng Yao, Ye Li, Dong Liang, Hairong Zheng, Sadia Shakil, Shuqiang Wang, Tao Sun* \
[IEEE Transactions on Consumer Electronics 2024] \
[[Paper](https://doi.org/10.1109/TCE.2024.3439594)]

**Modular Graph Encoding and Hierarchical Readout for Functional Brain Network Based eMCI Diagnosis** \
*Lang Mei, Mianxin Liu, Lingbin Bian, Yuyao Zhang, Feng Shi, Han Zhang, Dinggang Shen* \
[Imaging Systems for GI Endoscopy, and Graphs in Biomedical Image Analysis 2022] \
[[Paper](https://doi.org/10.1007/978-3-031-21083-9_7)]

---

### Gradient-based (Grad-CAM / saliency)
*12 studies*

**BrainPrompt: Multi-level Brain Prompt Enhancement for Neurological Condition Identification** \
*Jiaxing Xu, Kai He, Yue Tang, Wei Li, Mengcheng Lan, Xia Dong, Yiping Ke, Mengling Feng* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2025 2026] \
[[Paper](https://doi.org/10.1007/978-3-032-05162-2_17)] [[Code](https://github.com/AngusMonroe/BrainPrompt)]

**BIGFormer: A Graph Transformer With Local Structure Awareness for Diagnosis and Pathogenesis Identification of Alzheimer's Disease Using Imaging Genetic Data** \
*Qi Zou, Junliang Shang, Jin-Xing Liu, Rui Gao* \
[IEEE Journal of Biomedical and Health Informatics 2025] \
[[Paper](https://doi.org/10.1109/JBHI.2024.3442468)] [[Code](https://github.com/CDMB-lab/BIGFormer)]

**Biomarker Investigation Using Multiple Brain Measures from MRI Through Explainable Artificial Intelligence in Alzheimer's Disease Classification** \
*Davide Coluzzi, Valentina Bordin, Massimo W. Rivolta, Igor Fortel, Liang Zhan, Alex Leow, Giuseppe Baselli* \
[Bioengineering-Basel 2025] \
[[Paper](https://doi.org/10.3390/bioengineering12010082)]

**LGG-NeXt: A Next Generation CNN and Transformer Hybrid Model for the Diagnosis of Alzheimer's Disease Using 2D Structural MRI** \
*Jing Bai, Zhengyang Zhang, Yue Yin, Weikang Jin, Talal Ahmed Ali Ali, Yong Xiong, Zhu Xiao* \
[IEEE Journal of Biomedical and Health Informatics 2025] \
[[Paper](https://doi.org/10.1109/JBHI.2024.3495835)]

**Multi-order Simplex-Based Graph Neural Network for Brain Network Analysis** \
*Yechan Hwang, Soojin Hwang, Guorong Wu, Won Hwa Kim* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2024 2024] \
[[Paper](https://doi.org/10.1007/978-3-031-72086-4_50)]

**Stage Detection of Mild Cognitive Impairment: Region-dependent Graph Representation Learning on Brain Morphable Meshes** \
*Jiaqi Guo, Emanuel Azcona, Santiago Lopez-Tapia, Aggelos Katsaggelos* \
[Medical Imaging with Deep Learning 2024] \
[[Paper](https://proceedings.mlr.press/v227/guo24b.html)]

**Subtype-Specific Biomarkers of Alzheimer’s Disease from Anatomical and Functional Connectomes via Graph Neural Networks** \
*Yi Hao Chan, Jun Liang Ang, Sukrit Gupta, Yinan He, Jagath C. Rajapakse* \
[ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP) 2024] \
[[Paper](https://doi.org/10.1109/ICASSP48485.2024.10447054)]

**An evolving graph convolutional network for dynamic functional brain network** \
*Xinlei Wang, Junchang Xin, Zhongyang Wang, Qi Chen, Zhiqiong Wang* \
[Applied Intelligence 2023] \
[[Paper](https://doi.org/10.1007/s10489-022-04203-x)]

**Early Diagnosis and Biomarkers of Alzheimer’s Disease Based on Spatio-temporal Graph Convolution Network** \
*Ying Zhang, Juanjuan Jiang, Ronghua Ling, Luyao Wang, Jiehui Jiang, Min Wang* \
[2023 45th Annual International Conference of the IEEE Engineering in Medicine \& Biology Society (EMBC) 2023] \
[[Paper](https://doi.org/10.1109/EMBC40787.2023.10341155)]

**Feature aggregation graph convolutional network based on imaging genetic data for diagnosis and pathogeny identification of Alzheimer’s disease** \
*Xia-an Bi, Wenyan Zhou, Sheng Luo, Yuhua Mao, Xi Hu, Bin Zeng, Luyun Xu* \
[Briefings in Bioinformatics 2022] \
[[Paper](https://doi.org/10.1093/bib/bbac137)] [[Code](https://github.com/fmri123456/FAGCN)]

**Interpretable Graph Convolutional Network Of Multi-Modality Brain Imaging For Alzheimer’s Disease Diagnosis** \
*Houliang Zhou, Lifang He, Yu Zhang, Li Shen, Brian Chen* \
[2022 IEEE 19th International Symposium on Biomedical Imaging (ISBI) 2022] \
[[Paper](https://doi.org/10.1109/ISBI52829.2022.9761449)]

**Interpretation of Brain Morphology in Association to Alzheimer's Disease Dementia Classification Using Graph Convolutional Networks on Triangulated Meshes** \
*Emanuel A. Azcona, Pierre Besson, Yunan Wu, Arjun Punjabi, Adam Martersteck, Amil Dravid, Todd B. Parrish, S. Kathleen Bandt, Aggelos K. Katsaggelos* \
[Shape in Medical Imaging, Shapemi 2020 2020] \
[[Paper](https://doi.org/10.1007/978-3-030-61056-2_8)]

---

### GNNExplainer / SubgraphX
*5 studies*

**Graph neural networks for electroencephalogram analysis: Alzheimer's disease and epilepsy use cases** \
*Sergi Abadal, Pablo Galván, Alberto Mármol, Nadia Mammone, Cosimo Ieracitano, Michele Lo Giudice, Alessandro Salvini, Francesco Carlo Morabito* \
[Neural Networks: The Official Journal of the International Neural Network Society 2025] \
[[Paper](https://doi.org/10.1016/j.neunet.2024.106792)]

**Interpretable modality-specific and interactive graph convolutional network on brain functional and structural connectomes** \
*Jing Xia, Yi Hao Chan, Deepank Girish, Jagath C. Rajapakse* \
[Medical Image Analysis 2025] \
[[Paper](https://doi.org/10.1016/j.media.2025.103509)] [[Code](https://github.com/xiajing0904/GCN-FS-fusion.git)]

**Siamese Graph Convolutional Network quantifies increasing structure-function discrepancy over the cognitive decline continuum** \
*Gurur Gamgam, Zerrin Yıldırım, Alkan Kabakçıoğlu, Hakan Gurvit, Tamer Demiralp, Burak Acar* \
[Computer Methods and Programs in Biomedicine 2024] \
[[Paper](https://doi.org/10.1016/j.cmpb.2024.108290)] [[Code](https://github.com/gururgg/sfDLN)]

**Auto-Metric Graph Neural Network Based on a Meta-Learning Strategy for the Diagnosis of Alzheimer's Disease** \
*Xiaofan Song, Mingyi Mao, Xiaohua Qian* \
[IEEE Journal of Biomedical and Health Informatics 2021] \
[[Paper](https://doi.org/10.1109/JBHI.2021.3053568)] [[Code](https://github.com/SJTUBME-QianLab/AutoMetricGNN)]

**Interpretable temporal graph neural network for prognostic prediction of Alzheimer’s disease using longitudinal neuroimaging data** \
*Mansu Kim, Jaesik Kim, Jeffrey Qu, Heng Huang, Qi Long, Kyung-Ah Sohn, Dokyoon Kim, Li Shen* \
[2021 IEEE International Conference on Bioinformatics and Biomedicine (BIBM) 2021] \
[[Paper](https://doi.org/10.1109/BIBM52615.2021.9669504)] [[Code](https://github.com/JaesikKim/temporal-GNN)]

---

### Perturbation / masking
*7 studies*

**An enhanced graph convolutional network with bidirectional cooperative cross-attention for early diagnosis of Alzheimer’s disease using multi-scale functional connectivity and structural connectivity** \
*Yanan Wei, Zhenpeng Chen, Bin Jing, Yilu Shou, Ruijuan Dong, Beier Qi, Haiyun Li* \
[Expert Systems with Applications 2026] \
[[Paper](https://doi.org/10.1016/j.eswa.2026.131611)]

**A Multigraph Combination Screening Strategy Enabled Graph Convolutional Network for Alzheimer’s Disease Diagnosis** \
*Huabin Wang, Dongxu Shang, Zhe Jin, Fei Liu* \
[IEEE Transactions on Instrumentation and Measurement 2024] \
[[Paper](https://doi.org/10.1109/TIM.2024.3485439)]

**Self-guided Knowledge-Injected Graph Neural Network for Alzheimer’s Diseases** \
*Zhepeng Wang, Runxue Bao, Yawen Wu, Guodong Liu, Lei Yang, Liang Zhan, Feng Zheng, Weiwen Jiang, Yanfu Zhang* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2024 2024] \
[[Paper](https://doi.org/10.1007/978-3-031-72069-7_36)]

**Sparse Graph Representation Learning Based on Reinforcement Learning for Personalized Mild Cognitive Impairment (MCI) Diagnosis** \
*Chang-Hoon Ji, Dong-Hee Shin, Young-Han Son, Tae-Eui Kam* \
[IEEE Journal of Biomedical and Health Informatics 2024] \
[[Paper](https://doi.org/10.1109/JBHI.2024.3393625)] [[Code](https://github.com/BitAdventurer/A-Novel-Personalized-MCI-Diagnosis-Framework-with-RL)]

**Trustworthy Enhanced Multi-view Multi-modal Alzheimer's Disease Prediction with Brain-wide Imaging Transcriptomics Data** \
*Shan Cong, Zhoujie Fan, Hongwei Liu, Yinghan Zhang, Xin Wang, Haoran Luo, Xiaohui Yao* \
[2024 Ieee International Conference on Bioinformatics and Biomedicine, Bibm 2024] \
[[Paper](https://doi.org/10.1109/BIBM62325.2024.10822319)] [[Code](https://github.com/Yaolab-fantastic/TMM)]

**An Evolving Hypergraph Convolutional Network for the Diagnosis of Alzheimer's Disease** \
*Xinlei Wang, Junchang Xin, Zhongyang Wang, Chuangang Li, Zhiqiong Wang* \
[Diagnostics 2022] \
[[Paper](https://doi.org/10.3390/diagnostics12112632)]

**Graph convolutional network with sample and feature weights for Alzheimer’s disease diagnosis** \
*Lu Zeng, Hengxin Li, Tingsong Xiao, Fumin Shen, Zhi Zhong* \
[Information Processing \& Management 2022] \
[[Paper](https://doi.org/10.1016/j.ipm.2022.102952)]

---

### SHAP / surrogate
*2 studies*

**Siamese DenseNet: Unveiling interpretable insights in Alzheimer’s disease (AD) detection through structural MRI with explainable artificial intelligence (XAI)** \
*Seshu Kumar P., Viswanathan R., Naveen Kumar Nallabala* \
[Computers and Electrical Engineering 2026] \
[[Paper](https://doi.org/10.1016/j.compeleceng.2025.110734)]

**A feature-aware multimodal framework with auto-fusion for Alzheimer’s disease diagnosis** \
*Meiwei Zhang, Qiushi Cui, Yang Lü, Wenyuan Li* \
[Computers in Biology and Medicine 2024] \
[[Paper](https://doi.org/10.1016/j.compbiomed.2024.108740)]

---

### Counterfactual / causal
*2 studies*

**Interpretable Causal Feature Selection with GCN for Early Diagnosis of Alzheimer’s Disease** \
*Qingfeng Chen, Chuxun Liu, Debo Cheng, Rongyao Hu* \
[Advanced Data Mining and Applications 2026] \
[[Paper](https://doi.org/10.1007/978-981-95-3459-3_13)]

**BDHT: Generative AI Enables Causality Analysis for Mild Cognitive Impairment** \
*Qiankun Zuo, Ling Chen, Yanyan Shen, Michael Kwok-Po Ng, Baiying Lei, Shuqiang Wang* \
[Ieee Transactions on Automation Science and Engineering 2025] \
[[Paper](https://doi.org/10.1109/TASE.2024.3425949)] [[Code](https://github.com/zookhbue/BDHT)]

---

### Other / unspecified
*19 studies*

**Anatomy-Guided Multimodal Graph Networks for Alzheimer’s Disease: Integrative Analysis of Cross-Modal Brain Connectivity Signatures** \
*Wenzheng Hu, Zhenghua Guan, Peng Yang, Jiaqiang Li, Yi Liu, Shushen Gan, Tuo Cai, Ao Zhang, Tengda Zhang, Junlong Qu, Shaolong Wang, Gege Cai, Xiang Dong, Tianfu Wang, Baiying Lei* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2025 2026] \
[[Paper](https://doi.org/10.1007/978-3-032-05162-2_7)]

**Developing a knowledge-guided federated graph attention learning network with a diffusion module to diagnose Alzheimer’s disease** \
*Xuegang Song, Kaixiang Shu, Peng Yang, Cheng Zhao, Feng Zhou, Alejandro F Frangi, Jiuwen Cao, Xiaohua Xiao, Shuqiang Wang, Tianfu Wang, Baiying Lei* \
[Medical Image Analysis 2026] \
[[Paper](https://doi.org/10.1016/j.media.2025.103794)] [[Code](https://github.com/Xuegang-S)]

**GraSTI-ACL: Graph spatial–temporal infomax with adversarial contrastive learning for brain disorders diagnosis based on resting-state fMRI** \
*Biao He, Erni Ji, Xiaofen Zong, Zhen Liang, Gan Huang, Li Zhang* \
[Medical Image Analysis 2026] \
[[Paper](https://doi.org/10.1016/j.media.2025.103815)] [[Code](https://github.com/BiaoHe2025/GraSTIACL)]

**Multi-pattern learning and multi-mapping graph convolutional networks for Alzheimer’s disease diagnosis** \
*Lan Yang, Wenjie Yan, Yin Huang, Yuting Yuan, Zhuo Chen, Xingyu Zhang, Ying Li, Dandan Li, Jie Xiang, Tianyi Yan, Bin Wang* \
[Biomedical Signal Processing and Control 2026] \
[[Paper](https://doi.org/10.1016/j.bspc.2025.108729)]

**Community Graph Convolution Neural Network for Alzheimer’s Disease Classification and Pathogenetic Factors Identification** \
*Xia-An Bi, Ke Chen, Siyu Jiang, Sheng Luo, Wenyan Zhou, Zhaoxu Xing, Luyun Xu, Zhengliang Liu, Tianming Liu* \
[IEEE Transactions on Neural Networks and Learning Systems 2025] \
[[Paper](https://doi.org/10.1109/TNNLS.2023.3269446)]

**GCN-KAN: Graph Kolmogorov-Arnold Networks for Interpretable Alzheimer’s Disease Diagnosis from Structural MRI** \
*Liang Leon Dong, Tianqi Kirk Ding, Keith Evan Schubert* \
[2025 IEEE EMBS International Conference on Biomedical and Health Informatics (BHI) 2025] \
[[Paper](https://doi.org/10.1109/BHI67747.2025.11269497)]

**Information Geometry and Manifold Learning: A Novel Framework for Analyzing Alzheimer's Disease MRI Data** \
*Oemer Akguller, Mehmet Ali Balci, Gabriela Cioca* \
[Diagnostics 2025] \
[[Paper](https://doi.org/10.3390/diagnostics15020153)]

**Multi-View topology assisted dynamic graph learning for fMRI-based Alzheimer’s disease identification** \
*Xinyue Yan, Xianfu Zhang, Shengxiang Xia* \
[Neurocomputing 2025] \
[[Paper](https://doi.org/10.1016/j.neucom.2024.129025)]

**Alzheimer’s disease classification based on brain region-to-sample graph convolutional network** \
*Zhi Yang, Wenya Liu, Haitao Gan, Zhongwei Huang, Ran Zhou, Ming Shi* \
[Biomedical Signal Processing and Control 2024] \
[[Paper](https://doi.org/10.1016/j.bspc.2024.106589)]

**Jointly constrained group sparse connectivity representation improves early diagnosis of Alzheimer’s disease on routinely acquired T1-weighted imaging-based brain network** \
*Chuanzhen Zhu, Honglun Li, Zhiwei Song, Minbo Jiang, Limei Song, Lin Li, Xuan Wang, Qiang Zheng* \
[Health Information Science and Systems 2024] \
[[Paper](https://doi.org/10.1007/s13755-023-00269-0)]

**Explainable and programmable hypergraph convolutional network for imaging genetics data fusion** \
*Xia-an Bi, Sheng Luo, Siyu Jiang, Yu Wang, Zhaoxu Xing, Luyun Xu* \
[Information Fusion 2023] \
[[Paper](https://doi.org/10.1016/j.inffus.2023.101950)]

**FSNet: Dual Interpretable Graph Convolutional Network for Alzheimer’s Disease Analysis** \
*Hengxin Li, Xiaoshuang Shi, Xiaofeng Zhu, Shuihua Wang, Zheng Zhang* \
[IEEE Transactions on Emerging Topics in Computational Intelligence 2023] \
[[Paper](https://doi.org/10.1109/TETCI.2022.3183679)]

**Personalized Functional Connectivity Based Spatio-Temporal Aggregated Attention Network for MCI Identification** \
*Weigang Cui, Yulan Ma, Jianxun Ren, Jingyu Liu, Guolin Ma, Hesheng Liu, Yang Li* \
[IEEE transactions on neural systems and rehabilitation engineering: a publication of the IEEE Engineering in Medicine and Biology Society 2023] \
[[Paper](https://doi.org/10.1109/TNSRE.2023.3271062)]

**Towards better interpretable and generalizable AD detection using collective artificial intelligence** \
*Huy-Dung Nguyen, Michaël Clément, Boris Mansencal, Pierrick Coupé* \
[Computerized Medical Imaging and Graphics: The Official Journal of the Computerized Medical Imaging Society 2023] \
[[Paper](https://doi.org/10.1016/j.compmedimag.2022.102171)] [[Code](https://github.com/aramis-lab/clinicadl)]

**Uncovering Structural-Functional Coupling Alterations for Neurodegenerative Diseases** \
*Tingting Dan, Minjeong Kim, Won Hwa Kim, Guorong Wu* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2023 2023] \
[[Paper](https://doi.org/10.1007/978-3-031-43898-1_9)]

**Unsupervised contrastive graph learning for resting-state functional MRI analysis and brain disorder detection** \
*Xiaochuan Wang, Ying Chu, Qianqian Wang, Liang Cao, Lishan Qiao, Limei Zhang, Mingxia Liu* \
[Human Brain Mapping 2023] \
[[Paper](https://doi.org/10.1002/hbm.26469)] [[Code](https://github.com/xiaochuanwang-1005/UCGL)]

**Dual-Graph Learning Convolutional Networks for Interpretable Alzheimer’s Disease Diagnosis** \
*Tingsong Xiao, Lu Zeng, Xiaoshuang Shi, Xiaofeng Zhu, Guorong Wu* \
[Medical Image Computing and Computer Assisted Intervention – MICCAI 2022 2022] \
[[Paper](https://doi.org/10.1007/978-3-031-16452-1_39)] [[Code](https://github.com/xiaotingsong/dGLCN)]

**Interpretable learning based Dynamic Graph Convolutional Networks for Alzheimer’s Disease analysis** \
*Yonghua Zhu, Junbo Ma, Changan Yuan, Xiaofeng Zhu* \
[Information Fusion 2022] \
[[Paper](https://doi.org/10.1016/j.inffus.2021.07.013)]

**Deep Grading Based on Collective Artificial Intelligence for AD Diagnosis and Prognosis** \
*Huy-Dung Nguyen, Michaël Clément, Boris Mansencal, Pierrick Coupé* \
[Lect. Notes Comput. Sci. 2021] \
[[Paper](https://doi.org/10.1007/978-3-030-87444-5_3)]

---

## Datasets

Public and institutional cohorts drawn on by the 85 included studies (non-mutually-exclusive; several studies combine cohorts).

- **ADNI** — 75 studies [[Paper](https://doi.org/10.1212/WNL.0b013e3181cb3e25)] [[Access Data](https://adni.loni.usc.edu)]
- **OASIS** — 6 studies [[Paper](https://doi.org/10.1101/2019.12.13.19014902)] [[Access Data](https://www.oasis-brains.org)]
- **AIBL** — 5 studies [[Paper](https://doi.org/10.1017/S1041610209009405)] [[Access Data](https://aibl.org.au)]
- **TADPOLE** — 3 studies [[Access Data](https://tadpole.grand-challenge.org)]
- **NACC** — 2 studies [[Paper](https://doi.org/10.1097/WAD.0b013e318142774e)] [[Access Data](https://naccdata.org)]
- **HCP** — 1 study [[Paper](https://doi.org/10.1016/j.neuroimage.2013.05.041)] [[Access Data](https://www.humanconnectome.org)]
- **GAAIN** — 1 study [[Access Data](https://www.gaain.org)]
- **ANMerge** — 1 study [[Paper](https://doi.org/10.1002/trc2.12102)]
- **BrainLat** — 1 study [[Paper](https://doi.org/10.1038/s41597-023-02806-8)]
- **In-house / institutional cohorts** (e.g., Xuanwu, Pusan) — 13 studies; access on request from the respective authors

## How studies are organized

Studies are grouped by their **primary explainability method** (mirroring the review’s taxonomy and Supplementary Table S4). Many studies also use a secondary method and multiple GNN backbones; the full per-study charting (modality, graph type, GNN architecture, all explainability methods, biomarkers, validation, and code/data availability) is provided in the paper’s Supplementary Material (Tables S2–S5).

## License

This curated list is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copyright of the linked papers and datasets remains with their respective authors and publishers.
