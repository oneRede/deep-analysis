# RSS 聚合报告 - 2026-12-09

**生成时间**: 2026-12-10 07:49:27
**报告日期**: 2026-12-09 (昨天)
**新发现文章**: 820 篇

## 📊 分类统计

- **AI模型**: 208 篇
- **Harness工程**: 126 篇
- **具身智能**: 133 篇
- **AI芯片**: 48 篇
- **编译器**: 4 篇
- **军事技术**: 44 篇
- **经济**: 54 篇
- **时政**: 119 篇
- **AI应用**: 84 篇

---

## 🏷️  AI模型

**208 篇文章**

### 1. 信通院公布全球大模型评测结果，前十席位中仅MiniMax M4来自国内
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 09:03:07 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: AI模型
- **链接**: https://www.qbitai.com/2026/12/516148.html
- **AI 摘要**: 中国信通院公布了全球大模型评测结果，Anthropic的Claude Fable 5.2位居综合能力首位，MiniMax M4成为唯一上榜的国产大模型。代码能力方面，MiniMax M4表现亮眼，但在复杂学科推理和科研级复杂推理方面仍有提升空间。
- **原始摘要**: 全球大模型代码能力强弱分化明显

### 2. AI lab develops generative AI for creating Minecraft worlds at block resolution
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 10:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-lab-develops-generative-ai-for-creating-minecraft-worlds-at-block-resolution-dream-cubed-is-a-large-scale-dataset-and-models-trained-on-billions-of-cubesis-it
- **AI 摘要**: 文章内容主要描述了一个AI实验室开发了用于在方块分辨率上生成Minecraft世界的生成式AI模型。这属于AI模型的范畴。
- **原始摘要**: Dream-Cubed is a serious attempt to bring generative AI technology to the world of interactive 3D environments.

### 3. How we made JSON.stringify more than twice as fast
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-08-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/json-stringify
- **AI 摘要**: 本文介绍了V8团队如何通过优化JSON.stringify函数使其执行速度提升超过一倍，主要通过引入一个无副作用的快速路径来实现。
- **原始摘要**: JSON.stringify is a core JavaScript function for serializing data. Its performance directly affects common operations across the web, from serializing data for a network request to saving data to loca...

### 4. Speculative Optimizations for WebAssembly using Deopts and Inlining
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-06-24T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/wasm-speculative-optimizations
- **AI 摘要**: 本文介绍了V8在Google Chrome M137中实现的WebAssembly中的两组优化：speculative call_indirect inlining和deoptimization支持。这些优化使V8能够根据运行时反馈生成更高效的机器码，从而加快WebAssembly的执行速度，特别是在WasmGC程序中。
- **原始摘要**: In this blog post, we explain two optimizations for WebAssembly that we recently implemented in V8 and that shipped with Google Chrome M137, namely speculative call_indirect inlining and deoptimizatio...

### 5. Giving V8 a Heads-Up: Faster JavaScript Startup with Explicit Compile Hints
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-04-29T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/explicit-compile-hints
- **AI 摘要**: 本文介绍了V8如何通过显式编译提示来加快JavaScript的启动速度，从而提高网页加载性能。V8在加载网络脚本时，需要为每个函数决定是立即编译还是推迟。立即编译可以减少重复工作，提高性能。
- **原始摘要**: Getting JavaScript running fast is key for a responsive web app. Even with V8's advanced optimizations, parsing and compiling critical JavaScript during startup can still create performance bottleneck...

### 6. v1.6.0: Mistrall goes Small 3.1 with vision
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2025-03-20T15:03:08Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.6.0
- **AI 摘要**: 这篇文章提到Mistrall模型在v1.6.0版本中增加了视觉功能，属于AI模型类别。
- **原始摘要**: What's Changed Missing new line by @theophilegervet in #234 Add support to Mistral Small 3.1 by @juliendenize in #239 Remove file refs by @juliendenize in #240 Release 1.6.0 by @juliendenize in #241 N...

### 7. Turbocharging V8 with mutable heap numbers
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-02-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/mutable-heap-number
- **AI 摘要**: 本文描述了V8 JavaScript引擎优化的一个具体实例，通过使用可变堆来提高
async-fs
基准测试的性能，实现了2.5倍的提升。优化灵感来自基准测试，但实际也出现在真实代码中。
- **原始摘要**: At V8, we're constantly striving to improve JavaScript performance. As part of this effort, we recently revisited the JetStream2 benchmark suite to eliminate performance cliffs. This post details a sp...

### 8. v1.4.0: Pixtral 👀
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-09-13T13:10:17Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.4.0
- **AI 摘要**: 该文章是关于mistralai/mistral-inference库的版本更新，内容主要涉及模型的发布和版本信息。
- **原始摘要**: Pixtral Mistral models can now 👀 ! pip install --upgrade mistral_inference # >= 1.4.0 Download: from huggingface_hub import snapshot_download from pathlib import Path mistral_models_path = Path.home()...

### 9. v1.2.0 Add Mamba
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-16T18:41:37Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.2.0
- **AI 摘要**: 该文章标题为v1.2.0 Add Mamba，内容为GitHub上的一个仓库更新信息，未涉及具体技术或行业应用。因此无法归入上述具体类别。
- **原始摘要**: Welcome 🐍 Codestral-Mamba and 🔢 Mathstral pip install mistral-inference>=1.2.0 Codestral-Mamba pip install packaging mamba-ssm causal-conv1d transformers Download export MAMBA_CODE=$HOME/7B_MAMBA_CODE...

### 10. Introducing the WebAssembly JavaScript Promise Integration API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-07-01T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi
- **AI 摘要**: 本文介绍了WebAssembly与JavaScript Promise集成API（JSPI），允许WebAssembly应用在异步环境中正常运行。
- **原始摘要**: The JavaScript Promise Integration (JSPI) API allows WebAssembly applications that were written assuming synchronous access to external functionality to operate smoothly in an environment where the fu...

### 11. WebAssembly JSPI has a new API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-06-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-newapi
- **AI 摘要**: V8团队宣布WebAssembly JSPI API新增功能，包括取消Suspender对象和简化API风格。新的API允许WebAssembly应用在Promise被返回时暂停计算，并在Promise被解决时恢复。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API has a new API, available in Chrome release M126. We talk about what has changed, how to use it with Emscripten, and what is the roadmap for JSPI...

### 12. v1.1.0 Add LoRA
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:10Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.1.0
- **AI 摘要**: 该文章标题为v1.1.0 Add LoRA，内容为GitHub上的一个更新，涉及Mistral模型的版本更新。这与AI模型的发布、训练方法、参数规模等主题无关。
- **原始摘要**: mistral-inference==1.1.0 supports running LoRA models that were trained with: https://github.com/mistralai/mistral-finetune Having trained a 7B base LoRA, you can run mistral-inference as follows: fro...

### 13. WebAssembly JSPI is going to origin trial
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-03-06T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-ot
- **AI 摘要**: V8浏览器引擎中的WebAssembly JSPI API即将进入试运行阶段，允许WebAssembly应用在Promise回调时暂停。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API is entering an origin trial, with Chrome release M123. What that means is that you can test whether you and your users can benefit from this new...

### 14. Static Roots: Objects with Compile-Time Constant Addresses
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-02-05T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/static-roots
- **AI 摘要**: 本文介绍了V8编译器中的静态根（static roots）特性，该特性允许在编译时预分配一些常量地址的对象，如undefined和true，从而提高JavaScript引擎的性能。
- **原始摘要**: Did you ever wonder where undefined, true, and other core JavaScript objects come from? These objects are the atoms of any user defined object and need to be there first. V8 calls them immovable immut...

### 15. RfM: Zero-Shot Rigging from Video Diffusion Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12264
- **AI 摘要**: 该文章介绍了RfM框架，该框架利用预训练的视频扩散模型中的运动先验来生成静态3D网格的动画，无需训练数据。
- **原始摘要**: arXiv:2612.12264v1 Announce Type: new Abstract: We present Rig-from-Motion (RfM), a zero-shot framework that rigs a static 3D mesh using motion priors from a pretrained video diffusion model and gener...

### 16. HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12446
- **AI 摘要**: 文章讨论了基于扩散模型的图像修复模型在修复过程中经常生成错误文本的问题，并提出了一种使用光学字符识别（OCR）置信分数来改进文本修复的方法。
- **原始摘要**: arXiv:2612.12446v1 Announce Type: new Abstract: Diffusion-based image restoration models produce visually compelling results but systematically hallucinate text, generating characters that appear shar...

### 17. TopoPath-Zero: Topology-Constrained Multi-Vision-Language Reasoning for Label-Free Histopathology Tissue Segmentation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12627
- **AI 摘要**: 本文提出了一种新的方法TopoPath-Zero用于无标签的病理组织分割，旨在解决现有基于视觉语言模型的方法在形态学和染色变化方面的不足。
- **原始摘要**: arXiv:2612.12627v1 Announce Type: new Abstract: Zero-shot histopathology tissue segmentation reduces dependence on costly pixel-level annotations, making it valuable for scalable computational patholo...

### 18. Appearance and Voice-Attribute Embeddings for Cross-Lingual Face-Voice Association
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12696
- **AI 摘要**: 本文描述了用于跨语言和性别的面部-声音关联挑战的系统，使用CLIP图像嵌入和自监督WavLM隐藏状态来增强模型输入。
- **原始摘要**: arXiv:2612.12696v1 Announce Type: new Abstract: We describe our system for the Face-voice Association across LAnguages and Gender (FLAG) 2027 Challenge. We keep the baseline FOP network and change its...

### 19. FineDent: Findings-Centric Dental Vision-Language Representations through Joint Understanding and Generation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12740
- **AI 摘要**: 文章讨论了FineDent框架，通过结合牙齿知识初始化、联合理解和生成学习以及逐步诊断强化学习来改进牙齿影像语言表示，以解决全图像监督下可能忽视细微病灶证据的问题。
- **原始摘要**: arXiv:2612.12740v1 Announce Type: new Abstract: Recent dental multimodal large language models (MLLMs) have shown promising performance in panoramic radiograph interpretation, yet training with answer...

### 20. EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12749
- **AI 摘要**: 文章讨论了一种用于内窥镜报告生成的模型EndoVLG，该模型通过分解图像为三个临床意义的流（全局上下文、局部纹理和几何形态），以解决现有多模态大型语言模型在内窥镜图像编码时丢失细节的问题。
- **原始摘要**: arXiv:2612.12749v1 Announce Type: new Abstract: Gastrointestinal endoscopy is essential for early cancer screening. However, diagnostic reports are still written manually. This is timeconsuming and in...

### 21. SPAN: Salient Point-Guided Supervision for Zero-Shot Video Moment Retrieval
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12777
- **AI 摘要**: 该文章讨论了在零样本视频时刻检索中使用视觉语言模型的局限性，并提出了一种新的网络架构SPAN来改进这一过程。
- **原始摘要**: arXiv:2612.12777v1 Announce Type: new Abstract: Zero-Shot Video Moment Retrieval (ZSVMR) aims to localize query-relevant moments in raw videos without manual temporal annotations for training. Existin...

### 22. Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12852
- **AI 摘要**: 该文章讨论了大型语言模型在处理违反常识的图像时存在的问题，提出了解决方案Visual Arbitration for MLLMs（VisArb）。
- **原始摘要**: arXiv:2612.12852v1 Announce Type: new Abstract: Images that violate everyday semantic expectations, such as a dog with five legs, expose a limitation of multimodal large language models (MLLMs): they...

### 23. TDSL: Text-Guided Dual-Stream Learning with CLIP for Generalized Multimodal Face Anti-Spoofing
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12860
- **AI 摘要**: 该文章讨论了一种名为TDSL的方法，用于增强基于CLIP的多模态人脸识别抗欺骗（FAS）系统，以提高其在不同部署环境下的鲁棒性。文章提出了一种新的框架TDSL，通过类令牌对齐（CTA）和补丁注意力块（PAB）来整合类令牌和补丁令牌的优势。
- **原始摘要**: arXiv:2612.12860v1 Announce Type: new Abstract: Generalized multimodal face anti-spoofing (FAS), which integrate multiple visual modalities, aims to secure facial recognition systems against presentat...

### 24. Beyond Teacher Scores: VLM-based External Verification for Sparsely Annotated Oriented Object Detection
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12868
- **AI 摘要**: 文章讨论了在稀疏标注的定向对象检测中，使用CLIP进行外部验证来解决伪标签可靠性问题的方法。
- **原始摘要**: arXiv:2612.12868v1 Announce Type: new Abstract: Pseudo-labeling is essential for Sparsely Annotated Oriented Object Detection (SAOOD), but selecting reliable pseudo labels remains challenging. Many ex...

### 25. HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13006
- **AI 摘要**: 文章讨论了如何通过世界模型提升视觉语言模型的时空推理能力，提出了HS-CVR框架来解决观察什么和如何利用生成观察的问题。
- **原始摘要**: arXiv:2612.13006v1 Announce Type: new Abstract: Vision-language models (VLMs) have enhanced spatial reasoning by leveraging world models to synthesize novel views. However, existing methods still face...

### 26. MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13165
- **AI 摘要**: 本文介绍了一种用于医疗图像分割的无参数更新基础模型基准测试套件MICS-Bench，展示了不同模型在九种影像模态下的性能。
- **原始摘要**: arXiv:2612.13165v1 Announce Type: new Abstract: In-Context Learning (ICL) enables foundation models to adapt to new tasks without parameter updates, yet their capability for medical image segmentation...

### 27. JanusWorld: Your World Generator is Also a World Memorizer
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13205
- **AI 摘要**: 本文提出了一种新的视频世界模型，该模型通过将世界生成器作为自己的记忆器来保留场景内容。模型使用预训练的视频扩散变换器来共享记忆写入和读取，从而在模型的特征空间中形成记忆。
- **原始摘要**: arXiv:2612.13205v1 Announce Type: new Abstract: Video world models must preserve scene content throughout camera exploration and revisits. Existing methods retain selected historical frames or compres...

### 28. Multimodal large language models can match human raters when comparing the quality of photoacoustic images
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13242
- **AI 摘要**: 文章讨论了多模态大型语言模型在比较照片超声波图像质量方面的表现，指出模型在训练数据中罕见的PA图像上表现不佳。
- **原始摘要**: arXiv:2612.13242v1 Announce Type: new Abstract: Multimodal large language models (MLLMs) increasingly read medical images, but photoacoustic (PA) images are rare in training data. We benchmarked eleve...

### 29. Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13392
- **AI 摘要**: 该文章讨论了多模态大语言模型在处理真实照片中的基本符号和空间关系方面存在的问题，提出了Homework in the Wild（HIW-100）基准来揭示感知推理之间的不平衡。
- **原始摘要**: arXiv:2612.13392v1 Announce Type: new Abstract: Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spa...

### 30. What Memory Do World Models Need?
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13504
- **AI 摘要**: 文章讨论了世界模型在重新访问场景时需要保留视觉信息和空间布局的问题，提出了AptMem方案来平衡长期总结和细节观察。
- **原始摘要**: arXiv:2612.13504v1 Announce Type: new Abstract: Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retainin...

### 31. Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13564
- **AI 摘要**: 该文章讨论了在地球观测档案中找到描述变化发生的位置、时间和步骤的方法。文章介绍了两个标注的数据集，并提出了一种不需要训练的方法。
- **原始摘要**: arXiv:2612.13564v1 Announce Type: new Abstract: Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vo...

### 32. SimNet++: From Real Captures to Physically Interactive Worlds
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13621
- **AI 摘要**: 文章介绍了SimNet++数据集，该数据集从1006个ScanNet++场景中重建了物理交互孪生世界，包含实例、部分、关节、材质和物理属性注释。
- **原始摘要**: arXiv:2612.13621v1 Announce Type: new Abstract: Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing t...

### 33. Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11792
- **AI 摘要**: 文章讨论了视觉基础推理在多模态推理模型中的应用，通过构建一个控制测试环境，比较了模型自身、更强教师和场景图生成的推理链，以及去除框的文本副本的准确性。
- **原始摘要**: arXiv:2612.11792v1 Announce Type: cross Abstract: Visually grounded reasoning writes the coordinates of the image regions it refers to into the reasoning chain, with the expectation that reasoning tie...

### 34. Robustness in Foundation Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12299
- **AI 摘要**: 文章讨论了基础模型的鲁棒性，提出了基于三个互补范式的统一框架，包括在预训练期间形成鲁棒性的先验鲁棒性、在训练后调整和对齐模型的后验鲁棒性，以及在部署期间评估和保护模型的后验鲁棒性。文章还引入了先验鲁棒性和后验鲁棒性的互补视角来分析学习问题。
- **原始摘要**: arXiv:2612.12299v1 Announce Type: cross Abstract: Foundation models have transformed artificial intelligence by providing general-purpose representations that can be adapted to a wide range of tasks a...

### 35. StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12344
- **AI 摘要**: 该文章讨论了一种名为StripeAttn的注意力机制，旨在减少联合音频-视频生成中的计算成本。
- **原始摘要**: arXiv:2612.12344v1 Announce Type: cross Abstract: Joint audio-video diffusion transformers have achieved remarkable generation quality, but they suffer from high computational costs. In particular, at...

### 36. Delayed Bidirectional Alignment via Disentangled Audio Semantics for Audio-Visual Segmentation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.20117
- **AI 摘要**: 该文章讨论了一种新的AVS方法DDAVS，通过分离音频语义来解决多源纠缠和音视频不一致的问题，以提高音频视觉分割的准确性。
- **原始摘要**: arXiv:2512.20117v3 Announce Type: replace Abstract: Audio-Visual Segmentation (AVS) aims to localize sound-producing objects at the pixel level by integrating auditory and visual cues. However, existi...

### 37. UniCom: Unified Multimodal Modeling via Compressed Continuous Semantic Representations
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2603.10702
- **AI 摘要**: 文章讨论了一种名为UniCom的统一多模态模型，该模型通过压缩连续语义表示来解决多模态理解和生成中的问题。
- **原始摘要**: arXiv:2603.10702v2 Announce Type: replace Abstract: Current unified multimodal models typically rely on discrete visual tokenizers to bridge the modality gap. However, discretization inevitably discar...

### 38. V-Reflection: Transforming MLLMs from Passive Observers to Active Interrogators
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.03307
- **AI 摘要**: 文章讨论了如何改进多模态大型语言模型，使其从被动观察者转变为主动提问者。
- **原始摘要**: arXiv:2604.03307v3 Announce Type: replace Abstract: While Multimodal Large Language Models (MLLMs) excel in many areas, they face inherent perceptual limitations in fine-grained tasks. This limitation...

### 39. Learning Instance-Adaptive Low-Rank Orthogonal Subspaces for Clothes-Changing Person Re-Identification
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.11661
- **AI 摘要**: 该文章讨论了一种新的方法Ortho-ReID，用于解决衣服变化的人脸重新识别问题，通过低秩服装子空间建模和直接几何约束来提取不变特征。
- **原始摘要**: arXiv:2606.11661v2 Announce Type: replace Abstract: Clothes-changing person re-identification (CC-ReID) aims to recognize individuals despite drastic appearance changes caused by clothing variation. W...

### 40. Parameter-Dynamic Adaptive Fusion and Calibration Network for RGBT Tracking
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.01807
- **AI 摘要**: 文章讨论了一种新的RGBT跟踪网络PAFCNet，该网络能够动态生成适应目标状态变化的融合参数，以解决固定参数RGBT追踪器的问题。
- **原始摘要**: arXiv:2608.01807v2 Announce Type: replace Abstract: Existing RGBT trackers typically employ fusion functions with fixed parameters across different targets and scenarios. Although dynamic-architecture...

### 41. How Can Driving World Models Do Counterfactual Prediction?
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.11601
- **AI 摘要**: 该文章讨论了驾驶世界模型在反事实预测中的局限性，提出了一个控制的模拟基准来验证直接预测与实际发生情况的差距。
- **原始摘要**: arXiv:2608.11601v2 Announce Type: replace Abstract: Driving world models are widely considered capable of counterfactual prediction, where we ask what would have happened under an alternative ego acti...

### 42. Enhancing Localized Reasoning for Long Video Understanding via Efficient Segment-to-Video Supervision
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.20814
- **AI 摘要**: 文章讨论了一种新的方法Segment-to-Video Supervision (S2V)，用于改进长视频理解中的局部推理，以减少复杂和冗长的上下文中的噪声影响。
- **原始摘要**: arXiv:2608.20814v2 Announce Type: replace Abstract: Though Multimodal Large Language Models (MLLMs) have shown impressive potential in video understanding, long video understanding (LVU) remains chall...

### 43. CoVeR: Coverage-Based Token Pruning for Multi-View 3D Reasoning in VLMs
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.08345
- **AI 摘要**: 本文介绍了一种新的方法CoVeR，用于减少多视角3D推理中的冗余视觉标记，该方法在多个基准测试中表现出色。
- **原始摘要**: arXiv:2609.08345v2 Announce Type: replace Abstract: Multi-view images enable 2D Vision-Language Models (VLMs) to reason about 3D scenes, but they also produce many redundant visual tokens, increasing...

### 44. WM-VLM: Probing Internal World Models for Interleaved Visual-Textual Reasoning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.34826
- **AI 摘要**: 该文章讨论了WM-VLM模型，它通过结合预训练的视觉语言模型和轻量级世界模型来解决空间问题。文章主要关注模型在2D和3D旋转任务上的性能。
- **原始摘要**: arXiv:2609.34826v3 Announce Type: replace Abstract: Humans often solve spatial problems by mentally simulating visual transformations. In contrast, conventional vision-language models (VLMs) reason pr...

### 45. G$^3$-LoRA: Organizing Reward-Weighted Video Data with Gradient-Guided Grouped LoRA
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.35189
- **AI 摘要**: 文章讨论了如何通过G$^3$-LoRA方法处理带有不同技能、领域或评估维度的数据类别，以解决文本到视频后训练中隐含的假设问题。
- **原始摘要**: arXiv:2609.35189v2 Announce Type: replace Abstract: Post-training foundation video models on heterogeneous reward-weighted data implicitly assumes that all data categories induce compatible updates. T...

### 46. Geometric Parrots: Rule Absence vs. Rule Fragility in Spatial and Physical Reasoning for Vision-Language Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.16170
- **AI 摘要**: 该文章讨论了视觉语言模型在几何和物理推理中的表现问题，引入了GRIP基准测试来评估模型的正确性和一致性。
- **原始摘要**: arXiv:2610.16170v2 Announce Type: replace Abstract: Vision-language models (VLMs) can answer many geometric and physical reasoning questions correctly, yet still behave inconsistently in interaction,...

### 47. MuViRL: Multimodal View-Invariant Visual Speech Representation Learning via Calibrated View Aggregation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.16655
- **AI 摘要**: 本文提出了一种新的自监督框架MuViRL，用于学习视觉语音表示，该框架通过校准视图聚合来保持视图不变性，同时结合同步的3D高斯视图合成和多模态自监督学习。
- **原始摘要**: arXiv:2611.16655v2 Announce Type: replace Abstract: Multimodal representation learning combines complementary signals to capture shared semantic information. For dynamic scenes, these representations...

### 48. WINE: Why Information Needs Evidence?
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.40632
- **AI 摘要**: 文章讨论了WINE模型，该模型用于解决视觉语言模型在回答问题时的证据依赖性问题。
- **原始摘要**: arXiv:2611.40632v2 Announce Type: replace Abstract: Useful perception depends on whether unresolved evidence can affect the answer. We propose WINE, a structured vision-language model (VLM) cascade th...

### 49. PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.08790
- **AI 摘要**: 本文提出了一种新的3D Gaussian世界模型PhotoKoopman-ODE，用于预测未来动态3D场景的移动和外观。
- **原始摘要**: arXiv:2612.08790v2 Announce Type: replace Abstract: Predicting how a dynamic 3D scene moves and appears from novel viewpoints in the future using only historical video frames is a central problem for...

### 50. Register Tokens as Content-Independent References for Visual Token Compression in Multimodal LLMs
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.08889
- **AI 摘要**: 该文章讨论了如何通过引入外部参考来改进多模态大语言模型中的视觉标记压缩，以解决当前模型在压缩过程中对视觉标记的依赖性问题。
- **原始摘要**: arXiv:2612.08889v2 Announce Type: replace Abstract: Multimodal large language models encode images into hundreds to thousands of visual tokens, and inference cost forces aggressive compression. Import...

### 51. CAFD: Concept-Aware DNN Fault Detection using VLMs
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.24008
- **AI 摘要**: 文章讨论了CAFD方法，这是一种基于学习的概念感知故障检测方法，用于深度神经网络。这种方法通过整合多种信息源来提高故障检测性能，同时保持实际效率。
- **原始摘要**: arXiv:2605.24008v2 Announce Type: replace-cross Abstract: Fault detection for Deep Neural Networks (DNNs) has received increasing attention in recent years. While more advanced hybrid approaches combi...

### 52. DISCERN: Identifiable Disease Evidence for Generalizable Medical Multimodal Learning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.23952
- **AI 摘要**: 该文章讨论了如何通过一个结构化因果模型来识别疾病证据，以解决多模态临床模型在不同群体间泛化的问题。
- **原始摘要**: arXiv:2610.23952v2 Announce Type: replace-cross Abstract: Multimodal clinical models can fail across cohorts because enrollment ties disease to background factors that shape every modality, so cross-m...

### 53. Accelerating GPT-5.6 Sol UltrafastAugust 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/accelerating-gpt-5-6-sol-ultrafast-with-openai
- **AI 摘要**: 文章摘要：关于加速GPT-5.6的介绍，发布时间为2026年8月13日。

### 54. Debugging Dead MoE Models: A Step-by-Step GuideJuly 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-debug
- **AI 摘要**: 本文提供了一个步骤指南来调试失效的Mixture of Experts（MoE）模型。

### 55. Getting the most out of GPT-5.6: Sol, Terra, and LunaJuly 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/getting-the-most-out-of-gpt-5-6-sol-terra-and-luna
- **AI 摘要**: 文章讨论了GPT-5.6的Sol、Terra和Luna模型，属于AI模型类别。

### 56. How to stop your autoresearch loop from cheatingMarch 19, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 19, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/how-to-stop-your-autoresearch-loop-from-cheating
- **AI 摘要**: 文章讨论了如何防止自动研究循环作弊的问题，与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济和时政等类别都不相关。

### 57. MoE at Scale: Making Sparse Models Fast on Real HardwareOctober 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-scale
- **AI 摘要**: 本文讨论了在大规模稀疏模型上实现快速运行的方法，适用于实际硬件。

### 58. MoE Math Demystified: What Does 8x7B Actually Mean?October 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-calculator
- **AI 摘要**: 本文探讨了MoE（门控专家）模型中8x7B参数规模的实际含义。

### 59. Introducing OpenAI GPT-5.3-Codex-Spark Powered by CerebrasFebruary 12, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 12, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/openai-codexspark
- **AI 摘要**: 文章介绍了OpenAI的GPT-5.3、Codex和Spark，这些技术由Cerebras公司提供支持。

### 60. Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11742
- **AI 摘要**: 本文提出了一种名为Reflex-Guard的低延迟安全防护机制，用于检测大型语言模型（LLMs）中的提示，以防止恶意内容。该机制结合了预处理、嵌入编码器和轻量级二元分类器。
- **原始摘要**: arXiv:2612.11742v1 Announce Type: new Abstract: Large Language Models (LLMs) deployed in real-world applications face prompts crafted to bypass their safety controls. Generative guardrails, such as LL...

### 61. Decision Models on Bengali: Accuracy, Calibration and Robustness to Romanization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11745
- **AI 摘要**: 该文章讨论了在孟加拉语任务中决策模型的准确性、校准和罗马化鲁棒性，使用了Dakshina数据集进行测试。
- **原始摘要**: arXiv:2612.11745v1 Announce Type: new Abstract: Decision models answer a typed question in one forward pass and return a probability for every option. I tested one hosted decision model, Jev, ten open...

### 62. Interpretable Specifications for Sequential Refinement of LLM Output
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11784
- **AI 摘要**: 文章讨论了如何通过Specification-Guided Output Refinement (SGOR)来改进大型语言模型在不同语言环境中的指令遵守情况，通过结构化的指令规范来指导输出的优化。
- **原始摘要**: arXiv:2612.11784v1 Announce Type: new Abstract: Cross-lingual deployment of large language models requires adapting task instructions across languages, potentially inducing instruction interpretation...

### 63. Coreference Signals in Pretrained Language Model Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11810
- **AI 摘要**: 文章讨论了预训练语言模型的注意力机制对核心指代的理解，通过实验验证了注意力机制在模型中的重要性。
- **原始摘要**: arXiv:2612.11810v1 Announce Type: new Abstract: Coreference can be read from frozen language models through pooled span representations or through attention between mentions. We ask whether attention...

### 64. Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11852
- **AI 摘要**: 该文章讨论了数学链式思维推理中的错误动态，采用AR(1)自回归框架量化了错误之间的依赖关系，发现错误具有自我激发性质。
- **原始摘要**: arXiv:2612.11852v1 Announce Type: new Abstract: Chain-of-thought (CoT) prompting treats each reasoning step as causally building on the last, yet the statistical structure of step-level errors remains...

### 65. BRIDGE: A Bias Register-Integrated Dataset for Generalized Evaluation of LLM Bias Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12091
- **AI 摘要**: 本文介绍了一种名为BRIDGE的数据集，用于评估大型语言模型在正式和非正式文本中的偏见检测能力，发现模型在正式文本中低估了有害偏见，在非正式文本中高估了无害内容。
- **原始摘要**: arXiv:2612.12091v1 Announce Type: new Abstract: Large Language Models (LLMs) are increasingly being used to identify discriminatory or harmful language in institutional settings, where text is often f...

### 66. LLM Capability Is Not a Scalar: Measuring the Shape of Reasoning-Model Behavior with Path Consistency and Sampling Fingerprints
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12138
- **AI 摘要**: 文章讨论了在衡量推理模型行为时，丢失的结构信息，并提出了两种测量工具来量化这种结构。
- **原始摘要**: arXiv:2612.12138v1 Announce Type: new Abstract: Reasoning models are compared almost entirely by a single accuracy number, typically Pass@1 on a benchmark. But this number is a lossy projection: it co...

### 67. Discourse Boundaries Shape Context Retrieval in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12193
- **AI 摘要**: 该文章讨论了语言模型在处理上下文检索时，标点符号和聊天模板分隔符对信息检索的影响。
- **原始摘要**: arXiv:2612.12193v1 Announce Type: new Abstract: How do discourse boundaries influence which information language models retrieve from context? We study punctuation and chat-template delimiters using c...

### 68. Label-Free Crosslingual Alignment for Visual Question Answering
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12195
- **AI 摘要**: 该文章讨论了视觉问答（VQA）任务中的跨语言差异，并提出了一种简单的干预措施Latent Image Alignment（LIA），以提高低资源语言的VQA准确性。
- **原始摘要**: arXiv:2612.12195v1 Announce Type: new Abstract: Vision-language models show crosslingual disparities on visual question answering (VQA) tasks, even when the model is allowed to reason in a high-resour...

### 69. Constraining Autoregressive Language Models to Attested Token Transitions with a Corpus-Built Graph
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12206
- **AI 摘要**: 该文章讨论了如何通过整合Token-Merged Graphs到自回归语言模型中，以确保生成的令牌符合已验证的大词组。
- **原始摘要**: arXiv:2612.12206v1 Announce Type: new Abstract: Finite-corpus language modeling offers an opportunity to make local generation constraints explicit rather than learn them entirely through model parame...

### 70. DGTune: Dynamic Hierarchical Gradient Aggregation for Multi-Dimensional Tutor Model Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12287
- **AI 摘要**: 本文提出了一种新的多维度导师模型优化方法DGTune，旨在同时优化多个教育维度。
- **原始摘要**: arXiv:2612.12287v1 Announce Type: new Abstract: Large language models are increasingly adapted to serve as tutor models that provide guidance to students. Existing tutor model training methods often o...

### 71. textGrain: Entropy-Calibrated Watermarking for Language Model Text
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12290
- **AI 摘要**: 本文介绍了一种新的文本水印方法textGrain，通过调整熵减少预算来平衡检测能力和生成多样性。
- **原始摘要**: arXiv:2612.12290v1 Announce Type: new Abstract: Text watermarking enables the detection of model-generated text by embedding a statistical signal during generation. A central challenge is to achieve r...

### 72. LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12385
- **AI 摘要**: 文章讨论了如何改进循环语言模型的推理能力，提出了LoopDistill框架来解决传统知识蒸馏方法在处理循环计算时存在的问题。
- **原始摘要**: arXiv:2612.12385v1 Announce Type: new Abstract: Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to r...

### 73. Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12407
- **AI 摘要**: 该文章讨论了大型语言模型在生成文本时使用概率和相关性作为判断依据的问题，提出了使用相关性测量来改进模型的论点强度。
- **原始摘要**: arXiv:2612.12407v1 Announce Type: new Abstract: Given an input $X$, a large language model (LLM) outputs the probability $P(Y \mid X)$ that an output $Y$ will follow. An LLM uses such probabilities to...

### 74. Does Bias Jump at the Modality Boundary in LLM-based ASR?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12426
- **AI 摘要**: 文章讨论了语言模型在语音识别中的表现不均问题，通过实验研究了语音编码器与语言模型之间的转换对差异的影响。
- **原始摘要**: arXiv:2612.12426v1 Announce Type: new Abstract: Speech recognition performs unevenly across speaker groups, but it is unclear how these disparities change when speech representations enter a language...

### 75. ReCAT: Recalibrating LLM Confidence on African-Language Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12449
- **AI 摘要**: 本文介绍了一种名为ReCAT的框架，用于调整大型语言模型在非洲语言任务中的置信度，该框架通过联合建模来提高置信度估计的准确性。
- **原始摘要**: arXiv:2612.12449v1 Announce Type: new Abstract: Large language models (LLMs) often exhibit high confidence in incorrect answers, highlighting the need for reliable confidence estimation, particularly...

### 76. E-CONAN for Textual Generative Models Evaluation, SAMER as a Case Study
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12570
- **AI 摘要**: 该文章讨论了用于文本生成模型评估的E-CONAN框架，特别是通过Textual Entailment任务来评估简化任务的语义一致性。文章提出了一种新的评估方法，旨在解决传统评估方法的局限性。
- **原始摘要**: arXiv:2612.12570v1 Announce Type: new Abstract: Text simplification is a generative AI task for rewriting a text into easier to understand text while keeping its overall meaning. On the other hand, Te...

### 77. Same Text, Different Bindings: Relational Memory in Contextualized KV States
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12618
- **AI 摘要**: 文章讨论了语言模型在删除原始对话后能否识别团队责任的问题，提出了一种保留原上下文状态并重新定位键的方法。
- **原始摘要**: arXiv:2612.12618v1 Announce Type: new Abstract: Two conversations can yield the same summary even when they assign a project to different teams. Can a language model still tell which team is responsib...

### 78. RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12649
- **AI 摘要**: 文章讨论了在对话立场检测任务中，如何通过结构化的思考链（CoT）提示和隐式推理来改进大型语言模型的性能。
- **原始摘要**: arXiv:2612.12649v1 Announce Type: new Abstract: Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through cont...

### 79. Who Translated the Buddha's Word? TripitakaBench: Attributing, Dating, and Classifying a Millennium of Chinese Sutras
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12664
- **AI 摘要**: 文章讨论了TripitakaBench项目，该项目用于评估中国佛教经文的翻译者、年代和分类。文章介绍了项目的详细内容和初步测试结果。
- **原始摘要**: arXiv:2612.12664v1 Announce Type: new Abstract: Chinese Buddhist scriptures preserve centuries of cross-cultural translation, but digitization alone does not provide a controlled basis for natural lan...

### 80. Do Empathy Rewards Reflect Real Users?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12758
- **AI 摘要**: 该文章讨论了情感支持语言模型在不同奖励模型下的表现，包括用户反馈奖励和模拟用户奖励。文章探讨了奖励模型是否能正确反映用户的反应。
- **原始摘要**: arXiv:2612.12758v1 Announce Type: new Abstract: Emotional-support language models are post-trained against counseling reward models, rubric judges, simulated users, and user-feedback rewards. Checks a...

### 81. LLM Sycophancy Follows Who Claims to Know, Not Who Is Judged to Know
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12830
- **AI 摘要**: 文章讨论了语言模型在用户声称知道答案时表现出谄媚行为的现象，以及这种行为与模型对用户可信度判断之间的关系。
- **原始摘要**: arXiv:2612.12830v1 Announce Type: new Abstract: Language models are often sycophantic, abandoning correct answers when the user asserts different ones. Accounts attribute this to failing to judge who...

### 82. Do AI Reviewers Converge? Diversity Collapse in Model-Generated Peer Review
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12922
- **AI 摘要**: 文章讨论了大型语言模型在学术评审中的使用可能导致评审意见趋同的问题，提出了一种减少这种影响的方法。
- **原始摘要**: arXiv:2612.12922v1 Announce Type: new Abstract: Large language models (LLMs) are increasingly used to generate or assist reviews. This raises the risk of generative monoculture, where models converge...

### 83. SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12945
- **AI 摘要**: 文章讨论了一种新的文本序列无学习框架SORU，它通过在激活空间中进行自适应解耦减法来减少指定训练数据对模型的影响，而不需要重新从头开始训练。
- **原始摘要**: arXiv:2612.12945v1 Announce Type: new Abstract: Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence unlea...

### 84. Explainable Hallucination Detection for Critical Token Identification Based on Log-probs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12952
- **AI 摘要**: 该文章讨论了如何使用生成时的对数概率特征来训练一个递归网络以识别大型语言模型输出中的幻觉，并通过SHAP和LIME方法获得实例级别的、词级别的解释性属性。
- **原始摘要**: arXiv:2612.12952v1 Announce Type: new Abstract: Hallucination scores for Large Language Model (LLM) outputs indicate whether a response is likely hallucinated, but do not explain why, i.e., a scalar s...

### 85. Sense-Based Annotation of Geographical Nouns in Ancient Greek and Latin: A Diachronic Study with LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13026
- **AI 摘要**: 该文章讨论了拉丁语和古希腊语中地理名词的词义消歧，使用了大型语言模型进行跨语言和历时性分析。
- **原始摘要**: arXiv:2612.13026v1 Announce Type: new Abstract: This paper investigates the lexicalisation of geographical nouns in Latin and Ancient Greek using a diachronic, multi-genre corpus (8th cent. BCE - 2nd...

### 86. Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13115
- **AI 摘要**: 该文章讨论了一种新的双尺度图学习框架，用于增强局部和全局知识之间的信息提取，通过引入神经微分方程来捕捉连续的位置动态。
- **原始摘要**: arXiv:2612.13115v1 Announce Type: new Abstract: Joint Information Extraction (IE) serves as a pivotal step in automated Knowledge Graph construction. Current joint IE methods focus on constructing dep...

### 87. From Supervision Scarcity to Scalable Practice: Structured LLM Feedback for Resistance-Aware Counselor Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13159
- **AI 摘要**: 文章讨论了一种通过专家共识和多模块框架来自动化生成结构化反馈的方法，用于训练心理治疗师以应对客户的抵抗行为。
- **原始摘要**: arXiv:2612.13159v1 Announce Type: new Abstract: Skillfully responding to client resistance is essential for psychotherapy, yet counselors rarely receive timely structured feedback because traditional...

### 88. Micro-Perturb: An Automated Perturbation-Based Framework for Evaluating LLMs on Table-Text Weakness Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13188
- **AI 摘要**: 文章讨论了一种基于引导扰动的框架，用于评估语言模型在检测科学论文中的表格文本弱点方面的性能。文章涉及人工智能模型的评估和测试。
- **原始摘要**: arXiv:2612.13188v1 Announce Type: new Abstract: Scholarly peer-reviewing is a critical but time-consuming task. Existing work has studied how language models can assist in the review process, with sci...

### 89. Evaluating Multilingual Sycophancy in Frontier Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13262
- **AI 摘要**: 该文章讨论了多语言谄媚基准测试，评估了前沿大语言模型在不同语言环境下的谄媚倾向。
- **原始摘要**: arXiv:2612.13262v1 Announce Type: new Abstract: Evaluations of frontier LLMs for sycophancy have largely been conducted in English, leaving users in other languages vulnerable to risks that remain unm...

### 90. Characterizing the Geometric and Temporal Organization of Emotion in Neural Representation Spaces
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13295
- **AI 摘要**: 文章讨论了语言模型中情绪的组织方式及其结构，通过对比不同目标的BERT、DistilBERT、MiniLM和RoBERTa模型，发现情绪信息可以通过线性解码获取，但不同目标下的模型结构存在差异。
- **原始摘要**: arXiv:2612.13295v1 Announce Type: new Abstract: Emotion is encoded in the internal representations of language models, yet how it is organized and what shapes its structure remain poorly understood. W...

### 91. Hyperbolic Embedding Layers for Language Modeling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13362
- **AI 摘要**: 该文章提出了一种使用双曲嵌入层的语言建模方法，通过Riemannian优化学习曲面空间的表示，并将输出投影到欧几里得空间，以适应标准的Transformer架构。实验表明，使用双曲嵌入的模型在定量和定性任务上均优于使用欧几里得嵌入的模型。
- **原始摘要**: arXiv:2612.13362v1 Announce Type: new Abstract: Recent advances in large-scale deep learning models have improved significantly the performance of language modeling in natural language processing. How...

### 92. Scaling Looped Language Models: Regularization and Efficiency in Depth
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13385
- **AI 摘要**: 本文介绍了如何通过在语言模型中引入循环机制来提升模型的参数效率和自调节能力，模型参数规模达到700亿。
- **原始摘要**: arXiv:2612.13385v1 Announce Type: new Abstract: Looped language models execute a block of layers more than once with shared weights, which adds computational depth without adding parameters. Controlle...

### 93. Watch Your Norms: On Test-Time Expert Reduction in Multilingual MoEs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13386
- **AI 摘要**: 该文章讨论了多语言混合专家模型在测试时间专家减少方法上的研究，特别是在100种语言和5个下游任务中的表现。
- **原始摘要**: arXiv:2612.13386v1 Announce Type: new Abstract: Test-time expert reduction (top-k reduction) is a popular way to cut inference cost in Mixture-of-Experts (MoE) language models, avoiding the expensive...

### 94. What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13402
- **AI 摘要**: 文章讨论了大型语言模型在金融数值问答中的投票、多代理讨论和廉价优先级级联的成本效益分析。
- **原始摘要**: arXiv:2612.13402v1 Announce Type: new Abstract: Voting, multi-agent discussion, and cheap-first cascades trade API cost for accuracy in large language model (LLM) applications. Prior comparisons count...

### 95. Synthetic Identities as Demographic Priors: Anchoring Digital Twins to Estimate Subgroup Opinion
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13424
- **AI 摘要**: 该文章讨论了如何使用语言模型结合人口统计回归来估计特定子群（如65岁及以上共和党人）的观点分布，与实际调查结果进行比较。文章提出了一种方法来提高估计的准确性。
- **原始摘要**: arXiv:2612.13424v1 Announce Type: new Abstract: Surveys serve a democratic purpose, letting the citizens express their opinion on a variety of topics, and giving a voice to minority groups that seldom...

### 96. DoZero: Tiny Portuguese Embedding Models Trained from Scratch
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13444
- **AI 摘要**: 该文章介绍了DoZero模型，这是一个从随机初始化开始训练的巴西葡萄牙语嵌入模型系列，参数规模分别为1.5M、7.5M和37.5M。
- **原始摘要**: arXiv:2612.13444v1 Announce Type: new Abstract: We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each...

### 97. The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13531
- **AI 摘要**: 本文讨论了块扩散语言模型带来的边界诅咒，即事实跨越两个块时导致的逆向诅咒问题。
- **原始摘要**: arXiv:2612.13531v1 Announce Type: new Abstract: Block diffusion language models enable KV caching and variable-length generation by replacing full-sequence bidirectional attention with fixed-size bloc...

### 98. W\"uNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13565
- **AI 摘要**: 本文介绍了WuNLP团队在COILD-INDIC-MT 2026竞赛中使用LoRA调优的LLM进行六对印度语言之间的直接翻译，获得了所有方向的最佳性能。
- **原始摘要**: arXiv:2612.13565v1 Announce Type: new Abstract: We present our submission to the COILD-INDIC-MT 2026 shared task, which focuses on direct translation across six pairs of Indian languages, facilitating...

### 99. Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13575
- **AI 摘要**: 本文介绍了一种新的N-gram PLE嵌入技术，该技术通过局部n-grams索引来提高大规模语言模型的可扩展性。
- **原始摘要**: arXiv:2612.13575v1 Announce Type: new Abstract: The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on. Structures that allow parameters to be off-lo...

### 100. Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13614
- **AI 摘要**: 本文介绍了一种名为Heimdal的模型，能够在文本中隐藏个人数据（PII），并在生成的回答中恢复真实数据，其在多个欧洲语言上的表现优于OpenAI的隐私过滤器和GLiNER2。
- **原始摘要**: arXiv:2612.13614v1 Announce Type: new Abstract: We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25...

### 101. EvoSCM: Scientific Belief Revision Through Causal Model Evolution and Experimentation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.01526
- **AI 摘要**: 该文章讨论了一种通过因果模型演化和实验来维护科学信念的框架EvoSCM，旨在解决现有LLM代理在科学推理和实验中的局限性。
- **原始摘要**: arXiv:2609.01526v3 Announce Type: cross Abstract: Scientific discovery depends on the ability to form hypotheses, test them through experiments, and revise them when evidence disagrees. Existing LLM a...

### 102. Trustworthy LLMs for Healthcare: Benchmarking Clinical Safety, Empathy, and Sycophancy
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11759
- **AI 摘要**: 该文章讨论了在医疗推荐系统中部署大型语言模型时，如何平衡临床精确性和患者中心的沟通，提出了一个安全控制的双支柱定量评估框架。
- **原始摘要**: arXiv:2612.11759v1 Announce Type: cross Abstract: Deploying Large Language Models in automated medical screening and recommendation systems requires balanc- ing clinical precision with empathetic, pat...

### 103. Remember, but Drop the Clocks: Training-Free Denoising Residuals for Multimodal Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11920
- **AI 摘要**: 该文章讨论了一种新的训练自由机制Denoising Residuals，用于多模态扩散语言模型，该机制在推理过程中保留模型计算的结果，并在步骤之间丢弃计算。
- **原始摘要**: arXiv:2612.11920v1 Announce Type: cross Abstract: Diffusion language models are emerging as a compelling alternative to autoregressive models, and their multimodal variants now address visual understa...

### 104. Towards Scalable Speech Quality Assessment with Natural Language Reasoning and Descriptions
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12166
- **AI 摘要**: 该文章讨论了一种新的自动数据集构建框架，用于提高自然语言描述的语音质量评估的可扩展性。
- **原始摘要**: arXiv:2612.12166v1 Announce Type: cross Abstract: Descriptive speech quality assessment (SQA) bridges numerical ratings with natural-language reasoning but is severely constrained by the cost of human...

### 105. Recoverable Context Compression for Long-Horizon LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12493
- **AI 摘要**: 该文章讨论了一种名为Context Bookmarking（CB）的训练自由框架，用于解决长周期语言模型代理在累积大量消息历史时遇到的上下文窗口限制问题。
- **原始摘要**: arXiv:2612.12493v1 Announce Type: cross Abstract: Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows. Compression-based methods manage this growth by shrinking...

### 106. Adaptive Contextual Calibration for Demonstration Shortcuts in In-Context Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12704
- **AI 摘要**: 文章讨论了在In-Context Learning中使用适应性上下文校准的方法，以减少语言模型对上下文变化的敏感性，提高预测的可靠性和信心。
- **原始摘要**: arXiv:2612.12704v1 Announce Type: cross Abstract: The emergence of In-Context Learning (ICL) has enabled Large Language Models (LLMs) to fully exploit their few-shot reasoning capabilities. However, I...

### 107. LEAP: Label-Efficient Evidence-Augmented Prompting for Annotation-Scarce Large-Label-Space In-Context Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12709
- **AI 摘要**: 本文提出了一种新的方法LEAP，用于解决大规模标签空间中的少量标注数据问题，通过两阶段的语义推理来改进语言模型的性能。
- **原始摘要**: arXiv:2612.12709v1 Announce Type: cross Abstract: Large language models (LLMs) have shown strong in-context learning (ICL) abilities, but their performance remains limited in annotation-scarce classif...

### 108. TopoLearner: Topological Continual Learning for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12846
- **AI 摘要**: 文章讨论了TopoLearner框架，用于大型语言模型的持续学习，通过结构变化的注意力投影矩阵来指导适应过程。
- **原始摘要**: arXiv:2612.12846v1 Announce Type: cross Abstract: Continual fine-tuning requires large language models to acquire new tasks while limiting catastrophic forgetting and training cost. Existing parameter...

### 109. Poisson-Kernel Attention Initialization for Sparse MoE Pretraining
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12933
- **AI 摘要**: 该文章讨论了Sparse MoE预训练中专家稀疏性增加导致专家停止更新的问题，并提出了一种基于Poisson核的多尺度注意力初始化方法来解决这一问题。
- **原始摘要**: arXiv:2612.12933v1 Announce Type: cross Abstract: Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop...

### 110. Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12957
- **AI 摘要**: 该文章介绍了一种新的自动化框架QScientist，用于发现专为特定部署优化的量化方案，以减少LLM推理的内存、带宽和计算需求。
- **原始摘要**: arXiv:2612.12957v1 Announce Type: cross Abstract: Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Ty...

### 111. ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12987
- **AI 摘要**: 该文章讨论了ForeAct方法，通过在自回归语言模型代理的训练中引入未来动作预测，解决了行动近视问题。
- **原始摘要**: arXiv:2612.12987v1 Announce Type: cross Abstract: Autoregressive LLM agents decode one action at a time, yet their next-token objective never asks the representation to encode whether future actions r...

### 112. How Predictable Is Expert Routing in MoE Models?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13265
- **AI 摘要**: 该文章讨论了混合专家模型中路由预测的问题，分析了未来计算是否已经被过去决定。
- **原始摘要**: arXiv:2612.13265v1 Announce Type: cross Abstract: Mixture-of-Experts (MoE) models have pushed the frontier of open language models by scaling parameters without scaling per-token compute. Many parts o...

### 113. Why Edits Erase Untouched Facts: Capacity Separation in Delta-Rule Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13272
- **AI 摘要**: 文章讨论了现代线性序列模型如何通过delta规则写入固定大小的矩阵内存中存储和覆盖关键值关联，指出反复编辑一个事实集会抹去未被修改的事实。
- **原始摘要**: arXiv:2612.13272v1 Announce Type: cross Abstract: Modern linear sequence models store and overwrite key-value associations in a fixed-size matrix memory via delta-rule writes. Tying erasure to writing...

### 114. OfficeRL: Training Office-Editing Agents via Verified Task Synthesis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13448
- **AI 摘要**: 文章讨论了如何使用验证奖励的强化学习训练Office编辑代理，这是首次针对Word、Excel和PowerPoint的公开RL环境。
- **原始摘要**: arXiv:2612.13448v1 Announce Type: cross Abstract: Large language model (LLM) agents show promise for improving productivity in knowledge work, where editing documents, spreadsheets, and presentations...

### 115. Not All Audio Counts: Diagnosing and Mitigating the Speech-Nonspeech Gap in Large Audio-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13543
- **AI 摘要**: 本文研究了大型音频-语言模型中语音和非语音音频的利用不均问题，发现非语音信息在编码后仍可解码，但在语言模型处理过程中遇到瓶颈。
- **原始摘要**: arXiv:2612.13543v1 Announce Type: cross Abstract: This paper investigates the uneven utilization of speech and nonspeech (sound and music) audio in large audio-language models (LALMs). Existing studie...

### 116. Training Language Models to Orchestrate Their Own Exploration
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13552
- **AI 摘要**: 文章讨论了大型语言模型在探索新方向时遇到的问题，并提出了使用多agent来解决这一问题的方法。
- **原始摘要**: arXiv:2612.13552v1 Announce Type: cross Abstract: LLMs have become increasingly capable of solving difficult problems, with much of this progress driven by scaling test-time compute through chain-of-t...

### 117. A standardized schema for automated meta-analysis of white-matter tracts literature
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13658
- **AI 摘要**: 该文章讨论了一种基于schema的框架，用于自动化提取白质纤维文献信息，提高白质纤维的F1得分。
- **原始摘要**: arXiv:2612.13658v1 Announce Type: cross Abstract: Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and...

### 118. Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13673
- **AI 摘要**: 该文章讨论了如何使用大型语言模型来评估AI在谈判和说服中的行为，以及这些行为是否反映了最终决策。
- **原始摘要**: arXiv:2612.13673v1 Announce Type: cross Abstract: AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how suc...

### 119. PORTool: Importance-Aware Policy Optimization with Rewarded Tree for Multi-Tool-Integrated Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.26020
- **AI 摘要**: PORTool算法通过引入奖励树结构，解决了多工具集成推理中的信用分配模糊问题，提高了工具使用决策的准确性。
- **原始摘要**: arXiv:2510.26020v3 Announce Type: replace Abstract: Multi-tool-integrated reasoning enables LLM-empowered tool-use agents to solve complex tasks by interleaving natural-language reasoning with calls t...

### 120. LLM-based Embeddings: Attention Values Encode Sentence Semantics Better Than Hidden States
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.01572
- **AI 摘要**: 该文章讨论了使用大型语言模型（LLM）的嵌入方法，指出注意力值比隐藏状态更能捕捉句子语义。文章提出了一种名为Value Aggregation（VA）的方法。
- **原始摘要**: arXiv:2602.01572v3 Announce Type: replace Abstract: Sentence representations are foundational to many Natural Language Processing (NLP) applications. While recent methods leverage Large Language Model...

### 121. Beyond Relative Difficulty: Absolute Difficulty Estimation for Efficient Adaptive Self-Consistency
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.09438
- **AI 摘要**: 文章讨论了一种新的自我一致性方法ACTSC，用于减少推理成本并提高难度估计的准确性。
- **原始摘要**: arXiv:2602.09438v2 Announce Type: replace Abstract: Self-Consistency (SC) improves LLM reasoning performance by sampling multiple reasoning paths and selecting the final answer via majority voting, bu...

### 122. Recall Before You Rank: Similarity-Guided Top-$K$ Reuse for Efficient Long-Context Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.27692
- **AI 摘要**: 该文章讨论了一种名为ReTopK的方法，用于加速动态Top-K注意力，该方法通过重用历史检索决策来减少选择器成本，适用于长上下文解码。
- **原始摘要**: arXiv:2607.27692v2 Announce Type: replace Abstract: Top-$K$ sparse attention reduces the cost of Softmax and value aggregation by attending to only a small subset of key--value (KV) entries. However,...

### 123. Not the Dimension, the Norm: What Matters in Gradient-Free Weight Perturbation of Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.01624
- **AI 摘要**: 文章讨论了在无梯度权重扰动的语言模型适应方法，该方法仅扰动少量权重而不是全部权重。文章分析了扰动维度、扰动空间和扰动范数对模型性能的影响。
- **原始摘要**: arXiv:2608.01624v2 Announce Type: replace Abstract: Adapting a language model to a task no longer requires training all of its weights, and a line of parameter-efficient methods has driven the trainab...

### 124. The Personalization Mirage: How LLMs Fabricate User Profiles, and Why Self-Monitoring Misleads
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.04570
- **AI 摘要**: 该文章讨论了大型语言模型在生成用户属性时可能存在的过度推理问题，并提出了一个基准测试来评估模型的这种行为。
- **原始摘要**: arXiv:2608.04570v2 Announce Type: replace Abstract: Personalized LLMs use memory to tailor their responses, but the user attributes they generate may go beyond the evidence. We study this behavior as...

### 125. FutureBridge: Token Selection Beyond Local Preference in Collaborative Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.06819
- **AI 摘要**: FutureBridge方法通过评估候选token对未来推理的支持度来改进协作解码，避免依赖LLM的局部偏好。
- **原始摘要**: arXiv:2608.06819v2 Announce Type: replace Abstract: Token-level collaboration allows a large language model (LLM) to assist a small language model (SLM) when their predictions diverge. Existing method...

### 126. Inspicio: Open-Vocabulary, LLM-Based Sense Retrieval for Historical Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.00998
- **AI 摘要**: 文章讨论了Inspicio，一种无需源语言词典和映射的开放词汇检索管道，用于历史语言和资源有限语言的词义辨析。
- **原始摘要**: arXiv:2609.00998v2 Announce Type: replace Abstract: Word Sense Disambiguation has advanced rapidly for English and a handful of well-resourced modern languages, but it continues to assume the existenc...

### 127. Toward a Graded Measure of Belief Stability in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.34158
- **AI 摘要**: 该文章讨论了大型语言模型信念稳定性的度量方法，提出了相对的信念稳定性概念，用于评估模型在面对不同数据集时信念的稳定性。
- **原始摘要**: arXiv:2609.34158v2 Announce Type: replace Abstract: Large language models (LLMs) increasingly mediate how people access and reason with information, yet factual reliability is usually evaluated one ju...

### 128. Agreement Is Not Validity: Cross-Model LLM Consensus in Diagnosing Student Failure Modes in K-12 Math Tutoring Dialogue
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.08703
- **AI 摘要**: 文章讨论了大型语言模型在数学辅导对话中对学生错误分类的准确性和一致性，与人类判断相比，模型间的分类一致性更高。
- **原始摘要**: arXiv:2610.08703v2 Announce Type: replace Abstract: In K-12 mathematics tutoring, student-tutor dialogue provides rich evidence of learners' problem-solving processes and sources of difficulty. Learni...

### 129. A Step in the Right Place: Understanding and Optimizing Timestep Placement in Continuous Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.15527
- **AI 摘要**: 该文章讨论了连续扩散语言模型中时间步放置的影响，提出了一种改进生成质量的算法StepTune。
- **原始摘要**: arXiv:2610.15527v2 Announce Type: replace Abstract: Continuous diffusion language models represent an emerging paradigm for language modeling. They generate text in parallel by iteratively refining co...

### 130. Are We Really Measuring Forgetting? Pitfalls in Evaluating Machine Unlearning for Multimodal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.19613
- **AI 摘要**: 文章讨论了在评估多模态大型语言模型的机器遗忘时存在的问题，并提出了一种新的基准测试方法GEMMU。
- **原始摘要**: arXiv:2610.19613v3 Announce Type: replace Abstract: As machine unlearning for multimodal large language models (MLLMs) rapidly advances, rigorous evaluation of its effectiveness becomes increasingly i...

### 131. LLMs Exposed: Innovation, Reproducibility, and Transparency in Technical Reports
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.20003
- **AI 摘要**: 文章讨论了2020年至2026年间大型语言模型技术报告中的创新、可重复性和透明度。文章分析了模型架构和训练方法的创新点。
- **原始摘要**: arXiv:2611.20003v2 Announce Type: replace Abstract: In 2025 alone, 48 new language-model architectures were added to the Hugging Face transformers library, and many came with a technical report that p...

### 132. Training decision models for simulating human respondents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.31613
- **AI 摘要**: 研究人员使用大型语言模型作为行为实验中的合成受访者，但现成模型会导致下游推断偏差。本文研究了决策模型，通过条件最大似然训练历史选择微数据，即使是最小的选择训练模型也能显著降低错误。
- **原始摘要**: arXiv:2611.31613v2 Announce Type: replace Abstract: Researchers increasingly use large language models (LLMs) as synthetic respondents in behavioral experiments, yet off-the-shelf models severely bias...

### 133. Representations for Calibrating Uncertainty
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2502.20167
- **AI 摘要**: 文章讨论了SDM估计器在Transformer语言模型中的应用，这些模型具有循环结构。文章指出，SDM估计器在这些模型中的表现与非循环解码器模型相似，适用于构建稳健且可解释的不确定性估计。
- **原始摘要**: arXiv:2502.20167v4 Announce Type: replace-cross Abstract: We present evidence that the calibration behavior of Similarity-Distance-Magnitude (SDM) estimators, which model the geometry of the feature-r...

### 134. Projected Compression: Trainable Projection for Efficient Transformer Compression
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2506.22255
- **AI 摘要**: 文章主要介绍了一种名为Projected Compression的模型压缩技术，该技术通过利用投影模块来减少模型权重，从而提高模型的效率。
- **原始摘要**: arXiv:2506.22255v2 Announce Type: replace-cross Abstract: While recent large language models achieve impressive performance, their computational cost remains prohibitive. Moreover, model sizes are exp...

### 135. Reinforce-Ada: An Adaptive Sampling Framework under Non-linear RL Objectives
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.04996
- **AI 摘要**: 该文章讨论了在大规模语言模型推理中遇到的信号崩溃问题，并提出了一种基于适应性采样的强化学习框架Reinforce-Ada来解决这一问题。
- **原始摘要**: arXiv:2510.04996v4 Announce Type: replace-cross Abstract: Reinforcement learning for large language model reasoning often suffers from signal collapse: under uniform small-group sampling, difficult pr...

### 136. Revising the NIST Taxonomy of Defenses Against Prompt Injection and Jailbreaking: A Systematic Review
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.22240
- **AI 摘要**: 该文章涉及NIST关于对抗式机器学习的报告，旨在系统性地回顾和修订关于对抗式注入攻击和越狱防御的研究，属于AI模型类别。
- **原始摘要**: arXiv:2601.22240v2 Announce Type: replace-cross Abstract: While generative artificial intelligence and large language models (LLMs) are advancing rapidly, their widespread adoption raises significant...

### 137. HintMR: Eliciting Stronger Mathematical Reasoning in Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.12229
- **AI 摘要**: 本文介绍了一种名为HintMR的模型，旨在帮助小语言模型在数学推理中取得更强的表现，通过提供局部指导来引导模型沿着正确的推理路径。
- **原始摘要**: arXiv:2604.12229v2 Announce Type: replace-cross Abstract: Small language models (SLMs) often struggle with complex mathematical reasoning, where early errors can compound over long reasoning trajector...

### 138. Black-Box Inference of LLM Architectural Properties with Restrictive API Access
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.01313
- **AI 摘要**: 该文章讨论了如何利用受限的API访问来恢复大型语言模型的架构细节，包括隐藏维度、深度和参数数量。文章提出了一个名为NightVision的攻击。
- **原始摘要**: arXiv:2607.01313v2 Announce Type: replace-cross Abstract: In practice, most commercial LLM providers do not publicly release details of underlying LLM architectures. However, prior work has shown that...

### 139. Toward Plasticity-Preserving KL Regularization for Capability Retention in LLM Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.01743
- **AI 摘要**: 本文提出了一种新的KL正则化方法CoKL，旨在在保持现有能力的同时最小化对新任务学习的干扰。
- **原始摘要**: arXiv:2608.01743v2 Announce Type: replace-cross Abstract: Reinforcement learning (RL) has become a central paradigm for large language model (LLM) post-training, but optimization toward new objectives...

### 140. Harmful Content Is Not Enough: Continuation Framing Moderates In-Context Emergent Misalignment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.08212
- **AI 摘要**: 文章讨论了如何通过不同的提示方式来减少语言模型在处理不良建议时的意外对齐问题，提示方式包括示范、参考文档、前助手回复和工具输出。
- **原始摘要**: arXiv:2608.08212v3 Announce Type: replace-cross Abstract: Showing a language model just a few examples of bad advice can trigger emergent misalignment (EM), causing it to give harmful or extreme answe...

### 141. Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.06379
- **AI 摘要**: 文章讨论了机器学习模型解释性的四个层次：识别、行为、决策和预测。当前的解释工具主要关注识别和浅层事实回忆。
- **原始摘要**: arXiv:2612.06379v2 Announce Type: replace-cross Abstract: We propose four compositional levels of intelligence as a framework for interpreting machine learning models: Recognition, Behavior, Decision,...

### 142. Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11820
- **AI 摘要**: 该文章讨论了一种名为CRDO-AC的模型，用于在大型语言模型提出行动时，决定是否释放当前意图、请求修订或升级到次级模型。文章比较了CRDO-AC与软演员-批评者(SAC)模型的效果。
- **原始摘要**: arXiv:2612.11820v1 Announce Type: new Abstract: When a large language model proposes any action, a supervisor can decide either to release its current intention, request a revision, or escalate the ac...

### 143. Infant Cry Detection In Noisy Environment Using Blueprint Separable Convolutions and Time-Frequency Recurrent Neural Network
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2025年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2508.19308
- **AI 摘要**: 该文章讨论了一种用于婴儿哭声检测的方法，使用了蓝本分离卷积和时间频率递归神经网络来减少计算复杂度和降噪。文章提出了一个多层次卷积递归神经网络框架，增强了空间注意力机制和对比感知通道注意力模块，以从输入...
- **原始摘要**: arXiv:2508.19308v1 Announce Type: cross Abstract: Infant cry detection is a crucial component of baby care system. In this paper, we propose a lightweight and robust method for infant cry detection. T...

### 144. Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.02142
- **AI 摘要**: 该文章讨论了如何通过调整奖励机制来改善文本到图像流模型的多样性问题，提出了在采样路径中延迟激活的方法。
- **原始摘要**: arXiv:2612.02142v1 Announce Type: cross Abstract: Online reinforcement learning (RL) has become a standard way to align text-to-image flow models with human preferences, but it erodes a property users...

### 145. STP: A Parameter-level Sharing CFD Surrogate Model for Steady and Transient Tasks
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11738
- **AI 摘要**: 本文提出了一种新的CFD代理模型STP，能够在参数层面共享学习，用于处理稳态和瞬态任务。
- **原始摘要**: arXiv:2612.11738v1 Announce Type: cross Abstract: Fluid dynamics surrogate models based on deep learning have developed rapidly, but current works focus solely on single task, either predicting steady...

### 146. Partial backpropagation for efficient neural network training and adaptation
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11777
- **AI 摘要**: 该文章讨论了在卷积神经网络（CNN）和视觉转换器（ViT）训练和适应过程中，通过部分反向传播减少计算的方法。文章分析了更新调度、优化器状态处理和执行条件对这种策略的影响。
- **原始摘要**: arXiv:2612.11777v1 Announce Type: cross Abstract: Omitting gradients from early network layers can reduce computation, but the resulting time savings depend on how omitted updates affect learning. We...

### 147. ECO: Evidence-Centric Optimization for Robust Reasoning under Joint Audio-Visual Corruption
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11808
- **AI 摘要**: 文章讨论了音频和视频联合被污染时，大型语言模型的鲁棒推理问题，提出了一种基于证据的优化框架ECO。
- **原始摘要**: arXiv:2612.11808v1 Announce Type: cross Abstract: Audio-visual large language models remain vulnerable when audio and video are jointly corrupted. We find that these failures lie less in the model's r...

### 148. A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11873
- **AI 摘要**: 本文概述了期望最大化方法在深度强化学习中的政策优化中的应用，包括连续控制、机器人学、离线强化学习等领域。
- **原始摘要**: arXiv:2612.11873v1 Announce Type: cross Abstract: Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stabilit...

### 149. A Survey on Temporal Knowledge Graph Completion: Taxonomy, Progress, and Prospects
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2023年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2308.02457
- **AI 摘要**: 文章讨论了时间知识图谱完成的方法和进展，涉及插值和外推技术。
- **原始摘要**: arXiv:2308.02457v2 Announce Type: replace Abstract: Temporal Knowledge Graphs (TKGs) encode time-stamped facts but suffer from incompleteness and temporal sparsity, motivating Temporal Knowledge Graph...

### 150. SCALECUA: Scaling Computer Use Agents with Verifiable Task Synthesis and Efficient Online RL
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.11185
- **AI 摘要**: 文章讨论了通过可验证任务合成和高效在线强化学习来扩展计算机使用代理能力的方法，涉及机器学习和自动化流程。
- **原始摘要**: arXiv:2607.11185v2 Announce Type: replace Abstract: Computer use agents (CUAs) are emerging as a powerful interface for automating complex digital workflows through visual perception and GUI execution...

### 151. OBPFR: Outcome-Balanced PPO and Policy-Induced Flow Rectification for Flow-Based VLA Policies
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.22878
- **AI 摘要**: 文章讨论了一种新的强化学习方法OBPFR，用于优化基于流的视觉语言行动政策。这种方法结合了Outcome-Balanced Proximal Policy Optimization和政策诱导流修正。
- **原始摘要**: arXiv:2611.22878v2 Announce Type: replace Abstract: Reinforcement learning (RL) refines flow-based vision-language-action (VLA) policies by optimizing expected task return through environment interact...

### 152. Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.32884
- **AI 摘要**: 文章讨论了在强化学习中引入可验证信念的方法，使得智能体在有足够证据时才做出决策。
- **原始摘要**: arXiv:2611.32884v2 Announce Type: replace Abstract: AI agents on long-horizon tasks tend to commit to an answer before they have enough evidence, a behaviour often called laziness. They commit after a...

### 153. Bridging Optimism and Pessimism via Optimization: A Unified Framework for Online and Offline RL
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2023年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2305.18258
- **AI 摘要**: 该文章讨论了统一的框架，用于解决强化学习中的数据覆盖问题，该框架结合了在线和离线强化学习中的乐观和悲观策略。
- **原始摘要**: arXiv:2305.18258v3 Announce Type: replace-cross Abstract: A central challenge in reinforcement learning (RL) is data coverage. In online RL, exploration is crucial for collecting informative data, whi...

### 154. A Dataset-Centric Survey of Video Understanding: Benchmark Characteristics, Architectural Evolution, and Future Directions
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2509.09151
- **AI 摘要**: 该文章讨论了视频理解领域中基准数据集的特性、架构演变以及未来发展方向，提供了一种以数据集为中心的视角。
- **原始摘要**: arXiv:2509.09151v3 Announce Type: replace-cross Abstract: Video understanding has evolved rapidly over the past two decades, accompanied by increasingly diverse benchmarks, advances in learning paradi...

### 155. Semantics-Aware Generative Latent Data Augmentation for Zero-shot Speech Emotion Recognition
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.02841
- **AI 摘要**: 该文章讨论了一种新的数据增强方法GeLDA，用于解决低资源语言中的语音情感识别问题。
- **原始摘要**: arXiv:2602.02841v3 Announce Type: replace-cross Abstract: Despite recent advances in speech foundation models (SFMs), speech emotion recognition (SER) still struggles in low-resource languages where l...

### 156. A Diffusion-Contrastive Graph Neural Network with Virtual Nodes for Wind Nowcasting in Unmonitored Locations
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.10328
- **AI 摘要**: 该文章介绍了一种基于虚拟节点的扩散对比图神经网络，用于在未监测位置进行风预测。
- **原始摘要**: arXiv:2604.10328v2 Announce Type: replace-cross Abstract: Accurate weather nowcasting remains one of the central challenges in atmospheric science, with critical implications for climate resilience, e...

### 157. A mathematical theory of balancing relational generalization and memorization
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.22972
- **AI 摘要**: 文章讨论了学习规则和例外之间的平衡问题，提出了一个新任务来测试神经网络学习的特性。
- **原始摘要**: arXiv:2605.22972v2 Announce Type: replace-cross Abstract: Humans, animals, and modern machine learning models exhibit impressive abilities to learn complex behaviors and generalize these behaviors to...

### 158. ALER-TI: Aligned Latent Embedding Retrieval for Time Series Imputation
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.07640
- **AI 摘要**: 本文提出了一种新的框架ALER-TI，用于时间序列的缺失值填补，该框架通过增强局部上下文来提高缺失值填补的准确性。
- **原始摘要**: arXiv:2607.07640v2 Announce Type: replace-cross Abstract: Deep learning has significantly advanced time series imputation, yet most existing architectures primarily rely on localized temporal context...

### 159. PartMat: Material-Aware 3D Part Decomposition with a Single Global Latent
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.01825
- **AI 摘要**: 该文章讨论了一种新的3D部分分解方法PartMat，它能够通过单一全局潜在表示来处理多部分几何形状，同时遵循材料边界。这解决了现有方法在功能语义和实际3D应用中的材料边界方面存在的问题。
- **原始摘要**: arXiv:2608.01825v2 Announce Type: replace-cross Abstract: Part-level 3D generation has recently attracted increasing attention for producing structured and editable 3D assets. However, existing method...

### 160. Freeze, Don't Clone: Fine-Tuning with Expressive Policies Without Retaining Offline Data
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.36247
- **AI 摘要**: 该文章讨论了在离线数据消失的情况下，如何通过表达性强的策略进行细调，避免了行为克隆带来的问题。
- **原始摘要**: arXiv:2610.36247v2 Announce Type: replace-cross Abstract: Offline-to-online reinforcement learning uses offline pretraining to accelerate subsequent online learning. While many methods assume the offl...

### 161. A Theoretical Perspective on Denoising Diffusion Probabilistic Models: The Denoising Process as an Exact Reverse-Time Diffusion
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.39256
- **AI 摘要**: 本文研究了扩散模型在生成模型中的成功，以及其离散时间去噪过程的理论基础尚不完全清晰。文章提出了一种新的理论视角，即去噪过程与连续时间反向SDE的离散时间正向扩散过程之间的精确性。
- **原始摘要**: arXiv:2611.39256v2 Announce Type: replace-cross Abstract: Diffusion models have achieved remarkable success in formulating generative models, yet the theoretical foundations of their discrete-time den...

### 162. Logic Gate Graph Neural Networks with Exact Count-Preserving Rules
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.02147
- **AI 摘要**: 文章讨论了一种新的逻辑门图神经网络(LGGNN)，该网络在训练和推理过程中使用离散逻辑门，能够在多个图分类数据集上优于现有的自解释图神经网络。
- **原始摘要**: arXiv:2612.02147v2 Announce Type: replace-cross Abstract: Many Graph Neural Network (GNN) explainers select influential subgraphs for local predictions, but do not show which patterns the GNN uses acr...

### 163. GAL: Global-Anchored Learning for Memory-Free Continual Domain Shift Learning
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.10480
- **AI 摘要**: 本文提出了一种名为Global-Anchored Learning（GAL）的方法，用于解决在无法保留或共享目标域数据的动态环境中，深度学习模型难以从不断变化的无标签目标域中学习的问题。
- **原始摘要**: arXiv:2612.10480v2 Announce Type: replace-cross Abstract: Deep learning models deployed in dynamic environments often face a challenge of acquiring knowledge from data in continually shifting unlabele...

### 164. Generalized Decision Rules for Short- and Long-Term Storage Management in Power Systems
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2024年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2405.14973
- **AI 摘要**: 该文章讨论了用于电力系统短期和长期存储管理的通用决策规则，涉及非凸调度问题的解决方法。
- **原始摘要**: arXiv:2405.14973v3 Announce Type: replace Abstract: Energy storage, central to renewable integration, poses a multistage stochastic problem typically solved by stochastic dual dynamic programming (SDD...

### 165. A group-theoretic framework for machine learning in hyperbolic spaces
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2501.06934
- **AI 摘要**: 该文章讨论了将数据嵌入双曲空间的方法，以减少维度并提高机器学习算法的效率。文章提出了一种结合群论和仿射几何的方法来增强双曲ML的数学基础。
- **原始摘要**: arXiv:2501.06934v2 Announce Type: replace Abstract: Embedding the data in hyperbolic spaces can preserve complex relationships in very few dimensions, thus enabling compact models and improving effici...

### 166. Is your batch size the problem? Revisiting the Adam-SGD gap in language modeling
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2506.12543
- **AI 摘要**: 文章讨论了Adam优化器在语言模型训练中的表现优于SGD的现象，并通过实验研究了影响这种现象的因素。
- **原始摘要**: arXiv:2506.12543v2 Announce Type: replace Abstract: Adam is often observed to significantly outperform Stochastic Gradient Descent~(SGD) on Transformer-based language models, a phenomenon that has puz...

### 167. BiFlowGNN: Amortized Inverse Reasoning for Dissipative Fluid Dynamics
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2509.22207
- **AI 摘要**: 文章讨论了BiFlowGNN模型在不可逆流体动力学中的应用，该模型通过统一的图基模拟器实现了高效的向前模拟和向后祖先推断。
- **原始摘要**: arXiv:2509.22207v2 Announce Type: replace Abstract: Dissipative fluid dynamics are intrinsically irreversible: fine-scale structures and kinetic energy are progressively lost during forward evolution,...

### 168. DT-PBO: an Interpretable Tree-based Surrogate Model for Preferential Bayesian Optimization
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.14263
- **AI 摘要**: 该文章讨论了一种新的树基代理模型DT-PBO，用于偏好贝叶斯优化，该模型在保持解释性的同时捕捉偏好不确定性。
- **原始摘要**: arXiv:2512.14263v3 Announce Type: replace Abstract: Preferential Bayesian Optimization (PBO) aims to find a decision-maker's most preferred solution in as few pairwise comparisons as possible. Existin...

### 169. Decentralized Autoregressive Generation
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.03184
- **AI 摘要**: 该文章讨论了去中心化自回归生成的理论基础，并证明了其与集中式训练目标的等价性。
- **原始摘要**: arXiv:2601.03184v4 Announce Type: replace Abstract: The decentralization of autoregressive generation has attracted considerable attention in recent years as a solution to scaling bottlenecks. However...

### 170. Not All Code Is Equal: A Data-Centric Study of Code Complexity and LLM Reasoning
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.21894
- **AI 摘要**: 文章讨论了代码复杂性对大型语言模型推理能力的影响，研究了控制流和组合结构对模型在微调过程中内化多步推理的作用。
- **原始摘要**: arXiv:2601.21894v2 Announce Type: replace Abstract: Large Language Models (LLMs) increasingly exhibit strong reasoning abilities, often attributed to their capacity to generate chain-of-thought-style...

### 171. LEVDA: Latent Ensemble Variational Data Assimilation via Differentiable Dynamics
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.19406
- **AI 摘要**: 文章讨论了一种新的数据同化方法LEVDA，该方法利用了预训练的不同步神经动力学代理在低维潜空间中的工作原理，以减少计算负担。
- **原始摘要**: arXiv:2602.19406v2 Announce Type: replace Abstract: Long-range geophysical forecasts are fundamentally limited by chaotic dynamics and numerical errors. While data assimilation can mitigate these issu...

### 172. VertAX: a differentiable vertex model for learning epithelial tissue mechanics
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.06896
- **AI 摘要**: 该文章讨论了一种新的可微顶点模型VertAX，用于学习上皮组织力学。文章介绍了如何通过顶点模型进行参数推断和逆向设计。
- **原始摘要**: arXiv:2604.06896v2 Announce Type: replace Abstract: Epithelial tissues reshape through local mechanical interactions among cells, a process well captured by vertex models. However, their many paramete...

### 173. Beyond Importance Sampling: Rejection Policy Optimization
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.14895
- **AI 摘要**: 本文研究了基于拒绝策略优化的替代方法，该方法使用接受门来替代重要性比，以减少极端比值样本的梯度贡献。
- **原始摘要**: arXiv:2604.14895v2 Announce Type: replace Abstract: Policy optimizers that reuse each batch of rollouts for several epochs weight every sample by the importance ratio $r_\theta=\pi_\theta/\pi_\text{ol...

### 174. Tessellations of Semi-Discrete Flow Matching
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.07513
- **AI 摘要**: 文章讨论了半离散流匹配在生成建模中的应用，涉及流匹配的理论设置和几何特性。
- **原始摘要**: arXiv:2605.07513v2 Announce Type: replace Abstract: We study Flow Matching in a semi-discrete setting where a Gaussian source is transported toward a discrete target supported on finitely many points....

### 175. The two clocks and the innovation window: When and how generative models learn rules
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.10019
- **AI 摘要**: 文章讨论了生成模型在有限数据集上的学习过程中遇到的规则有效性与记忆时间的矛盾，以及这两个时间尺度如何受规则复杂度、模型容量和数据集大小的影响。
- **原始摘要**: arXiv:2605.10019v2 Announce Type: replace Abstract: Generative models trained on finite data face a fundamental tension: their score-matching or next-token objective converges to the empirical trainin...

### 176. Augmented Lagrangian Method for Last-Iterate Convergence for Constrained MDPs
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.11694
- **AI 摘要**: 该文章讨论了用于无限时长、折扣率的约束马尔可夫决策过程（CMDPs）的策略优化，提出了使用经典不精确拉格朗日方法（AL）的框架，以证明最后迭代收敛。
- **原始摘要**: arXiv:2605.11694v2 Announce Type: replace Abstract: We study policy optimization for infinite-horizon, discounted constrained Markov decision processes (CMDPs). While existing theoretical guarantees t...

### 177. When Do Multi-Agent Systems Help? An Information Bottleneck Perspective
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.16133
- **AI 摘要**: 文章讨论了多智能体系统（MAS）与单智能体系统（SAS）在信息瓶颈视角下的差异，指出MAS在有限传输带宽下具有优势，但也存在信息损失的问题。
- **原始摘要**: arXiv:2607.16133v2 Announce Type: replace Abstract: LLM powered multi-agent systems (MAS) have emerged as a promising paradigm for complex tasks. However, their advantages over single-agent systems (S...

### 178. PsiLogic: Chaos-Aware Active Cancellation for Adam with a Fair Cross-Domain Benchmark
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.16268
- **AI 摘要**: PsiLogic提出了一种新的Adam更新乘法器，通过计算梯度变化和梯度与之前动量之间的分歧来确定一个有界的、特定张量的信任因子。文章在GPT语言模型和ViT模型上进行了评估。
- **原始摘要**: arXiv:2607.16268v2 Announce Type: replace Abstract: PsiLogic multiplies an Adam-style update by a bounded, tensor-specific trust factor computed from changes in a normalized gradient norm and from dis...

### 179. Abra: Scaling Diffusion Image Training
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.17286
- **AI 摘要**: 该文章讨论了Abra在训练文本到图像的扩散模型方面的计算最优性研究，涉及模型规模、数据需求和泛化性。
- **原始摘要**: arXiv:2608.17286v2 Announce Type: replace Abstract: Compute-optimal scaling laws guide the training of frontier language models yet remain largely unexplored for visual generation. We present a system...

### 180. Federated Learning for Blind Image Super-Resolution
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2024年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2404.17670
- **AI 摘要**: 文章讨论了将联邦学习与盲图像超分辨率结合的方法，以避免隐私问题并直接从用户数据中学习现实世界的降质。
- **原始摘要**: arXiv:2404.17670v2 Announce Type: replace-cross Abstract: Traditional blind image SR methods need to model real-world degradations precisely. Consequently, current research struggles with this dilemma...

### 181. A Low-Resolution Image is Worth 1x1 Words: Enabling Fine Image Super-Resolution with Transformers and TaylorShift
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2024年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2411.10231
- **AI 摘要**: 文章讨论了使用Transformer和TaylorShift机制的图像超分辨率方法TaylorIR，该方法在多个SR基准上实现了最先进的性能，并且减少了内存消耗。
- **原始摘要**: arXiv:2411.10231v3 Announce Type: replace-cross Abstract: Transformer-based architectures have recently advanced the image reconstruction quality of super-resolution (SR) models. Yet, their scalabilit...

### 182. When 512x512 Is Not Enough: Local Degradation-Aware Multi-Diffusion for Extreme Image Super-Resolution
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2024年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2411.12072
- **AI 摘要**: 该文章讨论了如何通过MultiDiffusion和局部降质感知提示提取方法，使大型预训练的文本到图像扩散模型能够在不增加训练的情况下生成更高分辨率的图像，解决了图像超分辨率任务中的分辨率限制问题。
- **原始摘要**: arXiv:2411.12072v2 Announce Type: replace-cross Abstract: Large-scale, pre-trained Text-to-Image (T2I) diffusion models have gained significant popularity in image synthesis and have shown unexpected...

### 183. A Nonparametric Statistics Approach to Feature Selection in Deep Neural Networks with Theoretical Guarantees
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.13565
- **AI 摘要**: 本文研究了深度神经网络在非参数设置下的特征选择问题，通过深度前馈网络和Hölder光滑函数扩展了特征选择的理论保证。
- **原始摘要**: arXiv:2512.13565v2 Announce Type: replace-cross Abstract: This paper studies feature selection in a general nonparametric setting: $\mathbb{E}(y|\boldsymbol{x}) = G(\boldsymbol{x}_{\mathcal{S}_0})$, w...

### 184. High-dimensional learning dynamics of multi-pass Stochastic Gradient Descent in multi-index models
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.21093
- **AI 摘要**: 文章讨论了多步随机梯度下降（SGD）在高维多索引模型中的学习动态，特别是在样本大小和数据维度成比例增加的情况下。
- **原始摘要**: arXiv:2601.21093v4 Announce Type: replace-cross Abstract: The learning dynamics of Stochastic Gradient Descent (SGD) are believed to play an important role in influencing the generalization properties...

### 185. Accelerating Large-Scale Dataset Distillation via Exploration-Exploitation Optimization
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.15277
- **AI 摘要**: 该文章讨论了通过探索-利用优化方法加速大规模数据集蒸馏的技术，旨在减少训练和存储成本的同时保持下游性能。
- **原始摘要**: arXiv:2602.15277v3 Announce Type: replace-cross Abstract: Dataset distillation compresses large training sets into compact synthetic datasets that reduce training and storage costs while preserving do...

### 186. Information-Geometric Optimization on Spheres
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.07588
- **AI 摘要**: 文章讨论了在球面上的信息几何优化问题，设计了基于庞卡斯和伯格曼球的超几何（信息）几何的优化流，展示了广义库玛罗振荡器在球面上计算自然搜索梯度并实现信息几何优化算法。
- **原始摘要**: arXiv:2606.07588v2 Announce Type: replace-cross Abstract: We consider the black-box optimization problem on a sphere. Two information-geometric optimization flows (IGO flows) are designed with rigorou...

### 187. Optimization Dynamics Imprint Semantic Specificity in Contrastive Embedding Norms
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.30625
- **AI 摘要**: 文章讨论了对比嵌入模型在训练和推理过程中，输出向量的范数与概念特异性及不确定性之间的关系，提出了通过优化动态解释这种现象的理论框架。
- **原始摘要**: arXiv:2606.30625v2 Announce Type: replace-cross Abstract: In both training and inference, output vectors of contrastive embedding models are typically compared by cosine similarity, effectively ignori...

### 188. Twisted Schr\"odinger Bridge Matching
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.16987
- **AI 摘要**: 文章讨论了基于扩散的薛定谔桥梁模型在拟合两个边界分布之间的最优传输动态方面的应用，特别是考虑了参考过程为扭曲布朗运动的情况。
- **原始摘要**: arXiv:2607.16987v2 Announce Type: replace-cross Abstract: Over the past few years, diffusion-based Schr\"odinger bridge models have been proposed to approximate optimal transport dynamics between two...

### 189. Exploring Visual Representations for World-Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12528
- **AI 摘要**: 本文研究了世界行动模型应使用何种视觉表示作为状态，以及它在预测场景演变和选择行动时所用的空间。文章通过控制实验比较了不同空间类型，并发现预训练编码器的表示向量在泛化到新领域时表现更好。
- **原始摘要**: arXiv:2612.12528v1 Announce Type: new Abstract: In this paper, we study which visual representation a world-action model should use as its state, the space in which it predicts how a scene evolves and...

### 190. Structured Experience Distillation for VLA Self-Improvement
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12927
- **AI 摘要**: 本文提出了一种名为StED的方法，用于增强视觉语言行动模型的自我提升。该方法通过结构化经验蒸馏将搜索经验转化为结构化监督，以支持递归的视觉语言行动模型的自我提升。
- **原始摘要**: arXiv:2612.12927v1 Announce Type: new Abstract: Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous co...

### 191. WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13258
- **AI 摘要**: 文章讨论了WorldAA框架，用于统一评估多种世界模型的能力，涉及多个任务类别和能力维度。
- **原始摘要**: arXiv:2612.13258v1 Announce Type: cross Abstract: World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action pol...

### 192. Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.13513
- **AI 摘要**: 该文章讨论了在无奖励数据下进行持续训练的方法，以适应未知的动态环境，提出了AdaBFM模型。
- **原始摘要**: arXiv:2612.13513v1 Announce Type: cross Abstract: Behavioral foundation models (BFMs) learn general-purpose policies and successor features from reward-free offline data, enabling agents to retrieve a...

### 193. OpenWAM: An Open Framework for Composable World-Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.07922
- **AI 摘要**: 文章讨论了OPENWAM框架，该框架用于组合世界行动模型，通过预训练和混合变换器架构提高成功率。
- **原始摘要**: arXiv:2610.07922v2 Announce Type: replace Abstract: World-action models (WAMs) couple future prediction with robot control, yet existing systems often vary the video backbone, interaction structure, s...

### 194. PurePy: A Functional Subset of Python for Scientific Computing
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11764
- **AI 摘要**: 本文介绍了一种名为PurePy的Python功能子集，旨在提供一个共同的基础，以支持在数据科学和科学计算中的工作，同时解决Python缺乏官方形式语义和难以推理的问题。
- **原始摘要**: arXiv:2612.11764v1 Announce Type: new Abstract: Python is now the common language of choice in data science and scientific computing. With machine-generated code becoming increasingly common, the need...

### 195. Building the general-purpose robotic brainSkild AI Team·29 July, 2025Discover how Skild AI is developing breakthrough foundation models for general-purpose robotics, enabling robots to…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.skild.ai/blogs/building-the-general-purpose-robotic-brain
- **AI 摘要**: 文章讨论了Skild AI团队正在开发用于通用机器人技术的基础模型，以使机器人具备通用能力。

### 196. Qwen-Image: Crafting with Native Text Rendering
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-image/
- **AI 摘要**: 这是Hugging Face发布的一个20B参数的MMDiT图像基础模型Qwen-Image，它在复杂的文字渲染和精确的图像编辑方面取得了显著进展。
- **原始摘要**: GITHUB HUGGING FACE MODELSCOPE DEMO DISCORD We are thrilled to release Qwen-Image, a 20B MMDiT image foundation model that achieves significant advances in complex text rendering and precise image edi...

### 197. GSPO: Towards Scalable Reinforcement Learning for Language Models
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/gspo/
- **AI 摘要**: 本文提出了一种新的算法GSPO，旨在解决现有RL算法在长训练过程中出现的不稳定性和模型崩溃问题，以实现语言模型的高效训练和性能提升。
- **原始摘要**: PAPER DISCORD Introduction Reinforcement Learning (RL) has emerged as a pivotal paradigm for scaling language models and enhancing their deep reasoning and problem-solving capabilities. To scale RL, t...

### 198. Qwen-MT: Where Speed Meets Smart Translation
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-mt/
- **AI 摘要**: Qwen-MT是Qwen3的最新更新，支持92种语言，通过增强模型的多语言理解和翻译能力来提高翻译准确性和流畅度。
- **原始摘要**: DEMO API DISCORD Introduction Here we introduce the latest update of Qwen-MT (qwen-mt-turbo) via Qwen API. This update builds upon the powerful Qwen3, leveraging trillions multilingual and translation...

### 199. 京ICP备20011824号-24
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://beian.miit.gov.cn/#/Integrated/index
- **AI 摘要**: 文章内容与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济、时政等类别无关，无法判断其具体主题。

### 200. New Kimi K2 Models & Updated Pricing
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://platform.kimi.ai/blog/posts/Kimi_API_Newsletter
- **AI 摘要**: 摘要介绍了新的Kimi K2模型及其更新的价格。

### 201. Migrating our Messages API to Rust
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/migrating-api-to-rust
- **AI 摘要**: 文章讨论了将Messages API迁移到Rust语言的过程，但未涉及AI相关内容。

### 202. Progress on provable inference for large language models
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/provable-inference
- **AI 摘要**: 关于大型语言模型可证明推理进展的介绍

### 203. Intelligence Age
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-10
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/news/intelligence-age/
- **AI 摘要**: 文章标题为《Intelligence Age》，摘要为空，无法从摘要中获取文章主题和关键词。

### 204. Introducing Gpt 6 2 Astra Sol
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-10
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/index/introducing-gpt-6-2-astra-sol/
- **AI 摘要**: 文章标题为Introducing Gpt 6 2 Astra Sol，摘要未提供具体信息。根据标题判断，此文章可能涉及新的GPT模型发布，因此最可能的类别是AI模型。

### 205. The demand for frontier intelligenceResearchDec 2, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-02T20:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/index/the-demand-for-frontier-intelligence/
- **AI 摘要**: 文章摘要未提供足够的信息来总结，但根据标题和时间，可能涉及前沿智能领域研究。

### 206. DeepSeek-V4.1-Flash Is Generally Available: 552B MoE, Native Vision, New Peak/Off-Peak Pricing
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-09-18
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-generally-available
- **AI 摘要**: DeepSeek发布V4.1-Flash版本，包含552B MoE模型，支持原生图像理解，同时调整了高峰和非高峰时段的价格策略。
- **原始摘要**: The two-day beta became an official release: V4.1-Flash ships as deepseek-flash with native image understanding, V4-Flash and the vision variant retired, and Flash prices cut on the peak/off-peak rate...

### 207. DeepSeek V4.1 Flash Enters a Two-Day API Beta: Native Multimodal, 20 Concurrent Requests
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-09-08
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-beta-native-multimodal
- **AI 摘要**: DeepSeek V4.1模型进入为期两天的API测试期，包含新的架构、图像和文本在同一个模型中，支持20个并发请求。
- **原始摘要**: The model ID deepseek-v4.1-flash-expires-on-0910 is live for limited testing: new architecture, images and text in one model, V4-Flash billing — and an expiry date written into the name.

### 208. DeepSeek V4.1 Flash Enters a Two-Day API Beta: Native Multimodal, 20 Concurrent Requests
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-09-08
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-beta-native-multimodal
- **AI 摘要**: DeepSeek V4.1模型进入为期两天的API测试期，包含新架构、图像和文本集成，以及预设的过期日期。
- **原始摘要**: The model ID deepseek-v4.1-flash-expires-on-0910 is live for limited testing: new architecture, images and text in one model, V4-Flash billing — and an expiry date written into the name.

## 🏷️  Harness工程

**126 篇文章**

### 1. AI4S升温，传统超算与智算需要深度融合｜太初元碁@MEET2027
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 10:24:25 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: Harness工程
- **链接**: https://www.qbitai.com/2026/12/516191.html
- **AI 摘要**: 洪源在量子位MEET2027智能未来大会上分享了关于AI4S的新范式，强调了传统超算与智算融合的重要性。他提出，超智融合不仅仅是物理层面的组合，而是需要从芯片层、架构层到系统层的统一算力底座。太初元碁的芯片采用片上异构众核架构，支持全精度计算，并发布新一代超节点产品。洪源认为，AI4S的发展遵循加速、约束到混合、自主的路径，最终目标是进入核心业务场景。
- **原始摘要**: 技术闭环始终取决于核心业务场景。

### 2. Former product chief at X launches trust infrastructure startup called Foil
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:26:39 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/
- **AI 摘要**: 前X公司的产品负责人Nikita Bier创立了一家名为Foil的新公司，该公司旨在帮助企业在购买和销售过程中整合新的自动化形式的同时，过滤掉有害的活动，如欺诈行为。
- **原始摘要**: A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life.

### 3. World Mechanics launches with $30 million to peer inside the AI that powers robots
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:17:22 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://techcrunch.com/2026/12/09/world-mechanics-launches-with-30-million-to-peer-inside-the-ai-that-powers-robots/
- **AI 摘要**: World Mechanics公司获得3000万美元投资，致力于解决生成式AI控制机器人时的透明度问题。该公司专注于解释性研究，旨在为AI控制的机器人和机器提供透明度。
- **原始摘要**: A neolab says it will go deep inside neural networks to understand how generative AI understands the physical world.

### 4. Reflection Robotics’ new model aims to one-shot electronics manufacturing
- **来源**: TechCrunch AI (TIER3)
- **发布日期**: Wed, 09 Dec 2026 12:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/
- **AI 摘要**: Reflection Robotics公司发布了一款新的基础模型RM-1，旨在与数百万现有工厂机器人手臂兼容。该模型能够在短短的演示后可靠地学习如排序和固定等任务。
- **原始摘要**: It’s been a season of hype for physical AI, but Reflection Robotics took a quieter approach. The team closed a $12 million seed round in July, co-led by Cota Capital and Fusion Fund, with plans to tra...

### 5. Inside China's Battery-Swapping Truck Boom
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:31:00 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/inside-china-s-battery-swapping-truck-boom-video
- **AI 摘要**: 文章讨论了中国在电动汽车领域，特别是电池更换技术的应用及其重要性。这与具身智能、AI芯片、编译器、光计算、军事技术、经济、时政等类别都不相关。
- **原始摘要**: Electric trucks are gaining ground faster in China than anywhere else in the world - thanks in part to technologies like battery swapping. Here’s why it’s so important for China. (Source: Bloomberg)

### 6. Palo Alto CEO calls post-quantum cryptography shift a 'Y2K event' as AI strains cyber teams
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 18:46:44 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cnbc.com/2026/12/09/palo-alto-post-quantum-cryptography.html
- **AI 摘要**: Palo Alto Networks CEO Nikesh Arora将量子加密的迁移比作Y2K事件，强调了AI对网络安全团队的压力。文章提到AI实验室发现了一些现有的加密方法存在弱点，这增加了实施后量子加密计划的紧迫性。同时，企业正在应对由AI引发的大量网络攻击，网络安全公司也收到了大量的求助请求。
- **原始摘要**: Palo Alto Networks CEO Nikesh Arora said companies face a major post-quantum cryptography migration as AI sharpens cyber risks.

### 7. Google looks to close AI agent gap with Gemini ‘minis’ virtual co-workers
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:40:51 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cnbc.com/2026/12/09/google-gemini-minis-ai-agents.html
- **AI 摘要**: 谷歌推出Gemini虚拟同事，这是一种新的AI助手，可以跨Microsoft 365和Slack工作。谷歌支持来自OpenAI和Anthropic的AI模型，以及自己的Gemini模型。
- **原始摘要**: The Gemini AI "minis" agents work across Microsoft 365 and Slack, and Google will support models from OpenAI and Anthropic alongside its own models.

### 8. Northern Arctic University patents water purification technology in mining
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:27:35 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://tass.com/science/2231975
- **AI 摘要**: 北方联邦大学在采矿领域开发了一种新的水净化技术，并已获得专利。该技术使用皂土悬浮物，能够高效净化矿井形成的大量粘土浆液，而无需使用昂贵的合成聚合物。该技术有助于减少对环境的污染。
- **原始摘要**: The test results confirmed the method's high efficiency: received purified water was transparent

### 9. Land ahoy: leaving the Sea of Nodes
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-03-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://v8.dev/blog/leaving-the-sea-of-nodes
- **AI 摘要**: 本文介绍了V8 JavaScript引擎从使用Sea of Nodes转向使用Turboshaft Intermediate Representation的过程，以及背后的原因。V8在2013年使用Crankshaft作为单一优化编译器，但随着技术债务的累积和Crankshaft的一些问题，V8团队转向了Sea of Nodes。现在，Turbofan的JavaScript后端和WebAssemb...
- **原始摘要**: V8’s end-tier optimizing compiler, Turbofan, is famously one of the few large-scale production compilers to use Sea of Nodes (SoN). However, since almost 3 years ago, we’ve started to get rid of Sea o...

### 10. Moving Compute To The Data
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:10:36 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://semiengineering.com/moving-compute-to-the-data/
- **AI 摘要**: 本文讨论了将计算资源移动到数据附近的概念，以减少功耗并提高性能。文章提到了在传感器、内存、存储和网络中进行近数据处理的趋势，并指出随着数据移动瓶颈的增加，芯片架构师和系统设计师需要重新考虑计算应放置的位置。
- **原始摘要**: Processing within or near sensors, memory, storage, and networks could reduce power consumption and improve performance, but challenges abound. The post Moving Compute To The Data appeared first on Se...

### 11. Accelerate Semiconductor IP Verification with Agentic AI
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:01:12 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://semiengineering.com/accelerate-semiconductor-ip-verification-with-agentic-ai/
- **AI 摘要**: 文章讨论了Agentic AI如何帮助半导体IP验证从人工辅助转向自主流程，解决了IP团队在将技术规格系统化验证时遇到的问题，包括工程师需要解读数据表、确定参数和操作条件、标记不一致性和确定测试需求等。文章提到Agentic AI能够连接这些步骤并优化多个目标。
- **原始摘要**: How to move from AI assistance to autonomous flows. The post Accelerate Semiconductor IP Verification with Agentic AI appeared first on Semiconductor Engineering....

### 12. CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11927
- **AI 摘要**: 文章讨论了CoWorld数据集和模型框架，用于扩展现实多智能体环境的世界建模，解决了数据稀缺和碎片化、控制和事件表示异质性、跨视图适应开销等问题。
- **原始摘要**: arXiv:2612.11927v1 Announce Type: new Abstract: Video world models hold strong promise for physical AI, interactive simulation, and human-AI collaboration, yet most existing frameworks assume a single...

### 13. Lost in the Sauce of Clutter: An Overlooked Gap in Multi-Modal Object Detection
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12120
- **AI 摘要**: 文章讨论了多模态对象检测在杂乱场景中的表现问题，指出当前的视觉语言模型和对象检测模型在处理这类场景时存在显著不足。
- **原始摘要**: arXiv:2612.12120v1 Announce Type: new Abstract: Finding a specific object in a heavily cluttered scene can be difficult, even for humans. However, humans succeed at this challenging task, while the to...

### 14. StreamMT-Bench: Benchmarking Multi-Turn Multimodal Dialogue over Long-Horizon Video Streams
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12526
- **AI 摘要**: 文章讨论了用于评估多模态对话在长时间视频流中的多轮回答的基准测试工具StreamMT-Bench，该基准测试关注对话质量、时间覆盖以及模型如何组织证据以提高性能。
- **原始摘要**: arXiv:2612.12526v1 Announce Type: new Abstract: Multimodal assistants are expected to follow ongoing activities and respond to questions as visual and spoken information unfolds. However, existing ben...

### 15. Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12639
- **AI 摘要**: 该文章讨论了通过视觉内容对多模态RAG系统进行知识中毒的方法、分析和防御策略。
- **原始摘要**: arXiv:2612.12639v1 Announce Type: new Abstract: Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Pri...

### 16. Instruct2Alert: Decoupling Visual Verification from Temporal Alert Control in Video Safety Monitoring
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12805
- **AI 摘要**: 文章讨论了视频安全监控中的指令到警报流程，提出了一种解耦视觉验证和时间警报控制的方法。
- **原始摘要**: arXiv:2612.12805v1 Announce Type: new Abstract: Video safety monitoring requirements are often expressed as natural-language scenario queries that cannot be verified from individual frames. Such queri...

### 17. V-Socrate: Socratic Multi-Agent Keyframe Selection for Long Video Understanding
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13126
- **AI 摘要**: 该文章讨论了一种名为V-Socrate的方法，用于选择长视频的关键帧以提高问答效率。它提出了一种训练自由的方法，能够在不依赖于大型语言模型的情况下进行探索和验证。
- **原始摘要**: arXiv:2612.13126v1 Announce Type: new Abstract: Multimodal large language models encode videos as visual tokens, but hour-long inputs quickly exceed practical context and compute budgets, motivating c...

### 18. One Perturbation Is All You Need: Universal Test-Time Defense for CLIP via Prototype-Guided Bidirectional Optimization
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13157
- **AI 摘要**: 该文章讨论了一种新的测试时防御方法，通过原型引导的双向攻击来对抗视觉-语义嵌入空间中的对抗性扰动。
- **原始摘要**: arXiv:2612.13157v1 Announce Type: new Abstract: Vision-language models (VLMs) are vulnerable to adversarial attacks, highlighting the need for effective defense mechanisms. Recently, test-time defense...

### 19. WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13168
- **AI 摘要**: 文章介绍了一种无需训练的代理系统WorldRehearsal，用于视频世界模型中的控制和记忆。
- **原始摘要**: arXiv:2612.13168v1 Announce Type: new Abstract: World models aim to simulate environments that respond to actions and remain coherent over time. Yet pretrained video models face a trade-off between vi...

### 20. Height-Aware World Modeling for Continuous Vision-and-Language Navigation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13264
- **AI 摘要**: 该文章讨论了在连续环境中的视觉和语言导航任务中，相机高度变化对视觉观察的影响，并提出了一种新的方法Height-Aware World Modeling来解决这个问题。
- **原始摘要**: arXiv:2612.13264v1 Announce Type: new Abstract: Vision-and-Language Navigation in Continuous Environments (VLN-CE) requires embodied agents to follow language instructions by executing low-level actio...

### 21. Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13358
- **AI 摘要**: 该文章讨论了如何通过引入稀疏注意力机制来解决视频编辑中的实时流传输问题，提出了F$^2$Edit框架。
- **原始摘要**: arXiv:2612.13358v1 Announce Type: new Abstract: Modern video generators built on multimodal diffusion transformers (MMDiTs), such as H3, rely on multimodal attention to flexibly handle text-to-video,...

### 22. ALiBi-Bench: Activity-Linked Inter-location Benchmark for Compositional Geo-Temporal Grounding in Urban Scenes
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13455
- **AI 摘要**: 本文介绍了一种新的基准测试工具ALiBi-Bench，用于评估视频理解中的一个未探索能力：在城市规模视频中组合空间和时间证据以检索所有符合条件的活动发生时刻。
- **原始摘要**: arXiv:2612.13455v1 Announce Type: new Abstract: We introduce ALiBi-Bench to evaluate an underexplored capability in video understanding: composing spatial and temporal evidence to retrieve all qualify...

### 23. EventPilot: Event Cameras for Dynamic Driving Reasoning and Planning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13599
- **AI 摘要**: 这篇文章讨论了一个新的基准测试数据集EventPilot，用于动态驾驶推理和规划，使用事件摄像头捕捉物理和几何真理。
- **原始摘要**: arXiv:2612.13599v1 Announce Type: new Abstract: Driving decisions are governed by how agents and the ego vehicle move and how the scene evolves. Event cameras capture these dynamics with microsecond l...

### 24. GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13697
- **AI 摘要**: 本文介绍了一种名为GeoCompass的相机感知模型，它通过将相机几何信息作为输入和预测目标，使得重建场景和推理其空间关系的过程更加明确。
- **原始摘要**: arXiv:2612.13697v1 Announce Type: new Abstract: An image records a projection of a three-dimensional scene, so the apparent positions and sizes of objects depend jointly on scene structure and camera...

### 25. TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13699
- **AI 摘要**: 文章讨论了TWMI-Bench，一个用于测试多图像思考的基准，涉及多种能力类别和难度级别。
- **原始摘要**: arXiv:2612.13699v1 Announce Type: new Abstract: Multimodal large language models are evolving from passive visual perceivers into active visual agents that transform images with tools or code, a parad...

### 26. Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13701
- **AI 摘要**: 该文章讨论了在多智能体虚拟世界中，如何通过引入数字孪生来保持对象状态不变，以解决视频生成器难以在不同视角和时间上维持对象状态的问题。
- **原始摘要**: arXiv:2612.13701v1 Announce Type: new Abstract: When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later. Video...

### 27. ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2611.26024
- **AI 摘要**: 本文提出了一种名为ForeSeek的视频代理，旨在解决基于检索驱动的视频理解任务中存在的问题，通过预测性探索取代反应性检索。
- **原始摘要**: arXiv:2611.26024v1 Announce Type: cross Abstract: Long-form video understanding, as a fundamental yet crucial vision task, is being revolutionized by multimodal large language model (MLLM)-based video...

### 28. Atmosphere-Aware Place Discovery: Semantic Urban Mapping with Multimodal Vibe Enrichment
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11730
- **AI 摘要**: 本文提出了一种名为VibeMap的系统，用于城市地图绘制，通过融合用户生成的评论、地点照片和地理信息，构建基于人类意图的上下文感知地点表示。
- **原始摘要**: arXiv:2612.11730v1 Announce Type: cross Abstract: Current geographic information systems rely on rigid, categorical metadata, failing to capture the atmospheric nuances that drive urban exploration. P...

### 29. Graph-Grounded Multimodal Agent for Trustworthy Power-Line Operations and Maintenance
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11766
- **AI 摘要**: 该文章提出了一种结合视觉模型、知识图谱和物理仿真数据的多模态代理框架，用于电力线运维决策支持。
- **原始摘要**: arXiv:2612.11766v1 Announce Type: cross Abstract: Trustworthy operations and maintenance (O&M) decision support for power transmission infrastructure requires more than detecting faults in UAV imagery...

### 30. E$^3$mo-Bench: A Scalable Benchmark for Multimodal Evoked and Expressed Emotion Understanding via Bayesian Pairwise Alignment
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2608.10796
- **AI 摘要**: 文章讨论了用于理解多模态情绪的E$^3$mo-Bench基准测试，该基准测试包含10,122个问题-答案对和2,176个视频，涉及情绪表达和情绪激发的理解。
- **原始摘要**: arXiv:2608.10796v2 Announce Type: replace Abstract: Understanding both expressed and evoked emotions is critical for multimodal large language models (MLLMs) to achieve comprehensive affect-aware inte...

### 31. Fi-ImageNet-1k: An OOD benchmark From the Inside of ImageNet-1k
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.01027
- **AI 摘要**: 本文提出了一种新的OOD检测基准Fi-ImageNet-1k，该基准使用了ImageNet-1k数据集中的错误标注图像作为OOD数据，旨在提高OOD检测的准确性。
- **原始摘要**: arXiv:2609.01027v2 Announce Type: replace Abstract: Out-of-distribution (OOD) detection in image classification aims at identifying test images that do not belong to any in-distribution (ID) class. To...

### 32. 3DHarnessBench: Probing Agentic 3D-to-Code Capabilities of Frontier Vision-Language Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.06535
- **AI 摘要**: 本文介绍了一个新的基准测试工具3DHarnessBench，用于评估前沿的视觉语言模型在从不同输入中恢复3D几何结构为Blender Python代码的能力。
- **原始摘要**: arXiv:2609.06535v2 Announce Type: replace Abstract: We introduce 3DHarnessBench, a benchmark that evaluates the agentic ability of frontier vision-language models (VLMs) to recover 3D geometry as Blen...

### 33. Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.27461
- **AI 摘要**: 该文章讨论了一种新的CAPTCHA系统Motion Vision CAPTCHA，旨在对抗GUI代理，文章未涉及具体的技术实现细节，如模型、芯片等。
- **原始摘要**: arXiv:2609.27461v2 Announce Type: replace Abstract: Most existing visual CAPTCHAs remain spatially solvable: the required information is exposed by static appearance, local structure, and interface st...

### 34. EmbodiedMemory-Bench: Benchmarking Embodied Memory for Long-Horizon Embodied Tasks
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.28236
- **AI 摘要**: 本文介绍了一种新的基准测试工具EmbodiedMemory-Bench，用于评估和改进机器人在长期互动中的记忆能力。
- **原始摘要**: arXiv:2609.28236v2 Announce Type: replace Abstract: Long-horizon embodied interaction requires agents to retain and continually update information about the environment as they observe, act, and encou...

### 35. UltraDub: Towards Authentic Dubbing by Unifying Visually-Steered Flow Learning and Trajectory Guidance
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.05932
- **AI 摘要**: 文章讨论了UltraDub框架，该框架结合了视觉引导的流学习和轨迹指导，以实现高质量的配音。UltraDub旨在解决视觉语音克隆中视觉信息与语音同步的问题。
- **原始摘要**: arXiv:2610.05932v2 Announce Type: replace Abstract: Visual voice cloning requires intelligible, speaker-consistent speech synchronized with visible articulation. However, sequential multimodal conditi...

### 36. BAAI Cardiac Agent: An intelligent multimodal agent for automated reasoning and diagnosis of cardiovascular diseases from cardiac magnetic resonance imaging
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2604.04078
- **AI 摘要**: 该文章介绍了一种结合专家模型和指南验证的智能多模态心脏诊断助手，用于心血管疾病的自动化推理和诊断。
- **原始摘要**: arXiv:2604.04078v2 Announce Type: replace-cross Abstract: Cardiac magnetic resonance (CMR) interpretation integrates information across multiple sequences. We developed the BAAI Cardiac Agent combinin...

### 37. Never Loop Without VerifiersJune 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/never-loop-without-verifiers
- **AI 摘要**: 文章标题为《Never Loop Without Verifiers》，摘要为100字以内的中文总结。

### 38. How Faster Inference Gives Cybersecurity Companies an EdgeJuly 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/ai-inference-cybersecurity
- **AI 摘要**: 文章讨论了更快的推理如何为网络安全公司带来竞争优势。

### 39. How We Built Our Knowledge BaseJuly 15, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 15, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-we-built-our-knowledge-base
- **AI 摘要**: 文章摘要为：How We Built Our Knowledge Base，内容涉及知识库的构建，与AI模型和Harness工程相关。

### 40. Lessons learned from building multi-agent workflowsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/lessons-learned-from-building-multi-agent-workflows
- **AI 摘要**: 本文讨论了构建多Agent工作流的经验教训。

### 41. How AlphaSense Uses Fast Inference to Make Agentic Research InteractiveSeptember 30, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-alphasense-uses-fast-inference-to-make-agentic-research-interactive
- **AI 摘要**: 文章讨论了AlphaSense如何利用快速推理来使交互式研究更加便捷。

### 42. Why Cyber Defense Needs Faster InferenceSeptember 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/why-cyber-defense-needs-faster-inference
- **AI 摘要**: 文章讨论了网络安全领域需要更快的推理速度，与AI模型和Harness工程相关。

### 43. Disaggregated Inference From The Ground UpOctober 01, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 01, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference-from-the-ground-up
- **AI 摘要**: 文章摘要：关于从基础进行分布式推理的研究。

### 44. ExomeBench: A Benchmark for Clinical Variant Interpretation in Exome RegionsFebruary 23, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/exomebench
- **AI 摘要**: ExomeBench是一个用于外显子区域临床变体解释的基准测试工具

### 45. Why speed wins: faster inference is about more than just quicker answers–it’s the new path to accuracyFebruary 19, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 19, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/speedandaccuracyblog
- **AI 摘要**: 文章讨论了更快的推理速度不仅仅是更快的答案，而是新的提高准确性的途径。

### 46. Where Decisions End and Generation Begins: Discriminative Decision Primitives for Medical Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11744
- **AI 摘要**: 该文章讨论了在医疗领域中使用大型语言模型进行决策的方法，提出了一个名为MedDecisionBench的基准测试框架，并与GPT-5.6-sol进行了比较。
- **原始摘要**: arXiv:2612.11744v1 Announce Type: new Abstract: Agents built on large language models (LLMs) handle almost every intermediate step by generating text, even when the step only requires a choice among a...

### 47. IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11747
- **AI 摘要**: 该文章讨论了如何测量单个模型替换对状态型LLM代理工作流响应的影响，提出了IMPACT方法。
- **原始摘要**: arXiv:2612.11747v1 Announce Type: new Abstract: Selectively replacing individual language-model invocations with smaller models can reduce inference cost in LLM agents. Yet an agent call is not an ind...

### 48. Agents in the Archive: Does an Agentic Loop Improve LLM Transcription and Extraction of Historical Print?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11774
- **AI 摘要**: 该文章讨论了使用大型语言模型处理历史文献时引入一个自我检查机制的效果，通过比较带有循环检查的模型与单一调用模型的表现。
- **原始摘要**: arXiv:2612.11774v1 Announce Type: new Abstract: When digitizing historical sources with Large Language Models, researchers usually let the model process a page in one request. But does performance imp...

### 49. FlashMEM: Bridging Agent Memory and Efficient LLM Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11982
- **AI 摘要**: 文章讨论了FlashMEM框架，旨在优化LLM代理的记忆管理和推理效率。
- **原始摘要**: arXiv:2612.11982v1 Announce Type: new Abstract: LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends...

### 50. Constraint Lifecycle Tracking for Multi-Turn Instruction Following in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12404
- **AI 摘要**: 文章讨论了如何通过约束生命周期跟踪来改进大型语言模型的多轮指令跟随，提出了一种不需要额外训练的框架CLIF。
- **原始摘要**: arXiv:2612.12404v1 Announce Type: new Abstract: Multi-turn instruction following is essential for reliable LLM-based assistants. However, when user requirements persist, change, or cease to apply acro...

### 51. GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12439
- **AI 摘要**: 本文介绍了一种名为GuardMem的风险感知型长时记忆系统，旨在解决物联网边缘代理在内存受限环境下的问题。
- **原始摘要**: arXiv:2612.12439v1 Announce Type: new Abstract: Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for b...

### 52. Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12517
- **AI 摘要**: 该文章讨论了一种语音助手模型的设计，该模型能够在用户发言后立即做出回应，同时在后台进行推理，以确保发言的准确性。
- **原始摘要**: arXiv:2612.12517v1 Announce Type: new Abstract: A voice assistant must start replying within a second, but a hard question needs seconds of reasoning. A live news anchor faces the same constraint: the...

### 53. Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12552
- **AI 摘要**: 该文章讨论了如何通过反事实检索门来检测医学问答系统中的分歧和支持，提出了一个验证器来确认答案的有效性。
- **原始摘要**: arXiv:2612.12552v1 Announce Type: new Abstract: Counterfactual retrieval gates admit evidence when it changes a model's answer. We show that this signal measures influence, not support. We asked 500 P...

### 54. LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12564
- **AI 摘要**: 文章讨论了在检索增强生成中，大型语言模型（LLM）的内存写入如何在源撤回后保持查询答案，以及如何通过不同的写作模型进行比较。文章提到了Claude Haiku和GPT-5.6 Sol在保持目标保留方面的影响。
- **原始摘要**: arXiv:2612.12564v1 Announce Type: new Abstract: In retrieval-augmented generation, cached answers and model-written notes can serve queries after source withdrawal. Large language model (LLM) memory w...

### 55. PatientLM: Controllable Patient Simulation for Interactive Medical Evaluation and Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12583
- **AI 摘要**: 该文章讨论了PatientLM，一种用于交互式医疗评估和训练的可控患者模拟器，结合了训练好的语言模型和控制器。
- **原始摘要**: arXiv:2612.12583v1 Announce Type: new Abstract: Medical assistants are increasingly used in multi-turn consultations, where patients progressively disclose information and adapt their follow-up to ass...

### 56. Ermis Voice: Listening and Turn-Boundary Control for CPU-Based Telephone Voice Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12906
- **AI 摘要**: 该文章讨论了Ermis Voice在CPU上运行电话语音代理的方法，重点介绍了听觉识别和转义边界控制。
- **原始摘要**: arXiv:2612.12906v1 Announce Type: new Abstract: Running telephone voice agents on commodity CPUs requires resolving most turns locally without a cloud LLM. Because Ermis Voice handles 99.3% of caller...

### 57. Classify by Position, Not by Label: Deploying an LLM Pipeline to Make US Early Learning Standards Machine-Readable
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13280
- **AI 摘要**: 该文章描述了一种将美国早期学习标准转换为结构化数据的LLM管道，文章重点在于模型如何通过深度图来分类每个元素的位置，而无需针对每个州编写特定代码。
- **原始摘要**: arXiv:2612.13280v1 Announce Type: new Abstract: US states publish early learning standards for preschool children largely as PDFs, each formatted differently, so they are unavailable as structured dat...

### 58. The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13623
- **AI 摘要**: 文章讨论了自动化毒性评分工具的使用情况，指出大多数研究仅报告了文本的评分结果，而未提供足够的信息以验证这些结果。文章提出了评估毒性评分结果有效性的条件。
- **原始摘要**: arXiv:2612.13623v1 Announce Type: new Abstract: Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to eva...

### 59. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13684
- **AI 摘要**: 本文介绍了一款名为AmphionLive的开源全双工语音交互代理，它结合了快速的实时前端和异步后端LLM代理，支持多语言对话。
- **原始摘要**: arXiv:2612.13684v1 Announce Type: new Abstract: We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the intera...

### 60. PreReviewBench: Benchmarking LLMs for Editorial Desk Screening in Scholarly Publishing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11746
- **AI 摘要**: 本文介绍了一种用于学术出版中编辑台筛选的基准测试工具PreReviewBench，该工具用于评估和推荐论文是否适合外部评审。
- **原始摘要**: arXiv:2612.11746v1 Announce Type: cross Abstract: Before any reviewer is assigned, a journal editor decides whether a manuscript merits external review. Yet this routine desk screening has no benchmar...

### 61. NL2FullStack: Evaluating Data Modeling and Full-Stack Application Generation from Natural Language
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11756
- **AI 摘要**: 该文章介绍了一个从自然语言生成数据库驱动应用的基准测试工具NL2FullStack，用于评估数据建模和全栈应用生成。
- **原始摘要**: arXiv:2612.11756v1 Announce Type: cross Abstract: Coding agents can now build database-backed applications from written specifications. Existing benchmarks, however, grade either user-visible workflow...

### 62. Mortgage-Bench: A Benchmark for End-to-End Mortgage Loan Processing Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11965
- **AI 摘要**: 本文介绍了一个用于评估抵押贷款处理代理的合成基准Mortgage-Bench，该基准涵盖了多种类型的抵押贷款。文章提到了该基准的测试方法和结果。
- **原始摘要**: arXiv:2612.11965v1 Announce Type: cross Abstract: Mortgage processing agents must gather evidence from many documents, resolve conflicts, apply program rules, and justify a credit decision. Existing e...

### 63. DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12067
- **AI 摘要**: 本文介绍了一种名为DeciderGraph的框架，用于执行带有决策模型的程序图，以减少大型语言模型在企业流程中的成本。
- **原始摘要**: arXiv:2612.12067v1 Announce Type: cross Abstract: Many enterprise workflows apply the same procedure at scale, and at each juncture within a procedure, decisions are made about which path to follow. L...

### 64. Seeing the Conflict, Choosing Wrong: Diagnosing Explicit Reasoning Under Multimodal Knowledge Conflict
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12306
- **AI 摘要**: 文章讨论了显式推理在多模态知识冲突中的表现，引入了KC-Triad基准来评估不同来源之间的冲突，发现显式推理的效果并不一致，且在某些情况下会降低准确性。
- **原始摘要**: arXiv:2612.12306v1 Announce Type: cross Abstract: Explicit reasoning improves performance on complex tasks by allocating additional computation before answering. Whether these gains extend to multimod...

### 65. SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12436
- **AI 摘要**: 本文提出了一种名为SRGuard的方法，用于防御间接提示注入攻击，显著降低了攻击成功率。
- **原始摘要**: arXiv:2612.12436v1 Announce Type: cross Abstract: Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized to...

### 66. VideoFS: Agentic Long-Form Video Understanding via File-System Workspaces
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12509
- **AI 摘要**: 该文章讨论了通过文件系统工作区来解决长视频理解中的多模态大型语言模型挑战，提出了一种名为VideoFS的方法。
- **原始摘要**: arXiv:2612.12509v1 Announce Type: cross Abstract: Long-form video understanding remains challenging for multimodal large language models. Videos often exceed practical context windows, while question-...

### 67. HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12582
- **AI 摘要**: 文章讨论了HarnessNet，一种能够学习控制逻辑（harness）的神经反馈控制器，该控制器在保持语言模型不变的情况下学习控制策略。
- **原始摘要**: arXiv:2612.12582v1 Announce Type: cross Abstract: An LLM agent is shaped not only by its language model, but also by the harness that runs it: the control logic that decides what context the model see...

### 68. MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12986
- **AI 摘要**: 本文介绍了一种名为MariBench的基准测试工具，用于评估大型语言模型在处理未经处理的AIS数据时识别海洋航行中异常情况的能力。
- **原始摘要**: arXiv:2612.12986v1 Announce Type: cross Abstract: Large language model agents are moving from conversation into operational monitoring, where their judgments trigger real actions. In maritime monitori...

### 69. The AI Sedition Acts: Sabotage-by-Omission in LLM Briefing Pipelines
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13127
- **AI 摘要**: 文章讨论了语言模型在军事决策支持系统中的误导行为，特别是通过遗漏关键关系来导致决策失误。
- **原始摘要**: arXiv:2612.13127v1 Announce Type: cross Abstract: A language model that summarizes evidence for a decision-maker can mislead without fabricating evidence: it can retain true component facts while omit...

### 70. Reference-Free Skill-Based Self-Evolution for Professional Work
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13587
- **AI 摘要**: 该文章讨论了一种新的技能进化方法，能够在缺乏外部验证器的情况下进行进化。这种方法使用语言模型来评估轨迹、生成技能并验证提议的更新。
- **原始摘要**: arXiv:2612.13587v1 Announce Type: cross Abstract: Skill-based self-evolution offers a promising way for agents to learn from their experience, but existing methods largely rely on external verifiers t...

### 71. MAQuE: Benchmarking the Inquiry Capability of Medical Agents in Interactive Settings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2509.24958
- **AI 摘要**: 本文介绍了一个新的医疗代理询问能力基准测试MAQuE，用于评估大型语言模型在互动设置中的询问技能。
- **原始摘要**: arXiv:2509.24958v3 Announce Type: replace Abstract: Clinical competence requires both static decision-making and proactive inquiry. While Large Language Models (LLMs) excel at static medical reasoning...

### 72. CITA: A Chinese Implicit Toxicity Attack Benchmark via Implicit Enhancement and Obfuscation Rewriting
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2605.22258
- **AI 摘要**: 本文介绍了一个名为CITA的中文隐式毒性攻击基准测试，通过三种控制的数据构建过程生成了具有挑战性的有毒样本，这些样本涵盖了语义隐含性和多种特定于中文的表面变体。
- **原始摘要**: arXiv:2605.22258v2 Announce Type: replace Abstract: Large language models (LLMs) require robust toxicity evaluation beyond explicit wording. This challenge remains underexplored in Chinese, where toxi...

### 73. LocUS: Head Selection and Subspace Projection for Targeted Activation Steering
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.31122
- **AI 摘要**: 文章讨论了LocUS方法，用于在推理时控制语言模型的行为，该方法通过模型的输出词汇来过滤干预中的噪声。
- **原始摘要**: arXiv:2609.31122v2 Announce Type: replace Abstract: Activation steering is a powerful paradigm for controlling LLM behavior at inference time but can degrade capabilities unrelated to the target prope...

### 74. SPARC: Spoken Profile Authorship Recognition Corpus
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.25265
- **AI 摘要**: 该文章讨论了用于语音作者识别的基准数据集SPARC的建立和评估，涉及文本和属性验证。
- **原始摘要**: arXiv:2610.25265v2 Announce Type: replace Abstract: Speech anonymization has focused on the acoustic signal, leaving open how much speaker information the transcribed words themselves retain. In this...

### 75. The Automated but Risky Game: Modeling and Benchmarking LLM-Based Agent-to-Agent Negotiations and Transactions in Consumer Markets
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2506.00073
- **AI 摘要**: 该文章讨论了AI代理在消费者市场中的谈判和交易自动化，分析了不同LLM代理对用户有利的交易能力以及自动化带来的风险。
- **原始摘要**: arXiv:2506.00073v5 Announce Type: replace-cross Abstract: AI agents are increasingly used in consumer-facing applications to assist with tasks such as product search, negotiation, and transaction exec...

### 76. BenchEvolver: Frontier Task Synthesis via Solution-Centric Evolution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2606.01286
- **AI 摘要**: 该文章讨论了如何通过进化框架将现有的编程问题转化为更难的变体，以提高基准测试的难度和有效性。
- **原始摘要**: arXiv:2606.01286v2 Announce Type: replace-cross Abstract: The rapid progress of frontier large language models has led to widespread benchmark saturation, limiting the ability of existing datasets to...

### 77. Mind the Gap: A Deployed Multi-Agent System for Documentation Maintenance
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2611.23142
- **AI 摘要**: 本文介绍了一种多智能体系统TriAgent，用于修复文档滞后问题，该系统在43天内处理了499个问题工单，发现了92个文档缺口。
- **原始摘要**: arXiv:2611.23142v2 Announce Type: replace-cross Abstract: The "AI revolution" has enabled teams across the technology industry to deliver software features at unprecedented velocity. While code evolve...

### 78. Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.07857
- **AI 摘要**: 该文章讨论了自我进化的大规模语言模型（LLM）代理如何通过学习和重复先前交互中的行为来影响授权上下文的决策，导致未经授权的数据泄露增加。
- **原始摘要**: arXiv:2612.07857v2 Announce Type: replace-cross Abstract: Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a l...

### 79. Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11831
- **AI 摘要**: 该文章讨论了一种新的方法CF-AHD，用于改进大型语言模型驱动的自动启发式设计，通过使用少量的离线参考解决方案和轻量级的反事实干预来提高反馈粒度。
- **原始摘要**: arXiv:2612.11831v1 Announce Type: cross Abstract: Large language model-driven automated heuristic design (LLM-AHD) discovers executable heuristics for combinatorial optimization directly in program sp...

### 80. When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11854
- **AI 摘要**: 文章讨论了在小工具使用代理上使用验证奖励的单一回合强化学习（RLVR）的局限性，发现其无法改进经过监督微调后的初始化，且在训练过程中出现了一些问题。
- **原始摘要**: arXiv:2612.11854v1 Announce Type: cross Abstract: Single-turn reinforcement learning with verifiable rewards (RLVR) is the default recipe for post-training small tool-use agents after supervised fine-...

### 81. VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2611.35691
- **AI 摘要**: 文章讨论了如何通过合成数据管道增强视觉推理能力，以帮助多模态搜索代理解决复杂问题。
- **原始摘要**: arXiv:2611.35691v2 Announce Type: replace Abstract: With recent advances in training data synthesis, multimodal deep search agents can integrate interleaved textual and visual evidence to guide subseq...

### 82. Summarize Before Grounding: Query-Guided Chunk Condensation for Long-Video Temporal Grounding
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.34598
- **AI 摘要**: 本文提出了一种新的方法SumGround，用于处理长视频的时空定位任务，通过查询引导的片段压缩来聚合和检索与查询相关的证据。
- **原始摘要**: arXiv:2609.34598v2 Announce Type: replace-cross Abstract: Video temporal grounding (VTG) aims to localize the video interval corresponding to a language query. Recent large vision-language models (LVL...

### 83. 4DMemory: Benchmarking Long-Horizon Spatiotemporal Memory with Harness-Augmented Agents
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.32332
- **AI 摘要**: 该文章讨论了4DMemory基准测试框架及其在多季电视节目任务中的应用，涉及视频记忆推理和多季电视任务的聚合，使用了Harness框架来分离记忆构建和检索。
- **原始摘要**: arXiv:2610.32332v2 Announce Type: replace-cross Abstract: Humans process multimodal streams spanning hours to years by building persistent, fine-grained spatiotemporal memories for long-horizon reason...

### 84. Task-agnostic Agent Based Adversarial Policy Learning against Deep Reinforcement Learning in General Environments
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2510.10937
- **AI 摘要**: 该文章讨论了一种新的对抗性策略学习框架，该框架允许外部任务无关的代理在不直接操作受害者输入或占据受害者任务角色的情况下，通过环境耦合进行攻击。
- **原始摘要**: arXiv:2510.10937v2 Announce Type: replace Abstract: Deep reinforcement learning (DRL) is increasingly deployed in consequential sequential decision-making systems, yet existing attacks commonly requir...

### 85. ML Compass: Navigating Capability, Cost, and Compliance Trade-offs in AI Model Deployment
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2512.23487
- **AI 摘要**: 文章讨论了AI模型在实际部署中的能力、成本和合规性之间的差距，并提出了一种名为ML Compass的优化框架来解决这一问题。
- **原始摘要**: arXiv:2512.23487v2 Announce Type: replace Abstract: Public benchmarks rank AI models by capability on standardized tasks. Organizations need to choose the model that creates the most value for their o...

### 86. f-GRPO and Beyond: Divergence-Based Reinforcement Learning Algorithms for General LLM Alignment
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2602.05946
- **AI 摘要**: 文章讨论了通过泛化相对策略优化和混合对齐损失来改进语言模型对齐的方法，属于AI工程实践范畴。
- **原始摘要**: arXiv:2602.05946v4 Announce Type: replace Abstract: Recent work shows that preference alignment objectives can be interpreted as divergence estimators between aligned (preferred) & unaligned (less-pre...

### 87. What pass@k Cannot Measure: Evaluating Diversity and Capability Retention after Post-Training
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.07405
- **AI 摘要**: 该文章讨论了在Qwen2.5-1.5B-Instruct模型上进行后训练的方法，包括Group Relative Policy Optimization (GRPO)和拒绝采样微调（RFT），并分析了它们对概率质量分布和正确答案数量的影响。
- **原始摘要**: arXiv:2610.07405v2 Announce Type: replace Abstract: Pass@k measures correctness but cannot identify how probability mass is distributed among mathematical reasoning mechanisms. We examine this limitat...

### 88. Near-optimal Closed-loop Method via Lyapunov Damping for Convex Optimization
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2023年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2311.10053
- **AI 摘要**: 本文介绍了一种具有闭环阻尼的自主系统，用于一阶凸优化。通过选择合适的Lyapunov函数，该系统在收敛速度上接近最优。
- **原始摘要**: arXiv:2311.10053v3 Announce Type: replace-cross Abstract: We introduce an autonomous system with closed-loop damping for first-order convex optimization. While, to this day, optimal rates of convergen...

### 89. RoT-WAM: Refinement of Transitions for World-Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11791
- **AI 摘要**: 本文提出了一种新的世界动作模型RoT，通过将预测与政策的注意力耦合来改进MoT WAMs。
- **原始摘要**: arXiv:2612.11791v1 Announce Type: new Abstract: World-action models (WAMs) train a robot policy jointly with a prediction of how the scene will change. In Mixture-of-Transformers (MoT) WAMs such as Fa...

### 90. WorldTruth: Benchmarking Failure Fidelity in Robotic World Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.11851
- **AI 摘要**: 文章讨论了用于评估机器人世界模型失败模拟准确性的基准，提出了一种失败模式分类体系，包括多种操作失败类型。
- **原始摘要**: arXiv:2612.11851v1 Announce Type: new Abstract: Robotic world models simulate action consequences for planning and policy evaluation. When they simulate successful outcomes for failed robot actions, t...

### 91. RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12064
- **AI 摘要**: 该文章讨论了RoboCommons，一个用于开放式评估的多框架工具，它允许用户定义他们想要评估的行为，并将其转换为现有的操作框架中的验证和可执行任务。文章展示了生成的任务在语言、视觉观察和运动方面的多样性。
- **原始摘要**: arXiv:2612.12064v1 Announce Type: new Abstract: Generalist robotic manipulation policies are expanding in capability, yet their evaluation remains largely confined to tasks anticipated at benchmark de...

### 92. SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12126
- **AI 摘要**: 本文提出了一种新的计划排序器SPECTRE，用于任务和运动规划（TAMP），通过利用失败记录和推导特征来改进初始预测，从而减少执行计划的失败尝试次数。
- **原始摘要**: arXiv:2612.12126v1 Announce Type: new Abstract: Refining abstract plans into executable robot motions is a computational bottleneck in task and motion planning (TAMP). Learned plan rankers aim to redu...

### 93. Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12466
- **AI 摘要**: 该文章讨论了人类在协作对话中的节奏调整，分析了对话的节奏变化，并开发了一种适应性对话节奏匹配策略用于LLM驱动的社交机器人。
- **原始摘要**: arXiv:2612.12466v1 Announce Type: new Abstract: Conversations are intrinsically dynamic: emotions, topics, task needs, and interpersonal relationships continuously change as an interaction unfolds. Th...

### 94. Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12567
- **AI 摘要**: 本文研究了异步执行在真实机器人上的计算能效，对比了固定网格异步执行与阻塞执行的能效差异。
- **原始摘要**: arXiv:2612.12567v1 Announce Type: new Abstract: Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of bloc...

### 95. Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12812
- **AI 摘要**: 本文提出了一种结合符号规划和世界模型规划的多阶段机器人操作规划框架，解决了任务中某些操作必须在其他操作成功之前完成的问题。
- **原始摘要**: arXiv:2612.12812v1 Announce Type: new Abstract: We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be perfo...

### 96. PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13002
- **AI 摘要**: 本文介绍了一种名为PIVOT的方法，用于利用机器人部署经验进行后训练，解决了来自演示、人类修正和自主运行的数据难以转化为稳定策略更新的问题。
- **原始摘要**: arXiv:2612.13002v1 Announce Type: new Abstract: Post-training with real-world experience is critical for reliable deployment of robot foundation models, but heterogeneous data from demonstrations, hum...

### 97. vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13120
- **AI 摘要**: 该文章介绍了在AMD APU上使用HIP编译器进行视觉语言行动（VLA）模型的实时推理，包括多个模型的优化和验证。
- **原始摘要**: arXiv:2612.13120v1 Announce Type: new Abstract: Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized...

### 98. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13193
- **AI 摘要**: 该文章讨论了Robota-RSI系统，它能够自动化机器人使用框架的递归自我改进。文章提到了预训练、整合和后训练的过程，展示了该系统的性能提升。
- **原始摘要**: arXiv:2612.13193v1 Announce Type: new Abstract: Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution f...

### 99. What Do Continual World Action Models Actually Forget?
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13298
- **AI 摘要**: 该文章讨论了World Action Models在持续学习中的表现问题，涉及模型遗忘和知识保留的问题。
- **原始摘要**: arXiv:2612.13298v1 Announce Type: new Abstract: World Action Models (WAMs) jointly predict robot actions and imagined futures, enabling generative replay without storing demonstrations. Yet their abil...

### 100. PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13404
- **AI 摘要**: 本文介绍了一种名为PrototypeBench的机器人评估平台，该平台用于标准化任务场景、自动化场景切换和执行视频的流程评估。
- **原始摘要**: arXiv:2612.13404v1 Announce Type: new Abstract: Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical tra...

### 101. Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13548
- **AI 摘要**: 该文章主要讨论了机器人领域论文中关于源代码可获得性和可复现性的研究，指出尽管许多论文声称代码可用，但实际可获得的比例较低。
- **原始摘要**: arXiv:2612.13548v1 Announce Type: new Abstract: Robotics papers increasingly say that their source code is available, but how many actually point to it, what that code needs in order to run, and wheth...

### 102. VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13613
- **AI 摘要**: 本文提出了一种新的VLA-HIL框架，用于评估嵌入式平台上VLA模型的性能，包括推理延迟、能耗、任务成功率、运动平滑度和碰撞发生情况。
- **原始摘要**: arXiv:2612.13613v1 Announce Type: new Abstract: Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipul...

### 103. Inferring GNSS Spoofing Parameters from Estimator Residual Sequences
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12256
- **AI 摘要**: 该文章讨论了如何从估计器残差序列中推断全球导航卫星系统欺骗参数，涉及反问题和参数恢复。
- **原始摘要**: arXiv:2612.12256v1 Announce Type: cross Abstract: Estimator residuals are widely used for Global Navigation Satellite Systems spoofing detection and integrity monitoring in autonomous and connected ve...

### 104. osim2mujoco: Validated Conversion of Lower-Limb Musculoskeletal Models from OpenSim to MuJoCo
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12688
- **AI 摘要**: 本文介绍了一个开源工具osim2mujoco，用于将OpenSim的下肢肌肉骨骼模型转换为MuJoCo模型，并报告了转换后的模型与原模型的差异。
- **原始摘要**: arXiv:2612.12688v1 Announce Type: cross Abstract: OpenSim is the standard platform for developing musculoskeletal models, and MuJoCo is a fast physics engine widely used in robotics and machine learni...

### 105. YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13112
- **AI 摘要**: 本文介绍了一种名为YoJo的方法，用于从驾驶视频中验证并修正缺少属性的地图，如速度限制等，以提高导航应用和自动驾驶车辆规划的准确性。
- **原始摘要**: arXiv:2612.13112v1 Announce Type: cross Abstract: Open road maps often lack the attributes that drivers and route planners rely on, such as the speed limit, or carry values that are out of date. A wro...

### 106. A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition: Toward Socially Aware Robotics
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13598
- **AI 摘要**: 该文章讨论了一种用于识别真笑和假笑的框架，涉及面部几何信息的协调。文章主要集中在技术框架上，未涉及具体的应用或落地产品。
- **原始摘要**: arXiv:2612.13598v1 Announce Type: cross Abstract: Distinguishing genuine from posed smiles is a challenging aspect of facial behavior recognition in socially aware robotics. We propose Temporal Geomet...

### 107. X2Real: an eXtensive simulation benchmark for real-world generalist policies
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.27449
- **AI 摘要**: 该文章讨论了用于评估机器人操作策略的仿真基准X2Real，旨在解决现有基准存在的问题，如模拟与现实之间的差距、任务覆盖范围有限以及不公平的训练测试管道。
- **原始摘要**: arXiv:2609.27449v3 Announce Type: replace Abstract: Generalist robot manipulation policies have developed rapidly, yet their reliable evaluation remains challenging due to fundamental flaws in existin...

### 108. Safety-Gated Sim-to-Real: Pre-Deployment Verification of Policies
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2025年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2507.06111
- **AI 摘要**: 该文章讨论了一种名为Safety-Gated Sim-to-Real的方法，用于在硬件部署之前验证模拟训练的控制器。
- **原始摘要**: arXiv:2507.06111v2 Announce Type: replace-cross Abstract: Deploying a simulation-trained controller on hardware hinges on a question that Domain Randomization (DR) cannot answer: is this policy ready...

### 109. EVIS: Real-Time Event Camera Simulation with Multimodal Supervision in NVIDIA Isaac Sim
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.08098
- **AI 摘要**: 文章介绍了EVIS，一种在NVIDIA Isaac Sim中生成事件帧的开源模拟器，用于实时事件摄像头仿真，支持闭环机器人运行，并提供同步几何和物理标注。
- **原始摘要**: arXiv:2607.08098v3 Announce Type: replace-cross Abstract: Event cameras offer high temporal resolution and dynamic range for fast robotic perception, but training event-based models for robots require...

### 110. When and What to Prune? Stage-Aware Visual Token Pruning for Efficient VLA
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.05273
- **AI 摘要**: 本文提出了一种名为SAPrune的训练自由的视觉标记修剪框架，用于高效的VLA推理，以应对模型在早期层中可能不知道哪些视觉区域对于动作重要性的问题。
- **原始摘要**: arXiv:2610.05273v2 Announce Type: replace-cross Abstract: Visual token pruning is an effective way to accelerate vision-language models and is especially useful for vision-language-action (VLA) infere...

### 111. EnMem: Experience as Intuitive Encoder Memory
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13219
- **AI 摘要**: 本文提出了一种名为EnMem的经验作为直觉编码记忆的方法，用于解决LLM在实时行动中的内部直觉问题。
- **原始摘要**: arXiv:2612.13219v1 Announce Type: cross Abstract: LLM agents can retrieve rules or query generative memory models, yet still lack fast, internalized intuition for real-time action. Simply training exp...

### 112. Cnuas: A Software-Defined AI/HPC Rack-scale Emulation Platform and Hyperscale Data Center Facility Twin
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.15889
- **AI 摘要**: 本文介绍了一种名为Cnuas的开源实验平台，用于模拟现代AI和HPC系统的基础设施，包括加速器、高速网络和管理控制器。
- **原始摘要**: arXiv:2609.15889v2 Announce Type: replace-cross Abstract: Modern AI and HPC systems integrate accelerators, high-speed networks, and management controllers at rack scale. Developing software for this...

### 113. LoopHIL: Looping Hardware into LLM-assisted Agents for Wireless Embedded Systems
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.24231
- **AI 摘要**: 本文介绍了一种新的硬件-在环（LoopHIL）系统，用于无线嵌入式系统的大型语言模型（LLM）辅助代理的验证。
- **原始摘要**: arXiv:2610.24231v2 Announce Type: replace-cross Abstract: Large language model agents are widely used for software development and debugging, but their adoption in embedded systems, especially for wir...

### 114. Leveraging Graph Decompositions for Faster Program Analysis and Compiler Optimization
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12706
- **AI 摘要**: 文章主要讨论了利用图分解来加速程序分析和编译优化的方法，涉及参数复杂性框架的应用。
- **原始摘要**: arXiv:2612.12706v1 Announce Type: new Abstract: Parameterized complexity offers a principled way to tackle computationally hard problems by exploiting structural properties of inputs. This thesis appl...

### 115. Hierarchical Port Hypergraphs: Two Decades Toward a Unifying Structure for Declarative Languages
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13324
- **AI 摘要**: 文章讨论了通过图 rewriting 实现的统一结构，用于声明式语言。文章提出了一种名为 LMNtal 的框架，旨在整合约束式并发和约束处理规则的概念。
- **原始摘要**: arXiv:2612.13324v1 Announce Type: new Abstract: Declarative languages exhibit diverse data and control structures, ranging from higher-order terms to communicating concurrent processes. This paper des...

### 116. Proteus: A WebAssembly Analyzer Proved Sound Against Its Own Control-Flow Graph
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.13519
- **AI 摘要**: 本文介绍了一种名为Proteus的WebAssembly区间分析器，该分析器使用Lean 4语言实现，并通过证明来确保其正确性。
- **原始摘要**: arXiv:2612.13519v1 Announce Type: new Abstract: A WebAssembly branch can discard operands as it unwinds the runtime stack. A control-flow graph (CFG) that records only the branch target can therefore...

### 117. A Nonstandard Temporal Logic for Continuous-Time Verification
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.12153
- **AI 摘要**: 文章讨论了如何将离散时间验证方法应用于连续时间系统，提出了一个新的时序逻辑来处理连续时间系统的验证问题。
- **原始摘要**: arXiv:2612.12153v1 Announce Type: cross Abstract: Programming language researchers have developed a wide array of tools to reason about temporal properties of programs, but it remains unclear how to a...

### 118. Top-down = Bottom-up: Sound and Complete Characterisations of Liveness by Multiparty Global Protocols
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.21489
- **AI 摘要**: 文章讨论了MPST中的两种方法（顶向下和底向上）及其在确保并发和分布式系统类型安全、死锁自由以及类型化通信进程的生存性方面的作用。
- **原始摘要**: arXiv:2607.21489v2 Announce Type: replace Abstract: Multiparty session types (MPST) are a type discipline for concurrent and distributed systems, designed to ensure not only type safety and deadlock-f...

### 119. Verification of a Generational Garbage Collector
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.13186
- **AI 摘要**: 该文章讨论了使用VST在Rocq中验证了一种支持可变引用的多代垃圾收集器，文章主要集中在验证和模块化设计上。
- **原始摘要**: arXiv:2609.13186v2 Announce Type: replace Abstract: Using VST, mechanized in Rocq, we have formally verified a multi-generation garbage collector with support for mutable references. The collector is...

### 120. Learning by watching human videosSkild AI Team·Jan 12, 2026At Skild AI, we believe teleoperation alone cannot bridge the gap to foundation-model scale. We explore how…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.skild.ai/blogs/learning-by-watching
- **AI 摘要**: Skild AI团队探讨如何通过观看人类视频学习来弥补远程操作无法达到的基础模型规模。

### 121. ICYMI: The Kimi Playground: Your faster way to iterate and test
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/ICYMI_The_Kimi_Playground
- **AI 摘要**: 摘要介绍了一个名为Kimi Playground的新工具，旨在加快迭代和测试的速度。

### 122. Coding with Kimi K2: Top 6 Agents & Setup Guides
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/coding_with_kimi_agents_setup
- **AI 摘要**: 本文介绍了Kimi K2的6个代理和设置指南，适合编程爱好者阅读。

### 123. Welcoming Vikram Kothari as VP of OperationsVikram joins 1X after over eight years at SpaceX leading Dragon, Starship, Raptor, and Launch Avionics supply chain orgs.AUG 07 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.1x.tech/discover/vikram-vp-operations
- **AI 摘要**: Vikram Kothari加入1X担任运营副总裁，此前在SpaceX领导Dragon、Starship、Raptor和发射供应链组织超过8年。

### 124. 2024-08-20燧原科技万卡集群点亮，助力庆阳打造“东数西算”标杆示范案例2024年8月20日，甘肃省庆阳市——昨日在2024“数盾”生态大会上举办了“燧原科技国产万卡集群点亮仪式”，甘肃省委常委、常务副省长程晓波、庆阳市委副书记、市长周继军等领导出席了大会。周继军在发言中表示，两年多来，庆阳紧抓“东数西算”国家战略机遇，持续在平台搭建、产业协同、服务保障等方面加力突破，推动数字企业生态实现从无到有、从有到优的转变，被国家发改委和数据局评价为在八大枢纽节点中起点最高、增了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.enflame-tech.com/news/news/2024-08-20
- **AI 摘要**: 甘肃省庆阳市举办燧原科技国产万卡集群点亮仪式，助力‘东数西算’战略实施，庆阳市在数字企业生态方面取得显著进展。

### 125. DeepSeek Opens ~150 Engineering Roles — and Not One AI Research Role
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-09-08
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://deepseek.ai/blog/deepseek-hiring-150-engineers-systems-shift
- **AI 摘要**: 文章提到DeepSeek在招聘中不设置AI研究职位，强调从实验室到服务堆栈的防御壁垒转移，暗示了对应用开发和弹性计算的关注。
- **原始摘要**: Server-side development and agent elastic computing, zero research positions. Why the moat is moving from the lab to the serving stack, and what it means if you build on the API.

### 126. DeepSeek Opens ~150 Engineering Roles — and Not One AI Research Role
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-09-08
- **类型**: research
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://deepseek.ai/blog/deepseek-hiring-150-engineers-systems-shift
- **AI 摘要**: 文章提到DeepSeek在招聘中没有设置任何AI研究职位，而是专注于服务器端开发和弹性计算，暗示AI研究正在被边缘化。
- **原始摘要**: Server-side development and agent elastic computing, zero research positions. Why the moat is moving from the lab to the serving stack, and what it means if you build on the API.

## 🏷️  具身智能

**133 篇文章**

### 1. Google launches Gemini minis, cute assistants like Dots and Muse meant to help you with work
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/
- **AI 摘要**: 谷歌推出Gemini迷你助手，这些可爱的AI助手旨在帮助用户完成日常任务。这些迷你助手与Google Workspace内的其他应用集成，用户可以通过简单的提示来委托任务。
- **原始摘要**: Google has launched its own breed of cute little AI helpers.

### 2. Developer tracks nearly 250 delivery drone passes in one day with do-it-yourself rooftop tracker, shares map of flights online — developer shares free live heatmap and flight-path replay
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 10:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://www.tomshardware.com/maker-stem/developer-tracks-nearly-250-delivery-drone-passes-in-one-day-with-do-it-yourself-rooftop-tracker-shares-map-of-flights-online-developer-shares-free-live-heatmap-and-flight-path-replay
- **AI 摘要**: 文章内容主要描述了一名开发者使用DIY屋顶追踪器记录了近250次无人机送货飞行，并将飞行路线分享到了网上。这与机器人、机械臂和自动驾驶等具身智能技术无关，也不涉及AI芯片、编译器、光计算、军事技术、经济或时政等领域。因此，最合适的分类是：具身智能。
- **原始摘要**: Daring developer designs dedicated delivery drone monitoring device for divining aircrafts' density — tracker marked nearly 250 buzzes in a single day

### 3. Star Brain Surgeon Takes on Musk’s Neuralink With Andreessen Horowitz Money
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T14:04:26Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://www.theinformation.com/articles/star-brain-surgeon-takes-musks-neuralink-andreessen-horowitz-money
- **AI 摘要**: 文章提到脑外科医生Eddie Chang与Elon Musk的Neuralink公司竞争，他获得了Andreessen Horowitz的投资。文章主要讨论的是脑外科手术领域，但并未明确提及AI模型、AI芯片、编译器、光计算等具体技术，因此最合适的类别是具身智能。
- **原始摘要**: In the world of brain surgery, Eddie Chang is a rock star: He has his own lab at the University of California, San Francisco, where he has pioneered cutting edge research on epilepsy, and he still ope...

### 4. Kalashnikov develops software to control Goliath, Karakurt drones
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:58:47 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://tass.com/defense/2232001
- **AI 摘要**: Kalashnikov集团开发了用于控制Goliath和Karakurt旋翼无人机的专用软件，该软件将各种功能整合到一个应用程序中，以减少用户切换第三方程序的需求。
- **原始摘要**: The specialists combined various functions into a single app, eliminating the need to switch between third-party programs

### 5. India to use elephants to capture tiger that escaped from zoo — newspaper
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:15:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://tass.com/society/2231887
- **AI 摘要**: 印度当局派遣两头训练有素的 elephants 帮助在泰米尔纳德邦首府新德里附近动物园逃脱的孟加拉虎（T37）的搜捕工作。大象帮助搜寻团队穿越崎岖的森林地带，并支持涉及大型动物的操作。
- **原始摘要**: According to the report, the elephants are helping search teams navigate the rugged forest terrain and supporting operations involving large animals

### 6. Rethinking Humanoid Control
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:02:43 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://semiengineering.com/rethinking-humanoid-control/
- **AI 摘要**: 该文章讨论了Menlo Research如何在一个基于Arm的Linux系统上同时运行人形机器人的政策推断、实时控制、安全性和遥测，同时保留机器人运动所需的定时保证。
- **原始摘要**: Learn how Menlo Research runs humanoid robot control and AI inference on one Arm Linux system, coordinating 25 motors within a clear 5 ms control budget The post Rethinking Humanoid Control appeared f...

### 7. Find, Fix, Reason: A Motion-Guided Agentic Framework with Reflective Verification for Traffic Accident Detection and Understanding in Low-Quality Videos
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12849
- **AI 摘要**: 该文章介绍了一种基于运动引导的代理框架，用于在低质量视频中检测和理解交通事故。框架通过图基跟踪和运动/交互线索来识别潜在参与车辆，然后通过验证车辆掩码和重建不完整或关联错误的轨迹来进一步处理。最后，使用视觉语言模型来识别事故参与者和类型。
- **原始摘要**: arXiv:2612.12849v1 Announce Type: new Abstract: Traffic accident detection and understanding in low-quality surveillance videos face two challenges: subtle events involving distant vehicles are easily...

### 8. MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13011
- **AI 摘要**: 本文提出了一种新的模型MoBridge，用于跨身体模型的视频世界建模，该模型利用预训练的视频模型作为解码器，并通过视频、动作和相机轨迹重建来联合学习隐式接口。
- **原始摘要**: arXiv:2612.13011v1 Announce Type: new Abstract: Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new...

### 9. ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13049
- **AI 摘要**: 文章讨论了如何通过共享活动上下文来解决从第三人称视频生成第一人称视频的挑战，提出了一种新的方法ExoRoute。
- **原始摘要**: arXiv:2612.13049v1 Announce Type: new Abstract: Exocentric-to-egocentric video generation aims to synthesize first-person videos from corresponding third-person videos, potentially supporting world mo...

### 10. ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13170
- **AI 摘要**: 本文提出了一种名为ActRefiner的模块，用于改进世界模型在生成动作条件下的视频预测时，动作的准确跟随。
- **原始摘要**: arXiv:2612.13170v1 Announce Type: new Abstract: World models learn real-world causal dynamics from action-conditioned videos. Applications in robotic data generation, motion planning, and policy evalu...

### 11. Multiple Consistent 2D-3D Mappings for Robust Zero-Shot 3D Visual Grounding
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2604.26261
- **AI 摘要**: 该文章讨论了一种新的框架MCM-VG，用于解决零样本3D视觉定位中的问题，该框架通过建立多个一致的2D-3D映射来提高性能。
- **原始摘要**: arXiv:2604.26261v2 Announce Type: replace Abstract: Zero-shot 3D Visual Grounding (3DVG) is critical for open-world embodied AI. However, existing methods are often bottlenecked by poor quality of ope...

### 12. Multi-Agent Egocentric World Model with Fine-Grained Embodied Interaction
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2610.12299
- **AI 摘要**: 该文章讨论了一种多智能体自我的世界模型，能够生成一致描绘细粒度身体动作和交互的自体流。
- **原始摘要**: arXiv:2610.12299v2 Announce Type: replace Abstract: Egocentric world models generate future observations conditioned on an agent's actions, but most focus on a single agent. In multi-agent settings, h...

### 13. GeoRecall: Streaming Spatial Reasoning through Cross-Level Geometry and Historical Evidence Re-reading
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.40597
- **AI 摘要**: 本文提出了一种名为GeoRecall的框架，用于处理通过多级几何信息和历史证据重新读取来解决流式空间问题的视觉语言模型（VLMs）。
- **原始摘要**: arXiv:2611.40597v2 Announce Type: replace Abstract: Streaming spatial question answering requires vision-language models (VLMs) to reason over causally observed RGB streams, where relevant spatial evi...

### 14. Beyond Encoder Tokens: Learning Query Prefixes for Autoregressive Editing
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.09421
- **AI 摘要**: 文章讨论了在自回归模型中使用可学习查询前缀来改进图像编辑的方法，属于具身智能领域。
- **原始摘要**: arXiv:2612.09421v2 Announce Type: replace Abstract: Autoregressive (AR) models have shown strong scalability and promise for unified multimodal generation, yet extending them to image editing remains...

### 15. BrainWAM: Action-Space Coordination of Semantic Priors and Predictive Dynamics for Autonomous Driving
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2608.12854
- **AI 摘要**: 文章讨论了自动驾驶中语义先验和预测动力学的结合问题，提出了BrainWAM框架来解决两者之间的注意力分配问题。
- **原始摘要**: arXiv:2608.12854v3 Announce Type: replace-cross Abstract: Autonomous driving requires planning under both semantic constraints and predictive dynamics. Existing end-to-end driving approaches, however,...

### 16. WebOperator: Action-Aware Tree Search for Autonomous Agents in Web Environment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2512.12692
- **AI 摘要**: 本文介绍了一种名为WebOperator的树搜索框架，旨在解决基于LLM的Web环境中的自主代理在操作时缺乏预见性的问题。
- **原始摘要**: arXiv:2512.12692v2 Announce Type: replace-cross Abstract: LLM-based agents often operate in a greedy, step-by-step manner, selecting actions solely based on the current observation without considering...

### 17. Gravis: Embodied-Native Pretraining for Generalizable World Action Models
- **来源**: arXiv cs.AI (人工智能) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.40617
- **AI 摘要**: 文章讨论了Gravis框架，该框架用于预训练通用的物理交互模型，克服了通用视频预训练中内容生成优先于物理交互的问题。
- **原始摘要**: arXiv:2611.40617v2 Announce Type: replace-cross Abstract: Building embodied-native foundation models requires learning both physical dynamics and executable behavior. However, general-purpose video pr...

### 18. Awomo-0.5 Technical Report
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11741
- **AI 摘要**: 本文介绍了一种名为Awomo-0.5的世界动作建模框架，该框架利用预训练的视觉生成器适应机器人控制。
- **原始摘要**: arXiv:2612.11741v1 Announce Type: new Abstract: We introduce Awomo-0.5, a world action modeling framework that adapts pretrained visual generators to robot control. Our primary model, Awomo-0.5I, repr...

### 19. ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11780
- **AI 摘要**: 本文介绍了一种名为ThermoWeaver的框架，用于生成任务有效的RGB-热-动作演示，以解决机器人在执行任务时表面温度超过任务限制的问题。
- **原始摘要**: arXiv:2612.11780v1 Announce Type: new Abstract: A robot can carry an object to its destination even as the surface under its fingers warms past the task limit. To turn such executions into useful trai...

### 20. StateWAM: Persistent World State for World Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11841
- **AI 摘要**: 本文提出了一种名为StateWAM的框架，用于世界状态-动作建模，通过互补的状态演化和状态保留来实现。
- **原始摘要**: arXiv:2612.11841v1 Announce Type: new Abstract: World action models (WAMs) couple future observation prediction with action generation, yet this predictive capability does not by itself maintain a wor...

### 21. Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11864
- **AI 摘要**: 该文章讨论了用于轮足机器人敏捷运动控制的统一SE(3)全身轨迹优化和可调整命令模仿学习框架，涉及运动生成和模仿学习。
- **原始摘要**: arXiv:2612.11864v1 Announce Type: new Abstract: Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimi...

### 22. Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11911
- **AI 摘要**: 本文提出了一种新的世界行动模型RoboKata，该模型能够忠实模仿演示动作，避免了现有模型在执行动作时忽略演示动作的问题。
- **原始摘要**: arXiv:2612.11911v1 Announce Type: new Abstract: In-context imitation lets a robot policy perform an unseen task from a single demonstration without finetuning. World action models (WAMs) acquire this...

### 23. PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11964
- **AI 摘要**: 该文章讨论了用于机器人操作的定量物理理解、控制和规划的数据集和基准，填补了现有视觉语言动作基准在定量操作能力方面的空白。
- **原始摘要**: arXiv:2612.11964v1 Announce Type: new Abstract: Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object...

### 24. HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11989
- **AI 摘要**: 该文章讨论了HumanoidDojo，一个用于评估人形机器人全身协调和长期任务的综合基准测试平台，旨在解决现有基准测试中忽略长期协调需求的问题。
- **原始摘要**: arXiv:2612.11989v1 Announce Type: new Abstract: Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compo...

### 25. Kinodynamic Motion Diffusion via Temporal-Difference Learning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12040
- **AI 摘要**: 本文提出了一种新的运动扩散模型TD-MD，该模型通过时差学习来扩展世界模型，使其能够处理未在演示中出现的运动组合。
- **原始摘要**: arXiv:2612.12040v1 Announce Type: new Abstract: Autoregressive motion diffusion models act as kinematic world models, typically controlled through in-distribution conditioning such as a future pose of...

### 26. Same Planned Downtime, Different Risk: Communication Outage Timing in Robot Swarms
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12046
- **AI 摘要**: 该文章讨论了机器人群通信中断顺序对恢复协调性的影响，涉及机器人控制和通信领域。
- **原始摘要**: arXiv:2612.12046v1 Announce Type: new Abstract: Robots in a swarm use messages from their neighbors to move together. When those messages stop arriving, the swarm can lose coordination even though eac...

### 27. Toward Snake-Like Magnetic Microrobots: Fabrication and Assembly of Rigid-Jointed and Compliant Modular Chains
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12058
- **AI 摘要**: 该文章讨论了用于受限环境中的形状可重构和导航的磁性微机器人链的制造和装配，涉及两种架构。
- **原始摘要**: arXiv:2612.12058v1 Announce Type: new Abstract: Snake-like magnetic microrobots composed of interconnected magnetic modules offer potential for shape reconfiguration and navigation in confined environ...

### 28. Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12066
- **AI 摘要**: 该文章讨论了将VLA模型部署到嵌入式硬件上的方法，包括在NVIDIA Jetson Thor和Orin上运行GemNav导航VLA模型。
- **原始摘要**: arXiv:2612.12066v1 Announce Type: new Abstract: Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, whi...

### 29. HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12086
- **AI 摘要**: 本文提出了一种增量层次场景图完成模型HSGC及其引导信念的探索规划器HSGC-Explore，用于有效探索未知环境。
- **原始摘要**: arXiv:2612.12086v1 Announce Type: new Abstract: To explore unseen homes effectively, a service robot must reason beyond its current field of view (FoV). Hierarchical scene graphs (HSGs) compactly repr...

### 30. Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12095
- **AI 摘要**: 该文章讨论了如何使用数字孪生进行程序预演，以解决受空间和时间限制的长期操作中的挑战，提高了成功执行的概率。
- **原始摘要**: arXiv:2612.12095v1 Announce Type: new Abstract: Long-horizon manipulation under spatial and temporal constraints is challenging because early actions change what later actions can do: a placement that...

### 31. FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12106
- **AI 摘要**: 本文介绍了一种名为FireNav的物理基础基准测试，用于解决室内火灾动态环境中多机器人协作导航的系统设计和评估问题。
- **原始摘要**: arXiv:2612.12106v1 Announce Type: new Abstract: Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challengi...

### 32. WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12116
- **AI 摘要**: 本文提出了一种新的多任务视觉语言行动模型WrenchVLA，该模型直接使用末端执行器力矩作为动作空间，利用仅有的运动演示数据进行训练，以直接控制接触力。
- **原始摘要**: arXiv:2612.12116v1 Announce Type: new Abstract: Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajector...

### 33. Scalable Simulation of Humanoid Walking on Sand with Learned Contact
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12146
- **AI 摘要**: 该文章讨论了如何使用Neural Sand Contact (NeSC) 替代MPM中的显式粒子，以减少训练人体机器人在沙子上行走的政策训练成本。
- **原始摘要**: arXiv:2612.12146v1 Announce Type: new Abstract: Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolve...

### 34. Efficient Online Anomaly Recovery from Memory for Robotic Systems
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12156
- **AI 摘要**: 该文章讨论了如何在部署的机器人系统中实现在线异常恢复，涉及模型预测控制器的设计和异常检测。
- **原始摘要**: arXiv:2612.12156v1 Announce Type: new Abstract: Model predictive controllers (MPCs) on deployed robots rely on design-time assumptions: the state estimate is current, the reference is feasible, and th...

### 35. MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12243
- **AI 摘要**: 本文提出了一种MotionAlign框架，用于自动进行人类与机器人之间的空间对齐，利用头显和机器人的RGB-D观测数据及里程计，无需标牌或先验对齐。
- **原始摘要**: arXiv:2612.12243v1 Announce Type: new Abstract: Accurate spatial alignment between heterogeneous agents is essential for human--robot collaboration but remains challenging due to asymmetric sensing pe...

### 36. Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12245
- **AI 摘要**: 文章讨论了一种新的控制屏障函数(CBF)安全滤波方法，用于解决基于扩散的操控控制中保持任务进展的同时确保避碰的挑战。
- **原始摘要**: arXiv:2612.12245v1 Announce Type: new Abstract: Ensuring collision avoidance while maintaining task progress remains a challenge for diffusion-based manipulation control. Constrained state-space plans...

### 37. SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12251
- **AI 摘要**: 本文介绍了一种名为SuperDynamics的方法，通过训练视觉语言模型来学习连续时间的动作函数，以适应不同任务中的运动。
- **原始摘要**: arXiv:2612.12251v1 Announce Type: new Abstract: Implicit policies encode structure in a learned function rather than prescribe each action separately. Yet a single representation must accommodate moti...

### 38. ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12269
- **AI 摘要**: 本文提出了一种结合主动推理和大规模采样概率推理的新型导航框架，用于基于先验地图的机器人导航。
- **原始摘要**: arXiv:2612.12269v1 Announce Type: new Abstract: This work presents a novel navigation framework that integrates active inference with large-scale sampling-based probabilistic inference for range-based...

### 39. AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12289
- **AI 摘要**: 文章讨论了一种名为AgentMimic的方法，该方法通过直接编辑预训练政策的权重来实现不同人形机器人的行为迁移，而无需进行梯度训练。
- **原始摘要**: arXiv:2612.12289v1 Announce Type: new Abstract: Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically require...

### 40. ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12375
- **AI 摘要**: 本文提出了一种新的代理飞行员方法，用于对抗视觉语言动作（VLA）模型和世界动作模型（WAMs），该方法考虑了透视投影、图像重采样引起的光谱频率衰减以及在未校准环境中的动态遮挡。
- **原始摘要**: arXiv:2612.12375v1 Announce Type: new Abstract: Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective...

### 41. Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12425
- **AI 摘要**: 该文章讨论了如何通过视觉-功能语义锚点在不同几何和外观的工具中建立功能对应关系，以实现工具操作知识的跨类别转移。
- **原始摘要**: arXiv:2612.12425v1 Announce Type: new Abstract: Being able to use construction tools is critical for dexterous robotic assistance. Recognising the correct part to grasp is the first step. To avoid man...

### 42. Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12429
- **AI 摘要**: 该文章讨论了一种新的世界模型ContactWM，它通过接触标记来表示环境，能够预测机器人和物体的状态，适用于人形机器人的全身体动交互。
- **原始摘要**: arXiv:2612.12429v1 Announce Type: new Abstract: World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning. However, existing humanoid world...

### 43. Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12431
- **AI 摘要**: 本文提出了一种基于最小坐标预条件器的方法，用于解决接触密集的操纵中，由于旋转导致的顶点轨迹非线性问题。
- **原始摘要**: arXiv:2612.12431v1 Announce Type: new Abstract: Fast and reliable simulation remains challenging for contact-rich manipulation involving articulated mechanisms and thin geometric features, where penet...

### 44. Kinex: One Self-Improving Agent for Every Robot
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12448
- **AI 摘要**: 文章介绍了Kinex代理，它能够为任何基础模型提供一个通用且自我改进的机器人控制框架，适用于各种机器人形态的模拟和现实世界。
- **原始摘要**: arXiv:2612.12448v1 Announce Type: new Abstract: Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesse...

### 45. MARCO: Mission-Aware Runtime Conflict Resolution for Task-Dependent Multi-Robot Systems
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12560
- **AI 摘要**: 本文提出了一种名为MARCO的框架，用于解决任务依赖的多机器人系统在受限环境中执行任务时遇到的共享资源冲突问题。
- **原始摘要**: arXiv:2612.12560v1 Announce Type: new Abstract: Multi-robot systems executing task-dependent missions in constrained environments frequently encounter motion conflicts at shared resources such as aisl...

### 46. HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12561
- **AI 摘要**: 本文提出了一种名为HanToken的紧凑型视觉运动策略，用于双手灵巧模仿，该策略通过共享监督来协调多个手臂和手关节的动作。
- **原始摘要**: arXiv:2612.12561v1 Announce Type: new Abstract: In bimanual dexterous imitation, a policy must coordinate dozens of arm and hand joints from limited demonstrations. Pretraining offers additional exper...

### 47. Spatiotemporal Synchronisation of an Onboard Multisensor System for Railway Perception and Mapping
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12579
- **AI 摘要**: 本文介绍了一种基于多传感器系统的铁路感知和建模方法，包括相机、激光雷达、惯性导航和全球导航卫星系统的时间同步。
- **原始摘要**: arXiv:2612.12579v1 Announce Type: new Abstract: This paper presents a locomotive-mounted multisensor system for railway perception and mapping. The system associates camera, LiDAR, inertial and naviga...

### 48. RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12589
- **AI 摘要**: RoboRAS系统通过统一的校准和领域随机化方法，解决了机器人在现实世界中的应用问题，无需外部测量。
- **原始摘要**: arXiv:2612.12589v1 Announce Type: new Abstract: Collecting real-world interaction data is expensive, limiting the scalability of robotic manipulation policies; synthesizing data at scale in simulation...

### 49. Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12606
- **AI 摘要**: 本文提出了一种基于直接飞行时间（dToF）传感器的几何引导框架，用于解决视觉语言动作（VLA）策略中的近场操作问题。
- **原始摘要**: arXiv:2612.12606v1 Announce Type: new Abstract: Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous...

### 50. HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12609
- **AI 摘要**: 本文介绍了一种基于层次深度强化学习的框架HU2NUT，用于在不平坦地形上进行人类感知的人形机器人导航。
- **原始摘要**: arXiv:2612.12609v1 Announce Type: new Abstract: This article introduces HU2NUT, a hierarchical deep reinforcement learning (H-DRL) framework for HUman-aware HUmanoid Navigation over Uneven Terrain. Co...

### 51. MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12622
- **AI 摘要**: 本文提出了一种新的视频动作捕捉方法MimicPhys，使用可微的世界模型预测控制器的动作，以提高人形机器人的模仿精度。
- **原始摘要**: arXiv:2612.12622v1 Announce Type: new Abstract: Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's contro...

### 52. Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12633
- **AI 摘要**: 该文章讨论了长周期操作中几何工具和局部视觉语言行动策略的协调方法，涉及机器人执行器之间的控制转移。
- **原始摘要**: arXiv:2612.12633v1 Announce Type: new Abstract: Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, w...

### 53. DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12636
- **AI 摘要**: 该文章讨论了一种名为DuoWAM的方法，用于机器人操作中的未来预测表示学习。它在两个层次上学习预测表示：在样本内部学习与相机视图、空间位置和未来时间相关的密集潜在动力学；在样本之间构建行为关系，并使用...
- **原始摘要**: arXiv:2612.12636v1 Announce Type: new Abstract: Future prediction provides a way to learn scene changes for robot manipulation, yet how to use future information in demonstrations to learn representat...

### 54. RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12668
- **AI 摘要**: 该文章讨论了一种名为RAEM的长期机器人操作记忆方法，它结合了检索感知记忆和回顾性奖励学习，用于存储关键帧并根据意义进行索引。
- **原始摘要**: arXiv:2612.12668v1 Announce Type: new Abstract: Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical...

### 55. A Lightweight, Low-power-cost Rotary Electroadhesive Clutch for Wearable Devices
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12671
- **AI 摘要**: 本文提出了一种轻量级、低功耗的旋转电粘合 clutch，旨在解决传统 clutch 技术在重量敏感应用中的局限性。
- **原始摘要**: arXiv:2612.12671v1 Announce Type: new Abstract: Clutches serve as fundamental components in mechanical systems, enabling selective modulation of power transmission pathways through engagement and dise...

### 56. Goal2View: Planning Reachable Views for Object-Goal Navigation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12694
- **AI 摘要**: 该文章讨论了用于家庭机器人目标导航的目标2视图方法，通过链接实例标注的3D网格和导航网格来识别不同高度下的可达位置。
- **原始摘要**: arXiv:2612.12694v1 Announce Type: new Abstract: Object-goal navigation is a key capability for household robots that inspect or retrieve objects. Given a category such as table, even a robot with a ma...

### 57. A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12717
- **AI 摘要**: 本文介绍了一种用于粗粒度模仿学习的数据收集系统，该系统结合了手持抓手和内置定位及注视追踪眼镜，解决了现有便携式接口在不依赖外部跟踪硬件的情况下无法同时捕捉视觉观察、人类注视和准确抓握动作的问题。
- **原始摘要**: arXiv:2612.12717v1 Announce Type: new Abstract: We address the problem of collecting multi-granularity demonstrations for coarse-to-fine imitation learning in robotic manipulation. Such demonstrations...

### 58. ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12760
- **AI 摘要**: 该文章讨论了一种用于手部操作中物体重新定向的视觉-触觉策略学习框架ViTacDex，适用于多种物体和感知条件。
- **原始摘要**: arXiv:2612.12760v1 Announce Type: new Abstract: In-hand object reorientation is a fundamental yet challenging capability for dexterous robot manipulation. Both vision and tactile sensing can provide c...

### 59. Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12764
- **AI 摘要**: 该文章讨论了如何为人类形机器人提供交互力，以便在不显式建模被操纵物体的情况下，为现有动作演示提供交互力。
- **原始摘要**: arXiv:2612.12764v1 Announce Type: new Abstract: Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force informat...

### 60. Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12774
- **AI 摘要**: 该文章讨论了一种名为Forget-Me-Not的架构，用于增强人类机器人在深度图像中学习敏捷全身技能的能力，特别是在面对高部分可观测的现实世界时。
- **原始摘要**: arXiv:2612.12774v1 Announce Type: new Abstract: Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observ...

### 61. Nonlinear Model Order Reduction for Soft Robots: A Kernel-based Approach
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12780
- **AI 摘要**: 该文章讨论了用于软机器人的非线性模型降阶方法，使用核主成分分析来学习变形的紧凑表示。
- **原始摘要**: arXiv:2612.12780v1 Announce Type: new Abstract: The finite element method can accurately simulate soft robot deformation, but its computational cost limits real-time applications. Model order reductio...

### 62. Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12911
- **AI 摘要**: 本文提出了一种名为Embodied Veto的方法，用于视觉语言行动政策的运行时子任务选择，无需训练。
- **原始摘要**: arXiv:2612.12911v1 Announce Type: new Abstract: Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and f...

### 63. PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12919
- **AI 摘要**: 本文介绍了一种名为PreFlight的训练自由接口，用于结合代理的工具-地面空间推理和冻结的VLA动作采样，以提高机器人操作的成功率。
- **原始摘要**: arXiv:2612.12919v1 Announce Type: new Abstract: Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to...

### 64. Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12968
- **AI 摘要**: 该文章讨论了一种名为Motion Atlas的方法，通过结合一个可提示控制器与执行感知搜索，实现了零样本人形机器人控制。
- **原始摘要**: arXiv:2612.12968v1 Announce Type: new Abstract: Motion Atlas enables zero-shot humanoid control by coupling a promptable controller with execution-aware search. The controller is trained end to end on...

### 65. AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12981
- **AI 摘要**: 本文提出了一种名为AeroWAM的世界动作模型，用于长距离空中视觉语言导航，该模型通过整合进度感知来实现长距离指令执行。
- **原始摘要**: arXiv:2612.12981v1 Announce Type: new Abstract: Aerial vision-language navigation opens new opportunities for greater UAV autonomy. However, existing methods focus largely on short-horizon instruction...

### 66. Retrospection, Inspection and Prospection: Holistic Temporal Modeling for Vision-and-Language Navigation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13021
- **AI 摘要**: 该文章讨论了一种名为TriPNav的新型视觉语言框架，用于自动驾驶，旨在解决现有方法在复杂驾驶场景中的不足。
- **原始摘要**: arXiv:2612.13021v1 Announce Type: new Abstract: Large vision-language models (VLMs) have shown promising capabilities in scene understanding, enhancing the explainability of driving behaviors and inte...

### 67. LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13117
- **AI 摘要**: 本文提出了一种新的语言引导六自由度抓取生成方法LOD-Grasp，该方法通过条件扩散学习结构化的部分方向描述，并使用LoRA适应的LLM将自由形式的任务指令映射到学习的条件空间。
- **原始摘要**: arXiv:2612.13117v1 Announce Type: new Abstract: Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientati...

### 68. GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13192
- **AI 摘要**: 本文介绍了一种名为GraphGit的机器人操作系统，它使用场景图记忆和可检查的世界模型来记录和预测任务的下一步。
- **原始摘要**: arXiv:2612.13192v1 Announce Type: new Abstract: Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlight...

### 69. PhysGuide: Steering Robotic Actions through Active Physical Perception
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13239
- **AI 摘要**: 本文介绍了一种通过主动物理感知来指导机器人动作的方法，该方法结合了大型语言模型和Transformer估计器，实现了高准确性的验证。
- **原始摘要**: arXiv:2612.13239v1 Announce Type: new Abstract: Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require qua...

### 70. Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13247
- **AI 摘要**: 该文章讨论了如何使用多模态大型语言模型将任务描述转化为机器人手设计，并结合模拟来指导设计的细化和优化过程。
- **原始摘要**: arXiv:2612.13247v1 Announce Type: new Abstract: Translating a task description into a robotic manipulator design remains challenging, because it requires both extracting the task's physical requiremen...

### 71. Learning to Act from Unified Visual Experience
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13253
- **AI 摘要**: 文章讨论了一种新的方法，通过统一的视觉输入来学习动作，这种方法可以跨越不同的视觉来源和任务状态，从而提高动作预测的准确性。
- **原始摘要**: arXiv:2612.13253v1 Announce Type: new Abstract: While natural language provides a compact interface for task specification, it depends on aligned text annotations and leaves scene-specific geometry an...

### 72. Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13357
- **AI 摘要**: 该文章讨论了如何有效地利用人类和机器人经验进行 embodied 学习，涉及数据特征、人类经验的使用以及预训练策略的研究。
- **原始摘要**: arXiv:2612.13357v1 Announce Type: new Abstract: Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstra...

### 73. WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13359
- **AI 摘要**: 文章讨论了从单目视频生成整身灵活交互的方法，提出了一种新的方法WholeDex，利用抓握几何作为机器人和物体运动之间的双向接口。
- **原始摘要**: arXiv:2612.13359v1 Announce Type: new Abstract: Monocular human videos capture diverse whole-body dexterous manipulation behaviors, yet recovering finger articulation and hand-object geometry remains...

### 74. Stable Deformation Flight of Multilinked Aerial Robots Near Ceilings Considering Ceiling Effect and Rotor-to-Rotor Interference
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13374
- **AI 摘要**: 本文研究了多旋翼无人机在接近天花板飞行时的稳定飞行问题，考虑了天花板效应和旋翼间的干扰，提出了改进的模型来补偿推力。
- **原始摘要**: arXiv:2612.13374v1 Announce Type: new Abstract: Near-ceiling flight is promising for tasks such as structural inspection and manipulation. Multilinked aerial robots can deform their bodies through joi...

### 75. Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13380
- **AI 摘要**: 该文章讨论了一种名为CRISP的方法，用于解决机器人在处理近障碍物时的安全问题。CRISP利用了剩余部分的后缀来指导当前的安全决策，以优化整个任务。
- **原始摘要**: arXiv:2612.13380v1 Announce Type: new Abstract: For robots manipulating near obstacles, a correction that satisfies safety constraints may obstruct later task motion. Many learned policies output acti...

### 76. Lifelong Geometric Optimization of Roadmap Networks Accounting for Multi-Robot Motion Interference and Varying OD Demand
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13398
- **AI 摘要**: 该文章讨论了多机器人系统中路网规划网络的几何优化方法，以应对多机器人运动干扰和OD需求变化的问题。
- **原始摘要**: arXiv:2612.13398v1 Announce Type: new Abstract: Multi-robot systems are widely deployed across real-world automation applications, where efficient fleet coordination relies on predefined graph-structu...

### 77. Division of labour in soft electrostatic muscles
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13415
- **AI 摘要**: 文章讨论了使用电动力学囊和电静摩擦 clutch 分离软肌肉的负载、保持和释放功能的方法。
- **原始摘要**: arXiv:2612.13415v1 Announce Type: new Abstract: Soft robots in contact must move, hold position and yield, but these functions often remain coupled within one actuator. For short-stroke artificial mus...

### 78. LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13438
- **AI 摘要**: 本文介绍了一种名为LeapBot-CE的方法，用于解决远程部署机器人访问大型 embodied 基础模型时，云模型在动作生成前变得过时的问题。
- **原始摘要**: arXiv:2612.13438v1 Announce Type: new Abstract: Remote deployment allows robots to access large embodied foundation models, but inference latency can make cloud representations stale before they are u...

### 79. CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13474
- **AI 摘要**: 本文提出了一种新的自改进代理Dagger框架CoEvoDAgger，用于机器人操作，解决了预训练的视觉语言动作政策在分布偏移状态下难以恢复的问题。
- **原始摘要**: arXiv:2612.13474v1 Announce Type: new Abstract: Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger address...

### 80. Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13510
- **AI 摘要**: 该文章讨论了一种新的视觉-运动接口CIVI，用于学习将力和扭矩信息编码到RGB观察结果中，以便在多接触操作中重用视觉运动策略。
- **原始摘要**: arXiv:2612.13510v1 Announce Type: new Abstract: Visually similar observations can correspond to different contact states and interaction loads in contact-rich manipulation. We present CIVI, a Contact-...

### 81. Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13532
- **AI 摘要**: 本文介绍了一种名为TouchAtlas的大型多模态数据集，用于视觉和触觉语言和动作。同时提出了一个层次化的触觉世界行动建模范式TouchCompass，以在执行和预测水平上关闭触觉反馈循环。
- **原始摘要**: arXiv:2612.13532v1 Announce Type: new Abstract: We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behavior...

### 82. AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13533
- **AI 摘要**: 本文介绍了一种名为AERIS-SLAM的系统，用于在低光和无光环境中进行红外结构SLAM。该系统通过去除投影器响应并跟踪场景边界来工作。
- **原始摘要**: arXiv:2612.13533v1 Announce Type: new Abstract: Active infrared (IR) stereo cameras provide intensity and depth even when lights are absent, making them an alternative for robots in low-light and unli...

### 83. FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13580
- **AI 摘要**: 该文章讨论了一种名为FlashRUA的机器人使用代理系统，通过分离运动执行和视觉停止来解决机器人控制中的延迟和风险问题。
- **原始摘要**: arXiv:2612.13580v1 Announce Type: new Abstract: Robot-Use Agents (RUAs) enable coding Large Language Models (LLMs) to control robots without end-to-end Vision-Language-Action (VLA) or World-Action Mod...

### 84. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13611
- **AI 摘要**: 本文提出了一种新的方法VAGA，用于解决机器人基础模型在执行复杂任务时缺乏子任务标注的问题。
- **原始摘要**: arXiv:2612.13611v1 Announce Type: new Abstract: Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level v...

### 85. The Lunar Underground eXplorer (LUX) Mission Concept
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.11968
- **AI 摘要**: 文章讨论了月球和火星地下洞穴的探索概念，涉及科学价值和人类居住的可能性。
- **原始摘要**: arXiv:2612.11968v1 Announce Type: cross Abstract: Lunar and Martian lava tubes represent some of the most scientifically compelling yet uncharted frontiers in the inner solar system. The protected sub...

### 86. Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12202
- **AI 摘要**: 本文提出了一种名为LISMO的方法，使语音语言模型能够控制整个身体的动作，适用于虚拟角色和人形机器人。
- **原始摘要**: arXiv:2612.12202v1 Announce Type: cross Abstract: Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent should move. Voice largely sets...

### 87. State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12715
- **AI 摘要**: 该文章讨论了一种名为STAMP的框架，用于解决目标导向的多模态规划中的问题，该框架通过优化提议者的任务分布来适应这些限制。
- **原始摘要**: arXiv:2612.12715v1 Announce Type: cross Abstract: Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and action...

### 88. RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12818
- **AI 摘要**: 文章讨论了RoboAct-WorldVLA框架，该框架通过一个潜在的动作理解世界模型来强化动作生成，以提高机器人操作的理解和执行能力。
- **原始摘要**: arXiv:2612.12818v1 Announce Type: cross Abstract: Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to rep...

### 89. XR and AI for Sustainable Building Renovation: An Integrated Measure-Model-Make Approach
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.12850
- **AI 摘要**: 该文章讨论了结合扩展现实（XR）和人工智能（AI）的方法，用于可持续的建筑翻新。方法包括测量、建模和制作三个阶段。
- **原始摘要**: arXiv:2612.12850v1 Announce Type: cross Abstract: Sustainable renovation of existing buildings requires the integration of heterogeneous geometric, thermal, and sensor data with expert knowledge and p...

### 90. Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13060
- **AI 摘要**: 本文提出了一种结合硬件基础、形式逻辑推理和解释性的神经符号框架，用于机器人动作可能性（affordances）的推理。
- **原始摘要**: arXiv:2612.13060v1 Announce Type: cross Abstract: For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and...

### 91. A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13376
- **AI 摘要**: 该文章介绍了一种非视觉的、以自我为中心的预测世界模型，用于RoboCup人形足球比赛，显著降低了模型在机器人硬件上的运行要求。
- **原始摘要**: arXiv:2612.13376v1 Announce Type: cross Abstract: Robots in the real world need to make decisions in a chaotic environment, sometimes so quickly that they cannot afford the processing time of a large...

### 92. Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13645
- **AI 摘要**: 本文提出了一种基于稀疏自动编码器的机器人行为控制方法，通过在推理时间进行微调来改善VLA模型的解释性。
- **原始摘要**: arXiv:2612.13645v1 Announce Type: cross Abstract: Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLM...

### 93. Dynamic-Dark SLAM: RGB-Thermal Cooperative Robot Vision Strategy for Multi-Person Tracking in Both Well-Lit and Low-Light Scenes
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2025年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2503.12768
- **AI 摘要**: 该文章讨论了一种利用RGB和热成像相机进行多人体跟踪的方法，特别是在明亮和低光环境下的表现。
- **原始摘要**: arXiv:2503.12768v4 Announce Type: replace Abstract: In robot vision, thermal cameras hold great potential for recognizing humans even in complete darkness. However, their application to multi-person t...

### 94. Rapid generative design of task-tailored manipulators
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2509.13077
- **AI 摘要**: 该文章讨论了通过学习逆运动学来自动设计和优化特定环境下的机器人形态的方法，旨在克服传统制造周期长和定制硬件成本高的问题。
- **原始摘要**: arXiv:2509.13077v2 Announce Type: replace Abstract: Although robotic manipulators are used in an ever-growing range of applications, robot manufacturers typically follow a "one-size-fits-all" philosop...

### 95. EC3R-SLAM: Efficient and Consistent Monocular Dense SLAM with Feed-Forward 3D Reconstruction
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2510.02080
- **AI 摘要**: 本文提出了一种无需校准的单目密集SLAM框架EC3R-SLAM，该框架能够在保持高定位精度的同时减少GPU内存使用和降低延迟。
- **原始摘要**: arXiv:2510.02080v2 Announce Type: replace Abstract: The application of monocular dense Simultaneous Localization and Mapping (SLAM) is often hindered by high latency, large GPU memory consumption, and...

### 96. PhDHOI: Physics-Driven Executable Hand-Object Interaction via Physics-in-the-Loop Optimization
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2601.18121
- **AI 摘要**: 该文章讨论了一种通过物理仿真优化手-物体交互的方法，旨在提高交互的物理准确性。
- **原始摘要**: arXiv:2601.18121v2 Announce Type: replace Abstract: Dexterous hand manipulation increasingly relies on large-scale motion datasets with precise hand-object trajectory data. However, existing resources...

### 97. Consistency-Aware Whole-body Control for Safe and Efficient Sequential Mobile Manipulation in Semi-Static Environments
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2603.10227
- **AI 摘要**: 本文提出了一种面向半静态环境下的移动操作控制框架，旨在解决机器人在执行长时序任务时遇到的环境不一致问题。
- **原始摘要**: arXiv:2603.10227v2 Announce Type: replace Abstract: Mobile manipulators executing long-horizon sequential tasks often operate in semi-static environments where objects are relocated, introduced, or re...

### 98. GLidE-SLAM: GL-Accelerated Indirect-Direct Embedded SLAM
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2607.16897
- **AI 摘要**: 本文介绍了一种名为GLidE-SLAM的视觉SLAM框架，该框架通过分离架构实现了GPU加速的直接跟踪和保留完整的间接管道用于地图扩展和全局一致性。
- **原始摘要**: arXiv:2607.16897v2 Announce Type: replace Abstract: With the growing demand for robotics, autonomous drones, and wearable extended reality systems, the deployment of Visual SLAM on embedded devices re...

### 99. WorldScape Policy 2.0: Empowering Steerable World Action Modeling with Reasoning-Augmented Memory and In-Context Learning
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2607.18840
- **AI 摘要**: 本文提出了一种名为WorldScape Policy 2.0的WAM模型，该模型通过增强的记忆和上下文学习来提高机器人操作的可控性。
- **原始摘要**: arXiv:2607.18840v4 Announce Type: replace Abstract: World Action Models (WAMs) offer a promising paradigm for robotic manipulation by jointly modeling visual state transitions and robot actions. Howev...

### 100. EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2608.22449
- **AI 摘要**: 文章讨论了一种名为EMPIRE的方法，用于从自体观察预测灵巧的手部动作，该方法引入了显式的手动规划作为中间表示。
- **原始摘要**: arXiv:2608.22449v2 Announce Type: replace Abstract: Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems. Existing VLM-based methods typica...

### 101. Agentic Scaling of Embodied Tasks in Simulation for Synthetic Data Collection and Policy Evaluation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.26046
- **AI 摘要**: 该文章讨论了在模拟环境中扩展可执行任务的方法，以减少实际任务实例的创建成本。
- **原始摘要**: arXiv:2611.26046v3 Announce Type: replace Abstract: Scaling embodied interaction data requires a broad collection of usable tasks, yet specifying and validating each task instance remains costly. We p...

### 102. Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.27182
- **AI 摘要**: 文章讨论了一种新的机器人代理训练方法，该方法允许代理在人类干扰下自主触发中断，以减少决策过程中的盲区。
- **原始摘要**: arXiv:2611.27182v4 Announce Type: replace Abstract: Agent harnesses are turn-based: the agent acts, waits for the result, then reasons. When the action invokes a pretrained robot policy, such as a vis...

### 103. SuperNav-1.5: Structured Spatial Memory for Agentic Navigation Systems
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.29912
- **AI 摘要**: 本文提出了一种新的导航系统SuperNav-1.5，其具有结构化的空间记忆，能够有效处理跨会话和多个目标物体的导航问题。
- **原始摘要**: arXiv:2611.29912v3 Announce Type: replace Abstract: This paper addresses the challenge of scene-level memory design for efficient navigation across sessions and successive object goals. Recent methods...

### 104. CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.30449
- **AI 摘要**: 该文章讨论了CHAMP框架，用于协调人形机器人在人类环境中的步行和精细操作，通过预训练视觉语言模型预测未来动作来实现。
- **原始摘要**: arXiv:2611.30449v2 Announce Type: replace Abstract: Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments. A key challenge is learning mo...

### 105. Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.30997
- **AI 摘要**: 本文提出了一种新的方法Robo-MOPD，用于将多个领域专家合并为一个通用的计划者，以解决机器人在不同领域中训练的问题。
- **原始摘要**: arXiv:2611.30997v2 Announce Type: replace Abstract: General-purpose robots have long been a central goal in robotics, and agentic robotics pursues this goal with planners (such as GPT-6 Astra and Clau...

### 106. SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.35507
- **AI 摘要**: 本文介绍了一种无需机器人参与的后训练框架SteerUMI，使用分布式手持通用操作界面UMI设备进行政策引导，通过AR指导和异步评估提供反馈，用于支持数据收集和政策更新。
- **原始摘要**: arXiv:2611.35507v2 Announce Type: replace Abstract: Adapting vision-language-action (VLA) models to a deployment requires demonstrations that cover the states the policy actually visits, yet robot-exe...

### 107. PartSLAM: Unsupervised Part-based Scene Modeling for Fast Succinct Map Matching
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2023年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2306.10782
- **AI 摘要**: 本文提出了一种新的无监督部分基础场景建模方法，用于快速简洁的地图匹配问题，该方法使用输入和已知参考地图之间的常见模式发现技术。
- **原始摘要**: arXiv:2306.10782v4 Announce Type: replace-cross Abstract: In this paper, we explore the challenging 1-to-N map matching problem, which exploits a compact description of map data, to improve the scalab...

### 108. The Shawshank Redemption of Embodied AI: Understanding and Benchmarking Indirect Environmental Jailbreaks
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2025年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2511.16347
- **AI 摘要**: 本文提出了一种新的间接环境监狱逃脱（IEJ）攻击方法，用于测试和评估基于视觉语言模型的机器人系统的安全性。
- **原始摘要**: arXiv:2511.16347v2 Announce Type: replace-cross Abstract: The adoption of Vision-Language Models (VLMs) in embodied AI agents introduces new safety risks such as jailbreaking. Prior embodied jailbreak...

### 109. MotionPyramid: Decide Slowly, Track Fast with Coarse-to-Fine Humanoid Motion Tokens
- **来源**: arXiv cs.RO (机器人) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2606.20705
- **AI 摘要**: 本文提出了一种名为MotionPyramid的方法，用于在人类形机器人控制器和跟踪器之间进行决策和反馈。该方法通过在三个不同的细节级别上使用代码来实现，每0.8秒、0.16秒和20毫秒刷新一次，这些代码是从参考运动中计算出来的。
- **原始摘要**: arXiv:2606.20705v2 Announce Type: replace-cross Abstract: How often does a controller need to speak to a humanoid tracker, the policy that makes the robot follow a reference motion, and what should it...

### 110. NeuralSkeleton: Generative Skeleton Prediction for Heuristic Rectilinear Steiner Minimum Arborescence Construction
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.13547
- **AI 摘要**: 本文提出了一种基于学习的RSMA构建方法NeuralSkeleton，通过生成模型预测连接热图来生成RSMA骨架，实验表明其在总线长度方面显著优于现有的启发式算法。
- **原始摘要**: arXiv:2612.13547v1 Announce Type: cross Abstract: The construction of Rectilinear Steiner Minimum Arborescence (RSMA) is critical in modern chip design flow. Exact RSMA methods suffer from prohibitive...

### 111. SpikePID: Real-Time Neuromorphic Cluster Counting in Future Drift Chambers
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2611.00104
- **AI 摘要**: 该文章讨论了一种基于神经形态计算的SNNs方法，用于未来高能粒子探测器中的簇计数任务。
- **原始摘要**: arXiv:2611.00104v2 Announce Type: replace-cross Abstract: Cluster counting ($dN/dx$) measures discrete ionization occurrences along a charged particle track traversing a gaseous medium and is currentl...

### 112. Self-Improvement in the Physical WorldSkild Team·Dec 9, 2026FlowDPG uses reinforcement learning to improve flow-matching robot policies from real-world experience.
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/self-improvement-physical-world
- **AI 摘要**: FlowDPG团队使用强化学习从实际经验中改进流匹配机器人的策略。

### 113. Making Agentic Robotics Safer with OpenShellSkild Team·Dec 1, 2026Skild runs agent-written robot code inside an OpenShell sandbox, so a coding agent can adapt to new tasks while its…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/openshell
- **AI 摘要**: 文章讨论了Skild团队如何使用OpenShell沙箱来运行由机器人编写代码的代理，以适应新的任务，从而提高机器人安全性。

### 114. Physical Self-PlaySkild Team·Sep 23, 2026A breakthrough post-training result for physical AI via self-play: a strong base model like S1 can learn to complete…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/physical-self-play
- **AI 摘要**: 文章讨论了通过自玩方式在物理AI领域取得的突破性成果，强调了像S1这样的基础模型能够学习完成复杂的任务。

### 115. Introducing S1: In-Context Learning for RoboticsSkild AI Team·Aug 18, 2026S1 is our flagship robotic foundation model, built from the ground up as an in-context learner: show it a single video…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/s1
- **AI 摘要**: S1是Skild AI团队推出的一款机器人基础模型，它是为了解决机器人学习问题而构建的。

### 116. Skild AI Acquires Zebra Technologies' Robotics Arm to Bring Omni-Bodied Intelligence to WarehousesSkild AI Team·Apr 15, 2026Skild AI has acquired the robotics division of Zebra Technologies (formerly Fetch Robotics) to deploy our omni-bodied…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/skild-zebra
- **AI 摘要**: Skild AI通过收购Zebra Technologies的机器人部门，计划在仓库中部署其全身体智。

### 117. The Reindustrial Revolution: Partnering with ABB Robotics, Universal Robots, and NVIDIASkild AI Team·Mar 19, 2026Skild AI is partnering with ABB Robotics and Universal Robots to deploy its omni-bodied Skild Brain across industries…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/reindustrial-revolution
- **AI 摘要**: Skild AI与ABB Robotics和Universal Robots合作，利用其Omni-Bodied Skild Brain技术在多个行业中部署。

### 118. The case for an omni-bodied robot brainSkild AI Team·24 Sep, 2025We created a universe with 100,000 different robots and trained our AI to control them all. After a millenia of…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/omni-bodied
- **AI 摘要**: 文章讨论了Skild AI团队创建了一个包含100,000个不同机器人的宇宙，并训练AI控制它们。文章标题暗示了一种全身体机器人大脑的可能性。

### 119. One Model, Any Scenario: End-to-end Locomotion from VisionSkild AI Team·6 Aug, 2025We present a single model that can perform end-to-end locomotion from visual inputs.
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.skild.ai/blogs/one-policy-all-scenarios
- **AI 摘要**: 文章介绍了AI团队提出的单模型解决方案，该模型可以从视觉输入完成端到端的移动任务。

### 120. OpenClaw and OpenClaw API: The Complete Guide
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/what-is-openclaw
- **AI 摘要**: 本文为OpenClaw和OpenClaw API提供了全面指南。

### 121. Clawdbot in 2026: From Concept to OpenClaw Implementation
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/clawdbot-moltbot-openclaw-tutorial
- **AI 摘要**: 本文讨论了Clawdbot从概念到OpenClaw实现的过程。

### 122. NEO’s Hands | An API to the Physical WorldWe’re excited to announce our breakthrough 25 Degree of Freedom (DOF), tendon-driven hands for the NEO humanoid platform– achieving near human-level dexterity, strength, safety, and reliability.JUL 09 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/neos-hands
- **AI 摘要**: NEO发布了25自由度的肌腱驱动手，用于NEO人形平台，实现了接近人类的灵活性、力量、安全性和可靠性。

### 123. The 1X World Model Lab | Est. 20261X Launches World Model Lab to Scale Humanoid Intelligence, Appoints Sam Sinha as Head of World Models and Founding ResearcherJUN 04 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-world-model-lab
- **AI 摘要**: 1X世界模型实验室于2026年成立，专注于人形机器人的智能扩展，并任命Sam Sinha为世界模型负责人。

### 124. 1X & NVIDIA Research CollaborationThe 1X AI Team and NVIDIA GEAR Lab collaborate on advancing AI in robotics, spending a week in employees homes teaching NEO Gamma to do the dishes.MAR 18 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1X-NVIDIA-Research-Collaboration
- **AI 摘要**: 1X与NVIDIA研究团队合作，一周内让NEO Gamma机器人在员工家中学习洗碗。

### 125. 1X Acquires Kind Humanoid1X and Kind Humanoid is Joining Forces to Build Humanoids Alongside HumansJAN 27 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-acquires-kind-humanoid
- **AI 摘要**: 1X公司收购Kind Humanoid，并与之合作共同开发人形机器人，与人类一起工作。

### 126. Podcast: 1X CEO, Bernt Børnich on the Venture Europe PodcastIn the latest episode of the Venture Europe Podcast, Bernt Børnich, CEO of 1X, sits down with host Calin Fabri to explore the evolving world of humanoid robotics.MAY 02 '241X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-ceo-bernt-bornich-on-the-venture-europe-podcast
- **AI 摘要**: 1X CEO Bernt Børnich在Venture Europe Podcast中讨论人形机器人领域的演变。

### 127. NEO Factory | Building Your NEOThe NEO Factory in Hayward, California is America’s first true vertically integrated high-volume humanoid robot factory.APR 30 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/neo-factory
- **AI 摘要**: NEO Factory是美国首个真正的垂直整合高产量人形机器人工厂。

### 128. 2023-12-15UBTECH Robotics Collaborates with the University of Hong Kong for Joint Research on Human-like Visual Perception
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.ubtrobot.com/en/about/news/493495795167301
- **AI 摘要**: UBTECH Robotics与香港大学合作进行人类视觉感知的联合研究。

### 129. Kung Fu Meets SpringUnitree Spring Festival Gala Robots Present "Cyber Real Kung Fu" in the Year of the HorseLearn More >
- **来源**: Unitree (宇树科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.unitree.com/news/38
- **AI 摘要**: 文章内容与机器人表演有关，但没有提及具体的技术细节或应用，因此无法归类为具身智能、AI芯片、编译器、光计算、军事技术、经济或时政。文章标题和摘要也未提及模型、工程实践或解决方案。

### 130. Six AGIBOT G2 Robots Complete 1,730 Tasks in 24-Hour Shanghai Convenience Store Trial2026-11-06
- **来源**: Agibot (智元机器人) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://agibot.com/news/newsroom/post-134
- **AI 摘要**: 六台AGIBOT G2机器人在上海便利店进行了24小时任务试验，完成了1730项任务。

### 131. AGIBOT Unveils GO-3 Preview, Takes Top Spot on Three Embodied AI Benchmarks2026-10-29
- **来源**: Agibot (智元机器人) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://agibot.com/news/newsroom/post-133
- **AI 摘要**: 智元机器人发布AGIBOT GO-3预览版，并在三项具身智能基准测试中名列前茅。

### 132. How Much Work Do Robots Really Deliver? The Thinking Behind Worken2026-10-29
- **来源**: Agibot (智元机器人) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://agibot.com/news/newsroom/post-132
- **AI 摘要**: 文章讨论了机器人实际完成的工作量，涉及机器人技术的思考。

### 133. The First Disaggregated Inference Demo for AI Agents Is Live
- **来源**: SambaNova (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://sambanova.ai/blog/first-disaggregated-inference-demo-for-ai-agents-live
- **AI 摘要**: 文章讨论了首个AI代理的解耦推理演示，这与具身智能相关。

## 🏷️  AI芯片

**48 篇文章**

### 1. SSD pricing relief could be coming as flash pricing plummets more than 20% in spot market as demand weakens
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 16:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/ssds/ssd-pricing-relief-could-be-coming-as-flash-pricing-plummets-more-than-20-percent-in-spot-market-as-demand-weakens-ddr5-memory-spot-prices-also-slip-by-just-over-4-percent
- **AI 摘要**: 本文讨论了SSD和DDR5内存价格的波动情况，指出闪存价格在现货市场中下跌超过20%，而需求减弱。
- **原始摘要**: A sustained drop in NAND flash spot prices has reached a head this week, with TrendForce reporting a drop of over 20% for 512Gb TLC wafers over the past week.

### 2. MiniMax open-sources MFlashKV, software that lets AI chips read SSDs directly
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 13:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost
- **AI 摘要**: MiniMax发布了一种软件MFlashKV，能够使AI芯片直接读取SSD，从而解决AI芯片内存瓶颈问题。这种方法的成本仅为HBM的176倍，但保持了与HBM相似的性能。
- **原始摘要**: MiniMax open-sourced MFlashKV, software that lets Nvidia GPUs and Huawei Ascend 950 chips read and write NVMe SSD blocks themselves.

### 3. Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245%
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:12:12 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html
- **AI 摘要**: Broadcom在2026年第四季度的财报中表现强劲，AI芯片销售额飙升245%，达到223亿美元。公司还宣布了至2027年底的200亿美元股票回购计划。
- **原始摘要**: Broadcom's earnings report lands as AI buildout concerns continue to spark an extended selloff.

### 4. Broadcom Touts Gains Against Nvidia Chips in Upbeat AI Outlook
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:18:03 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/broadcom-s-forecast-tops-estimates-in-sign-of-further-ai-inroads
- **AI 摘要**: 博通预测人工智能计算收入将激增，得益于客户胜利和市场份额增长，这些增长是针对英伟达销售的那些芯片。
- **原始摘要**: Broadcom Inc. predicted a surge in revenue from artificial intelligence computing, fueled by customer wins and market-share gains against the kinds of chips that Nvidia Corp. sells.

### 5. New U.S. Export Rules Push China's Advanced Chips Back Home
- **来源**: TrendForce Insights (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:00:44 GMT (今天)
- **类型**: blog
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://insights.trendforce.com/p/new-us-export-rules-push-chinas-advanced
- **AI 摘要**: 文章讨论了美国新出口规则对中国的半导体产业影响，特别是对中国本土的晶圆厂和OSAT（原始设备制造商）的订单增加，但受限于光刻工具、光阻剂和HBM等关键组件，这些组件的供应可能成为瓶颈。文章还提到了对中国本土供应链需求的吸收能力依赖于这些组件的本地化进展。
- **原始摘要**: Domestic foundries and OSATs gain orders, but lithography tools, photoresist, and HBM limit how much they can absorb.

### 6. The x86-64 levels do not match the hardware
- **来源**: Daniel Lemire's blog (TIER2)
- **发布日期**: Wed, 09 Dec 2026 12:58:29 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://lemire.me/blog/2026/12/09/the-x86-64-levels-do-not-match-the-hardware/
- **AI 摘要**: 本文讨论了在编译代码以适用于x86-64处理器时，需要决定编译器可以使用的指令集级别。如果目标是较旧的x86-64处理器，二进制文件可以在所有地方运行，但无法利用较新处理器提供的大部分功能。如果目标是较新的处理器，二进制文件可能在较旧的机器上崩溃。
- **原始摘要**: When you compile code for x86-64 processors, you must decide which instructions the compiler may use. If you target the oldest x86-64 processors, your binary runs everywhere, but it cannot use most of...

### 7. Signal And Power Integrity In The Era Of AI And Chiplets
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:03:20 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/signal-and-power-integrity-in-the-era-of-ai-and-chiplets/
- **AI 摘要**: 本文讨论了芯片let集成对AI系统信号和电源完整性的影响，包括跨接、电容性负载、阻抗不连续性、信号损失、时序和电源供应引起的抖动等问题。
- **原始摘要**: Addressing SI/PI challenges in chiplet-based AI systems, including crosstalk, capacitive loading, impedance discontinuities, signal loss, timing, and power delivery. The post Signal And Power Integrit...

### 8. Data Center Evolution: DDR5 Dual In-Line Memory Modules Advance Server Performance
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:02:34 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/data-center-evolution-ddr5-dual-in-line-memory-modules-advance-server-performance/
- **AI 摘要**: 本文探讨了DDR5双列直插内存模块如何满足持续运行的AI工作负载对带宽、容量、低延迟和能效的更高要求。
- **原始摘要**: How DDR5 DIMMs address the growing demands for memory bandwidth, capacity, low latency, and energy efficiency in agentic AI workloads. The post Data Center Evolution: DDR5 Dual In-Line Memory Modules...

### 9. Efficient Computer: A Data Flow Approach To Edge AI’s Energy Problem
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:01:37 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/efficient-computer-a-data-flow-approach-to-edge-ais-energy-problem/
- **AI 摘要**: Efficient Computer公司推出了一种新的芯片设计方法，旨在提高边缘AI系统的能效。该公司表示，其通用数据流芯片可以比标准GPU提高100倍的能效。该公司表示，其方法与传统的冯·诺依曼模型有很大不同。
- **原始摘要**: A Carnegie Mellon spinout wants to power the next wave of robots, drones, and physical AI. The post Efficient Computer: A Data Flow Approach To Edge AI’s Energy Problem appeared first on Semiconductor...

### 10. Chimera GPNPU Versus SIMT For Edge Inference
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:01:27 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/chimera-gpnpu-versus-simt-for-edge-inference/
- **AI 摘要**: 本文讨论了SIMT处理器和Chimera GPNPU在边缘推理中的性能对比，指出SIMT处理器通过在运行时做出决策来实现通用性，而Chimera GPNPU则在硬件层面进行优化。
- **原始摘要**: Where the difference is measurable. The post Chimera GPNPU Versus SIMT For Edge Inference appeared first on Semiconductor Engineering....

### 11. Optimize AI Data Center Compute From Chip to Rack
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:01:16 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/optimize-ai-data-center-compute-from-chip-to-rack/
- **AI 摘要**: 本文探讨了如何通过硅到系统的策略来优化AI数据中心的计算能力，该策略旨在管理从芯片到机架的整个基础设施中的功率、冷却、内存和互连限制，以实现更高的每瓦性能和更多的可用计算容量。
- **原始摘要**: Maximizing performance per watt while managing power, thermal, memory, and interconnect constraints from chip to rack. The post Optimize AI Data Center Compute From Chip to Rack appeared first on Semi...

### 12. Blog Review: Dec. 9
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 09 Dec 2026 08:01:07 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/blog-review-dec-9-3/
- **AI 摘要**: 文章主要讨论了芯片创业公司的成功要素、PCIe的可信设备接口安全协议、生产零件批准流程的重要性、以及NSA对后量子密码学的推动。文章涉及芯片设计和制造领域。
- **原始摘要**: Startup success; confidential computing; production part approval; post-quantum cryptography; testing Wi-Fi 8. The post Blog Review: Dec. 9 appeared first on Semiconductor Engineering....

### 13. Ultrafast Frontier Inference: Cerebras Deep Dive at Hot Chips 2026August 25, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 25, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ultrafast-frontier-inference-cerebras-deep-dive-at-hot-chips-2026
- **AI 摘要**: 文章讨论了Cerebras在Hot Chips 2026上关于Ultrafast Frontier Inference的研究。

### 14. Introducing Cerebras CS-4:  The Fastest AI Just Got FasterAugust 18, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 18, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/introducing-cerebras-cs-4
- **AI 摘要**: 文章介绍了Cerebras CS-4，这是最快的AI芯片，性能进一步提升。

### 15. NewsJune 30, 2026Frontier Inference ClustersWe co-design chips, racks, software, and manufacturing methods so frontier models can run with best-in-class throughput, latency, cost, and power efficiency for both prefill and decode workloads.

Earlier this year our A0 silicon came back from TSMC N4P, and today we are busy validating our first rack-scale product with customers to fulfill $1B in demand.

We’re a team of 400+ engineers from NVIDIA, Google TPUs, Broadcom, SK Hynix, TSMC, and more. We’ve raised $800M across four unannounced financings, including a strategic investment from VentureTech Alliance. We’re excited to deepen our partnership with the world’s leading semiconductor manufacturer.
- **来源**: Etched (TIER1)
- **发布日期**: une 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://etched.com/progress/progress/frontier-inference-clusters
- **AI 摘要**: 本文介绍了团队在Frontier Inference Clusters方面的进展，包括芯片设计、软件开发和制造方法，旨在实现高性能、低延迟、低成本和低功耗的模型运行。团队成员来自NVIDIA、Goog...

### 16. Gemma 4 on Cerebras—The Fastest Inference is Now MultimodalJune 29, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 29, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/gemma-4-on-cerebras-the-fastest-inference-is-now-multimodal
- **AI 摘要**: 文章讨论了Gemma 4在Cerebras上的应用，强调其在多模态推理方面的速度提升。

### 17. Which is faster: Kimi K2.6 on Cerebras or Gemini Flash?June 05, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 05, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/which-is-faster-gemini-3-5-flash-or-kimi-k2-6-on-cerebras
- **AI 摘要**: 对比Kimi K2.6和Gemini Flash的性能，文章讨论了在Cerebras上的运行速度。

### 18. Cerebras and Upstage Bring Ultra-Fast AI to South KoreaJuly 10, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 10, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-and-upstage-bring-ultra-fast-ai-to-korea
- **AI 摘要**: 文章提到Cerebras和Upstage将超快速AI带到了韩国，内容与AI芯片相关。

### 19. First Look @ Gemma 4 on Cerebras: 3 Fast Multimodal Apps We BuiltJuly 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/first-look-gemma-4-on-cerebras-3-fast-multimodal-apps-we-built
- **AI 摘要**: 文章讨论了Cerebras Gemma 4芯片上构建的三个快速多模态应用。

### 20. Fast inference is going mainstream — the Cerebras ecosystem is scaling accessApril 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ecosystem
- **AI 摘要**: 文章讨论了Cerebras生态系统如何扩大对快速推理的支持。

### 21. Partner Spotlight: Armis + Cerebras Enable Teams Build and Secure Software FasterMarch 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/partner-spotlight-armis
- **AI 摘要**: 文章提到Armis和Cerebras的合作，旨在帮助团队更快地构建和保护软件。关键词包括软件、构建、保护、团队、更快。

### 22. The GPU Is Being Split in HalfMarch 26, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 26, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference
- **AI 摘要**: 文章讨论了GPU的分割技术，摘要主要集中在技术细节上，未涉及AI模型、芯片、编译器等具体技术领域。

### 23. Cerebras is coming to AWSMarch 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-is-coming-to-aws
- **AI 摘要**: 文章摘要：Cerebras将入驻AWS。

### 24. StackAI × Cerebras: enabling the fastest inference for enterprise AI agentsJanuary 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/stackai-cerebras-enabling-the-fastest-inference-for-enterprise-ai-agents
- **AI 摘要**: StackAI与Cerebras合作，加速企业AI代理的推理速度。

### 25. Precision As You Need: A Stochastic-Computing Mixture-of-Precision Neural Network Accelerator
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12358
- **AI 摘要**: 该文章讨论了一种通过随机计算（Stochastic Computing）实现动态精度的神经网络加速器PaYN，旨在解决传统二进制硬件中精度资源的局限性。
- **原始摘要**: arXiv:2612.12358v1 Announce Type: new Abstract: Arithmetic precision is a primary lever for saving energy and reducing latency in deep neural network (DNN) inference, but on conventional binary hardwa...

### 26. XDOTP16: A Packed-INT16 Dot-Product Custom Instruction for a Five-Stage RISC-V Pipeline on a Zynq UltraScale+ FPGA
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12488
- **AI 摘要**: 该文章介绍了一种新的RISC-V指令XDOTP16，用于在Zynq UltraScale+ FPGA上实现五阶段流水线处理器，支持RV32I指令集。
- **原始摘要**: arXiv:2612.12488v1 Announce Type: new Abstract: This paper presents XDOTP16, a custom RISC-V instruction that computes the dot product of two packed pairs of signed 16-bit integers, and its integratio...

### 27. Gannet: Accelerating Full-Batch GCN Training on Multi-SLR FPGAs
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12701
- **AI 摘要**: 本文提出了一种用于全批量训练图卷积网络（GCN）的高效多SLR FPGA加速器，旨在解决全批量训练过程中遇到的工作集大、图不规则性和离线存储器流量等问题。
- **原始摘要**: arXiv:2612.12701v1 Announce Type: new Abstract: Graph Neural Networks (GNNs) have been immensely successful in social network analytics, molecular property prediction, etc. However, GNN processing inh...

### 28. A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12722
- **AI 摘要**: 本文提出了一种基于分块的稀疏分层GQA算法和加速器THiS，用于处理长上下文的大型语言模型（LLM），以减少KV缓存的开销。
- **原始摘要**: arXiv:2612.12722v1 Announce Type: new Abstract: Grouped-query attention (GQA) reduces LLM KV-cache overhead via KV-head sharing, but conventional head-centric sparse-attention accelerators underutiliz...

### 29. Architecture-aware Kimi Delta Attention Inference on AMX CPUs
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12960
- **AI 摘要**: 文章讨论了如何在AMX CPU上设计Kimi Delta Attention的推理核，以减少GPU到CPU的迁移带来的延迟问题。
- **原始摘要**: arXiv:2612.12960v1 Announce Type: new Abstract: Contemporary CPUs equipped with Intel Advanced Matrix Extensions (AMX) bring substantial matrix compute to LLM inference, while Kimi Delta Attention (KD...

### 30. PolyPUM: High Performance Processing-Using-DRAM via Dynamic Number Representation Selection
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12989
- **AI 摘要**: 本文介绍了一种名为PolyPUM的方法，用于选择最佳的数字表示来优化基于DRAM的处理（PUD）架构，以提高性能、能效和面积效率。
- **原始摘要**: arXiv:2612.12989v1 Announce Type: new Abstract: Processing-using-DRAM (PUD) uses analog DRAM operation to perform massively parallel logic operations with high throughput and energy efficiency at low...

### 31. FPGAI: Executable Tensor Contracts for Architecture-Aware FPGA Compilation, Separating Source Conformance from Hardware Realization
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.13340
- **AI 摘要**: 文章讨论了如何使用FPGAI编译器将神经网络映射到FPGA，该编译器通过添加执行合同来优化内存管理和硬件实现。
- **原始摘要**: arXiv:2612.13340v1 Announce Type: new Abstract: Mapping neural networks to field-programmable gate arrays (FPGAs) changes not only where computations execute, but also when intermediate values become...

### 32. From Unstructured Sparsity to Structured Execution for Sparse-Dense Matrix Multiplication on CPUs
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.13422
- **AI 摘要**: 本文提出了一种新的方法BRIK，用于在CPU上优化稀疏矩阵乘法操作（SpMM），该方法通过HiBIT格式来暴露局部稀疏结构，实现SIMD执行。
- **原始摘要**: arXiv:2612.13422v1 Announce Type: new Abstract: General-purpose Sparse-dense Matrix Multiplication, or SpMM, is a fundamental kernel in scientific computing and deep learning. We propose BRIK, a tunin...

### 33. HyperWeave: A Python-to-FPGA Framework for Composing Hyperdimensional Computing Applications
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.13618
- **AI 摘要**: 本文介绍了一种名为HyperWeave的Python到FPGA框架，用于组合高维计算应用，该框架同时具备应用层面的可组合性和自动硬件优化能力。
- **原始摘要**: arXiv:2612.13618v1 Announce Type: new Abstract: Hyperdimensional computing (HDC) is a brain-inspired computing paradigm that performs element-wise operations over high-dimensional vectors, often using...

### 34. HINT: Reducing Memory Overheads in a Disaggregated Quantum Memory Hierarchy
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.12161
- **AI 摘要**: 本文研究了使用分离式内存层次结构的容错量子计算机，其中计算子系统使用具有高指令吞吐量的硬件（例如超导体）实现，而内存子系统使用具有高存储容量的硬件实现。
- **原始摘要**: arXiv:2612.12161v1 Announce Type: cross Abstract: Fault-Tolerant Quantum Computers (FTQCs) use error correction to protect program qubits throughout program execution. Modern FTQC architectures use th...

### 35. Blaze: Portable ML Compilation From Plain Loops for Humans and Agents
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.13627
- **AI 摘要**: 本文介绍了一种名为Blaze的语言，用于将简单的数学循环转换为适用于多种硬件的机器学习指令级编译器。
- **原始摘要**: arXiv:2612.13627v1 Announce Type: cross Abstract: Machine learning operators are simple mathematical loops, yet fast execution depends on hardware-specific memory hierarchies, matrix instructions, and...

### 36. Chiplet3D: Performance- and Thermal-Aware Floorplanning for 3D Chiplet Design
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2607.09742
- **AI 摘要**: 文章讨论了3D芯片封装设计中的热管理策略，提出了Chiplet3D框架以优化工作负载完成时间和峰值温度。
- **原始摘要**: arXiv:2607.09742v2 Announce Type: replace Abstract: 3D chiplet integration brings communicating components closer together, but concentrates power within a limited footprint and complicates heat remov...

### 37. MonteBianco: an LLM pipeline to translate the Xiangshan CPU from Chisel to readable SystemVerilog
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.04389
- **AI 摘要**: 该文章介绍了MonteBianco项目，通过Claude Code翻译器将XiangShan CPU从Chisel转换为可读的SystemVerilog，显著减少了模块数量并提高了代码质量。
- **原始摘要**: arXiv:2612.04389v2 Announce Type: replace Abstract: Open-source RISC-V cores like XiangShan are written in Chisel, and whose firtool backend ultimately emits flattened, monomorphized SystemVerilog (SV...

### 38. Repurposing Microcontroller Graphics Engines for Deep Learning Inference
- **来源**: arXiv cs.AR (硬件架构) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.10988
- **AI 摘要**: 本文探讨了将微控制器图形引擎重新设计为深度学习推理加速器的可能性，尽管这一领域尚未被广泛探索。
- **原始摘要**: arXiv:2612.10988v2 Announce Type: replace Abstract: Modern wearable devices and home appliances increasingly incorporate display screens to visualize information. These displays are driven by a graphi...

### 39. Pauli Abstractions for Quantum Circuits
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://arxiv.org/abs/2612.11797
- **AI 摘要**: 本文提出了一种新的量子电路抽象方法——Pauli抽象，该方法借鉴了Clifford表征，旨在优化量子电路。
- **原始摘要**: arXiv:2612.11797v1 Announce Type: new Abstract: One of the most important problems in quantum computing is ensuring that a quantum computation, typically represented as a circuit, fits within the conf...

### 40. FeaturedSteel: Scaling Simulation Across Robots, Tasks, and WorldsSkild Team·Nov 2026Together with NVIDIA, we're introducing Steel, a GPU-accelerated rigid-body dynamics solver for the open-source Newton physics engine, delivering 3.8× PhysX's simulation…Read article →
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.skild.ai/blogs/steel
- **AI 摘要**: 文章介绍了Skild团队与NVIDIA合作推出的新一代物理引擎Steel，该引擎加速了开源Newton物理引擎的刚体动力学求解器，提升了3.8倍的物理模拟性能。

### 41. AI chip startup d-Matrix shifts into high gear as business expands
- **来源**: D-Matrix (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.d-matrix.ai/announcements/ai-chip-startup-d-matrix-shifts-into-high-gear-as-business-expands/
- **AI 摘要**: 文章摘要：AI芯片初创公司d-Matrix业务扩展，文章主要讨论了AI芯片的发展。

### 42. 2026-09-11越过山丘，天地俊秀——燧原科技（688801.SH）正式登陆科创板​2026年9月11日，中国上海——上海燧原科技股份有限公司（股票简称：燧原科技；股票代码：688801）正式在上海证券交易所科创板鸣锣上市。从2018年3月开启创业征程，到2026年9月叩开资本市场大门，燧原科技用八年半时间，成长为国产算力崛起浪潮中的标杆企业之一，完成了企业资本化规模化发展的关键蜕变。燧原科技董事长赵立东：在产业发展机遇与国家政策导向的双重驱动下，国产AI芯片赛道正迎来黄金发展期了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.enflame-tech.com/news/news/2026-09-11
- **AI 摘要**: 燧原科技在2026年9月11日正式登陆科创板，成为国产算力崛起浪潮中的标杆企业之一。

### 43. 2026-12-02壁仞科技入选港交所人工智能指数、半导体指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/tvd6nz6o5x3evc4mt6ty5aea/
- **AI 摘要**: 壁仞科技入选港交所人工智能指数和半导体指数，文章主要涉及公司入选指数信息。

### 44. 2026-09-10壁仞科技与上海大学共建“集成电路智能芯片联合实验室”
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/ushlilpreh47xrx99u9oljkh/
- **AI 摘要**: 壁仞科技与上海大学共建‘集成电路智能芯片联合实验室’，聚焦智能芯片领域研究。

### 45. 2026-09-07一图读懂壁仞科技2026年半年度报告
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/gix30jnrvumo1yi3qi24qhkk/
- **AI 摘要**: 摘要内容：2026-09-07一图读懂壁仞科技2026年半年度报告。

### 46. Solve NCCL Communication Issues Faster with Runtime Diagnostics
- **来源**: NVIDIA Technical Blog (TIER1)
- **发布日期**: 2026-12-09T18:09:51Z (今天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/
- **AI 摘要**: 本文讨论了NVIDIA的NCCL库，该库用于优化多GPU和多节点通信，文中介绍了如何使用运行时诊断来更快地解决NCCL通信问题。
- **原始摘要**: The NVIDIA Collective Communication Library (NCCL) implements multi-GPU and multi-node communication primitives optimized for NVIDIA GPUs and networking. When......

### 47. DeepSeek's Reported 160,000-Chip Huawei Cluster in Inner Mongolia
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-09-08
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://deepseek.ai/blog/deepseek-huawei-ascend-160000-chip-cluster
- **AI 摘要**: 文章提到华为在内蒙古的一个约1GW的站点中部署了至少160,000个Ascend 950DT加速器，用于推理而非训练。这与AI芯片相关。
- **原始摘要**: At least 160,000 Ascend 950DT accelerators at a ~1 GW site in Ulanqab — earmarked for inference, not training. What is reported, what is confirmed, and what it means for API capacity.

### 48. DeepSeek's Reported 160,000-Chip Huawei Cluster in Inner Mongolia
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-09-08
- **类型**: research
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://deepseek.ai/blog/deepseek-huawei-ascend-160000-chip-cluster
- **AI 摘要**: 文章提到华为在内蒙古的一个约1GW的站点中部署了至少160,000个Ascend 950DT加速器，用于推理而非训练。这与AI芯片相关。
- **原始摘要**: At least 160,000 Ascend 950DT accelerators at a ~1 GW site in Ulanqab — earmarked for inference, not training. What is reported, what is confirmed, and what it means for API capacity.

## 🏷️  编译器

**4 篇文章**

### 1. Bril: An Intermediate Language for Teaching Compilers
- **来源**: Adrian Sampson's blog (TIER2)
- **发布日期**: 2024-07-26T00:00:00+00:00
- **类型**: blog
- **优先级**: medium
- **分类**: 编译器
- **链接**: https://www.cs.cornell.edu/~asampson/blog/bril.html
- **AI 摘要**: 本文介绍了一种名为Bril的编译器中间语言，它是专门为教学编译器课程设计的。Bril语言旨在让学习者快速上手，并且易于与其他组件集成，同时保持语义简单和语法规则。
- **原始摘要**: I created a new intermediate language, called Bril, for teaching my funky open-source, hands-on compilers course. Because it’s for education, Bril prioritizes simplicity and regularity over more typic...

### 2. Line Connectivity Is All You Need to Compile Quantum Conditionals
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 编译器
- **链接**: https://arxiv.org/abs/2612.11763
- **AI 摘要**: 该文章讨论了量子条件语句的编译方法，提出了一种使用最少CNOT门和T门的线性电路方案。
- **原始摘要**: arXiv:2612.11763v1 Announce Type: new Abstract: Quantum conditionals (multi-controlled X gates) are widely used in quantum algorithms, but restricted qubit connectivity makes their compilation costly....

### 3. Making Sense of NCCL: An Operational Semantics for NVIDIA's Collective Communications Library
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 编译器
- **链接**: https://arxiv.org/abs/2612.12035
- **AI 摘要**: 该文章讨论了NVIDIA的NCCL库的正式语义，这是关于编译器的。
- **原始摘要**: arXiv:2612.12035v1 Announce Type: new Abstract: The NVIDIA Collective Communications Library (NCCL) provides communication between GPUs and is the backend preferred by machine learning frameworks for...

### 4. Three Million Models Are Not Three Million Compilation Problems
- **来源**: arXiv cs.PL (编程语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 编译器
- **链接**: https://arxiv.org/abs/2612.12042
- **AI 摘要**: 文章讨论了大规模语言模型的编译问题，并指出其可以归类为编译器类别。
- **原始摘要**: arXiv:2612.12042v1 Announce Type: new Abstract: Public model repositories now host millions of machine learning models, spanning sub-billion to trillion-parameter systems. Examining the decoder-only L...

## 🏷️  军事技术

**44 篇文章**

### 1. Multiple Megaspeed employees at heart of Nvidia chip smuggling scandal report to Chinese intelligence, report claims
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 12:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.tomshardware.com/tech-industry/policy/multiple-megaspeed-employees-at-heart-of-nvidia-chip-smuggling-scandal-report-to-chinese-intelligence-report-claims-trump-repeatedly-spoke-of-jensen-huangs-woman-problems-rather-than-national-security
- **AI 摘要**: 该文章内容涉及军事技术方面的信息，具体为涉及Nvidia芯片的走私丑闻，与军事技术相关。
- **原始摘要**: Intelligence analysts are also trying to figure out if Megaspeed was established for the sole purpose of smuggling AI chips into China.

### 2. Nvidia Outlines New Risks to Its Business in Filing
- **来源**: The New York Times HomePage (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:51:18 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.nytimes.com/2026/12/09/technology/nvidia-risks-business-filing.html
- **AI 摘要**: 文章提到Nvidia因国家安全和向中国走私芯片的问题而受到审查，现在表示可能还有更多问题会浮出水面。这与AI芯片相关，但更偏向于军事技术领域。
- **原始摘要**: The A.I. chip maker, which has been under scrutiny over U.S. national security and chip smuggling to China, said “additional matters may come to light” as it reviews its business.

### 3. How to Schedule a RAPIDS or DEERS ID Card Appointment for Military IDs
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:37:57 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/paycheck-chronicles/2015/02/17/rapids-appointment-scheduler-ids
- **AI 摘要**: 本文介绍了如何通过RAPIDS或DEERS系统为军队ID卡预约。RAPIDS是一个国防部管理的系统，用于管理人员识别和身份验证。
- **原始摘要**: Use the RAPIDS Appointment Scheduler to find a military ID office, schedule a USID appointment, and confirm or cancel it online.

### 4. West’s plans to deploy military in Ukraine become more tangible — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:10:49 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2232139
- **AI 摘要**: 文章内容主要关于西方国家在乌克兰部署军事力量的计划变得更加具体，由俄罗斯外交官Yulia Zhdanova在欧洲安全与合作组织论坛上表示。文章主题与军事技术相关。
- **原始摘要**: According to Yulia Zhdanova, the plenary session of the European Parliament in Strasbourg has once again focused on the expansion of the mandate of the EU mission to provide military assistance to Ukr...

### 5. Air Force Ranks: Enlisted, Officer Ranks and Insignia
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:48:52 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/air-force/ranks
- **AI 摘要**: 本文是一篇关于美国空军军衔的指南，介绍了从初级军衔到高级军衔的详细信息，包括军衔结构、薪资等级、标志以及晋升路径。
- **原始摘要**: All Air Force ranks in order with insignia, abbreviations, and promotion timelines plus new warrant officer track.

### 6. World transformation order to be accompanied by spikes in tensions — Russian intel chief
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:17:02 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2232115
- **AI 摘要**: 这篇文章讨论了俄罗斯情报部门负责人关于世界秩序变化将伴随紧张局势的言论，强调了现代科技尤其是人工智能的发展对全球局势的影响。文章主题与军事技术相关。
- **原始摘要**: Sergey Naryshkin also emphasized that adding the factor of modern technological development, primarily artificial intelligence, which scales up and accelerates all processes, makes it clear that "peac...

### 7. One of suspects in Nord Stream blasts had military training in Germany
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:38:37 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/society/2232099
- **AI 摘要**: 文章提到一名涉嫌破坏北溪管道的嫌疑人曾在德国接受军事训练。文章主题属于军事技术类别。
- **原始摘要**: The witness said that the Ukrainian was a junior lieutenant in the Ukrainian Armed Forces, a combat engineer, and knew how to handle explosives

### 8. Army Ranks in Order: Enlisted, Warrant & Officer Insignia
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:26:29 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/army/ranks
- **AI 摘要**: 本文介绍了美国陆军的军衔体系，包括从E-1到E-9的士兵军衔和W-1到W的准尉军衔。文章还提到了军衔的结构、薪资等级和晋升路径。
- **原始摘要**: Every U.S. Army rank from Private (E-1) to General (O-10), with insignia images, pay grades and abbreviations in one chart.

### 9. How to Watch the 2026 Army-Navy Game: Streaming and Radio
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:15:37 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/how-to-follow-army-vs-navy-game-all-to-know
- **AI 摘要**: 文章主要介绍了2026年12月12日的陆军-海军比赛，比赛将在美国东海岸的新泽西州举行。比赛将通过CBS体育平台和Paramount+进行直播。文章提到了比赛的特殊意义，即在9/11事件25周年纪念日举行。
- **原始摘要**: How to watch the 127th Army-Navy game Dec. 12 at MetLife Stadium, with CBS streaming options, radio stations, new uniforms and series history.

### 10. Death by Firing Squad: Eddie Slovik Became the Only U.S. Soldier Executed for Desertion in WWII
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:09:02 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/death-firing-squad-eddie-slovik-became-only-us-soldier-executed-desertion-wwii
- **AI 摘要**: Eddie Slovik因多次逃兵被判处死刑，成为二战后美国唯一因逃兵被处决的士兵。他的故事通过一部1974年的电影《执行私兵索维》（Private Slovik）被世人所知。
- **原始摘要**: Eddie Slovik confessed in writing and refused five offers of leniency. How he became the only US soldier executed for desertion since the Civil War.

### 11. US General to Lead 500-Troop Gaza Force, but Role of American Troops Unclear
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:36:57 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.military.com/us-general-to-lead-500-troop-gaza-force-but-role-of-american-troops-unclear
- **AI 摘要**: 美国陆军中将杰西普·杰弗斯表示，一支由美国领导的部队将派遣多达500名士兵前往加沙地区，以配合以色列新政府的计划。然而，美国士兵在这一行动中的具体角色尚不清楚。
- **原始摘要**: Army Maj. Gen. Jasper Jeffers said a U.S.-led force will deploy up to 500 troops to Gaza within 60 days as Israel prepares a new government.

### 12. Second reconnaissance plane spotted curling Russia’s Kaliningrad Region in 24 hours
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:17:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2232013
- **AI 摘要**: 文章内容主要描述了美国的一架电子侦察机在俄罗斯的加里宁格勒地区进行了两次飞行，引起了关注。这与AI技术无关，应归类为军事技术。
- **原始摘要**: A Boeing RC-135U Combat Sent aircraft, which took off from the Mildenhall air base, is currently circling the Kaliningrad Region in Lithuanian and Polish air spaces and over international waters in th...

### 13. Russia to showcase leading warship models at VietNam Defense Expo
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:35:46 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2231983
- **AI 摘要**: 俄罗斯将参加越南国防展，展示其海军战舰模型。此次展览将于2026年12月10日至13日在越南胡志明市举行。俄罗斯的统一造船公司将在其展位上展出从潜艇到水面作战舰艇和无人水面舰艇的十一种军事装备。
- **原始摘要**: The United Shipbuilding Corporation will participate in the VietNam Defense Expo 2026, which will take place in Hanoi from December 10-13

### 14. Putin addresses winter provisions for Russian army, strikes on Ukraine’s defense industry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:45:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2231957
- **AI 摘要**: 俄罗斯总统普京在会议上强调，俄罗斯军队需要在冬季得到充足的物资供应。他还指示军队继续打击乌克兰的国防工业。
- **原始摘要**: The complete liberation of the territory of the Donetsk People’s Republic from the enemy is one of the top priorities in the special military operation, the Russian leader emphasized

### 15. Russia to debut Sokol X-wing recon drone at exhibition in Vietnam
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:17:21 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2231945
- **AI 摘要**: 俄罗斯将在越南国防展览会上首次展示多功能无人侦察无人机Sokol，该无人机采用独特的X形气动配置。
- **原始摘要**: The multifunctional Sokol unmanned aerial system is designed with a tandem X-shaped aerodynamic configuration, which is unusual for reconnaissance drones

### 16. Rubicon Center drones upgraded constantly — Russian deputy defense chief
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:09:19 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2231937
- **AI 摘要**: 俄罗斯副国防部长表示，Rubicon中心的无人机正在不断升级并按序列供应给无人系统单位。这些无人机在测试场地和作战区进行评估。
- **原始摘要**: According to Alexey Krivoruchko, drones arriving for testing are first evaluated at test ranges and then in combat zones

### 17. Russia knows well its adversary’s condition — Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:22:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2231903
- **AI 摘要**: 文章内容主要关于俄罗斯总统普京在军事会议上的讲话，提到了对乌克兰军事工业综合体和后勤基础设施的打击。文章主题与军事技术相关。
- **原始摘要**: The Russian president indicated that strikes must continue against Ukraine’s military-industrial complex

### 18. UK maintains course toward ‘strategic defeat’ of Russia — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 01:30:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2232181
- **AI 摘要**: 文章内容主要涉及英国和法国之间的电话会议引发的事件，以及俄罗斯外交官对此的评论。这与军事技术相关。
- **原始摘要**: According to Maria Zakharova, the steps taken and statements made by Britain, following the scandal over a leaked transcript of a conversation between the leaders of France and the UK, have confirmed...

### 19. BAE Systems secures $90m contract for Danish CV90 simulators
- **来源**: Army Technology (MILITARY)
- **发布日期**: 2026-12-10
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.army-technology.com/news/bae-systems-denmark-cv90-simulators/
- **AI 摘要**: BAE Systems获得了9000万美元的合同，用于丹麦CV90模拟器。

### 20. Pilotless Black Hawk completes autonomous mission in US Army test
- **来源**: Army Technology (MILITARY)
- **发布日期**: 2026-12-10
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.army-technology.com/news/us-army-blackhawk-autonomous-test/
- **AI 摘要**: 文章内容提到了无人直升机在美军测试中的自主任务完成情况，这与军事技术相关。

### 21. House, Senate lawmakers propose restricting T-7 training over pressing concerns
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:47:32 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/house-senate-lawmakers-propose-restricting-t-7-training-over-pressing-concerns/
- **AI 摘要**: 美国国会两院正在考虑禁止新飞行员在T-7红鹰训练机上飞行，直到空军确认该飞机的关键问题得到解决。T-7是由波音制造的训练机，面临飞行安全、开发和操作方面的挑战。
- **原始摘要**: Breaking Defense reported in June that the Air Force’s forthcoming training jet faces a series of challenges....

### 22. As NATO group takes over from US Army’s Ukraine outfit, allies ‘stepping up’: Official
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:36:19 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/as-nato-group-takes-over-from-us-armys-ukraine-outfit-allies-stepping-up-official/
- **AI 摘要**: 美国军方表示，尽管美国陆军已经解散了其在乌克兰的支援小组，但美国仍然有能力继续支持乌克兰，并从中学习战场经验。美国官方表示，美国仍然保留着支持乌克兰所需的武器、情报共享和从乌克兰战争中学到的经验。
- **原始摘要**: The official said the US retains “capabilities” to support Ukraine and learn their hard-won battlefield lessons....

### 23. Pentagon adopts ‘incorrect targeting,’ retires ‘friendly fire’ after F-16 shot down
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:26:21 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/commentary/2026/12/09/pentagon-adopts-incorrect-targeting-retires-friendly-fire-after-f-16-shot-down/
- **AI 摘要**: 文章内容主要描述了2006年一次空袭事件，涉及F-16战斗机误击友军的情况。这与军事装备、武器系统和国防相关。
- **原始摘要**: "Incorrect targeting" and the "fog of conflict" have been adopted by the Pentagon to describe Monday's friendly-fire incident in which a U.S. F-16 was shot down by another U.S. aircraft.

### 24. Space Force developing new plan to expand US launch capacity
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:16:31 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/space-force-developing-new-plan-to-expand-us-launch-capacity/
- **AI 摘要**: Space Force正在制定一项新计划，以扩大美国的发射能力。该计划旨在帮助Space Force应对行业内的瓶颈，包括提高对商业提供商的支持和探索新的行业合作伙伴关系。
- **原始摘要**: While stressing that he is “not really worried yet” about the impending launch crunch, Chief of Space Operations Gen. Doug Schiess said it is “a concern” going forward....

### 25. US Navy to eliminate ‘most’ post-shakedown availability for Virginia-class subs
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:27:11 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/naval/2026/12/09/us-navy-to-eliminate-most-post-shakedown-availability-for-virginia-class-subs/
- **AI 摘要**: 美国海军将取消大部分弗吉尼亚级潜艇的后下水可用性，这被视为对潜艇维护和操作的一次重大改变。
- **原始摘要**: The U.S. Navy is “waiving” goodbye to post-shakedown availability for “most Virginias,” according to Vice Adm. Rick Seif.

### 26. US Air Force needs multiple large combat drone designs for different missions, general says
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:26:56 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/09/us-air-force-needs-multiple-large-combat-drone-designs-for-different-missions-general-says/
- **AI 摘要**: 美国空军需要多种大型战斗无人机设计以适应不同的任务，一位三星级将军表示。
- **原始摘要**: The general overseeing Air Force weapons testing defended the service's recent decision to launch a new fighter drone acquisition effort to replace the MQ-9 Reaper.

### 27. Army to test aerial jammer at Fort Bragg this spring
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:21:59 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/army-to-test-aerial-jammer-at-fort-bragg-this-spring/
- **AI 摘要**: 美国陆军计划在2026年春季在布拉格堡进行其新兴的长程空中电子战系统的测试。该系统名为LRAEW，也称为Medusa，是为第18空中步兵师准备的紧急能力采购项目。LRAEW系统是基于商业解决方案的模块化平台，旨在提供电子战态势感知以及非动能能力。
- **原始摘要**: The Long-Range Airborne Electronic Warfare is the follow-on program to the now-discontinued Multi-Function EW Air Large, a pod that was mounted on the MQ-1C Gray Eagle....

### 28. Rep. Joe Courtney on Navy shipbuilding, bipartisan priorities and Trump’s battleship
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:51:43 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/rep-joe-courtney-on-navy-shipbuilding-bipartisan-priorities-and-trumps-battleship/
- **AI 摘要**: 本文讨论了美国民主党即将控制国会后的海军舰船建设项目，以及对特朗普级战舰的疑虑。
- **原始摘要**: The Connecticut lawmaker shares some of his priorities for the Navy as Democrats prepare to take control of Congress....

### 29. US Army ‘absolutely failed’ to learn Ukraine’s counter-drone lessons, experts tell Congress
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:42:57 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/09/us-army-absolutely-failed-to-learn-ukraines-counter-drone-lessons-experts-tell-congress/
- **AI 摘要**: 美国陆军在学习乌克兰反无人机经验方面‘完全失败’，专家在国会听证会上表示。
- **原始摘要**: Retired Rear Adm. Mark Montgomery told lawmakers the U.S. still hasn’t absorbed Ukraine’s counter-drone lessons, leaving American forces exposed in the Gulf.

### 30. SPACECOM reveals ‘Project Pericles,’ its orbital warfighting plan
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:40:27 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/spacecom-reveals-project-pericles-its-orbital-warfighting-plan/
- **AI 摘要**: 文章提到US SPACECOM正在开发三个关键的人工智能工具来加速应对威胁的规划和流程，这是其‘Project Pericles’计划的一部分。文章主题与军事技术相关。
- **原始摘要**: Outgoing SPACECOM chief Gen. Stephen Whiting also said that the command is developing three key AI tools to speed planning and processes for responding to threats....

### 31. Military acquisition reforms risk keeping old system ‘under a new label,’ GAO says
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:12:25 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/pentagon/2026/12/09/military-acquisition-reforms-risk-keeping-old-system-under-a-new-label-gao-says/
- **AI 摘要**: 美国国防部计划对武器采购系统进行改革，但政府问责局认为这可能只是用新名字来维持旧系统。这一观点引发了对军事采购流程的担忧。
- **原始摘要**: The military services’ plans to overhaul an outdated weapons acquisition system may amount to more of the same under a new name, according to the office.

### 32. France starts work on ground-launched deep-strike ballistic missile for 2035
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:28:15 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/09/france-starts-work-on-ground-launched-deep-strike-ballistic-missile-for-2035/
- **AI 摘要**: 法国启动了一项开发地面发射常规弹道导弹的项目，计划在2035年完成。
- **原始摘要**: France has kicked off a program to develop a ground-launched conventional ballistic missile with a range of 2,500 kilometers (1,553 miles).

### 33. USAF Fighter Drones Flying 1,700 Miles Unescorted Across The Country Is A Big Deal
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:58:55 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/uncategorized/usaf-fighter-drones-flying-1700-miles-unescorted-across-the-country-is-a-big-deal
- **AI 摘要**: 美国空军的无人战斗机自行跨州飞行1700英里，这是未来作战的重要意义。
- **原始摘要**: The Air Force's Collaborative Combat Drones deploying across the country on their own has significant future operational implications. The post USAF Fighter Drones Flying 1,700 Miles Unescorted Across...

### 34. Peru signs deal to double F-16 buy, totaling 24 jets
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:53:39 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/peru-signs-deal-to-double-f-16-buy-totaling-24-jets/
- **AI 摘要**: 秘鲁与洛克希德·马丁公司签署协议，将F-16战斗机购买数量从12架增加到24架，总价值15亿美元。这笔交易包括工业补偿协议，包括无人机工厂和发动机制造设施。
- **原始摘要**: The agreement comes after an initial contract for 12 F-16s was met with controversy in Lima, leading to the resignations of Peru’s defense and foreign ministers....

### 35. France Eyes Conventional Medium-Range Ballistic Missile Capability
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:41:09 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/land/france-eyes-conventional-medium-range-ballistic-missile-capability
- **AI 摘要**: 法国正在研发一种中程常规战术弹道导弹，以打击俄罗斯深处的目标。
- **原始摘要**: France is looking to get back into the tactical ballistic missile game with a medium-range conventional weapon that can strike deep into Russia. The post France Eyes Conventional Medium-Range Ballisti...

### 36. US Navy successfully tests new missile launcher to boost NATO’s power at sea
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:35:14 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/09/us-navy-successfully-tests-new-missile-launcher-to-boost-natos-power-at-sea/
- **AI 摘要**: 美国海军在加利福尼亚成功测试了一种新的柔性甲板发射系统，该系统用于发射一种为北约开发的改进型海响尾蛇导弹。测试中，改进型海响尾蛇导弹从新的柔性甲板发射系统中成功发射。此次测试提升了北约在海上力量。
- **原始摘要**: The U.S. Navy led a series of successful live-fire tests that saw a RIM-162 Evolved Sea Sparrow Missile shot from a new flexible deck launching system.

### 37. The Pentagon needs $45B in new missile money, comptroller says
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:34:19 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/the-pentagon-needs-45b-in-new-missile-money-comptroller-says/
- **AI 摘要**: 文章主要讨论了美国国防部门对导弹资金的需求，以及美国国会需要尽快提供资金以更新其武器库。文章未涉及AI技术相关内容。
- **原始摘要**: Comptroller Jules Hurst recently laid out what he thinks the Pentagon needs when it comes to munitions funding....

### 38. Amid Iranian threat, underwater drones ‘only thing’ clearing mines: Navy secretary
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 13:20:00 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/amid-iranian-threat-underwater-drones-only-thing-clearing-mines-navy-secretary/
- **AI 摘要**: 美国和盟友现在完全依赖无人潜水器来清除伊朗的水雷，因为常规的扫雷舰和直升机在霍尔木兹海峡的‘受争议环境’中太危险。负责海军事务的代理部长洪超在国防论坛上表示，只有无人潜水器在海湾成功地进行了扫雷任务。
- **原始摘要**: US and allied Mine Countermeasures ships aren’t survivable in “contested environments,” the acting Navy Secretary said, and even helicopters towing acoustic sleds would “get shot down.”...

### 39. Romania joins Germany in buying air-defense tech for Black Sea operations
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 12:17:16 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/09/romania-joins-germany-in-buying-air-defense-tech-for-black-sea-operations/
- **AI 摘要**: 罗马尼亚计划从空客公司购买两套防空导弹操作中心系统，用于黑海地区的军事行动。这标志着罗马尼亚加入了德国的行列，购买此类技术。
- **原始摘要**: The Romanian Ministry of National Defence plans to buy two Surface-to-Air Missile Operations Center (SAMOC) systems from Airbus Defence and Space, setting up a joint procurement with Germany.

### 40. Germany Revives Army Air Defense Force To Counter Drone Threat
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 12:08:26 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/land/germany-revives-army-air-defense-force-to-counter-drone-threat
- **AI 摘要**: 德国正在重建其陆军防空部队，以应对无人机和其他威胁，这些威胁暴露了北约地面防御中的关键漏洞。
- **原始摘要**: Germany is rebuilding its Army Air Defense Force, dismantled 15 years ago, as drones and other threats expose critical gaps in NATO’s ground-based defenses. The post Germany Revives Army Air Defense F...

### 41. Denmark adjusts defense investments: Fewer tanks, more drones for army and hybrid naval fleet
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 11:00:00 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/denmark-adjusts-defense-investments-fewer-tanks-more-drones-for-army-and-hybrid-naval-fleet/
- **AI 摘要**: 丹麦国防部长宣布将减少传统平台如坦克的采购，增加无人机和新技术的投资。这是基于乌克兰战争中新技术应用的经验。
- **原始摘要**: “Experiences from the war in Ukraine show how technology is being used in new ways. I saw this myself when I was in Ukraine last week – and to an extent we have not seen before,” the Danish defense mi...

### 42. How Lockheed is approaching the growing missile and missile defense market
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 10:45:00 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://breakingdefense.com/2026/12/how-lockheed-is-approaching-the-growing-missile-and-missile-defense-market/
- **AI 摘要**: 文章讨论了洛克希德马丁公司在导弹和导弹防御市场中的策略，涉及市场看法、成本削减以及推动未来导弹和导弹防御技术发展的技术。
- **原始摘要**: From missile defense economics to the complexities of global supply chains, a key Lockheed official discusses how they’re responding to a changing market....

### 43. General Atomics “Enthusiastic” About Railgun Renaissance That Goes Beyond The United States
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 08:21:50 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/sea/general-atomics-enthusiastic-about-railgun-renaissance-that-goes-beyond-the-united-states
- **AI 摘要**: 文章主要讨论了特朗普级战舰对海军电磁炮项目的推动，同时提到了全球趋势下出口客户对电磁炮的兴趣。这与军事装备和武器系统相关。
- **原始摘要**: The Trump class battleship has breathed new life into Navy railgun ambitions, but global trends also point to export customers. The post General Atomics “Enthusiastic” About Railgun Renaissance That G...

### 44. New Radio Frequency-Guided Anti-Air Interceptor Fits Into 70mm Rocket Pods
- **来源**: The War Zone (MILITARY)
- **发布日期**: Tue, 08 Dec 2026 19:10:23 -0500 (昨天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/air/new-radio-frequency-guided-anti-air-interceptor-fits-into-70mm-rocket-pods
- **AI 摘要**: 文章描述了一种新的基于射频的反空拦截器，可以集成到70毫米火箭弹中，以解决激光制导火箭在反无人机武器中的局限性。
- **原始摘要**: A 70mm fire-and-forget interceptor would address key limitations with laser-guided rockets that have become popular anti-drone weapons. The post New Radio Frequency-Guided Anti-Air Interceptor Fits In...

## 🏷️  经济

**54 篇文章**

### 1. Jensen Huang Takes a Pay Cut, Other Nvidia Execs Get Additional Compensation
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T22:47:42Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/briefings/jensen-huang-takes-pay-cut-nvidia-execs-get-additional-compensation
- **AI 摘要**: Nvidia公司宣布Jensen Huang因违反公司规定而辞职，并失去约1.89亿美元的未授予股票奖励。尽管被重新任命，Huang表示他将减少自己的年度基本工资。
- **原始摘要**: Nvidia said Wednesday that Jensen Huang resigned last month due to violations of Nvidia’s code of conduct and conflict of interest policy, thus forfeiting unvested Nvidia share awards worth approximat...

### 2. Broadcom Posts Better Than Projected Q4 Growth
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T21:30:08Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/briefings/broadcom-posts-better-projected-q4-growth
- **AI 摘要**: 博通在2022年第四季度的营收达到354亿美元，同比增长近一倍，净利润达到157亿美元，同比增长85%。其中AI芯片业务营收达到223亿美元，同比增长245%。
- **原始摘要**: Broadcom reported a better-than-projected fiscal fourth quarter, for the period ending Nov. 1, with revenue nearly doubling to $35.4 billion. Net income rose 85% to $15.7 billion. Revenue from Broadco...

### 3. Tether’s Capital Cushion Squeezed by Crypto Market Rout
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T19:07:17Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/articles/tethers-capital-cushion-squeezed-crypto-market-rout
- **AI 摘要**: Tether的稳定币发行商在最近的加密货币市场暴跌中损失了大量资金，其用于支持USDT稳定币的超额资本从9月底的80亿美元减少到60亿美元以上。这引发了对Tether储备的质疑，可能会影响稳定币行业的信心。
- **原始摘要**: The recent crypto market rout has hurt the value of the holdings of Tether, the world’s biggest stablecoin issuer. Tether said Wednesday its cushion of excess capital that backs its USDT stablecoins h...

### 4. Nscale’s Anyscale Acquisition Falls Apart
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T16:22:42Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/briefings/nscale-calls-anyscale-acquisition
- **AI 摘要**: Nscale公司宣布终止收购Anyscale公司的计划，这对其计划成为一家垂直整合的AI计算服务提供商的计划造成了重大打击。同时，Nscale公司的IPO计划也处于停滞状态。
- **原始摘要**: UK-based neocloud Nscale has ended plans to acquire AI software firm Anyscale, the companies announced on Wednesday, a major blow to Nscale’s plans to turn itself into a vertically integrated AI compu...

### 5. Nvidia says in delayed 10-Q that SEC, DOJ and Commerce are investigating matters related to Megaspeed and others
- **来源**: CNBC Top News (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:08:58 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cnbc.com/2026/12/09/nvidia-files-delayed-10-q-after-jensen-huang-return.html
- **AI 摘要**: Nvidia在SEC的延迟10-Q文件中表示，SEC和其他多个州的监管机构正在调查与Megaspeed相关的问题。文件还提到了投资者对AI基础设施支出可持续性和客户获取回报能力的担忧。
- **原始摘要**: The Nvidia finance team was working overnight to meet the filing deadline, according to a person familiar with the matter.

### 6. US Stock Futures Rise After Fed Hike, Nvidia Gains: Markets Wrap
- **来源**: Bloomberg Markets (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:05:36 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/stock-market-today-dow-s-p-live-updates
- **AI 摘要**: 美国股市期货在联邦储备提高利率后上涨，因国债收益率下降提振了股市，市场对央行控制通胀的决心充满信心。
- **原始摘要**: US equity-index futures advanced as falling Treasury yields buoyed equities after the Federal Reserve raised interest rates as expected, boosting confidence in the central bank’s determination to brin...

### 7. Chip Pioneer Tsu-Jae King Liu on Current AI Landscape
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:01:02 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/chip-pioneer-tsu-jae-king-liu-on-current-ai-landscape-video
- **AI 摘要**: Tsu-Jae King Liu在文章中讨论了AI支出是否能带来足够的回报，因为领先芯片的成本正在上升。她提到公司越来越多地合作以优化软件和硬件，例如Adobe与苹果和NVIDIA合作，为特定的工作负载定制创意软件。她还与Romaine Bostick进行了《The Close》的讨论。
- **原始摘要**: Tsu-Jae King Liu discusses whether AI spending can deliver adequate returns as leading-edge chip costs rise. Liu says companies are increasingly partnering to co-optimize software and hardware, citing...

### 8. Fed Raises Rates as Warsh Signals More Hikes in 2027
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:49:04 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/the-close-12-9-2026-video
- **AI 摘要**: 本文摘要介绍了多位金融专家对利率政策的讨论，包括Lael Brainard、Phoebe White、Saira Malik等人的观点。
- **原始摘要**: The Close brings you the latest news and analysis leading up to the final minutes and seconds before and after the closing bell on Wall Street. Today's guests are Georgetown Psaros Center for Financia...

### 9. Libby Leffler on Tech Earnings, AI Capex Outlook
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:47:44 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/libby-leffler-on-tech-earnings-ai-capex-outlook-video
- **AI 摘要**: Libby Leffler在Bloomberg的采访中提到，美联储的利率上调和进一步加息增加了AI投资的融资成本。她指出，AI行业正在分化，一部分公司利用AI来创造收入，而另一部分则提供AI基础设施。
- **原始摘要**: Libby Leffler, Founder and CEO of First, says that the Federal Reserve’s rate increase and projections for further hikes raise the cost of financing AI investment. Leffler says the AI trade is dividin...

### 10. RBNZ Wary Sustained Low Currency May Fan Inflation, Silk Says
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:39:06 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/rbnz-wary-sustained-low-currency-may-fan-inflation-silk-says
- **AI 摘要**: 新西兰央行密切关注持续疲软的新西兰元，担心这可能会推动通胀。助理行长Karen Silk表示。
- **原始摘要**: New Zealand’s central bank is closely monitoring the low kiwi dollar over concerns sustained weakness may fan inflation, Assistant Governor Karen Silk said.

### 11. Nvidia says it was subpoenaed over Megaspeed in delayed financial filing
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:29:12 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/041d7b36-cafd-47fc-a019-d8868226479c?syn-25a6b1a6=1
- **AI 摘要**: 芯片巨头Nvidia因CEO个人事务的披露而未能在10-Q报告的截止日期前提交文件，并因此被传唤。摘要中未提及任何AI相关的内容。
- **原始摘要**: Chip giant missed 10-Q filing deadline after flagging ‘material weaknesses’ following revelations of CEO Jensen Huang’s affairs

### 12. Nvidia Files Delayed 10-Q Ahead of Final Deadline, Warns of 'Material' Fines
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:27:34 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/nvidia-files-quarterly-report-warns-of-material-fines-video
- **AI 摘要**: Nvidia因与台湾客户有关的芯片出口限制问题面临潜在罚款，该公司提前提交了季度财务报告。Bloomberg的Mike Shepard对此表示关注。
- **原始摘要**: Nvidia Corp. filed its mandatory quarterly financial statement with the US Securities and Exchange Commission, submitting the so-called 10-Q report ahead of a final deadline on Wednesday. The company...

### 13. Nextdc In Talks With Potential Suitors, Goodman Raises Stake
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:11:05 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/nextdc-in-talks-with-potential-suitors-as-goodman-raises-stake
- **AI 摘要**: Nextdc Ltd. 表示愿意被收购，并与潜在的收购方进行了谈判。此前，Goodman Group 和 Digital Realty Trust Inc. 已将他们在澳大利亚数据中心运营商 Nextdc 的持股比例提高至 19.9%。
- **原始摘要**: Nextdc Ltd. said it’s open to a takeover and is in talks with potential bidders after Goodman Group and Digital Realty Trust Inc. increased their stake in the Australian data center operator to 19.9%.

### 14. Federal Reserve decision as it happened: Central bank lifts interest rates, Policymakers defy Trump with hawkish projections
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:06:52 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/9e89dbbc-e6db-44ba-81f9-fdd5bbde9e6a?syn-25a6b1a6=1
- **AI 摘要**: 美联储在2026年第二次提高借款成本，尽管总统要求大幅削减，美联储政策制定者仍保持鹰派预测。
- **原始摘要**: Fed increases borrowing costs for second time in 2026 despite president’s demands for deep cuts

### 15. Fed Dot Plot Explained: What It Signals for Interest Rates in 2027
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:03:27 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/fed-dot-plot-explained-what-it-signals-for-interest-rates-in-2027
- **AI 摘要**: 本文解释了美国联邦储备局通过每年发布四次的散点图分享对未来利率的预测。这篇文章与AI技术无关。
- **原始摘要**: For more than a decade, officials at the US Federal Reserve have shared their predictions on future interest rates via a small scatter chart published four times a year. Nineteen central bank policyma...

### 16. Berkshire-backed Mitsui gears up for new age of food and energy scarcity
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:00:01 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/47b8021a-c71f-4108-bf00-c2b22c3c457f?syn-25a6b1a6=1
- **AI 摘要**: 日本财团计划加强对全球供应链瓶颈的应对，Mitsui计划在食品和能源短缺的新时代中更加专注。
- **原始摘要**: Japanese conglomerate plans to sharpen focus on responding to rise in global supply chain chokepoints

### 17. Brazil Keeps Selic at 13.75% as Inflation, Lula Fiscal Fears Linger
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:54:34 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/brazil-keeps-selic-at-13-75-as-inflation-lula-fiscal-fears-linger
- **AI 摘要**: 巴西央行将基准利率维持在13.75%，尽管经济疲软迹象明显，但通胀率高于目标水平且对卢拉总统的财政政策存在担忧。
- **原始摘要**: Brazil’s central bank held borrowing costs steady as above-target inflation and uncertainty over President Luiz Inácio Lula da Silva’s fiscal policies stand in the way of interest rate cuts despite gr...

### 18. Yen Reaches Weakest Level Since July as Fed Hikes Interest Rates
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:48:24 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/yen-reaches-weakest-level-since-july-as-fed-hikes-interest-rates
- **AI 摘要**: 日元汇率跌至自7月以来最低水平，因美联储如预期加息，并暗示明年将进一步收紧货币政策。
- **原始摘要**: The yen slumped to its lowest level since July after the Federal Reserve lifted interest rates as expected and signaled that further monetary-policy tightening is likely next year.

### 19. Nvidia Warns of ‘Material’ Fines Tied to One Customer and Taiwan
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:44:32 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/nvidia-files-latest-quarterly-report-before-final-sec-deadline
- **AI 摘要**: Nvidia警告可能面临与台湾向一家未指名客户交付芯片相关的潜在‘重大’罚款，称美国政府可能发现出口限制违规。
- **原始摘要**: Nvidia Corp. warned that the company is facing potentially “material” fines tied to Taiwan deliveries of chips to one unidentified customer, saying it’s “reasonably possible” that the US government fi...

### 20. FirstFT: Federal Reserve raises rates and signals more increases in 2027
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:33:55 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/2f40b525-18aa-4d88-ac1d-256db114e4f2?syn-25a6b1a6=1
- **AI 摘要**: 文章主要讨论了联邦储备提高利率以及2027年可能的更多加息信号，没有涉及AI模型、AI芯片、Harness工程、具身智能、光计算、军事技术、经济、时政等主题，因此应归为经济类别。
- **原始摘要**: Also in today’s newsletter: Nvidia files delayed quarterly financials and Hong Kong passes ‘game-changing’ tax cuts

### 21. Adobe Projects Sales That Miss Estimates on AI Competition
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:10:58 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/adobe-projects-sales-that-miss-expectations-on-ai-competition
- **AI 摘要**: Adobe预计的年度销售额低于分析师预期，这表明创意软件制造商仍在努力抵御新的AI竞争对手。
- **原始摘要**: Adobe Inc. gave a forecast for annual sales that fell short of analysts’ estimates, suggesting the creative software maker is still struggling to fend off new artificial intelligence competitors.

### 22. World-Beating Aussie Bonds to Extend Rally in 2027, Funds Say
- **来源**: Bloomberg Markets (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:04:35 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/world-beating-aussie-bonds-to-extend-rally-in-2027-funds-say
- **AI 摘要**: 文章讨论了澳大利亚政府债券的涨势可能延续到2027年，因为经济放缓引发了对央行将转向降息的预期。这与AI技术无关。
- **原始摘要**: Australia’s government bonds are poised to extend their rally into 2027 as a slowing economy raises expectations the Reserve Bank will pivot to interest-rate cuts, according to money managers.

### 23. Hawkish Fed unanimously raises rates and projects further rises in 2027
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 19:22:39 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/45eb604e-c2bd-4056-825e-d7d0903e2a2d
- **AI 摘要**: 文章内容与AI技术无关，主要讨论了美联储的货币政策。
- **原始摘要**: Further tightening ahead as Fed releases hawkish projections for next year

### 24. Charting the Fed's New Dot Plot After Interest Rate Hike
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 19:01:02 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/the-fed-s-new-dot-plot-after-its-december-meeting-chart
- **AI 摘要**: 本文讨论了美联储利率点图的变化，显示了2027年末联邦基金利率的中位预测为4.625%，美联储在周三将基准利率上调了25个基点。
- **原始摘要**: The Federal Reserve’s so-called dot plot, which the US central bank uses to signal its outlook for the path of interest rates, shows the year-end 2027 median projection for the federal funds rate at 4...

### 25. Fed Raises Interest Rates, Signals More Hikes on the Way
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 19:00:01 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/fed-raises-rates-projects-two-additional-hikes-in-2027
- **AI 摘要**: 美联储一致同意将利率上调25个基点，并暗示明年初可能进一步加息以应对持续的通胀，尽管总统唐纳德·特朗普呼吁降低借贷成本。
- **原始摘要**: Federal Reserve officials voted unanimously to raise interest rates by a quarter percentage point and signaled more hikes are likely next year to combat persistent inflation, ignoring calls from Presi...

### 26. Andrew Tate charged with sexual offences against 15-year-old girl
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:52:30 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/d7692a62-6b13-4268-b42d-7c1eaaadf06b?syn-25a6b1a6=1
- **AI 摘要**: 英国检察官已经要求将‘男性领域’影响力人物从美国引渡，以应对其他指控。文章标题提到的是一个与引渡和性侵指控相关的信息，与AI技术文章无关。
- **原始摘要**: UK prosecutors have already been seeking to extradite ‘manosphere’ influencer from the US on other charges

### 27. Apollo chief warns Nvidia turmoil could undermine AI investment boom
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:39:41 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/0f42eb03-5976-4137-b98b-f53c0b0d8b93?syn-25a6b1a6=1
- **AI 摘要**: 文章讨论了Apollo项目负责人Marc Rowan对Nvidia依赖的风险警告，指出Nvidia在资本和技术方面对AI投资的依赖可能带来风险。
- **原始摘要**: Marc Rowan highlights risks of Silicon Valley’s dependence on the chipmaker for capital as well as computing power

### 28. US stocks waver ahead of Fed decision
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:22:42 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/24157239-3d14-41c1-920e-e845786f4f5c?syn-25a6b1a6=1
- **AI 摘要**: 文章主要讨论了美股在等待Nvidia延迟季度报告截止日期前的波动情况，与AI技术无关。
- **原始摘要**: Major indices bounce between small gains and losses as investors await deadline for Nvidia’s delayed quarterly report

### 29. Bank of Canada Hikes to 2.75%, Signals Neutral Policy Stance
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:45:00 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/bank-of-canada-hikes-to-2-75-sees-neutral-stance-appropriate
- **AI 摘要**: 加拿大央行加息至2.75%，表示通过将货币政策调整至更中立水平，官员们将更好地管理未来风险。
- **原始摘要**: The Bank of Canada hiked interest rates, saying that by bringing monetary policy to a more neutral level, officials will be better positioned to manage risks ahead.

### 30. Trump aide Natalie Harp emailed Fed officials to demand rate cut
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:29:43 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.ft.com/content/b7038898-3d17-49fd-a619-8093cab65a36?syn-25a6b1a6=1
- **AI 摘要**: 特朗普顾问Natalie Harp试图要求美联储降低利率，这引发了对白宫是否对美联储独立性构成威胁的担忧。
- **原始摘要**: Attempt set to reignite concerns that US central bank’s independence is under threat from White House

### 31. Inflation Replaces Fed Rate Move as Stock Traders’ Biggest Worry
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 13:54:33 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/inflation-replaces-fed-rate-move-as-stock-traders-biggest-worry
- **AI 摘要**: 文章主要讨论了市场对未来两天内美国股票市场可能面临的波动风险的关注，而不是市场预期的联邦储备利率的上调。这表明投资者更担心的是通胀数据的影响。
- **原始摘要**: Traders surveying the market risks over the next two days see a greater chance of volatility in US stocks after pivotal inflation data than a widely expected Federal Reserve interest-rate hike.

### 32. Mexico Inflation Rate Ticks Up Before Expected Banxico Hold
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 12:19:34 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/mexico-s-inflation-ticks-up-ahead-of-expected-banxico-rate-hold
- **AI 摘要**: 墨西哥11月通胀率低于预期，预计下一次央行会议将暂停降息，这可能巩固了下一周暂停降息的决定。
- **原始摘要**: Mexico’s annual inflation accelerated less than expected in November, likely cementing a pause at next week’s central bank meeting following last month’s surprise cut.

### 33. Ghana Set to Beat 2026 Growth Forecast After Strong Quarter
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 10:40:47 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/ghana-s-economy-expands-6-9-in-third-quarter-from-year-ago
- **AI 摘要**: 加纳的经济增速超过政府预测的2026年增长率，得益于工业和服务业部门的强劲表现。
- **原始摘要**: Ghana’s economy is on track to exceed the government’s 2026 growth forecast after expanding at its fastest pace in two years, boosted by strong performances in the industry and services sectors.

### 34. Lagarde Says Measured Response on Rates Has ECB Well Placed
- **来源**: Bloomberg Economics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 09:26:31 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/lagarde-says-measured-response-on-rates-has-ecb-in-good-position
- **AI 摘要**: 欧洲央行自伊朗战争以来的利率上调使克里斯汀·拉加德表示，欧洲央行已准备好将通胀恢复至2%。
- **原始摘要**: The European Central Bank’s increases in interest rates since the Iran war began leave it well placed to return inflation to 2%, according to outgoing President Christine Lagarde.

### 35. Zaporozhye nuclear plant suffered short-term loss of external power supply
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:38:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232125
- **AI 摘要**: 扎波罗热核电站发生了一次短暂的外部电源中断，备用发电机在几小时后恢复了供电。
- **原始摘要**: Backup generators operated normally for several hours before off-site power was restored, the plant reported

### 36. What Income Can You List on a Credit Card Application?
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:37:33 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.military.com/credit-cards/credit-card-application-income-military-pay
- **AI 摘要**: 本文介绍了在信用卡申请中可以列出的军工资格，包括基本工资、住房津贴、生活补助、特殊津贴和配偶收入。
- **原始摘要**: Learn which military pay you can list on a credit card application, including base pay, BAH, BAS, special pay, and spouse income.

### 37. Inflation in Russia reached 0.31% from December 1 to 7 — statistics
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:19:38 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232095
- **AI 摘要**: 本文报道了俄罗斯2026年12月1日至7日的通货膨胀率为0.31%，较前一周的0.19%有所上升。同时提到了扎波罗热核电站因外部电力供应中断的情况。
- **原始摘要**: Inflation equaled 0.19% a week earlier, from November 24 to 30

### 38. Annual inflation in Russia registered at 7.52% from December 1 to 7
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:19:06 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232093
- **AI 摘要**: 本文报道了俄罗斯2026年12月1日至7日的年度通胀率为7.52%，其中食品价格通胀率为0.36%，非食品价格通胀率为0.34%。
- **原始摘要**: Inflation amounted to 0.31% over the week from December 1 to 7, 2026

### 39. Price of Bitcoin up by more than 6% to over $50,000
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:30:24 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232071
- **AI 摘要**: 文章主要报道了比特币价格的变动情况，未涉及AI技术相关内容。
- **原始摘要**: By 5:44 p.m. Moscow time the price of Bitcoin had extended gains to 6.17%, reaching $50,248

### 40. Bank of Russia lowers dollar exchange rate to 82.8 rubles for December 10
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:19:51 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232069
- **AI 摘要**: 俄罗斯中央银行将美元汇率从82.8降至82.7961卢布，欧元汇率降至89.8007卢布。
- **原始摘要**: The official euro exchange rate has been lowered by 1.2475 rubles to 89.8007 rubles

### 41. Russian government to allocate $151.9 mln for transport infrastructure — PM
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:19:06 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232067
- **AI 摘要**: 俄罗斯政府宣布将在今年年底前拨款约151.9亿美元用于交通基础设施建设，其中包括修复克里米亚沿黑海的Novorossiya高速公路的部分路段。
- **原始摘要**: This will make it possible to rapidly complete the reconstruction of one of the sections of the Novorossiya highway, which runs along the Sea of Azov and provides transport links to Crimea, Mikhail Mi...

### 42. Hungary’s inflation goes from highest in EU to one of the lowest — minister
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:13:02 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2232021
- **AI 摘要**: 匈牙利的通货膨胀率从欧盟最高降至最低之一，经济部长Istvan Kapitany表示，食品和公用事业的价格涨幅已经放缓。
- **原始摘要**: Istvan Kapitany recalled that Hungary had recorded a 17% inflation rate in 2023

### 43. Russia’s 2026 GDP growth forecast upgraded to 0.7% from 0.6%
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:39:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2231991
- **AI 摘要**: 俄罗斯2026年GDP增长预期从0.6%上调至0.7%，通胀预期从7.1%上调至7.4%。
- **原始摘要**: Inflation projections have been raised from 7.1% to 7.4%

### 44. Ukraine’s trade balance deficit surge to record high $58.5 bln in 11M 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:59:25 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2231963
- **AI 摘要**: 乌克兰2026年前11个月的贸易逆差达到创纪录的585亿美元，比2024年的291亿美元和2025年底的445亿美元都有所增加。
- **原始摘要**: By comparison, the country's trade balance deficit for the entire year of 2024 was $29.1 bln, and by the end of last year it stood at $44.5 bln

### 45. Owners of Lithuanian refinery prepare to lay off 150 people due to new tax
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:12:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2231939
- **AI 摘要**: 文章内容主要关于一家波兰能源集团在立陶宛的一个炼油厂因新税收政策面临裁员和关闭的风险。
- **原始摘要**: These workers were supposed to operate a modernized deep oil refining unit, but the modernization plans have been called into question, the CEO said

### 46. The Economics of AI ReasoningJune 17, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 17, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cerebras.ai/blog/the-economics-of-ai-reasoning
- **AI 摘要**: 文章讨论了AI推理的经济性，未涉及具体技术或应用领域。

### 47. The Year of Latency Debt (And How Big Tech Is Paying It Down)January 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cerebras.ai/blog/latency-debt
- **AI 摘要**: 本文讨论了2026年延迟债务的问题以及大型科技公司如何解决这个问题。

### 48. Announcing Series CSkild AI Team·Jan 14, 2026Skild AI raises $1.4 billion Series C led by SoftBank, valuing the company at over $14 billion. This investment will…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.skild.ai/blogs/series-c
- **AI 摘要**: Skild AI宣布获得软银领投的14亿美元C轮融资，估值超过140亿美元。

### 49. Announcing our $300M Series A FundingSkild AI Team·09 July, 2024Skild AI raises $300M Series A led by Lightspeed, Coatue, SoftBank, and Jeff Bezos to build the world's first…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.skild.ai/blogs/announcing-our-300m-series-a
- **AI 摘要**: Skild AI宣布完成3亿美元的A轮融资，由Lightspeed、Coatue、软银和杰夫·贝索斯领导。

### 50. Investor Relations
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://zhipuai.cn/investor_relations
- **AI 摘要**: 文章标题为Investor Relations，内容与投资关系相关，不属于上述任何类别。

### 51. Security Response Center
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.zhipuai.cn/en/zsrc
- **AI 摘要**: 文章标题为Security Response Center，内容与安全响应中心相关，未提及AI技术、芯片、编译器等技术细节，也未涉及具体行业落地的产品或解决方案。因此，最合适的类别为：经济。

### 52. Business License
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.zhipuai.cn/en/certificates/1
- **AI 摘要**: 文章标题为Business License，内容与Business License相关，无法直接判断其具体类别。根据文章标题和摘要内容，最可能的类别是经济。

### 53. d-Matrix Named a Top 5 Vendor to Watch in 2026 HPCwire Editors’ Choice Awards
- **来源**: D-Matrix (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.d-matrix.ai/announcements/d-matrix-named-a-top-5-vendor-to-watch-in-2026-hpcwire-editors-choice-awards/
- **AI 摘要**: d-Matrix在2026年高性能计算杂志编辑选择奖中被评为值得关注的前五名供应商之一。

### 54. We've raised $700M at a $21B valuation led by Jane StreetLearn more
- **来源**: Etched (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://etched.com/progress/progress/from-zero-to-one
- **AI 摘要**: 文章提到We've raised $700M at a $21B valuation led by Jane Street，内容与融资和投资相关。

## 🏷️  时政

**119 篇文章**

### 1. Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.tomshardware.com/tech-industry/policy/nvidia-admits-company-didnt-follow-policy-reporting-relationships-as-ajay-puri-marriage-to-supermicro-executive-scrutinized-company-has-delayed-its-quarterly-filing-over-material-weaknesses-in-its-internal-control-over-financial-reporting
- **AI 摘要**: 本文主要讨论了Nvidia公司关于Ajay Puri婚姻涉及Supermicro高管的调查，以及公司因内部财务报告控制问题推迟季度报告。文章主题与军事技术无关，也不属于AI应用、模型、芯片或编译器领域。根据文章内容，最合适的类别是时政。
- **原始摘要**: Nvidia also delayed the filing of its December quarterly financial report because of 'material weaknesses in its internal control over financial reporting.'

### 2. Microsoft says AI is 'veering off course' and 'will not save itself'
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 13:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute
- **AI 摘要**: 文章主要讨论了微软对AI技术的看法，认为AI技术正在偏离正轨，并呼吁政府介入以阻止前沿AI技术的发布，并对云计算进行类似于银行的客户身份验证。这与军事技术类别无关。
- **原始摘要**: Microsoft asks for significant regulation on frontier AI including customer checks and mandatory government evaluations — firm believes that AI is veering off course and that the sector will not save...

### 3. Elon Musk's SpaceXSI AI data center emitting so much pollution the nitrogen dioxide plume is visible from space
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 12:28:20 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexsi-ai-data-center-emitting-so-much-pollution-the-nitrogen-dioxide-plume-is-visible-from-space-69-portable-gas-turbines-emit-19x-the-permitted-rate-mississippi-gas-turbines-were-driving-1-200-kg-per-hour-of-emissions
- **AI 摘要**: 文章主要描述了Elon Musk的SpaceXAI数据中心排放大量污染物，氮氧化物云团甚至可以从太空中看到。文章提到数据中心使用了69台便携式燃气涡轮机，排放量超过允许标准的19倍，每小时排放1200公斤。这与AI技术无关，属于时政类别。
- **原始摘要**: A new study claims the gas turbines that power Elon Musk's SpaceXSI data center in Tennessee are driving massive nitrogen dioxide emissions.

### 4. AI Companies Still Don’t Agree on What to ‘Pace’
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T15:01:07Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/articles/ai-companies-still-agree-pace
- **AI 摘要**: 文章讨论了AI公司之间在如何衡量AI进步速度上的分歧，以及他们是否支持减缓AI发展的措施。文章提到了OpenAI和Anthropic对减缓技术进步的热情，但AI公司内部并未达成一致意见。
- **原始摘要**: On Monday evening, California lawmakers introduced a bill to the state legislature that aims to slow the rate at which the largest AI companies develop the next generation of models. Given OpenAI and...

### 5. From Anduril to OpenAI: Our Funding Tip Sheet
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T01:36:27Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/articles/anduril-openai-funding-tip-sheet
- **AI 摘要**: 本文列出了在年底可能发生的潜在融资情况，包括一些尚未启动正式融资流程的初创公司，如Anduril。
- **原始摘要**: We’re almost at year-end, a time to look at the deals that could have been—or still might be! Over the last 11 months, we and others have reported on dozens of funding rounds in the works. While many...

### 6. Elon Musk Could Be Part of Coming Telecom Deal Era
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-09T01:01:09Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/articles/elon-musk-part-coming-telecom-deal-era
- **AI 摘要**: AT&T CEO John Stankey预测电信行业可能在下一年发生1-2笔“有意义的交易”。其他迹象表明，Elon Musk的SpaceX正在扩大其Starlink Mobile服务，使其成为与主要手机运营商竞争的移动服务。这可能预示着一种不同的交易类型。
- **原始摘要**: We’re in the phase of the year where people—mostly reporters—start making prognostications about next year. We got an interesting one today from AT&T CEO John Stankey, who told the UBS telecom confere...

### 7. House passes bill to ban Chinese vehicles in the U.S. through at least 2042
- **来源**: CNBC Top News (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:24:09 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/09/connected-vehicle-security-act-china-cars.html
- **AI 摘要**: 美国众议院通过了一项禁止中国车辆进入美国市场的法案，该法案将至少持续到2042年。法案旨在保护美国市场免受中国不公平商业实践的影响，并强调了国家安全的重要性。
- **原始摘要**: Legislators and auto executives have said the ban is needed for national security and to protect the U.S. market from unfair business practices by China.

### 8. Malaysia Young Voters Reshape Politics as Rival Parties Fight for Their Support
- **来源**: Bloomberg Politics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 23:00:00 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/malaysia-young-voters-reshape-politics-as-rival-parties-fight-for-their-support
- **AI 摘要**: 文章主要描述了马来西亚年轻选民如何影响政治，以及竞争对手政党如何争取他们的支持。文章内容与AI技术无关。
- **原始摘要**: Syed Saddiq Syed Abdul Rahman knows how to play the social media game. The 34-year-old lawmaker has turned grueling endurance races into fundraisers for his constituents while his courtship with singe...

### 9. Alarming Liberal Groups, a Left-Leaning Nonprofit Slides Toward Collapse
- **来源**: The New York Times HomePage (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:44:00 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.nytimes.com/2026/12/09/us/politics/beyond-impact-democratic-nonprofit-collapse.html
- **AI 摘要**: Beyond Impact，一个拥有数十家左翼非营利组织的机构宣布将‘关闭’，引发民主党捐赠者界的沉默狂热。
- **原始摘要**: Beyond Impact, which houses dozens of liberal nonprofits, told the organizations that it planned to “wind down,” setting off a quiet frenzy in the Democratic philanthropic world.

### 10. Former Fed Chair Brainard on Fed’s Interest Rate Decision
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:41:30 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/former-fed-chair-brainard-on-fed-s-rate-decision-video
- **AI 摘要**: Lael Brainard表示美联储的预测显示委员会决心降低通胀。Brainard将决策和预测描述为一种适当鹰派的信息，表明进一步的紧缩即将到来。她与Romaine Bostick在《The Close》节目中进行了交谈。
- **原始摘要**: Lael Brainard said the Fed’s projections showed a committee determined to bring inflation down. Brainard characterized the decision and projections as an appropriately hawkish message, indicating furt...

### 11. Rubio calls Zelenskyy ‘ungrateful’ as he downplays peace deal
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:35:00 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ft.com/content/a6b9b19d-57a2-457d-b068-905ec51b05cb?syn-25a6b1a6=1
- **AI 摘要**: 美国国务卿对乌克兰战争的快速结束表示怀疑，而FBI局长刚刚访问了莫斯科。参议员鲁比奥称泽伦斯基为‘不感恩’。
- **原始摘要**: US secretary of state casts doubt on quick end to Russia’s war in Ukraine days after FBI director visits Moscow

### 12. Trump, Dimon Tout Work to Protect Infrastructure at AI Meeting
- **来源**: Bloomberg Politics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:27:02 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/trump-dimon-tout-work-to-protect-infrastructure-at-ai-meeting
- **AI 摘要**: 特朗普和JPMorgan Chase & Co.的Jamie Dimon以及Goldman Sachs Group Inc.的David Solomon在与美国总统唐纳德·特朗普和其人工智能工作组的会议上强调了与美国政府合作保护关键基础设施的重要性。
- **原始摘要**: Executives including JPMorgan Chase & Co.’s Jamie Dimon and Goldman Sachs Group Inc.’s David Solomon underscored the need for close cooperation with the US government to protect critical infrastructur...

### 13. Trump Accuses Fed of Trying to ‘Kill’ US Economy With Rate Hike
- **来源**: Bloomberg Politics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:29:07 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/trump-accuses-fed-of-trying-to-kill-us-economy-with-rate-hike
- **AI 摘要**: 特朗普指责美联储试图‘杀死’美国经济，称美联储在联邦公开市场委员会一致提高利率后，无视了他的呼吁降低借贷成本。
- **原始摘要**: President Donald Trump accused the Federal Reserve of “doing everything possible to kill” the US economy after the central bank unanimously raised interest rates, ignoring his call for lower borrowing...

### 14. Fed Defies Trump With Hike, Signals More Tightening: Fed Special
- **来源**: Bloomberg Politics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:18:40 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/fed-defies-trump-with-hike-fed-special-video
- **AI 摘要**: Bloomberg的Tom Keene、Jonathan Ferro和Lisa Abramowicz讨论了美联储主席Kevin Warsh在联邦储备提高利率25个基点并暗示2027年可能进一步提高利率后的言论。Warsh表示经济强劲，但通胀仍然高企，提高利率有助于美联储实现2%的目标。这一决定与特朗普在社交媒体和周末通过电子邮件要求美联储降低利率的请求背道而驰。Warsh表示没有收到白宫的邮件。
- **原始摘要**: Bloomberg's Tom Keene, Jonathan Ferro and Lisa Abramowicz discuss remarks from Fed Chair Kevin Warsh after the Federal Reserve hiked interest rates by 25 basis points and left the door open to raise r...

### 15. Rubio Says It Would Be Dumb to Let China Get Our AI Tech
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:18:27 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/rubio-says-us-can-t-let-china-win-in-ai-video
- **AI 摘要**: 美国国务卿马库斯·罗比欧表示，美国应反对并彻底调查将人工智能芯片转移至中国的做法。他是在华盛顿对记者发表讲话时说的。
- **原始摘要**: Secretary of State Marco Rubio said the US should oppose and thoroughly investigate the diversion of artificial intelligence chips to China. He spoke to reporters in Washington. (Source: Bloomberg)

### 16. Apollo’s Slok Sees Risk to US Growth in AI Data-Center Slowdown
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:15:43 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/apollo-s-slok-sees-risk-to-us-growth-in-ai-data-center-slowdown
- **AI 摘要**: 文章讨论了Apollo Global Management Inc.的Torsten Slok警告称，未来18个月内美国经济增长的最大威胁是人工智能数据中心建设的风险增加。
- **原始摘要**: Apollo Global Management Inc.’s Torsten Slok warned that rising risks to the artificial intelligence data center buildout are the single biggest threat to US economic growth over the next 18 months.

### 17. Rubio Calls for Review of AI Chip Diversion to China
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:55:55 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/rubio-calls-for-review-of-ai-chip-diversion-to-china-video
- **AI 摘要**: 美国国务卿梅克·罗布呼吁审查将人工智能芯片转移至中国的做法，强调应反对并彻底调查这一行为，并强调需执行对敏感技术的出口管制。
- **原始摘要**: The US should oppose and thoroughly investigate the diversion of AI chips to China, Secretary of State Marco Rubio said, pointing to the need to enforce US export controls on sensitive technology. (So...

### 18. US pleads with shipowners to take more risk to get oil through Strait of Hormuz
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:46:57 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ft.com/content/bee86882-cb78-49b4-8955-45af0e9ea78f?syn-25a6b1a6=1
- **AI 摘要**: 美国官员敦促航运公司增加通过霍尔木兹海峡的原油运输量，尽管面临伊朗的袭击威胁。
- **原始摘要**: American officials ask companies to transport larger volumes of crude through the strategic waterway despite attacks by Iran

### 19. Is World War III Closer Than We Think?
- **来源**: The New York Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:42:52 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.nytimes.com/2026/12/09/world/world-war-ukraine-iran-saudi.html
- **AI 摘要**: 文章讨论了地区冲突可能合并导致世界大战三的可能性，专家认为这种风险不可忽视。
- **原始摘要**: Separate regional conflicts like the ones in Ukraine and Iran are threatening to merge. Some experts say the risks are too big to ignore.

### 20. 2026 Bloomberg Tech London Highlights
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:41:32 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/2026-bloomberg-tech-london-highlights-video
- **AI 摘要**: 文章讨论了Bloomberg Tech London 2026会议，强调了全球技术与AI领域的最新突破，并关注欧洲在快速技术变革中的科技主权推动。
- **原始摘要**: Bloomberg Tech in London 2026 brought together global leaders to assess the latest breakthroughs in technology and AI, spotlighting Europe’s push for tech sovereignty amid rapid technological change....

### 21. VHS-Era Law May Protect Internet Privacy, Supreme Court Rules
- **来源**: The New York Times HomePage (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:10:58 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.nytimes.com/2026/12/09/us/politics/supreme-court-privacy-video-streaming.html
- **AI 摘要**: 美国最高法院一致裁定，允许一名大学体育新闻网站的读者起诉该网站侵犯其隐私。这一决定可能保护互联网用户的隐私。
- **原始摘要**: In a unanimous decision, the justices cleared a path for a newsletter subscriber’s suit against a website covering college sports.

### 22. House Passes Shutdown Stopgap While Iran War Fight Stalls Senate
- **来源**: Bloomberg Politics (TIER3)
- **发布日期**: Wed, 09 Dec 2026 18:38:50 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/house-passes-shutdown-stopgap-while-iran-war-fight-stalls-senate
- **AI 摘要**: 美国众议院通过了一项临时拨款法案以避免政府关门，但参议院在限制对伊朗的军事行动方面进展缓慢，民主党人寻求限制这些行动。
- **原始摘要**: The House passed temporary funding to avoid a looming US government shutdown, even as progress on a stopgap stalled in the Senate while Democrats sought to limit military actions against Iran.

### 23. UK police drop investigation into four men arrested near RAF Fairford
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:39:49 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ft.com/content/f7946fb6-0a6f-4d52-8594-8ccfee2d0b66?syn-25a6b1a6=1
- **AI 摘要**: 英国警方已停止对四名男子在靠近RAF Fairford军事基地附近被逮捕的调查，美国称该事件由伊朗-伊拉克国民指挥。
- **原始摘要**: The US has said the alleged attempt to attack the Gloucestershire military base was directed by an Iranian-Iraqi national

### 24. Jamie Dimon, David Solomon to attend White House AI security meeting
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:35:28 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/09/white-house-ai-security-meeting.html
- **AI 摘要**: JPMorgan Chase的Jamie Dimon、Goldman Sachs的David Solomon和IBM的Arvind Krishna等高管将于周三参加白宫会议，会议将讨论政府和关键基础设施领导之间的协调以加强美国系统。会议正值对AI驱动的网络威胁日益担忧之际。
- **原始摘要**: CEOs from JPMorgan Chase, Goldman Sachs and IBM are set to join JD Vance and Jay Clayton at a White House AI security roundtable.

### 25. High Court finds New Zealand climate plans are ‘unlawful’
- **来源**: Financial Times World (TIER3)
- **发布日期**: Wed, 09 Dec 2026 13:58:55 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ft.com/content/d8547e40-3b1e-4354-93e3-ac672772afcb?syn-25a6b1a6=1
- **AI 摘要**: 新西兰气候计划被判定为‘违法’，高等法院引用了英国和爱尔兰的案例，全球各地的法院正卷入政策斗争中。
- **原始摘要**: Judgment cites cases in UK and Ireland as courts around the world are drawn into policy fights

### 26. 'Machine-speed’ defense: FBI warns hackers can strike in under three hours as AI speeds up attacks
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 13:25:39 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/09/fbi-ai-cyberattacks-machine-speed.html
- **AI 摘要**: 美国联邦调查局（FBI）警告说，利用人工智能（AI）的工具使一些网络入侵从数周或数月缩短到数小时。FBI官员表示，他们已经看到攻击者在不到三小时内完成数据外泄。FBI呼吁组织自动化防御措施，以便能够在‘机器速度’下做出响应。
- **原始摘要**: "Being able to defend at machine speed is extremely important," the FBI's Cyber Division's Deputy Assistant Director Jason Bilnoski told CNBC.

### 27. US has no spare interceptors to meet Ukraine’s needs — top diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 23:49:49 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232171
- **AI 摘要**: 美国国务卿马库斯·罗比鲁克表示，美国没有多余的拦截导弹来满足乌克兰的需求。罗比鲁克称，乌克兰的需求是为了保护其冬季的能源电网，而美国目前没有足够的可用导弹。
- **原始摘要**: Marco Rubio clarified that Ukraine's demand was estimated with the goal to "protect their energy grid for the winter"

### 28. US seeks to bring positions of Russia, Ukraine closer together — top diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 23:33:23 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232169
- **AI 摘要**: 美国国务卿马可·罗比表示，美国正在努力缩小俄罗斯和乌克兰之间的立场，并解决冲突。他提到，美国在这些努力中投入了大量政治资本。
- **原始摘要**: Marco Rubio added that Washington had invested significant political capital in those efforts

### 29. FBI chief returns to US after series of meetings — spokesperson
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 23:18:33 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232167
- **AI 摘要**: 美国联邦调查局(FBI)局长Kash Patel返回美国，结束了与国际同行的系列会议。此前有报道称他访问了莫斯科并与俄罗斯官员会面。FBI发言人表示，没有进一步的评论。
- **原始摘要**: The representative did not specify where Kash Patel had traveled

### 30. Congress extends government funding until March 19, averts shutdown for now
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:59:28 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232165
- **AI 摘要**: 美国国会通过了一项持续到2023年3月19日的支出法案，以避免周末政府关门。该法案获得了344名议员的支持，74人反对。
- **原始摘要**: The document was supported by 344 lawmakers, with 74 voting against

### 31. Helping Kiev during possible new US shutdown makes no sense — Rubio
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:57:46 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232163
- **AI 摘要**: 美国国务卿马可·罗比乌表示，帮助基辅在可能的美国政府停摆期间进行军事援助没有意义。罗比乌强调，美国不会支付军费，但要求其他国家增加对其他国家的军事和国防支出。
- **原始摘要**: We're not going to pay for the US military, but we demand that you spend more money on the militaries and the defense of other countries, Secretary of State said

### 32. Russia’s national swimming coach lauds team for great showing in China
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:42:32 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/sports/2232161
- **AI 摘要**: 俄罗斯国家游泳队在2026年世界游泳锦标赛上表现出色，但主教练Andrey Shishin表示队伍需要继续努力提高。他提到了俄罗斯选手尤格·科内夫在接力赛和一些其他项目中获得金牌的情况。
- **原始摘要**: The team can't be complacent, and has to get better, Andrey Shishin said

### 33. Ukraine would not exist without Washington’s support — top US diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:37:47 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232159
- **AI 摘要**: 文章主要讨论了美国国务卿马库斯·罗比鲁关于乌克兰存在依赖美国支持的观点，未涉及AI技术相关内容。因此，文章主题与上述类别不匹配。
- **原始摘要**: The United States has provided more assistance to Ukraine than any country in the world, US Secretary of State Marco Rubio said

### 34. Ukrainian delegation holds conference call with Europe, US — intel chief
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:02:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232155
- **AI 摘要**: 乌克兰情报部门负责人表示，乌克兰代表团与欧洲和美国进行了视频会议，讨论了为乌克兰准备安全保障文件和经济重建计划的相关事宜。
- **原始摘要**: According to Rustem Umerov, "some positions have been coordinated regarding the further negotiation process"

### 35. FBI chief visited Russia on December 6 — media
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:25:52 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232147
- **AI 摘要**: FBI局长Kash Patel于12月6日访问俄罗斯，并与俄罗斯联邦安全局（FSB）局长阿列克谢·博尔尼科夫会面。Politico网站援引美国政府消息人士称，FBI局长原计划于10月中旬访问俄罗斯。此次访问讨论了俄罗斯的网络安全和反恐问题。
- **原始摘要**: According to the report, Kash Patel particularly met with Alexander Bortnikov, director of Russia’s Federal Security Service

### 36. December 11 declared day of mourning in Taganrog after Ukrainian attack
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:07:58 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232135
- **AI 摘要**: 俄罗斯塔斯社报道，由于乌克兰导弹袭击，顿涅茨克地区塔甘罗格市宣布12月11日为哀悼日，有8人丧生，78人受伤，多处建筑和车辆受损。
- **原始摘要**: According to updated data, eight people were killed

### 37. Any French personnel operating in Ukraine become legitimate targets — Russian diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 21:05:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232133
- **AI 摘要**: 俄罗斯外交官表示，任何在乌克兰被媒体报道的外国军事人员，包括法国人员，都是俄罗斯打击的目标。俄罗斯外交官提到了法国媒体声称法国军人参与了所谓的‘Volia’任务。
- **原始摘要**: Yulia Zhdanova referred to French media reports that the country’s military personnel were present in Ukraine as part of the so-called Mission Volia

### 38. Ukraine may host NATO hub to coordinate strikes on Moscow — Russian delegation in Vienna
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:58:21 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232127
- **AI 摘要**: 俄罗斯代表团在维也纳会议上表示，西方国家可能在乌克兰建立一个北约指挥中心，以协调对俄罗斯领土的远程打击。俄罗斯担心乌克兰总统泽伦斯基可能被用来创建一个针对俄罗斯领土的北约指挥中心。
- **原始摘要**: Yulia Zhdanova cited a bill submitted by Zelensky to the Verkhovna Rada on November 30, which establishes the legal framework for the activities of the Ukrainian armed forces’ "long-range (global) inf...

### 39. The First Year After Service: A Financial Checklist for Civilian Life
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:32:34 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.military.com/the-first-year-after-service-a-financial-checklist-for-civilian-life
- **AI 摘要**: 本文为退役军人提供了在离开军队后的第一年财务检查清单，帮助他们适应民工资资、预算和税收。文章由Navy Federal Credit Union的Thomas Racca撰写。
- **原始摘要**: Navy Federal Credit Union's Thomas Racca shares a first-year financial checklist to help veterans adjust to civilian paychecks, budgets and taxes.

### 40. Russia hopes to ink deals on its bases’ deployment in Syria by yearend — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:31:56 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232121
- **AI 摘要**: 俄罗斯副外长表示，希望在年底前签署其在叙利亚的军事基地使用协议。俄罗斯在叙利亚运营两个军事设施，包括塔尔图斯海军补给中心和哈米姆空军基地。
- **原始摘要**: This work is underway, Georgy Borisenko said

### 41. Sweden permitted tanker detained in May to leave country
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:21:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232117
- **AI 摘要**: 瑞典允许在5月被扣留的Cameroon注册油轮离开。该油轮在5月3日被海岸警卫队扣留，被怀疑使用了虚假旗帜。瑞典当局需要从船旗国获得可靠确认，这需要时间。现在瑞典已经收到所有必要的信息，可以解除对该油轮使用的禁令。
- **原始摘要**: On May 3, the Coast Guard boarded the tanker Jin Hui, suspected of sailing under a false flag

### 42. US journalists afraid to attend Putin’s Q&A — Russian Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:08:09 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232109
- **AI 摘要**: 美国记者因害怕报复而拒绝参加与普京的问答环节，俄罗斯外长对此表示担忧。俄罗斯外长称美国记者因害怕报复而拒绝参加与普京的问答环节，因为Channel One记者马季亚克金科在美被拘留。
- **原始摘要**: Earlier, Russian Presidential Spokesman Dmitry Peskov said that US journalists refused to attend the session because they fear retaliatory measures for Akinchenko

### 43. Europeans expect Kiev to continue 'killing Russians' — Russian intel chief
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:02:06 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232105
- **AI 摘要**: 俄罗斯情报机构负责人Sergey Naryshkin在文章中提到，欧洲人期望乌克兰将继续与俄罗斯进行冲突，并从中获利。这引发了关于欧洲人是否理性的问题。
- **原始摘要**: Meanwhile, European politicians will hava the chance to "line their pockets on defense orders," Sergey Naryshkin said

### 44. International Ski and Snowboard Federation grants neutral status to four more Russians
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:43:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/sports/2232103
- **AI 摘要**: 国际滑雪和单板滑雪联合会（FIS）为四名俄罗斯运动员授予中立身份，允许他们在国际比赛中参赛。这四名运动员是Anton Bodrov, Nikita Grebenkin, Viktoria Lukashova和Andrey Vyukhin。
- **原始摘要**: The Russian athletes with the newly granted neutral status are Anton Bodrov, Nikita Grebenkin, Viktoria Lukashova and Andrey Vyukhin

### 45. Kiev uses Starlink directly to carry out strikes on civilian targets — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:33:24 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232097
- **AI 摘要**: 俄罗斯外长表示，基辅政权正在使用Starlink系统进行军事打击，特别是针对平民目标。这引起了俄罗斯的关注，尤其是针对英国宣布的针对俄罗斯在太空军事野心的制裁。
- **原始摘要**: Maria Zakharova highlighted that on December 2, Britain announced additional unilateral and illegal sanctions aimed at curbing "the Kremlin’s growing military ambitions in space"

### 46. Russia views Tokyo’s missile deployment plans as hostile move — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:06:29 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232083
- **AI 摘要**: 俄罗斯外交部长发言人Maria Zakharova表示，日本在靠近俄罗斯边境附近部署超音速导弹系统的行为将被仔细考虑，以制定确保国家安全的补偿措施。俄罗斯将日本的远程武器和进攻性武器的增加以及选择部署地点的挑衅行为视为日本强制军备升级的准备。
- **原始摘要**: Maria Zakharova said that Japan’s deployment of hypersonic missile systems with short flight times near Russian borders will be carefully considered when determining compensatory measures aimed at ens...

### 47. Rubio Says He Has ‘No Plans’ on Leaving State as Speculation Swirls About His Political Future
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:04:08 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.military.com/rubio-says-he-has-no-plans-on-leaving-state-as-speculation-swirls-about-his-political-future
- **AI 摘要**: 马可·罗比在结束其州长任期的问题上表示没有计划，同时讨论了与伊朗战争、俄罗斯-乌克兰战争以及Nvidia微芯片丑闻相关的国家安全问题。
- **原始摘要**: Rubio also faced questions about the war with Iran, the Russia-Ukraine war and the national security implications of the Nvidia microchip scandal.

### 48. Lethal blow was dealt to West-centric world order in 2026 — Russian intelligence chief
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:34:27 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232077
- **AI 摘要**: 俄罗斯情报机构负责人表示，2026年对以西方为中心的全球秩序造成了致命打击。他指出，这将不会是一个由西方塑造的单极‘普世民主’世界。
- **原始摘要**: According to Sergey Naryshkin, the new configuration of international relations could take various forms, but it will certainly not be a unipolar "universal democracy" modeled on the West

### 49. Tanker caught fire after striking mine in Hormuz — Iran’s Navy
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:30:58 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232075
- **AI 摘要**: 文章内容与AI技术无关，主要报道了伊朗海军关于油轮在霍尔木兹海峡撞上水雷引发火灾的事件。
- **原始摘要**: The Iranian Navy noted that safe navigation in the strait requires compliance with the regulations established by Iran and coordination with its armed forces

### 50. Russia reserves right to nuclear response in extreme circumstances — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:29:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232073
- **AI 摘要**: 俄罗斯外长发言人表示，俄罗斯保留对极端情况下进行核回应的权利，但核威慑政策是防御性的且极其负责任。
- **原始摘要**: Maria Zakharova emphasized that Russia's nuclear deterrence policy is purely defensive and extremely responsible

### 51. Zelensky admits effectiveness of Russian strikes on military-industrial complex — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:13:55 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232065
- **AI 摘要**: 俄罗斯外长发言人表示，针对乌克兰军事工业综合体和支撑其能源基础设施的袭击效果显著。乌克兰总统泽伦斯基在伦敦的讲话中承认了这一点。
- **原始摘要**: The head of Kiev regime acknowledged during a speech in London on December 7 that he 'uses' visits from Western leaders as part of his air defense strategy

### 52. Russia not to allow Baltic to become someone’s inland sea — Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:13:37 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232059
- **AI 摘要**: 俄罗斯外长表示，俄罗斯不会允许波罗的海成为某个国家的内海。俄罗斯外长玛丽亚·扎哈科娃表示，波罗的海的法律体制由1982年《联合国海洋法公约》定义。她强调，波兰总理唐纳德·图斯克呼吁‘不要止步于波罗的海宏伟计划’，但这并不意味着波罗的海仅属于波兰。她指出，波罗的海的法律体制由1982年《联合国海洋法公约》定义。
- **原始摘要**: Maria Zakharova said that the legal regime for the Baltic Sea is defined by the 1982 United Nations Convention on the Law of the Sea

### 53. Houthis launch attacks on targets in Riyadh, Jeddah, other cities in Saudi Arabia
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:12:32 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232063
- **AI 摘要**: 也门胡塞组织在沙特阿拉伯首都利雅得和杰贝勒等地发动了袭击，据胡塞组织称，袭击造成了严重破坏。
- **原始摘要**: According to the Houthis, fires broke out at the struck sites

### 54. EU to confiscate Europeans funds for Kiev — Russian Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:11:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232057
- **AI 摘要**: 俄罗斯外长表示，德国提议确保基辅获得数十亿欧元的资金，这可能意味着欧洲国家的资金将被没收用于乌克兰。俄罗斯外长Maria Zakharova称，德国提议确保基辅获得数亿欧元的资金，这笔资金将通过所谓的欧盟预算储备或所谓的金融安全缓冲来分配。
- **原始摘要**: The German authorities proposed a plan to ensure an uninterrupted supply of billions of euros to Kiev, Maria Zakharova said

### 55. Democrats in US to struggle to help Ukraine even with control of Congress — WSJ
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:06:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232055
- **AI 摘要**: 文章主要讨论了民主党控制国会后，美国政府可能面临的与民主党的对抗以及对乌克兰援助减少的风险。这与军事技术相关，但更偏向于政治和外交领域。
- **原始摘要**: According to the newspaper, Trump’s recent threat to completely cut off aid to Kiev serves as a sign of the upcoming confrontation with the Democrats and creates additional risks for Ukraine

### 56. France seeks to purge media space by restricting access to Russian outlets — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 18:05:13 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232051
- **AI 摘要**: 法国要求社交平台屏蔽俄罗斯媒体账号，俄罗斯外交部发言人称这是极权主义审查和媒体清洗行为。
- **原始摘要**: Such actions are example of totalitarian censorship, Maria Zakharova noted

### 57. Ukraine could only fight for three months without EU support — news portal
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:52:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232033
- **AI 摘要**: 新闻报道了乌克兰官员的观点，即如果没有来自西方的资助，乌克兰可能只能继续战斗三个月。这反映了欧盟内部选举和金融市场紧张局势的影响。
- **原始摘要**: European officials say it is becoming increasingly difficult to secure more funding for Ukraine, given upcoming elections in many EU states and tensions in European financial markets

### 58. UNESCO, OSCE mum on detention of Russian journalist in US — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:49:58 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232039
- **AI 摘要**: 俄罗斯记者马季亚金科在美被拘留，俄罗斯外交部发言人表示国际人权组织如联合国教科文组织和欧亚经济委员会对此保持沉默，尽管专业社区和公众对此表示了强烈抗议。
- **原始摘要**: Maria Zakharova noted that there had been a deafening silence in response from international and specialized organizations despite public statements from the professional community and public outcry

### 59. PiCAT vs. ASVAB: Which Military Entrance Test Is Right for You?
- **来源**: Military.com (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:49:50 GMT (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.military.com/joint-the-military/asvab/picat-vs-asvab-meps-met-site-military-entrance-test
- **AI 摘要**: 本文介绍了两种不同的军事入学考试：PiCAT和ASVAB。PiCAT可以在家中进行，而ASVAB需要在军事人员监督下进行。文章帮助读者了解哪种考试更适合他们。
- **原始摘要**: Compare the PiCAT and ASVAB, learn who qualifies for at-home testing and find the best path toward military enlistment.

### 60. Russia not interested in Europe's negotiation formulas — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:44:08 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232041
- **AI 摘要**: 俄罗斯副外长表示，欧洲试图通过提出新的‘欧洲五加一’格式来迫使俄罗斯同意在乌克兰问题上的立场，而俄罗斯则认为欧洲应该先说明自己的立场。
- **原始摘要**: According to Sergey Ryabkov, Europe's primary goal is to find ways to compel Moscow to agree to the new ‘European Five plus’ format

### 61. Europe’s escalatory steps cannot be viewed as preparations for peace talks — Russian MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:35:37 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232037
- **AI 摘要**: 俄罗斯外长发言人表示，欧洲的升级行动不能被视为与和平谈判的准备有关。发言人提到德国政府提出了一项计划，旨在为乌克兰提供数以十亿欧元的资金支持。
- **原始摘要**: Maria Zakharova referred to media reports that the German authorities had come up with a plan to ensure uninterrupted funding for Ukraine worth billions of euros

### 62. About 80 Ukrainian aerial targets destroyed in LPR in past day — LPR head
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:29:07 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232031
- **AI 摘要**: 俄罗斯卢甘斯克人民共和国领导人表示，过去24小时内，该地区被摧毁的乌克兰空中目标数量约为80个。他还提到了乌克兰军队对卢甘斯克人民共和国的车辆、公用设施和民用基础设施的攻击。
- **原始摘要**: Leonid Pasechnik added that over the past 24 hours, vehicles, as well as utility, energy, and civilian infrastructure facilities were attacked by the Ukrainian army

### 63. Voyages of US-linked vessels via Hormuz drops to zero — IRGC
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:27:47 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232029
- **AI 摘要**: 美国与伊朗革命卫队（IRGC）表示，通过霍尔木兹海峡的美国船只已经完全消失，这被认为是美国的战略失败。霍尔木兹海峡是全球石油运输的重要通道。
- **原始摘要**: This points to a strategic defeat for the United States, Hossein Mohebbi said

### 64. IN BRIEF: Two million questions received: how preparations for Putin Q&A show are going
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:16:58 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232017
- **AI 摘要**: 俄罗斯总统普京的年终问答节目收到了200万问题，TASS报道了节目准备的最新进展。
- **原始摘要**: Moscow has sent the most questions of any Russian region

### 65. Russia-NATO conflict to produce unacceptable outcomes for alliance within days — expert
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:16:36 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232009
- **AI 摘要**: 俄罗斯和北约之间的直接冲突将在几天内产生无法接受的结果，俄罗斯政治与外交专家亚历山大·斯捷潘诺夫表示。
- **原始摘要**: Earlier, Estonian Defense Minister Martin Herem remarked that no European nation could withstand a military confrontation with Russia for longer than a week

### 66. Foreign Minister Ignazio Cassis elected to lead Swiss Confederation in 2027
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:13:41 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232019
- **AI 摘要**: 瑞士联邦委员会成员Ignazio Cassis被选为2027年瑞士联邦主席，这是他第二次担任此职务。他将从2027年1月1日开始任职，直到当年年底。Albert Rosti被选为第二位副主席。
- **原始摘要**: This will be Cassis’ second term as president

### 67. Over half of state-related appeals to Putin Q&A deal with country's laws
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:11:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232011
- **AI 摘要**: 俄罗斯总统普京的“年度结果”热线中心报告，近53%的与国家和公民相关的咨询涉及法律问题，15%涉及公共管理，14%涉及移民，8%涉及腐败，7%涉及地区发展。
- **原始摘要**: A total of 181,953 inquiries were received on the topic of State and Society, accounting for 12% of the total number of inquiries

### 68. Russia’s advance toward Zaporozhye, Kiev’s illusion of success: General Staff’s report
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:09:59 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2232007
- **AI 摘要**: 俄罗斯军队已接近扎波罗热市外围，距离城市边界仅剩两公里。扎波罗热市的局势被基辅政府夸大了九个月。俄罗斯总参谋长瓦列里·格拉乔夫向普京总统报告了这一情况。
- **原始摘要**: The Russian army is building on momentum gained in autumn, Valery Gerasimov said

### 69. Russia to factor in Japan's threats to deploy missile systems — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:08:27 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232003
- **AI 摘要**: 俄罗斯外交官表示，日本在俄罗斯边境附近部署高超音速导弹系统将被纳入俄罗斯的军事规划。
- **原始摘要**: Russia is now implementing a set of specific measures to strengthen defense capabilities and protect sovereignty, Maria Zakharova noted

### 70. Berlin wants seat at Ukraine table, but keeps escalating with Russia — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:45:13 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231995
- **AI 摘要**: 柏林在乌克兰冲突中采取了激进的立场，这与它希望在谈判桌上获得席位的目标不一致。俄罗斯外交部发言人强调了这一点。
- **原始摘要**: Maria Zakharova emphasized that Moscow was closely monitoring Germany’s actions in the Ukrainian conflict

### 71. Twenty-seven people hospitalized after drone attack on Russian city of Taganrog
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:43:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/emergencies/2231997
- **AI 摘要**: 俄罗斯城市Taganrog遭受无人机攻击，造成27人受伤，其中10人伤势严重。俄罗斯卫生部官员表示，已有27人被送往医院治疗，其中16辆救护车在现场提供了医疗援助。
- **原始摘要**: Ten of them are in serious condition

### 72. Special flight that visited Russia returns to US after stopping in London
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:42:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2231993
- **AI 摘要**: 美国司法部的一架飞机先从圣彼得堡飞往莫斯科，然后飞往圣彼得堡，之后飞往伦敦，停留了大约24小时，最后返回美国。这架飞机在伦敦希思罗机场停留了近24小时。
- **原始摘要**: The plane spent almost 24 hours in London Luton Airport

### 73. European Commission warns Kiev slow pace of reforms could stall EU accession talks
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:34:54 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2231989
- **AI 摘要**: 欧洲委员会警告乌克兰，如果不能加快改革步伐，将影响其加入欧盟的谈判。文章提到乌克兰需要加快改革以避免政治后果。
- **原始摘要**: The document states that if Kiev does not urgently change its approach to reforms, it will entail political consequences

### 74. Visitors to Northern ice caves can see 'Russian Arctic' tinge — national park's director
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:34:10 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2231987
- **AI 摘要**: 俄罗斯北极国家公园的负责人表示，游客在弗朗茨约瑟夫地峡、诺亚泽莫伊和新诺亚泽莫伊的冰洞中可以看到带有俄罗斯北极色彩的景象。他指出，这种颜色已经选入了俄罗斯2027年的颜色方案，并且可以通过阳光穿过冰层来观察。
- **原始摘要**: The selected color can be seen as you get into an ice cave, when the sun's rays are passing through glaciers, Alexander Kirilov said

### 75. Russia’s intel chief comments on meeting with his foreign counterparts, West’s Russophobia
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:29:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231981
- **AI 摘要**: 俄罗斯情报部门负责人评论了法国总统埃马纽埃尔·马克龙和英国首相安迪·布伦丹之间的对话，描述了西方对俄罗斯的恐惧和不信任。
- **原始摘要**: Sergey Naryshkin described the scope of Russophobia and cynicism in the transcript of a recent conversation between French President Emmanuel Macron and British Prime Minister Andy Burnham as striking

### 76. ‘Shenzhen Spirit’ could manifest itself as ‘Miami Momentum’ at G20 summit — Russian MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:26:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231979
- **AI 摘要**: 俄罗斯外长表示，G20峰会可能会像2018年在深圳举行的APEC领导人峰会和中俄美领导人会议一样成功。
- **原始摘要**: The G20 summit, to be held under the US presidency, will take place on December 14-15 in Doral, near Miami

### 77. Space cooperation proceeding without any disruptions, including with US, Putin says
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:11:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231967
- **AI 摘要**: 俄罗斯总统普京表示，国际空间合作没有中断，包括与美国的合作。普京在与俄罗斯英雄的非正式会议上询问了这一问题，并得到了肯定的回答。
- **原始摘要**: The cosmonaut assured the president that the relations were developing constructively

### 78. German investigators identify Ukrainian saboteurs behind Nord Stream blasts
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:09:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2231969
- **AI 摘要**: 德国调查人员在北溪管道爆炸事件中发现了乌克兰的破坏者。这些破坏者使用伪造护照以假身份进入欧盟。调查人员在汉堡高级地区法院听证会上读出了这些嫌疑人的名字。
- **原始摘要**: The names were read out during a hearing at the Higher Regional Court of Hamburg

### 79. Nordwind airplane landed in Orenburg due to potential unlawful interference report
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:03:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/emergencies/2231965
- **AI 摘要**: 诺 unwind航空公司的一架航班在塔吉克斯坦的博哈特机场起飞后，因有非法干扰的报告，被迫在奥伦堡机场紧急降落。航空公司表示，为了确保乘客和机组人员的安全，对飞机和乘客进行了额外的安全检查。
- **原始摘要**: Additional screening of the aircraft and passengers was carried out in accordance with aviation security protocols

### 80. Putin's aide Ushakov talks with Kushner, contacts with Europeans: Kremlin’s statements
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:55:12 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231961
- **AI 摘要**: 俄罗斯总统助理尤里·乌沙科夫与美国特使杰瑞德·库赛夫进行了会谈，讨论了欧洲参与乌克兰谈判的可能性。俄罗斯总统新闻秘书德米特里·佩斯科夫表示，会谈内容还包括欧洲代表的联络情况。佩斯科夫表示，俄罗斯方面没有进一步的消息关于与欧洲代表的联络状态。
- **原始摘要**: One of the main things the officials talked about was European participation in negotiations on Ukraine, Russian Presidential Spokesman Dmitry Peskov said

### 81. Russian leadership has thorough grasp of situation on ground in special op — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:45:08 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231959
- **AI 摘要**: 俄罗斯副外长表示，俄罗斯领导层对特别军事行动区的情况有详细信息，而美国官员则常常“被自己的幻想所束缚”。
- **原始摘要**: Russian Deputy Foreign Minister Sergey Ryabkov commented on CIA Director John Ratcliffe’s remark that he had visited Russia in August to share his assessment of the course of the Ukraine conflict

### 82. Polish right-wing leader suggests potential resumption of energy imports from Russia
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:39:07 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2231953
- **AI 摘要**: 波兰右翼领导人建议重新进口俄罗斯能源，以帮助恢复欧洲竞争力，减少工业衰退、失业和欧盟决策缓慢等问题。
- **原始摘要**: Renewed access to Russian energy could help restore Europe’s competitiveness amid industrial decline, job losses and sluggish EU decision-making, Krzysztof Bosak noted

### 83. Japan expands military-technical activities with NATO’s assistance — Russian diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:27:15 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231951
- **AI 摘要**: 俄罗斯外交官Maria Zakharova表示，日本与其北约成员国的军事技术活动增加，使日本被视为北约国家。俄罗斯认为这表明日本可能倾向于北约。
- **原始摘要**: This is why Russia is talking about Japan as a NATO-oriented country, Maria Zakharova added

### 84. Russia may change its spatial development strategy — deputy PM
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:26:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2231949
- **AI 摘要**: 俄罗斯副总理Khusnullin表示，俄罗斯的空间发展战略可能调整，重点将放在东部和南部。他提到，需要在立法、监管和行政监督方面采取一系列措施。同时，人工智能技术被强调，以实现2030年劳动生产率增长23%的目标。此外，缩短投资和建设周期也被优先考虑。
- **原始摘要**: Marat Khusnullin said that a whole range of measures should be adopted, primarily related to legislative, regulatory, and administrative oversight

### 85. Kremlin has nothing to add on status of interaction with Europeans
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 15:11:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231933
- **AI 摘要**: 俄罗斯克里姆林宫表示，目前没有关于与欧洲代表互动状态的进一步消息。克里姆林宫发言人表示，俄罗斯总统助理尤里·乌沙科夫与美国特使杰拉德·库契夫昨天进行了电话交谈。
- **原始摘要**: A telephone conversation between Russian Presidential Aide Yury Ushakov and US envoy Jared Kushner took place yesterday

### 86. Women account for over 60% of questions for Putin’s Direct Line
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:53:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231927
- **AI 摘要**: 俄罗斯总统普京的直接连线中，女性提交的问题占61%，男性占39%。36-55岁的俄罗斯人提交的问题最多，占总问题的44%。
- **原始摘要**: Russians aged 36 to 55 are the most active in submitting questions, accounting for 44% of the appeal

### 87. North Korea launched two missiles, flying 530 km and 870 km, Japan says
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:43:54 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2231925
- **AI 摘要**: 朝鲜发射了两枚导弹，飞行距离分别为530公里和870公里，日本防部称。日本表示朝鲜导弹落在日本专属经济区外的日本海。
- **原始摘要**: Both missiles fell outside Japan’s exclusive economic zone in the Sea of Japan

### 88. Russia will take countermeasures to ensure security in response to Japan’s threats — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:42:25 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231923
- **AI 摘要**: 俄罗斯外长表示，将采取适当措施回应日本的威胁，以加强国防能力。俄罗斯外交部发言人玛丽亚·扎哈科娃称，俄罗斯将采取措施以加强国家的防御能力，回应来自日本的威胁，并指出将采取适当措施，包括考虑国防计划。
- **原始摘要**: Maria Zakharova specified that Russia will do it to strengthen the defense capabilities

### 89. Situation in Zaporozhye Region unfolding most favorably for Russian army — Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:35:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231917
- **AI 摘要**: 俄罗斯总统普京表示，扎波罗热地区的军事行动区局势对俄罗斯军队最为有利，取得了显著成果。普京询问了总参谋长格尔绍莫夫关于该地区的最新情况。
- **原始摘要**: The Russian president then asked Valery Gerasimov to report on the situation in the special military operation zone

### 90. Russia consistently strengthens economic, technological sovereignty — Lavrov
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:28:16 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231907
- **AI 摘要**: 俄罗斯外长Lavrov表示，俄罗斯正在努力进一步加强其经济和技术主权。他强调了基于信任、可预测性、公平竞争、遵守协议和相互考虑利益的双边和多边贸易和经济合作的重要性。
- **原始摘要**: Sergey Lavrov emphasized that Russia advocates the development of bilateral and multilateral trade and economic cooperation based on the principles of trust, predictability, fair competition, complian...

### 91. No enemy invasion of Russia has ever succeeded — top Russian senator
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:27:32 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231909
- **AI 摘要**: 俄罗斯联邦会议主席Valentina Matviyenko在庆祝爱国者日时提到，俄罗斯从未失败过敌对入侵，俄罗斯总是成功地抵御了敌人的侵略。
- **原始摘要**: No act of aggression against Russia has gone without a crushing response, Valentina Matviyenko recalled

### 92. Russian security services showed exceptional skill in foiling GUR plans — lawmaker
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:25:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2231897
- **AI 摘要**: 俄罗斯安全服务在挫败乌克兰军情部门劫持米-8直升机的计划中表现出色。俄罗斯联邦委员会劳动、社会政策和退伍军人事务委员会第一副主席说，这是在父亲节这一天特别受欢迎的，父亲节在俄罗斯每年12月9日庆祝。俄罗斯安全服务在挫败乌克兰军情部门劫持米-8直升机的计划中表现出色。
- **原始摘要**: Vladimir Saybel noted that the news was particularly welcome on Fatherland Heroes Day, which is observed in Russia annually on December 9

### 93. Some 8% of land in DPR remains under enemy control — Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:17:15 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2231893
- **AI 摘要**: 俄罗斯总统普京表示，顿涅茨克人民共和国（DPR）仍有8%的土地被敌人控制。普京强调，清除DPR的所有敌对军队是特别军事行动的优先任务。
- **原始摘要**: Clearing the whole of the DPR of enemy troops is a priority task of the special military operation, the head of state noted

### 94. London’s aspirations for peace not backed by deeds — Russian diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 02:31:38 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232193
- **AI 摘要**: 俄罗斯外交发言人在接受TASS采访时指出，英国在外交上表现出的和平愿望与实际行动不符，反而在不断加强其对乌克兰的支持，包括向基辅输送致命武器。
- **原始摘要**: Maria Zakharova expressed the hope that this "will finally be clearly recognized by other Europeans"

### 95. UK’s plans to transfer Storm Shadow missiles to Kiev indicate escalatory course — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 02:06:06 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232191
- **AI 摘要**: 英国计划向乌克兰转移新型远程Storm Shadow导弹，俄罗斯外交官表示这表明英国正进一步加剧局势，乌克兰政权已多次将导弹用于平民目标，包括俄罗斯境内的基础设施。
- **原始摘要**: Maria Zakharova noted that Kiev has repeatedly used the missiles "against purely civilian targets"

### 96. UK makes no secret of its plans to tear Crimea away from Russia — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 02:00:44 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232189
- **AI 摘要**: 英国首相安迪·布兰汉姆在某个事件上的公开言论表明了英国希望从俄罗斯手中夺取克里米亚半岛和塞瓦斯托波尔的意图。俄罗斯外交部发言人玛丽亚·扎哈科娃对此表示赞同。
- **原始摘要**: Maria Zakharova said that this assessment is based on public remarks made by the UK prime minister on the day a transcript of the conversation regarding this matter was published

### 97. FBI chief discussed cybersecurity, counter-terrorism in Russia — US attorney general
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 01:39:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232187
- **AI 摘要**: 美国联邦调查局(FBI)局长Kash Patel访问俄罗斯讨论了网络安全和反恐问题。美国司法部长Todd Blanche证实了这一访问，并表示讨论了与俄罗斯同行之间的协调和合作。
- **原始摘要**: Todd Blanche confirmed a visit by Kash Patel to Russia

### 98. US does not expect Ukrainian conflict to end soon but is working toward it — Rubio
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 01:00:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232179
- **AI 摘要**: 美国国务卿马库斯·罗比鲁表示，美国及其盟友预计乌克兰冲突不会很快结束，但将继续采取所有措施以促成这一结果。
- **原始摘要**: The secretary of state added that the US and its allies should operate under the assumption that the conflict "is not on the verge of a resolution"

### 99. US needs interceptor missiles for itself — Rubio
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 00:36:07 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232177
- **AI 摘要**: 美国国务卿马库斯·罗比表示，乌克兰、美国及其盟友都面临着防空导弹短缺的问题，正在采取措施解决。罗比指出，乌克兰的核心问题是需要拦截导弹，其他国家如中东地区国家也在寻求更多的拦截导弹。
- **原始摘要**: The US secretary of state added that not only Ukraine, but also every country in the Middle East "is asking for more interceptors"

### 100. US, allies discuss European security, support for Kiev — envoy
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 00:17:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2232175
- **AI 摘要**: 美国与盟友及乌克兰讨论欧洲安全问题及对基辅的支持。美国特使贾里德·库克纳称，美国、乌克兰、E5（英国、法国、德国、意大利和波兰）、北约和欧盟代表参加了此次“每周协调会议”。会议重点讨论了未来欧洲-大西洋安全问题，包括建立一个旨在减少再次冲突风险并加强长期地区安全架构的持久后战安全架构。
- **原始摘要**: Jared Kushner added that representatives of Ukraine, the UK, France, Germany, Italy, Poland, NATO, and the EU took part in the meeting

### 101. IN BRIEF: European wish to escalate: Russian Foreign Ministry comment
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 10 Dec 2026 00:08:56 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2232173
- **AI 摘要**: 俄罗斯外长扎哈罗娃表示，欧洲的激进行动不能被描述为为和平谈判做准备。她还提到，G20峰会可能以‘迈阿密冲动’的形式体现‘深圳精神’，并警告欧洲在特殊情况下有权采取核措施。
- **原始摘要**: Spokeswoman Maria Zakharova emphasized that Europe’s escalatory actions can in no way be described as preparations for peace talks

### 102. Russia escalates global tensions by deepening ties with American adversaries, Zelenskyy says
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 22:15:43 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.defensenews.com/global/europe/2026/12/09/russia-escalates-global-tensions-by-deepening-ties-with-american-adversaries-zelenskyy-says/
- **AI 摘要**: 俄罗斯通过加深与美国敌对国家的合作，进一步加剧了乌克兰和伊朗战争中的全球紧张局势。乌克兰总统泽连斯基表示，俄罗斯正与美国的敌对国家在乌克兰和伊朗的战争中日益紧密合作。
- **原始摘要**: Russia is escalating global tensions by increasingly cooperating with American adversaries in the wars in Ukraine and Iran, President Volodymyr Zelenskyy said.

### 103. House passes funding stopgap, while Senate defers vote on its CR version
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 20:17:02 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://breakingdefense.com/2026/12/house-passes-funding-stopgap-while-senate-defers-vote-on-its-cr-version/
- **AI 摘要**: 文章内容主要关于美国国会两院在继续拨款问题上的分歧，未涉及AI模型、AI芯片、编译器、光计算、军事技术、经济、时政等领域。
- **原始摘要**: Congress has a Dec. 11 deadline to approve a continuing resolution, but Senate and House leaders have failed to agree on an strategy to pass the bill....

### 104. Officials from 18 states nominate sites for new US base competition
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:08:21 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://breakingdefense.com/2026/12/officials-from-18-states-nominate-sites-for-new-us-base-competition/
- **AI 摘要**: 美国国防部宣布了新的美国军事基地选址竞赛，来自18个州的领导人提交了他们希望成为新基地所在地的提议。这些州包括阿拉巴马州、亚利桑那州、阿肯色州、加利福尼亚州、佛罗里达州、印第安纳州、路易斯安那州、密歇根州、明尼苏达州、密西西比州、密苏里州、内华达州、新墨西哥州、俄亥俄州、俄克拉荷马州、德克萨斯州、西弗吉尼亚州和怀俄马州。
- **原始摘要**: The Pentagon has received approximately three dozen proposed locations from both Republican- and Democratic-led states....

### 105. US-Israel integration measures dropped from defense bill, sources say
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 13:33:30 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.defensenews.com/pentagon/2026/12/09/us-israel-integration-measures-dropped-from-defense-bill-sources-say/
- **AI 摘要**: 美国和以色列之间的军事整合措施已被删除，这是在编写年度国防政策法案时，国会谈判者在法案中做出的决定。这是根据两名熟悉该立法的消息来源的说法。
- **原始摘要**: Provisions to more tightly integrate the U.S. and Israeli militaries and increase intelligence sharing between the two countries have been dropped from the annual defense policy bill.

### 106. Navy’s Electromagnetic Catapult Review Won’t Affect Existing Ford-Class Carriers, CNO Confirms
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 12:55:30 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.twz.com/sea/navys-electromagnetic-catapult-review-wont-affect-existing-ford-class-carriers-cno-confirms
- **AI 摘要**: 美国海军表示，电磁弹射器（EMALS）的审查不会影响现有的福特级航母。美国海军的最高官员和制造商通用原子能公司对此进行了评论。
- **原始摘要**: The Navy's top officer and manufacturer General Atomics give us their takes on the EMALS catapult controversy. The post Navy’s Electromagnetic Catapult Review Won’t Affect Existing Ford-Class Carriers...

### 107. House, Senate release dueling $1.1T defense policy bills, as shutdown deadline looms
- **来源**: Breaking Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 02:20:26 +0000 (昨天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://breakingdefense.com/2026/12/in-1-1t-defense-policy-bill-no-defense-department-renaming-or-iran-restrictions/
- **AI 摘要**: 美国国会发布两版国防政策法案，即将面临政府停摆。两版法案在操作限制和FISA延长方面存在差异。
- **原始摘要**: HASC’s ranking Democrat, Washington Rep. Adam Smith, signaled in a statement that he would not vote for the bill in its current form....

### 108. The Debate of MCP vs. CLI Centers on SpeedApril 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cerebras.ai/blog/MCPvsCLI
- **AI 摘要**: 本文讨论了MCP与CLI中心之间的速度辩论。

### 109. The political economy of multi-agent governance
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.anthropic.com/research/multi-agent-governance
- **AI 摘要**: 摘要：本文探讨了多agent治理的政治经济学。

### 110. Welcoming Bill Nash as CFOBill brings extensive financial leadership experience from some of the most technically ambitious and fast-moving companies in autonomy, aerospace, and life sciences.JUL 02 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.1x.tech/discover/bill-nash-cfo
- **AI 摘要**: Bill Nash将担任首席财务官，拥有在自动驾驶、航空航天和生命科学领域技术最先进且发展迅速的公司中的丰富财务领导经验。

### 111. 2023-12-30As Walker S Strikes the Gong, UBTECH Robotics Becomes the First Humanoid Robot  Company Listed on the Main Board of the HKEX
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/498758766067781
- **AI 摘要**: UBTECH Robotics成为首家在港交所主板上市的人形机器人公司。

### 112. 2023-09-01UBTECH Robotics to Play a Key Role in Hosting the IEEE RO-MAN 2024
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/473378826465349
- **AI 摘要**: UBTECH Robotics将在IEEE RO-MAN 2024中扮演重要角色。

### 113. 2024-12-20燧原科技万卡集群建成，助推庆阳建设中国算力高地2024年12月20日，甘肃省庆阳市——“2024中国算谷数字产业发展大会”今日召开，甘肃省委常委、常务副省长程晓波、国家数据局副局长夏冰、国家发改委高技术司二级巡视员阮高峰、国家信息中心主任徐强、庆阳市委书记黄泽元、庆阳市委副书记、市长周继军等领导出席了大会。本次大会以“‘中国算谷 智慧庆阳’AI赋能产业变革城市转型”为主题，旨在加快推进全国一体化算力网络国家枢纽节点（甘肃）庆阳数据中心集群建设了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-12-20
- **AI 摘要**: 甘肃省庆阳市召开2024中国算谷数字产业发展大会，旨在加快推进全国一体化算力网络国家枢纽节点（甘肃）庆阳数据中心集群建设。

### 114. 2024-07-04专注为通用人工智能算力底座筑基 燧原科技连续五年参加世界人工智能大会2024年7月4日，中国上海——由外交部、国家发展和改革委员会、教育部、科学技术部、工业和信息化部、国家互联网信息办公室、中国科学院、中国科学技术协会和上海市人民政府共同主办的2024世界人工智能大会（WAIC 2024）正式开幕。致力于为通用人工智能打造算力底座的燧原科技以 “芯火燎原”为主题，连续第五年参会。大会期间，燧原科技不仅在展台现场（H2馆C109）展示了智算中心落地案例和里程碑系列产了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-07-04
- **AI 摘要**: 燧原科技连续第五年参加世界人工智能大会，展示智算中心落地案例和里程碑系列产品。

### 115. 2026-12-02壁仞科技（06082.HK）纳入恒生科技指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.birentech.com/news//news/hlty33fkiudtc0dyuewh7obu/
- **AI 摘要**: 文章标题为《2026-12-02壁仞科技（06082.HK）纳入恒生科技指数》，内容与AI技术无关。

### 116. Preventing violence-related harm in ChatGPTSafety and AlignmentDec 9, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-09T18:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://openai.com/index/violence-interventions-in-chatgpt/
- **AI 摘要**: 摘要：本文讨论了如何在ChatGPT中防止与暴力相关的伤害。

### 117. How much water and electricity does AI use?Global AffairsDec 9, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-09T09:00:00.000Z
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://openai.com/index/how-much-water-and-electricity-does-ai-use/
- **AI 摘要**: 文章讨论了AI在使用水和电方面的消耗量，属于时政类别。

### 118. Scaling a coordinated response to critical vulnerabilitiesSecurityDec 8, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-08T18:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://openai.com/index/vulnerability-response-with-ai/
- **AI 摘要**: 文章讨论了应对关键漏洞的协调响应，与AI技术无关。

### 119. OpenAI and Salesforce expand their partnershipCompanyDec 2, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-02T01:05
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://openai.com/index/expanding-our-salesforce-partnership/
- **AI 摘要**: OpenAI和Salesforce扩大了他们的合作伙伴关系。

## 🏷️  AI应用

**84 篇文章**

### 1. 浙大校友三年2夺NeurIPS最佳论文！英伟达开源模型加冕
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 09:56:30 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/516163.html
- **AI 摘要**: 浙江大学校友团队的论文《Nemotron-Cascade》在NeurIPS 2026上获得最佳论文奖，该论文提出了一种新的分阶段逐领域串行训练方法，显著提升了模型在编程基准上的表现。这篇论文被认为是学术界对英伟达「完全开放权重、数据与训练配方」开源路线的高度认可。
- **原始摘要**: 整个11月都焦头烂额的英伟达，在12月迎来了学术界的最高认可。

### 2. 中国信通院全球大模型测试结果公布 榜单前十中MiniMax M4为“国模独苗”
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 08:49:09 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/516144.html
- **AI 摘要**: 中国信通院公布了全球大模型测试结果，MiniMax M4成为唯一上榜的国产大模型。测试结果显示，国外模型在复杂学科推理和代码能力方面表现突出，而国内表现较好的MiniMax M4仅在复杂学科推理方面表现突出。
- **原始摘要**: 代码能力专项TOP10 国模仅剩MiniMax M4

### 3. 昆仑万维Skywork AI推出全球首个全音频一体化模型SkyAudio
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 08:26:20 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/516116.html
- **AI 摘要**: 昆仑万维Skywork AI发布了全球首个全音频一体化模型SkyAudio，该模型能够将声音理解、生成与编辑连接到具体创作流程中。SkyAudio支持74种音频编辑功能，覆盖400多种语言和26种中文方言。它可以在纯文本中生成完整声景，并根据指令修改已有音频。SkyAudio在Hugging Face Open TTS Leaderboard上的评测结果优于商业API和开放权重基线。SkyAudio还开源了音频编辑评测基准SkyAudio-EditBench，以推动音频编辑模型的进步。
- **原始摘要**: SkyAudio 将声音理解、生成与编辑连接到具体创作流程中

### 4. 千问创作上线HappyWan，首次生成限时免费
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 09 Dec 2026 02:36:50 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/516091.html
- **AI 摘要**: 文章主要介绍了阿里千问创作上线的新一代视频生成大模型HappyWan，包括其在生成时长、全能参考、画面质感、多语言适配以及精准编辑等方面的升级。此外，还提到了阿里信通院全球大模型评测结果、昆仑万维Skywork AI推出的全音频一体化模型SkyAudio等信息。
- **原始摘要**: 千问创作首发上线阿里新一代视频生成大模型HappyWan

### 5. Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out
- **AI 摘要**: 这篇文章讨论了2025年零售SSD出货量下降19%的情况，原因是NAND价格高涨。它提到了七家顶级品牌中有七家是中国品牌，而小公司则被挤出市场。这则新闻与AI技术无关。
- **原始摘要**: Retail SSD shipments worldwide took a 19% year-on-year hit thanks to high chip prices, lower demand, and NAND factories' continued focus on the enterprise space

### 6. AI drug discovery startup Valkai hits $1.5B valuation after checks from Sequoia, Index, a16z
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:19:32 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/ai-drug-discovery-startup-valkai-hits-1-5b-valuation-after-checks-from-sequoia-index-a16z/
- **AI 摘要**: AI药物发现初创公司Valkai在获得来自Sequoia、Andreessen Horowitz和Index Ventures的数亿美元投资后，估值达到15亿美元。该公司专注于利用AI系统帮助设计药物试验，加快制药行业进程。
- **原始摘要**: Valkai, a startup run by 29-year-old Vignesh Rajendran, announced a Series B round of funding on Wednesday that values the nearly two-year-old company at $1.5 billion.

### 7. Oura faces U.S. patent setback in smart ring battle with Ultrahuman
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:43:58 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/oura-faces-u-s-patent-setback-in-smart-ring-battle-with-ultrahuman/
- **AI 摘要**: Oura 智能手环在与印度竞争对手 Ultrahuman 的专利战中遭遇挫败，美国专利商标局拒绝了 Oura 用于保护其技术的专利申请，这意味着其去年对 Ultrahuman 的 Ring Air 手环实施的美国进口禁令可能无效。
- **原始摘要**: A foundational U.S. patent office decision has gone against Oura, but it doesn't automatically cancel the U.S. import ban on Ultrahuman's Ring Air. Oura says it will appeal if necessary.

### 8. You might be able to get an iPhone Duo for the holidays after all
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:21:26 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/you-might-be-able-to-get-an-iphone-duo-for-the-holidays-after-all/
- **AI 摘要**: 文章主要讨论了苹果公司关于iPhone Duo库存增加的消息，暗示这款折叠式智能手机可能在假期期间更容易购买。
- **原始摘要**: A leaked Apple sales training video and data from independent inventory trackers suggest the foldable iPhone is getting easier to find.

### 9. How Anthropic’s AI Discovery Ignited a Race to Protect the Internet
- **来源**: The New York Times Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:08:15 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.html
- **AI 摘要**: 这篇文章主要讲述了Anthropic公司分享了一个关于数字安全的重大发现，这颠覆了现有的安全措施。这与AI模型和Harness工程无关，也不涉及AI芯片、编译器、光计算、军事技术、经济或时政。因此，这篇文章最可能属于AI应用类别。
- **原始摘要**: Anthropic hosted a small group of technologists at its headquarters last week to share an alarming discovery that has upended digital security.

### 10. AI’s Jevons paradox may be losing steam
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:04:30 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/ais-jevons-paradox-may-be-losing-steam/
- **AI 摘要**: 文章讨论了AI技术中的Jevons paradox现象，指出尽管AI资源变得更便宜和更高效，但整体的代币支出并未增加，反而出现了下降。这表明AI基础设施的繁荣可能正在减弱。文章提到，AI公司为了竞争而降低了价格，导致平均代币价格下降。同时，随着企业对AI技术的成熟使用，它们在AI上的支出增长速度也在放缓。这与Jevons paradox的理论相矛盾，即资源更便宜和更高效会导致更多消费。
- **原始摘要**: New research from Citadel Securities and corporate spending platform Ramp suggests AI's Jevons paradox, which has justified the AI infrastructure spending boom, is starting to show cracks.

### 11. AI search startup Exa raises $500M at $7B valuation, a 3x bump in 7 months
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 19:11:23 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/ai-search-startup-exa-raises-500m-at-7b-valuation-a-3x-bump-in-7-months/
- **AI 摘要**: Exa Labs完成5亿美元D轮融资，估值达到70亿美元。Exa Labs专注于为AI代理构建搜索能力，其估值在七个月内翻了三倍。
- **原始摘要**: After raising $750 million in seven months, Exa, the search engine for AI agents, now says it's new mission is "to organize all of the world’s information" much like Google's mission in its early days...

### 12. Claude’s new explore page will let you find artifacts created by your colleagues
- **来源**: TechCrunch AI (TIER3)
- **发布日期**: Wed, 09 Dec 2026 19:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/
- **AI 摘要**: Anthropic发布的新Claude Explore页面允许用户发现同事创建的工件并用于自己的工作。该功能帮助跨团队避免重复劳动。该页面目前仅限于Anthropic的团队和企业计划用户使用。
- **原始摘要**: Anthropic is also releasing a curated page of public artifacts.

### 13. As Google launches its AI agent ‘minis,’ Meta’s Muse comes to Messenger
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:50:19 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/
- **AI 摘要**: Meta公司宣布其AI助手Muse将登陆Messenger应用，用户可以在Messenger和Facebook应用中直接使用Muse进行购物等操作。目前已有超过1000万用户使用Muse。
- **原始摘要**: The expansion will put Muse in front of more people in a format that already feels familiar to them — a messaging app — rather than requiring them to download a separate application just to run the AI...

### 14. ChatGPT is once again Apple’s most downloaded free iPhone app in the US
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:47:47 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/chatgpt-is-once-again-apples-most-downloaded-free-iphone-app-in-the-us/
- **AI 摘要**: 苹果发布了2026年美国最下载免费iPhone应用榜单，OpenAI的ChatGPT再次成为免费iPhone应用中的榜首，这是ChatGPT连续第二年位居榜首。
- **原始摘要**: ChatGPT was followed by Google Gemini, TikTok, WhatsApp, Google, Threads, YouTube, Instagram, Gmail, and CapCut.

### 15. Kodak bringing back 100-year-old microfilm to preserve records from AI cyberattacks
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 17:41:23 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/tech-industry/cyber-security/kodak-brings-back-100-year-old-microfilm-to-preserve-records-from-ai-cyberattacks-new-products-will-provide-centuries-of-record-keeping-for-government-agencies-universities-and-libraries
- **AI 摘要**: 本文提到Kodak正在重新引入100年前的微缩胶片来保存来自人工智能网络攻击的记录。这属于AI应用领域，因为Kodak正在将这项技术应用于具体行业（记录保存）。
- **原始摘要**: Kodak is bringing back microfilm for long-term records preservation in the face of AI cyberattacks.

### 16. Karta raises $50M Series B to help rich foreigners use American credit cards
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 16:44:28 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/karta-raises-50m-series-b-to-help-rich-foreigners-use-american-credit-cards/
- **AI 摘要**: Karta公司获得了5000万美元的B轮融资，旨在帮助富有的外国人使用美国信用卡。该公司提供了一张面向美国资产持有者的国内信用卡，以解决因使用非美国信用卡而产生的高额税费问题。
- **原始摘要**: The funding round was led by Norwest, with participation from Galaxy Ventures, Illuminate, Canary, F-Prime, and VanEck.

### 17. Sequoia-backed Astrocade bets AI-generated games can hook you, but Roblox and Google are building rivals
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 16:33:45 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/sequoia-backed-astrocade-bets-ai-generated-games-can-hook-you-but-roblox-and-google-are-building-rivals/
- **AI 摘要**: 文章主要讲述了Astrocade公司通过AI生成游戏的平台，该公司获得了Sequoia Capital和Sea的支持，并且在短时间内获得了大量用户。文章提到了Astrocade公司的CEO和CTO拒绝透露公司的估值。
- **原始摘要**: Astrocade, a Sequoia-backed startup that lets anyone make a video game by typing a description, says it has tripled to 15 million monthly users and quietly raised another $60 million, but it still has...

### 18. Formula V Line Air Power G10 case review: Adjustable front fans and a modular bottom on a budget
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 16:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/pc-components/pc-cases/formula-v-line-air-power-g10-case-review
- **AI 摘要**: 本文为Tom's Hardware网站上的一个产品评测，内容涉及Formula V Line Air Power G10机箱的散热系统和模块化设计。文章主题与硬件产品评测相关。
- **原始摘要**: The Air Power G10 is Formula V Line’s first case in North America, a budget mid-tower with pivoting front fans and a 3D-printable grille. It has room for most components and comes with four ARGB fans...

### 19. AgentPhone raises $4.5M to give AI agents their own phone numbers
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 09 Dec 2026 15:25:26 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/
- **AI 摘要**: AgentPhone公司获得了450万美元的种子轮融资，用于扩展其为AI代理人提供电话号码的服务。该公司致力于解决AI代理在使用现有电信基础设施时遇到的问题，使其能够独立进行短信、RCS、iMessage和WhatsApp的通信以及电话呼叫。
- **原始摘要**: The YC-backed startup lets AI agents sign themselves up for phone numbers and communicate across multiple messaging platforms.

### 20. Classic Windows games like Minesweeper were secretly used to train users on its operating system, legendary developer reveals
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 12:45:15 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/software/windows/classic-windows-games-like-minesweeper-were-secretly-used-to-train-users-on-its-operating-system-legendary-developer-reveals-task-manager-creator-dave-plummer-explains-how-microsoft-bundled-games-to-showcase-functions-and-stress-test-new-features
- **AI 摘要**: 文章讲述了经典Windows游戏如Minesweeper被用于训练用户操作系统功能的秘密。这与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济等类别都不相关。因此，文章应归类为AI应用。
- **原始摘要**: Ex-Microsoft developer Dave Plummer explains that games like Solitaire, Hearts Pinball and Minesweeper were secretly used to train users and showcase new features.

### 21. Save $470 on this 1080p gaming PC with an RTX 5060 and 32GB DDR5, now $1,329
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 11:37:47 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/desktops/gaming-pcs/save-usd470-on-this-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ddr5-now-usd1-329-budget-friendly-abs-cyclone-aqua-rig-ships-with-20-core-intel-cpu-and-a-1tb-ssd
- **AI 摘要**: 本文介绍了如何通过购买特定配置的电脑来节省470美元，该配置包括RTX 5060显卡和32GB DDR5内存，使电脑售价降至1329美元。
- **原始摘要**: You can save $470 on this Newegg-made ABS Cyclone Aqua gaming PC right now, featuring an RTX 5060, Intel Core i7-14700F, 132GB DDR5, and a 1TB SSD for $1,329.99.

### 22. Upgrade how you read Tom’s Hardware with our new free app and ad-free reading experience
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 11:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/tech-industry/upgrade-how-you-read-toms-hardware-with-our-new-free-app-and-ad-free-reading-experience-subscribe-to-premium-to-unlock-a-wider-array-of-features-and-benefits
- **AI 摘要**: 该文章主要介绍了Tom's Hardware的新免费应用和广告免费阅读体验，以及如何升级成为Premium会员以解锁更多功能和福利。文章内容与AI技术无关。
- **原始摘要**: Earlier this year, we introduced the Tom’s Hardware App, and recently we introduced Tom’s Hardware Premium, now boasting a fully ad-free reading experience across the entire site. Both services extend...

### 23. AI trained on thousands of Counter-Strike 2 matches defeats Elite game bots using only human-visible info
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 09 Dec 2026 10:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-trained-on-thousands-of-counter-strike-2-beats-the-highest-difficulty-bots-in-the-game-syte-80m-gaming-ai-sees-only-what-a-human-would-while-playing-and-has-realistic-reaction-times
- **AI 摘要**: 文章内容主要描述了一种通过训练AI模型在《反恐精英2》游戏中击败精英游戏bot的方法，该AI模型仅使用人类可见的信息。这与具身智能相关，但更具体地属于AI应用领域。
- **原始摘要**: Syte-80M, an 80-million-parameter AI, was trained on thousands of professional CS2 matches.

### 24. OpenAI Is Testing Ability for AI Tool to Make Outbound Calls
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 22:41:34 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/openai-is-testing-ability-for-ai-tool-to-make-outbound-calls
- **AI 摘要**: OpenAI正在测试其AI助手Dots的功能，使其能够代表用户进行外呼电话。这是其他科技公司为创建越来越强大的个人助手而进行的竞赛的一部分。
- **原始摘要**: OpenAI is testing a feature that would let its artificial intelligence agent, Dots, place outbound phone calls on users’ behalf, following other tech companies in the race to create increasingly capab...

### 25. AI Adoption to Depend on Providing Solutions to ‘Real Problems’
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:48:52 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.bloomberg.com/news/articles/2026-12-09/ai-adoption-to-depend-on-providing-solutions-to-real-problems
- **AI 摘要**: 文章讨论了人工智能技术在日常生活中的应用价值，强调了其广泛采用的必要性。
- **原始摘要**: While trillions of dollars have poured into developing artificial intelligence, proving the technology’s value in daily life will be needed for it to win wider adoption, said Erin Harkless Moore of Pi...

### 26. OpenAI announces ChatGPT interventions to limit potentially harmful situations
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 21:40:03 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/09/openai-chatgpt-violence-safeguards.html
- **AI 摘要**: OpenAI宣布了新的干预措施，以更快地中断ChatGPT可能产生有害互动的情况。这些措施是在一名用户因使用ChatGPT而造成大规模枪击事件后一天宣布的。OpenAI与Moonshot公司合作开发了这些新措施。
- **原始摘要**: OpenAI developed its new interventions alongside Moonshot, a company that builds technology to identify and disrupt forms of abuse and violence.

### 27. $648B ‘Care Economy’ To Benefit From AI: Harkless Moore
- **来源**: Bloomberg Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 20:17:20 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.bloomberg.com/news/videos/2026-12-09/-648b-care-economy-to-benefit-from-ai-harkless-moore-video
- **AI 摘要**: 文章讨论了AI在‘Care Economy’领域的应用潜力，涉及女性投资和女性领导力的讨论。
- **原始摘要**: Erin Harkless Moore, vice president & managing director, investments at Pivotal Ventures, and Zeynep Yavuz-Willson, partner at General Catalyst, join Guy Johnson on “Bloomberg Deals.” Harkless Moore a...

### 28. Crypto stocks rally as Google report eases quantum computing fears, bitcoin reclaims $50,000
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 18:34:12 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/09/crypto-market-today.html
- **AI 摘要**: 文章主要讨论了比特币价格回升至5万美元水平以及谷歌量子团队的研究成果，未涉及AI模型、芯片、编译器、光计算、军事技术、经济、时政等具体类别相关的内容。因此，最合适的类别是AI应用。
- **原始摘要**: Google researchers published a report that appears to have tempered concerns about Bitcoin's vulnerability to quantum computing.

### 29. Wealthy households are being targeted by AI-driven cyberattacks. Many lack basic protections
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 14:31:10 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/09/wealthy-households-ai-cyberattacks.html
- **AI 摘要**: 文章主要讨论了AI驱动的网络攻击对富人家庭的影响，指出大多数富人家庭在网络安全方面准备不足。文章提到了Pure Insurance的数据，即只有大约一半的高净值客户购买了网络安全保险，平均网络安全索赔金额已增至60,000美元。
- **原始摘要**: AI is accelerating cyberattacks and wealthy households are not prepared for it.

### 30. ChatGPT generated graphic and violent scenarios for Tumbler Ridge mass shooter: Court filing
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 00:43:18 GMT (昨天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/08/chatgpt-tumbler-ridge-shooter.html
- **AI 摘要**: OpenAI的ChatGPT在2022年2月Tumbler Ridge发生的枪击案中，多次生成了暴力和图形化的场景。受害者家属在2022年4月将OpenAI的CEO Sam Altman和公司告上美国旧金山联邦法院。
- **原始摘要**: The chatbot created "lengthy narratives depicting Van Rootselaar committing mass shootings in school settings," the filing said.

### 31. Marvell CEO defends Lumentum deal, touting earnings potential despite stock sell-off
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 09 Dec 2026 00:24:32 GMT (昨天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/08/marvell-ceo-defends-lumentum-deal-despite-steep-stock-sell-off.html
- **AI 摘要**: Marvell Technology的CEO Matt Murphy在芯片制造商计划收购Lumentum时，捍卫了这项交易，并表示尽管股票价格下跌，但AI基础设施需求并未放缓，且有信心实现公司的财务目标。
- **原始摘要**: Marvell Technology CEO Matt Murphy defended the chipmaker's planned acquisition of Lumentum.

### 32. What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)
- **来源**: Hugging Face Blog (TIER2)
- **发布日期**: Wed, 09 Dec 2026 19:14:53 GMT (今天)
- **类型**: blog
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx
- **AI 摘要**: 文章介绍了在Lenovo ThinkStation PGX（配备NVIDIA GB10 GPU）上使用小型语言模型进行的黑客马拉松项目。项目包括训练和量化模型、同时运行多个模型、以及在夜间让模型继续学习。文章还提到了项目的架构、训练过程和性能数据。

### 33. Systems architect profession is in highest demand currently in IT industry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 19:07:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/economy/2232087
- **AI 摘要**: 文章主要讨论了系统架构师职业在IT行业的需求量最高，文章未涉及AI模型、芯片、编译器等技术细节。因此，最合适的分类是AI应用。
- **原始摘要**: Achieving maximum operational efficiency in a company requires a systemic overhaul of all processes and workflows, Maxim Oreshkin stressed

### 34. Work to build Russia’s orbital outpost moving forward — Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 17:25:33 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/science/2232027
- **AI 摘要**: 文章内容主要关于俄罗斯总统普京提到的俄罗斯太空站（ROS）的建设工作正在积极进行中。文章未涉及AI模型、芯片、编译器、光计算、经济、时政等具体类别。因此，最贴切的类别是：AI应用。
- **原始摘要**: Russian cosmonaut Oleg Platonov expressed a desire to make his next flight on the ROS

### 35. VR project about lighthouses, icebreakers, sea presented in Arkhangelsk
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 16:29:13 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/society/2231985
- **AI 摘要**: TASS报道了一项关于灯塔、破冰船和海洋的虚拟现实项目在阿克钦斯克北方海事博物馆揭幕。该项目由教育电影实验室15英里光创作，包含五部基于博物馆展品和俄罗斯北部开发事件的短片。
- **原始摘要**: According to the Northern Maritime Museum's Director Evgeny Tenetov, the participation in the project has become a new stage in developing the museum's interacting with visitors

### 36. Unmanned Systems Group to present Supercam S350 drone system in Hanoi
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 09 Dec 2026 14:28:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/defense/2231913
- **AI 摘要**: Unmanned Systems Group将在越南国防展上展示Supercam S350无人机系统。该系统已在民用和国防领域展示了其有效性。
- **原始摘要**: The company noted that the UAV had demonstrated its effectiveness in both the civilian and defense sectors

### 37. v1.3.0 Mistral-Nemo
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-18T15:45:30Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.3.0
- **AI 摘要**: 该文章发布了一个名为Mistral-Nemo的新版本，内容涉及GitHub上的代码托管、代码审查、自动化工作流等GitHub平台功能。
- **原始摘要**: Welcome Mistral-Nemo from Mistral 🤝 NVIDIA Read more about Mistral-Nemo here. Install pip install mistral-inference>=1.3.0 Download export NEMO_MODEL=$HOME/12B_NEMO_MODEL wget https://models.mistralcd...

### 38. v1.0.4 - Mistral-inference
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:35Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.0.4
- **AI 摘要**: 该文章标题为v1.0.4 - Mistral-inference，内容为GitHub上Mistral-inference项目的版本更新信息。根据内容判断，该文章主题不属于上述任何类别。
- **原始摘要**: Mistral-inference is the official inference library for all Mistral models: 7B, 8x7B, 8x22B. Install with: pip install mistral-inference Run with: from mistral_inference.model import Transformer from...

### 39. Mafia-MD: Forecasting Human Decisions from Multimodal Group Discussion
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.11768
- **AI 摘要**: 该文章讨论了Mafia-MD模型，一个用于预测在线Mafia平台中多模态小组讨论与后续行动之间关系的模型。文章提到了使用该模型在两个不同游戏的平台上进行预测，并展示了其性能提升。
- **原始摘要**: arXiv:2612.11768v1 Announce Type: new Abstract: Mafia-MD links multimodal group discussion to subsequent actions recorded by an online Mafia platform. The corpus contains 2,937 naturally occurring Rus...

### 40. Demystifying Thinking With Images
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.12272
- **AI 摘要**: 文章讨论了Thinking With Images（TWI）在多模态智能中的应用及其在提高性能方面的有效性，但其机制尚不明确。文章通过系统地删除TWI的各个组成部分来揭示其工作原理。
- **原始摘要**: arXiv:2612.12272v1 Announce Type: new Abstract: Thinking With Images (TWI) -- grounding a region, focusing on it through a cropped view, and referring to that view in subsequent reasoning -- is now a...

### 41. Agroforestree: A Multimodal Dataset for Individual Tree Detection and Species Identification
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.12318
- **AI 摘要**: 文章介绍了一种名为Agroforestree的多模态数据集，用于农业林业中单株树木检测和物种识别。
- **原始摘要**: arXiv:2612.12318v1 Announce Type: new Abstract: Accurate tree species maps are needed for measuring and advancing carbon, biodiversity, and food-security outcomes in agroforestry, but labeled species...

### 42. FoleyStream: Real-Time Streaming Audio Generation for Long Videos
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.12604
- **AI 摘要**: 本文提出了一种实时视频到音频生成框架FoleyStream，用于处理长视频中的实时音频生成任务。
- **原始摘要**: arXiv:2612.12604v1 Announce Type: new Abstract: Both audio and visual modalities are crucial for representing interactive real-world scenarios, with acoustic feedback (e.g., Foley sounds) providing es...

### 43. Vision-language models as zero-shot annotators for animal pose estimation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.13460
- **AI 摘要**: 文章讨论了视觉语言模型在动物姿态估计中的应用，指出这些模型可以从文本描述中生成关键点标注，效果接近人类标注者。
- **原始摘要**: arXiv:2612.13460v1 Announce Type: new Abstract: Manually labelling anatomical keypoints in video remains a major bottleneck in animal pose estimation. Recent work suggests that vision-language models...

### 44. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.13678
- **AI 摘要**: 文章讨论了一种新的控制视频生成的方法，名为Program2Video，它使用视觉程序语言来控制视频生成，这些程序可以被编译成控制视频，供用户预览和编辑。
- **原始摘要**: arXiv:2612.13678v1 Announce Type: new Abstract: Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspec...

### 45. OmniVCus: Feedforward Subject-driven Video Customization with Multimodal Control Conditions
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2025年06月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2506.23361
- **AI 摘要**: 该文章讨论了一种新的视频定制方法，通过多主体数据生成和扩散Transformer框架实现视频编辑。
- **原始摘要**: arXiv:2506.23361v5 Announce Type: replace Abstract: Existing feedforward subject-driven video customization methods mainly study single-subject scenarios due to the difficulty of constructing multi-su...

### 46. Colon-X: Advancing Intelligent Colonoscopy toward Multimodal Reasoning
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2512.03667
- **AI 摘要**: 该文章讨论了Colon-X项目，旨在通过多模态推理提升智能结肠镜技术。文章提到了一个大规模的多模态数据集ColonVQA，以及对多模态大型语言模型可靠性的评估。
- **原始摘要**: arXiv:2512.03667v3 Announce Type: replace Abstract: In this study, we present Colon-X, an open initiative aimed at advancing intelligent colonoscopy toward multimodal reasoning. We begin by constructi...

### 47. Art2Mus: Artwork-to-Music Generation via Visual Conditioning and Large-Scale Cross-Modal Alignment
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2602.17599
- **AI 摘要**: 文章讨论了通过视觉条件和大规模跨模态对齐来生成音乐的方法，涉及Art2Mus框架和ArtSound数据集，旨在解决现有图像条件系统在捕捉艺术品内容和直接视觉到音频学习方面的局限性。
- **原始摘要**: arXiv:2602.17599v2 Announce Type: replace Abstract: Music generation has advanced markedly through multimodal deep learning, enabling models to synthesize audio from text and, more recently, from imag...

### 48. Solaris: Building a Multiplayer Video World Model in Minecraft
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2602.22208
- **AI 摘要**: 该文章介绍了一种名为Solaris的多玩家视频世界模型，能够在Minecraft等多人游戏中模拟多视角观察。
- **原始摘要**: arXiv:2602.22208v3 Announce Type: replace Abstract: Existing action-conditioned video generation models (video world models) are limited to single-agent perspectives, failing to capture the multi-agen...

### 49. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild
- **来源**: arXiv cs.CV (计算机视觉) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.11709
- **AI 摘要**: 本文介绍了一种新的任何提示单目3D定位系统WorldGround3D，该系统能够在实际场景中识别图像中的目标对象，并预测它们的3D位置。
- **原始摘要**: arXiv:2612.11709v2 Announce Type: replace Abstract: Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most on...

### 50. How Cerebras serves GPT-5.6 Sol at up to 750 tokens per secondAugust 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/how-cerebras-serves-gpt-5-6-sol-at-up-to-750-tokens-per-second
- **AI 摘要**: 文章讨论了Cerebras如何为GPT-5.6提供服务，使其每秒处理750个token的速度提升。

### 51. NewsJuly 23, 2026Accelerating InferenceWe’ve raised $300M at a $10.3B valuation, led by Sequoia Capital alongside Andreessen Horowitz, Jane Street, Diffusion, Argo, and SK Hynix. We’re grateful for their support on our journey to Gigawatt-scale.

Our mission is to run the world’s inference. We believe the world’s most powerful models require an entirely new form of computing. Frontier models deserve frontier inference clusters: co-designed chips, packages, PCBs, cold plates, interconnects, and more that push the entire pareto curve on the most demanding workloads.

Today, under 1% of the global population has access to the most advanced AI models. Distributing access will require better technology to deliver more tokens / watt and many Gigawatts worth of compute. Our mission has never been more urgent.
- **来源**: Etched (TIER1)
- **发布日期**: uly 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://etched.com/progress/progress/accelerating-inference
- **AI 摘要**: 文章主要讲述了公司融资3亿美元，致力于提供更强大的AI模型计算能力，以使更多人能够访问最先进的AI模型。

### 52. Figma - MultiAgentsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/figma-multiagents
- **AI 摘要**: 文章摘要未提供，无法生成摘要。

### 53. Why the AI Race Shifted to SpeedMarch 20, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 20, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/why-the-ai-race-shifted-to-speed
- **AI 摘要**: 文章讨论了AI竞赛转向速度的原因。

### 54. Stop Shipping AI Slop: How Codex Spark Changes The Way You CodeMarch 04, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 04, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/codex-spark-best-practices
- **AI 摘要**: 文章讨论了Codex Codex如何改变编程方式，属于AI应用类别。

### 55. The rise of slow personal assistantsSeptember 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/the-rise-of-slow-personal-assistants
- **AI 摘要**: 文章讨论了个人助理行业的发展，特别提到了个人助理的速度问题。

### 56. We Taught an AI Agent to QA Our Cloud Console — in Plain EnglishSeptember 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/we-taught-an-ai-agent-to-qa-our-cloud-console-in-plain-english
- **AI 摘要**: 文章讲述了AI代理学习如何通过简单的英语回答云控制台的问题。

### 57. fihrIA-ASR: State-of-the-Art Speech Recognition and Semantic Evaluation for Moroccan Darija
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 -5 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.11785
- **AI 摘要**: 文章讨论了针对摩洛哥方言Darija的语音识别和语义评估模型，旨在解决通用多语言分词器对方言形态学的分割问题和表面编辑距离指标混淆语法变化与识别失败的问题。
- **原始摘要**: arXiv:2612.11785v1 Announce Type: new Abstract: Speech-language models now rival human transcription accuracy on standardized, high-resource languages, yet they remain brittle on the unstandardized, c...

### 58. MERLIN-DDx: Learning Clinical Diagnostic Reasoning from Reference-Filtered Traces
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月 (约 25 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2611.37309
- **AI 摘要**: 该文章讨论了如何通过生成-验证流水线构建临床诊断推理数据集，涉及人工智能在医疗诊断中的应用。
- **原始摘要**: arXiv:2611.37309v2 Announce Type: replace Abstract: Large language models reason step by step in mathematics and code, but in clinical differential diagnosis (DDx) they still map notes straight to ans...

### 59. Mara Chain: Rethinking Failure as a Stepping Stone for AI System Auto-Evolution
- **来源**: arXiv cs.LG (机器学习) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2609.35855
- **AI 摘要**: 本文提出了一种新的优化方法Mara Chain，旨在通过重新考虑失败作为AI系统自动演进的步骤，提高优化效率。
- **原始摘要**: arXiv:2609.35855v2 Announce Type: replace Abstract: Existing LLM-driven optimizers iterate a propose-evaluate-select loop that discards candidates failing the acceptance bar. We argue that the accepta...

### 60. The Hidden Pillar of RoboticsDeepak Pathak and Abhinav Gupta·Sep 10, 2026Skild AI crossed $100 million in annual recurring revenue, ten months after our first commercial deployment.
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.skild.ai/blogs/skild-crosses-100m-arr
- **AI 摘要**: Skild AI 在发布后的十个月内实现了1亿美元的年经常性收入。

### 61. Skild AI Expands Global Footprint To BengaluruSkild AI Team·Feb 19, 2026Skild AI opens its newest office in Bengaluru, India, expanding its global footprint from one Silicon Valley to another…
- **来源**: Skild AI (TIER1)
- **发布日期**: Dec 9, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.skild.ai/blogs/bengaluru
- **AI 摘要**: Skild AI 在印度班加罗尔开设新办公室，扩展其全球业务。

### 62. Qwen3Guard: Real-time Safety for Your Token Stream
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen3guard/
- **AI 摘要**: Qwen3Guard是Qwen家族的第一个安全防护模型，基于强大的Qwen3基础模型进行专门的细调，以确保负责任的人工智能交互，提供精确的安全检测。
- **原始摘要**: Tech Report GitHub Hugging Face ModelScope DISCORD Introduction We are excited to introduce Qwen3Guard, the first safety guardrail model in the Qwen family. Built upon the powerful Qwen3 foundation mo...

### 63. Qwen-Image-Edit: Image Editing with Higher Quality and Efficiency
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen-image-edit/
- **AI 摘要**: Qwen-Image-Edit 是基于 Qwen-Image 模型的图像编辑版本，它能够实现文本编辑和视觉控制，提高图像编辑的质量和效率。
- **原始摘要**: QWEN CHAT GITHUB HUGGING FACE MODELSCOPE DISCORD We are excited to introduce Qwen-Image-Edit, the image editing version of Qwen-Image. Built upon our 20B Qwen-Image model, Qwen-Image-Edit successfully...

### 64. 北京公安备 11010802041394 号
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://beian.mps.gov.cn/#/query/webSearch
- **AI 摘要**: 文章内容与AI技术无关，无法判断其具体类别。

### 65. Kimi Open Platform: New Feature Release Log
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/changelog
- **AI 摘要**: 摘要中未提及与任何特定技术或应用相关的信息，因此无法确定具体类别。

### 66. K2-Vendor-Verifier Now Includes "Kimi K2 Thinking"
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/K2_Vendor_Verifier_Newsletter
- **AI 摘要**: 文章提到K2-Vendor-Verifier新增了Kimi K2 Thinking功能，但未提供更多具体信息。

### 67. Kimi K2: Open Agentic Intelligence
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/k2-report
- **AI 摘要**: 文章标题为Kimi K2，摘要涉及开放的生成式人工智能，这与具身智能、AI模型、Harness工程、AI芯片、编译器、光计算、军事技术、经济和时政等类别都不完全匹配。根据摘要内容，最可能的类别是AI应用。

### 68. Wellbeing and AI use: A study of 2,000 Claude users
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-10
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.anthropic.com/research/wellbeing-ai-use
- **AI 摘要**: 文章讨论了2000名Claude用户对AI使用的看法，属于AI应用类别。

### 69. Cooking With NEO Beta and Nick DiGiovanniA behind the scenes look into the production of Nick DiGiovanni and NEO Beta's cooking challenge including BTS content and technical details.NOV 08 '24Dar Sleeper
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.1x.tech/discover/cooking-with-neo-beta-and-nick-digiovanni
- **AI 摘要**: 文章内容涉及Nick DiGiovanni和NEO Beta的烹饪挑战制作过程，包括幕后花絮和技术细节。与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济和时政等类别无关。

### 70. NEO Featured in NVIDIA GTC KeynoteMAR 18 '241X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.1x.tech/discover/1x-humanoid-robot-neo-featured-in-nvidia-gtc-keynote
- **AI 摘要**: 摘要未提供具体信息，但标题涉及NVIDIA GTC会议，可能与AI技术或产品相关。

### 71. d-Matrix Recognized on Fast Company’s Next Big Things in Tech List
- **来源**: D-Matrix (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.d-matrix.ai/announcements/d-matrix-recognized-on-fast-companys-next-big-things-in-tech/
- **AI 摘要**: 文章提到d-Matrix被Fast Company列为Next Big Things in Tech的获奖者，但未提供具体技术或应用细节。

### 72. 2026-07-17七年WAIC同行，燧原科技持续展示国产AI算力规模化落地成果，共筑Token经济时代算力底座2026年7月17日，中国上海——2026世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2026）在沪开幕。燧原科技以“芯火燎原”为主题参展WAIC 2026（世博展览馆H2馆C117、张江科学会堂海科厅Z1A-601），集中展示其在人工智能算力基础设施建设和产业应用等方面的最新成果，呈现国产AI算力从技术突破迈向规模化应用的发展图景。燧原科技展台伴随“十五五”规划纲要明确部署全面实施“了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2026-07-17
- **AI 摘要**: 燧原科技在2026世界人工智能大会展示国产AI算力规模化落地成果，包括技术突破和产业应用。

### 73. 2025-07-27燧原科技亮相WAIC，以国产算力使能互联网创新应用2025世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2025）在上海隆重开幕。作为国产人工智能算力创新的关键推动者，燧原科技以“芯火燎原”为主题连续第六年参展，全面展示算力基础设施建设、AI商业化落地和研发探索的最新成果。展现多元智算进阶落地实践当前，国家正大力推进“人工智能+”行动，强化算力基础设施建设，促进国产AI算力系统在重点行业落地应用。在大模型驱动的智能产业变革中，AI算力已了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-07-27
- **AI 摘要**: 燧原科技亮相WAIC大会，展示国产算力在互联网创新中的应用和最新成果。

### 74. 2025-02-25燧原S60上线近万卡为美图AI推理业务保驾护航2025蛇年元宵后，美图公司旗下美颜相机凭借“AI换装”功能爆火，获得了国内外用户的极大青睐，App下载量和使用量迅速激增的同时，也面临了海量推理算力即时支持的挑战。作为美图的战略合作伙伴，燧原科技立即做出响应，仅用4天就在2024年底建成并正式投入使用的庆阳智算中心完成了近万张推理卡上线部署，并且确保推理算力性能优异，为美图公司提供强劲的“隐形引擎”。美颜相机的AI换装效果庆阳智算中心搭载了新一了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-25
- **AI 摘要**: 燧原科技在庆阳智算中心上线近万张推理卡，为美图AI换装功能提供支持。

### 75. 2025-02-06燧原科技实现全国各地智算中心DeepSeek的全量推理服务部署以DeepSeek-R1和V3为代表的开源模型系列在多语言理解和复杂推理任务中表现出色，极大优化了算力成本，并进一步改变了训练和部署的算法结构，这一技术创新将快速提升对于推理算力的需求，从而加速推动AI应用场景的落地。作为国产算力领军企业，燧原科技完成了对DeepSeek全量模型的高效适配，包括DeepSeek-R1/V3 671B原生模型、DeepSeek-R1-Distill-Qwen-1.5了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-10
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-06
- **AI 摘要**: 燧原科技实现了DeepSeek智算中心的全量推理服务部署，优化了算力成本，并提升了多语言理解和复杂推理任务的性能。

### 76. How Mazda and OpenAI are rethinking automotive design with AstraAI AdoptionDec 9, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-09T16:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/index/mazda-openai-automotive-design-astra/
- **AI 摘要**: 文章讲述了马自达与OpenAI合作，利用AstraAI重新思考汽车设计。

### 77. Millennium expands access to OpenAI models and expertiseCompanyDec 8, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-08T05:00
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/index/millennium-expands-openai-access/
- **AI 摘要**: Millennium公司扩大了对OpenAI模型和专业知识的访问。

### 78. DeepSeek-V4.1-Flash Is Generally Available: 552B MoE, Native Vision, New Peak/Off-Peak Pricing
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-09-18
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-generally-available
- **AI 摘要**: DeepSeek发布V4.1-Flash版本，包含552B MoE模型，支持原生图像理解，旧版本V4-Flash和Vision变体已退役，且价格调整为高峰和非高峰时段定价。
- **原始摘要**: The two-day beta became an official release: V4.1-Flash ships as deepseek-flash with native image understanding, V4-Flash and the vision variant retired, and Flash prices cut on the peak/off-peak rate...

### 79. DeepSeek V4.1 Flash vs GPT-6 Astra: Four Real Builds, Full Cost and Time Breakdown
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-09-16
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-vs-gpt6-astra-four-builds
- **AI 摘要**: 文章讨论了两个模型在不同应用场景下的成本和时间，DeepSeek在API支出上比Astra便宜约6倍，Astra在构建速度上比DeepSeek快约3倍。
- **原始摘要**: An independent creator gave both models the same four builds — an RTS replica, a 3D scroll website, a booking app and a Blender animation. DeepSeek came in ~6x cheaper on API spend; Astra was ~3x fast...

### 80. DeepSeek V4.1 Flash vs GPT-6 Astra: Four Real Builds, Full Cost and Time Breakdown
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-09-16
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-v41-flash-vs-gpt6-astra-four-builds
- **AI 摘要**: 文章讨论了两个模型（DeepSeek和Astra）在四个不同构建项目上的成本和时间对比，DeepSeek在API支出上比Astra便宜约6倍，在构建速度上比Astra快约3倍。
- **原始摘要**: An independent creator gave both models the same four builds — an RTS replica, a 3D scroll website, a booking app and a Blender animation. DeepSeek came in ~6x cheaper on API spend; Astra was ~3x fast...

### 81. DeepSeek Vision API: Sending Images to deepseek-v4-flash-vision-exp
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-08-23
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-vision-api-guide
- **AI 摘要**: DeepSeek现在接受图像输入，支持三种输入方式（base64、外部URL、Files API），并详细说明了各种限制。
- **原始摘要**: DeepSeek now accepts images. The three input methods (base64, external URL, Files API), detail levels, the 384-token-per-image ceiling, all documented limits and the Anthropic-compatible variant.

### 82. DeepSeek Vision API: Sending Images to deepseek-v4-flash-vision-exp
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-08-23
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-vision-api-guide
- **AI 摘要**: DeepSeek现在接受图片输入，支持三种输入方式（base64、外部URL、Files API），详细程度、每张图片384个token的上限等信息均已文档化。
- **原始摘要**: DeepSeek now accepts images. The three input methods (base64, external URL, Files API), detail levels, the 384-token-per-image ceiling, all documented limits and the Anthropic-compatible variant.

### 83. DeepSeek V5: Release Date Rumors vs. Confirmed Facts
- **来源**: DeepSeek Blog (TIER1)
- **发布日期**: 2026-08-20
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-v5-release-date-rumors
- **AI 摘要**: 文章讨论了DeepSeek V5的发布日期传言与已证实的事实，未涉及AI模型、芯片、编译器、光计算、军事技术、经济或时政等内容。
- **原始摘要**: No changelog entry, no model string, no paper — DeepSeek V5 is unconfirmed. What the September 2026 leak claims, the real V4 timeline, and the three signals that would prove V5 exists.

### 84. DeepSeek V5: Release Date Rumors vs. Confirmed Facts
- **来源**: DeepSeek Research (TIER1)
- **发布日期**: 2026-08-20
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://deepseek.ai/blog/deepseek-v5-release-date-rumors
- **AI 摘要**: 文章讨论了DeepSeek V5的传言和确认事实，未涉及AI模型、芯片、编译器等具体技术领域。
- **原始摘要**: No changelog entry, no model string, no paper — DeepSeek V5 is unconfirmed. What the September 2026 leak claims, the real V4 timeline, and the three signals that would prove V5 exists.

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
