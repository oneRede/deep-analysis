# RSS 聚合报告 - AI模型

**生成时间**: 2026-12-10 07:49:27
**文章数量**: 208 篇

---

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

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
