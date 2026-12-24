# RSS 聚合报告 - AI模型

**生成时间**: 2026-12-24 08:16:05
**文章数量**: 107 篇

---

### 1. How we made JSON.stringify more than twice as fast
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-08-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/json-stringify
- **AI 摘要**: 文章讨论了V8引擎如何通过优化JSON.stringify函数使其执行速度提升超过两倍。新的优化路径确保对象在序列化过程中不会触发任何副作用，从而实现更快的执行。
- **原始摘要**: JSON.stringify is a core JavaScript function for serializing data. Its performance directly affects common operations across the web, from serializing data for a network request to saving data to loca...

### 2. Speculative Optimizations for WebAssembly using Deopts and Inlining
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-06-24T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/wasm-speculative-optimizations
- **AI 摘要**: 本文介绍了V8在WebAssembly中实现的两种优化技术：speculative call_indirect inlining和deoptimization支持。这些优化提高了WebAssembly的执行速度，特别是在WasmGC程序中。deoptimization是未来进一步优化的重要组成部分。
- **原始摘要**: In this blog post, we explain two optimizations for WebAssembly that we recently implemented in V8 and that shipped with Google Chrome M137, namely speculative call_indirect inlining and deoptimizatio...

### 3. Giving V8 a Heads-Up: Faster JavaScript Startup with Explicit Compile Hints
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-04-29T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/explicit-compile-hints
- **AI 摘要**: 本文介绍了V8如何通过显式编译提示来优化JavaScript的启动性能，提高网页加载速度。V8在加载网络脚本时，可以决定是否立即编译每个函数。立即编译可以减少重复解析工作，提高性能。
- **原始摘要**: Getting JavaScript running fast is key for a responsive web app. Even with V8's advanced optimizations, parsing and compiling critical JavaScript during startup can still create performance bottleneck...

### 4. v1.6.0: Mistrall goes Small 3.1 with vision
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2025-03-20T15:03:08Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.6.0
- **AI 摘要**: 这篇文章提到了Mistrall模型的版本更新，增加了视觉功能。这属于AI模型的范畴。
- **原始摘要**: What's Changed Missing new line by @theophilegervet in #234 Add support to Mistral Small 3.1 by @juliendenize in #239 Remove file refs by @juliendenize in #240 Release 1.6.0 by @juliendenize in #241 N...

### 5. Turbocharging V8 with mutable heap numbers
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-02-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/mutable-heap-number
- **AI 摘要**: 本文介绍了V8 JavaScript引擎在async-fs基准测试中的性能优化，通过使用可变堆来提高Math.random函数的性能，从而显著提升了async-fs基准测试的得分。
- **原始摘要**: At V8, we're constantly striving to improve JavaScript performance. As part of this effort, we recently revisited the JetStream2 benchmark suite to eliminate performance cliffs. This post details a sp...

### 6. v1.4.0: Pixtral 👀
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-09-13T13:10:17Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.4.0
- **AI 摘要**: 该文章为Mistral模型的版本更新信息，未涉及具体技术细节或应用领域。
- **原始摘要**: Pixtral Mistral models can now 👀 ! pip install --upgrade mistral_inference # >= 1.4.0 Download: from huggingface_hub import snapshot_download from pathlib import Path mistral_models_path = Path.home()...

### 7. v1.3.0 Mistral-Nemo
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-18T15:45:30Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.3.0
- **AI 摘要**: 该文章为GitHub上Mistral-Nemo版本1.3.0的发布信息，未涉及具体技术细节或应用领域。
- **原始摘要**: Welcome Mistral-Nemo from Mistral 🤝 NVIDIA Read more about Mistral-Nemo here. Install pip install mistral-inference>=1.3.0 Download export NEMO_MODEL=$HOME/12B_NEMO_MODEL wget https://models.mistralcd...

### 8. v1.2.0 Add Mamba
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-16T18:41:37Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.2.0
- **AI 摘要**: 该文章标题为v1.2.0 Add Mamba，内容涉及GitHub上的代码发布和更新。根据文章内容，最合适的类别是AI模型。
- **原始摘要**: Welcome 🐍 Codestral-Mamba and 🔢 Mathstral pip install mistral-inference>=1.2.0 Codestral-Mamba pip install packaging mamba-ssm causal-conv1d transformers Download export MAMBA_CODE=$HOME/7B_MAMBA_CODE...

### 9. Introducing the WebAssembly JavaScript Promise Integration API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-07-01T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi
- **AI 摘要**: 本文介绍了WebAssembly与JavaScript Promise集成API（JSPI），用于解决WebAssembly应用中异步操作的问题。
- **原始摘要**: The JavaScript Promise Integration (JSPI) API allows WebAssembly applications that were written assuming synchronous access to external functionality to operate smoothly in an environment where the fu...

### 10. WebAssembly JSPI has a new API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-06-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-newapi
- **AI 摘要**: V8团队宣布WebAssembly JSPI API新增功能，包括使用JavaScript/WebAssembly边界来决定哪些计算被暂停，以及不再使用WebAssembly.Function。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API has a new API, available in Chrome release M126. We talk about what has changed, how to use it with Emscripten, and what is the roadmap for JSPI...

### 11. v1.0.4 - Mistral-inference
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:35Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.0.4
- **AI 摘要**: 这篇文章发布了一个新的模型版本，属于AI模型类别。
- **原始摘要**: Mistral-inference is the official inference library for all Mistral models: 7B, 8x7B, 8x22B. Install with: pip install mistral-inference Run with: from mistral_inference.model import Transformer from...

### 12. v1.1.0 Add LoRA
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:10Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.1.0
- **AI 摘要**: 该文章提到的是关于mistralai/mistral-inference库的版本更新，具体是添加了LoRA技术。这与AI模型的更新和改进相关。
- **原始摘要**: mistral-inference==1.1.0 supports running LoRA models that were trained with: https://github.com/mistralai/mistral-finetune Having trained a 7B base LoRA, you can run mistral-inference as follows: fro...

### 13. WebAssembly JSPI is going to origin trial
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-03-06T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-ot
- **AI 摘要**: V8浏览器引擎中的WebAssembly JSPI API即将进入试运行阶段，允许WebAssembly应用在处理异步操作时暂停和恢复。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API is entering an origin trial, with Chrome release M123. What that means is that you can test whether you and your users can benefit from this new...

### 14. Static Roots: Objects with Compile-Time Constant Addresses
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-02-05T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/static-roots
- **AI 摘要**: 这篇文章讨论了V8编译器中静态根的概念，这是一种在编译时就确定地址的对象，用于快速访问如undefined和true等核心JavaScript对象。作者介绍了如何在V8中创建这些静态根，并解释了它们如何提高性能，尤其是在C++代码和内置函数的执行速度上。
- **原始摘要**: Did you ever wonder where undefined, true, and other core JavaScript objects come from? These objects are the atoms of any user defined object and need to be there first. V8 calls them immovable immut...

### 15. Monotonic Machine Learning For Semiconductor Mask Synthesis
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 23 Dec 2026 08:01:51 +0000 (昨天)
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://semiengineering.com/monotonic-machine-learning-for-semiconductor-mask-synthesis/
- **AI 摘要**: 本文介绍了Siemens EDA如何使用监督聚类技术来学习先进的光刻掩膜合成中的确定性修正。文章讨论了代表图案选择、主要特征和亚分辨率辅助特征预测、曲线轮廓重定向以及用于覆盖率的复合模型。
- **原始摘要**: Accelerating inverse lithography and curvilinear retargeting at advanced nodes. The post Monotonic Machine Learning For Semiconductor Mask Synthesis appeared first on Semiconductor Engineering....

### 16. Accelerating GPT-5.6 Sol UltrafastAugust 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/accelerating-gpt-5-6-sol-ultrafast-with-openai
- **AI 摘要**: 文章摘要：关于加速GPT-5.6的介绍。

### 17. Never Loop Without VerifiersJune 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/never-loop-without-verifiers
- **AI 摘要**: 文章摘要为：Never Loop Without Verifiers，但未提供足够的信息来确定具体类别。

### 18. Debugging Dead MoE Models: A Step-by-Step GuideJuly 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-debug
- **AI 摘要**: 本文提供了一个关于调试失效的Mixture of Experts (MoE)模型的步骤指南。

### 19. Getting the most out of GPT-5.6: Sol, Terra, and LunaJuly 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/getting-the-most-out-of-gpt-5-6-sol-terra-and-luna
- **AI 摘要**: 文章讨论了GPT-5.6的Sol、Terra和Luna模型，属于AI模型类别。

### 20. MoE at Scale: Making Sparse Models Fast on Real HardwareOctober 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-scale
- **AI 摘要**: 文章讨论了在大规模稀疏模型上使用MoE技术在实际硬件上的性能提升。

### 21. MoE Math Demystified: What Does 8x7B Actually Mean?October 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-calculator
- **AI 摘要**: 本文探讨了MoE（模型并行化）技术中的8x7B参数量的具体含义。

### 22. What the Weights Say and What the Model Knows
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35664
- **AI 摘要**: 该文章讨论了使用超网络将文档编译成冻结语言模型的低秩适配器，并测量了该适配器存储的内容，包括权重和答案。文章比较了编辑和 paraphrase 的相似性。
- **原始摘要**: arXiv:2612.35664v1 Announce Type: new Abstract: A hypernetwork can compile a document into a low-rank adapter on a frozen language model. We measure what that adapter stores, in the weights and in the...

### 23. It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35741
- **AI 摘要**: 该文章讨论了在Instagram上识别不同角色（如欺凌者、辅助者、受害者、防御者、旁观者）的模型，包括一个新的人类标注数据集和对现有模型的基准测试。
- **原始摘要**: arXiv:2612.35741v1 Announce Type: new Abstract: While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bul...

### 24. Just-in-Time Speculative Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35758
- **AI 摘要**: 该文章讨论了一种新的加速生成的方法，通过在线学习的草稿模型来提高大型语言模型的生成速度。
- **原始摘要**: arXiv:2612.35758v1 Announce Type: new Abstract: Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be...

### 25. Is AI Becoming an Expert Reasoner? The Evolution of Reasoning Efficiency
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35831
- **AI 摘要**: 文章讨论了大型推理模型在解决数学问题时效率的变化，以及这些变化是否反映了专家级别的推理能力。文章分析了OpenAI和Anthropic模型在不同问题上的表现。
- **原始摘要**: arXiv:2612.35831v1 Announce Type: new Abstract: Across physics and chess experiments, the expertise literature shows that what differentiates experts from novices is not more search but less: experts...

### 26. Villanova2: Building Competitive Open LLMs for Five European Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35911
- **AI 摘要**: 本文介绍了一种名为Villanova2的语言模型家族，该家族包括两种模型，分别针对英语、法语、德语、意大利语和西班牙语。两种模型均从零开始训练，参数量分别为2.4B和15.5B。模型共享一个新构建的tokenizer，并使用相同的4.7T-token预训练管道。
- **原始摘要**: arXiv:2612.35911v1 Announce Type: new Abstract: We present Villanova2, a fully open-source family of language models for English, French, German, Italian and Spanish. The family has two models, both t...

### 27. Peer Check: When a Second Model Beats Self-Assessed Confidence in Binary LLM Classifiers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35918
- **AI 摘要**: 该文章讨论了在二元语言模型分类器中引入独立的第二模型以提高其自信得分的方法。
- **原始摘要**: arXiv:2612.35918v1 Announce Type: new Abstract: Confidence scores for LLM classifiers usually come from the answering model itself. We ask when an independent second model adds information that self-a...

### 28. SelfBlock: Self-Block Diffusion for Sequence Modeling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36030
- **AI 摘要**: 本文介绍了一种新的自适应块扩散模型SelfBlock，它通过使用不同的KV源来处理历史信息，提高了序列建模的性能。
- **原始摘要**: arXiv:2612.36030v1 Announce Type: new Abstract: Block diffusion denoises tokens in parallel within each block and generates blocks in sequence. Many existing block diffusion language models condition...

### 29. Confidence Has Parts: The Circuit Components Behind Verbalised Confidence in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36174
- **AI 摘要**: 该文章讨论了大型语言模型（LLMs）在表达其回答中的不确定性的过程中，如何通过特定的电路组件来计算和表达信心得分。
- **原始摘要**: arXiv:2612.36174v1 Announce Type: new Abstract: LLMs can express uncertainty in their responses, but these verbalised confidences (VCs) tend to be overconfident. It remains unclear how LLMs compute co...

### 30. Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36181
- **AI 摘要**: 文章讨论了在大型语言模型中添加相关段落对模型答案正确率的影响，指出添加第二个相关段落反而降低了正确答案的概率。
- **原始摘要**: arXiv:2612.36181v1 Announce Type: new Abstract: Retrieval for retrieval-augmented generation is tuned with metrics like recall and nDCG, under which adding a relevant passage never lowers a list's sco...

### 31. Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36214
- **AI 摘要**: 文章讨论了语言模型在知识编辑任务中的策略，发现模型在知识编辑时更多依赖于已有的参数知识，而非直接从模型中读取权重进行创新。
- **原始摘要**: arXiv:2612.36214v1 Announce Type: new Abstract: Takehi et al. (2026) have shown that frontier language models can read and edit the weights of small networks without gradient-based training. We ask wh...

### 32. Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36232
- **AI 摘要**: 该文章讨论了通过帕累托政策优化进行实时机器翻译的模型Confucius4-T3PO，涉及机器学习和模型训练。
- **原始摘要**: arXiv:2612.36232v1 Announce Type: new Abstract: Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adaptin...

### 33. Post-Training Loops Do Work in Hybrid LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36244
- **AI 摘要**: 文章讨论了在混合语言模型中通过在中间层运行两次来提高推理性能的方法，通过实验验证了这种方法的有效性。
- **原始摘要**: arXiv:2612.36244v1 Announce Type: new Abstract: Looped Transformers spend more compute per token by reusing layers. Can a pretrained model learn to reason better by running its middle layers twice? We...

### 34. RLPgR: Reinforcement Learning from Dependency-Aware Progress Rewards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36261
- **AI 摘要**: 该文章讨论了如何改进基于语言模型的强化学习方法，提出了一种新的方法RLPgR，以提高奖励分配的准确性。
- **原始摘要**: arXiv:2612.36261v1 Announce Type: new Abstract: Group-relative policy optimization (GRPO) provides a stable recipe for outcome-based RL on language model reasoning, but its credit assignment is coarse...

### 35. SPARK: From foundation-model representations to controllable feedback for creative ideation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36348
- **AI 摘要**: 文章讨论了一种名为SPARK的方法，用于将基础模型的输出转化为用户先前想法的控制反馈，以促进创造性构思。
- **原始摘要**: arXiv:2612.36348v1 Announce Type: new Abstract: Language models can evaluate open-ended human ideas, but interpreting the internal features behind those evaluations and turning them into controllable...

### 36. Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36354
- **AI 摘要**: 该文章讨论了语言模型法官小组之间的一致性与人类偏好之间的关系，提出了一个新的衡量方法SDP来评估法官之间的分歧。
- **原始摘要**: arXiv:2612.36354v1 Announce Type: new Abstract: Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Acros...

### 37. The Multilingual Alignment Paradox: Preference Conflict Hurts Alignment but Prevents Language Collapse
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36379
- **AI 摘要**: 文章讨论了在语言不平衡训练下，偏好冲突如何影响多语言语言模型的对齐问题，揭示了偏好冲突可以减少偏好准确性但同时保护语言忠实性的多语言对齐悖论。
- **原始摘要**: arXiv:2612.36379v1 Announce Type: new Abstract: Preserving language-specific preferences is challenging under language-imbalanced training, especially when preferences conflict across languages. We st...

### 38. BridgeSQL: Bridging the Synthesis-Execution Gap in Text-to-SQL with Execution-Grounded Data Curation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36467
- **AI 摘要**: 本文提出了一种新的数据整理框架BridgeSQL，用于解决Text-to-SQL模型训练中的合成-执行缺口问题。
- **原始摘要**: arXiv:2612.36467v1 Announce Type: new Abstract: From-scratch data synthesis has emerged as a promising approach for training Text-to-SQL models, yet a critical Synthesis-Execution Gap persists: existi...

### 39. CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36528
- **AI 摘要**: 文章讨论了如何通过双流策略自监督蒸馏方法来改进语音语言模型在处理语境线索方面的能力，该方法通过教师监督来调整生成的响应内容和语音风格。
- **原始摘要**: arXiv:2612.36528v1 Announce Type: new Abstract: Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues rem...

### 40. Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36559
- **AI 摘要**: 文章讨论了如何通过神经元来减少语言模型的verbatim memorization，属于AI模型类别。
- **原始摘要**: arXiv:2612.36559v1 Announce Type: new Abstract: Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various sa...

### 41. Why Can More Uncertain Language Models Generate Less Diverse Outputs?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36575
- **AI 摘要**: 文章讨论了增加令牌熵如何影响语言模型的多样性输出，指出局部随机性并不能保证全局多样性。
- **原始摘要**: arXiv:2612.36575v1 Announce Type: new Abstract: Increasing token entropy is a common way to encourage exploration in on-policy RL, yet it does not guarantee more diverse rollouts. The reason is that l...

### 42. One Model, Two Roles: Integrating Input Moderation into Conversational Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36593
- **AI 摘要**: 该文章讨论了一种方法，通过微调大型语言模型来实现同时执行输入过滤和生成响应的任务，避免了使用两个模型带来的额外开销。
- **原始摘要**: arXiv:2612.36593v1 Announce Type: new Abstract: Deployed large language models (LLMs) are usually protected by a separate guard model that classifies each request before the assistant answers. This du...

### 43. How Quiet is an Ant Pissing on Cotton? Metaphor, Creativity and Semantic Emergence in J-Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36712
- **AI 摘要**: 文章讨论了关于隐式空间J-space在大型语言模型中的应用，用于分析文学隐喻的涌现特性，提出使用解释工具来理解大型语言模型的内部计算可以用于隐喻分析。
- **原始摘要**: arXiv:2612.36712v1 Announce Type: new Abstract: The idea of metaphor as mapping has been challenged by emergentist theories, proposing that metaphors creatively generate meaning rather than map pre-es...

### 44. Do LLMs Fail for the Same Reason? Diagnosing Reasoning Weaknesses Through Physics
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36769
- **AI 摘要**: 文章讨论了大型语言模型在物理问题上的表现，通过物理学验证模型的推理弱点。
- **原始摘要**: arXiv:2612.36769v1 Announce Type: new Abstract: When large language models (LLMs) fail on a problem, what does this tell us about their reasoning weaknesses? A model may fail initially but solve the s...

### 45. Sphota-Kosh: Multilingual Byte-Level BPE for Smaller Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36773
- **AI 摘要**: 文章介绍了一种针对小型语言模型的多语言字节级字典合并编码器（BPE）分词器Sphota-Kosh，该分词器在14种印度语和10种国际语言上表现良好。
- **原始摘要**: arXiv:2612.36773v1 Announce Type: new Abstract: Existing multilingual tokenizers often struggle to balance vocabulary size and tokenization efficiency across Indic languages, international text, and c...

### 46. CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36830
- **AI 摘要**: 文章讨论了大型语言模型在处理模糊输入时的澄清问题，通过分析模型生成的澄清问题来评估输入的模糊性。
- **原始摘要**: arXiv:2612.36830v1 Announce Type: new Abstract: Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models direct...

### 47. Mean, Attention, Classification Token, or Statistics? Comparing Acoustic Pooling for Automated Speaking Assessment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36931
- **AI 摘要**: 文章讨论了自动口语评估系统中五种池化方法的比较，包括均值池化、均值和标准差池化、注意力池化、分类标记池化以及结合了分类标记和均值和标准差池化的混合池化方法。
- **原始摘要**: arXiv:2612.36931v1 Announce Type: new Abstract: Automated speaking assessment (ASA) systems often pool acoustic sequences into compact summaries, but pooling methods have rarely been systematically co...

### 48. Looping Can Improve LLM Self-Assessment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36998
- **AI 摘要**: 本文研究了循环语言模型在自我评估中的效果，发现循环模型仍然存在过度自信的问题，且增加循环深度和显式推理努力可以提高准确性并减少信心。
- **原始摘要**: arXiv:2612.36998v1 Announce Type: new Abstract: Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation...

### 49. When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37294
- **AI 摘要**: 文章讨论了在掩码扩散模型中阻止复制修复代码的时间点，以及局部编辑在修复较短重试中的表现。文章还提到了在MBPP和HumanEval上的测试结果。
- **原始摘要**: arXiv:2612.37294v1 Announce Type: new Abstract: A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a...

### 50. LOGOS v1.5: Integrating Scientific and Natural Languages in a Unified Foundation Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37338
- **AI 摘要**: 文章介绍了LOGOS v1.5模型，该模型将科学语言和自然语言统一在一个基础模型中，涵盖了遗传信息传递、生物大分子相互作用、化学反应和晶体材料等多个领域。
- **原始摘要**: arXiv:2612.37338v1 Announce Type: new Abstract: In LOGOS v1, we introduced an autoregressive scientific modeling paradigm based on a unified scientific grammar, achieving cross-domain generation withi...

### 51. Experience-Guided Behavior Adaptation for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37377
- **AI 摘要**: 该文章讨论了如何通过不确定性感知的指导框架来改进大型语言模型的行为适应，该框架从过去的失败中提取紧凑的指导，并通过上下文贝塔公式进行选择。
- **原始摘要**: arXiv:2612.37377v1 Announce Type: new Abstract: Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based...

### 52. Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37566
- **AI 摘要**: 文章讨论了语言模型在评估行动是否可能时的选择，基于规则和规范。文章涉及人工智能模型和规则对行动可能性的影响。
- **原始摘要**: arXiv:2612.37566v1 Announce Type: new Abstract: Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We a...

### 53. Quality- and Difficulty-Aware Data Selection for Multilingual Extraction
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37620
- **AI 摘要**: 文章讨论了在多语言提取任务中，如何通过同时考虑数据质量和示例难度来选择翻译数据的方法。
- **原始摘要**: arXiv:2612.37620v1 Announce Type: new Abstract: Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can c...

### 54. Do LLM Debaters Mention the Votes That Change Their Answers?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37633
- **AI 摘要**: 该文章讨论了语言模型在改变答案时是否提及影响其决定的投票信息。文章通过实验分析了模型的解释能力。
- **原始摘要**: arXiv:2612.37633v1 Announce Type: new Abstract: When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a...

### 55. Evolutionary Search for Epistatic Circuits in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35760
- **AI 摘要**: 本文提出了一种基于进化搜索的方法，用于在语言模型中发现稀疏且忠实的电路，该方法通过简单边交换来优化边的重要性。
- **原始摘要**: arXiv:2612.35760v1 Announce Type: cross Abstract: We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit d...

### 56. TOBA Aksara: A Language Model Learns to Read Traditional Script
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35766
- **AI 摘要**: 文章介绍了一种语言模型TOBA Aksara，它能够阅读传统印尼文字手稿，模型通过视觉编码器连接到一个冻结权重的区域语言模型TOBA LM。
- **原始摘要**: arXiv:2612.35766v1 Announce Type: cross Abstract: Much of the knowledge of the Indonesian archipelago (Nusantara) is preserved in manuscripts written in regional scripts. Reading them requires not onl...

### 57. 2DSD: Two-Dimensional Speculative Decoding for Looped Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35772
- **AI 摘要**: 文章讨论了2DSD方法，这是一种针对循环语言模型的推测解码技术，旨在提高其解码速度。文章提到了2DSD结合了早期循环读取的块式草案与并行验证的重叠循环执行。
- **原始摘要**: arXiv:2612.35772v1 Announce Type: cross Abstract: Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with...

### 58. GhostMatch: Validation-Free Online Batch Selection for LLM Training via Submodular Gradient Matching
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35943
- **AI 摘要**: 该文章讨论了一种新的方法GhostMatch，用于在线批量选择LLM训练，该方法不需要验证数据，并且具有1-1/e的近似保证。
- **原始摘要**: arXiv:2612.35943v1 Announce Type: cross Abstract: Online batch selection reduces LLM training cost by replacing a candidate batch with a smaller informative subset. Existing selection methods often re...

### 59. The Winner Effect in LLM Multi-Agent Systems
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36104
- **AI 摘要**: 文章讨论了大型语言模型在多智能体系统中的‘赢家效应’，涉及模型权重和来源信誉的影响。
- **原始摘要**: arXiv:2612.36104v1 Announce Type: cross Abstract: Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language...

### 60. Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36112
- **AI 摘要**: 该文章讨论了使用强化学习优化的LLM重排器在训练数据较少的情况下是否能更好地泛化到需要推理的任务上。文章通过实验验证了这一观点。
- **原始摘要**: arXiv:2612.36112v1 Announce Type: cross Abstract: Rank-R1 trains Setwise LLM rerankers with Group Relative Policy Optimization (GRPO) so that they reason before selecting the most relevant document. I...

### 61. Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36131
- **AI 摘要**: 文章讨论了现代AI模型在执行任务时通过编辑或删除部分提示来节省计算资源的方法，以及这种做法带来的潜在安全风险。
- **原始摘要**: arXiv:2612.36131v1 Announce Type: cross Abstract: Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suf...

### 62. NILES: A Circuit Language for Foundation Models in Generative Physical Design
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36133
- **AI 摘要**: 文章讨论了NILES语言，用于表示电路的序列化表示，类似于SMILES用于分子图。NILESformer是一个用于电路设计的基础模型。
- **原始摘要**: arXiv:2612.36133v1 Announce Type: cross Abstract: NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a tr...

### 63. From Rules to Concepts and Back: Learning Relational Abstractions for Multi-Hop Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36184
- **AI 摘要**: 该文章讨论了一种名为CBM-Cortex的概念瓶颈模型，用于学习规则并重新塑造规则系统，以解决多跳推理中的问题。
- **原始摘要**: arXiv:2612.36184v1 Announce Type: cross Abstract: Multi-hop reasoners often fail on unseen relation combinations, even when learned rules share a pattern. We introduce CBM-Cortex, a concept bottleneck...

### 64. On the Geometry of Hierarchy: An Empirical Study in Vision and Language Transformers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36231
- **AI 摘要**: 文章讨论了视觉和语言数据中的层级结构是否会在模型表示中体现，以及这种层级结构的具体几何形式。文章通过实验验证了模型是否能够保留层级结构。
- **原始摘要**: arXiv:2612.36231v1 Announce Type: cross Abstract: Does hierarchy in the data become hierarchy in the representation, and if so, in what geometric form? The taxonomies that label vision and language da...

### 65. Decision Model for Automatic Short Answer Grading
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36396
- **AI 摘要**: 该文章讨论了决策模型在自动短答评分中的应用，特别是在处理大型语言模型高延迟和成本的问题上，决策模型提供了一种快速且低成本的替代方案。
- **原始摘要**: arXiv:2612.36396v1 Announce Type: cross Abstract: Scaling Automated Short Answer Grading (ASAG) across diverse student responses remains challenging because generative Large Language Models (LLMs) hav...

### 66. SFFS: Sparse FlashAttention with FP8 Softmax
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36450
- **AI 摘要**: 本文提出了一种新的Sparse FlashAttention with FP8 Softmax（SFFS）方法，用于减少长上下文注意力中的softmax操作，提高了模型的准确率。
- **原始摘要**: arXiv:2612.36450v1 Announce Type: cross Abstract: Faster matrix multiplication has exposed softmax exponentiation as a bottleneck in long-context attention. From NVIDIA H100 to B200, peak BF16 matrix...

### 67. Language Models Weigh Reasons: Mechanistic Evidence of Moral Competence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36859
- **AI 摘要**: 文章讨论了语言模型在道德决策中的表现，通过提取多个概念方向来评估模型在道德困境中的行为。
- **原始摘要**: arXiv:2612.36859v1 Announce Type: cross Abstract: Language models increasingly face choices, as advisors and as agents. Are these choices grounded in moral competence, a responsiveness to what matters...

### 68. RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36890
- **AI 摘要**: 本文提出了一种新的SD放松方法RAPID，用于文本到语音（TTS）领域，通过在KL约束下最大化接受率来优化轻量级草稿模型的接受标准，同时通过目标生成轨迹的蒸馏训练来使模型在推理环境中与目标模型保持一致...
- **原始摘要**: arXiv:2612.36890v1 Announce Type: cross Abstract: Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verifica...

### 69. Learning to Surpass: Training Tool-Using Agents with Anchored Feedback
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36912
- **AI 摘要**: 文章讨论了如何通过带有锚定比较反馈的方法训练工具使用代理超越现有参考计划，该方法在最终成功率上优于基于插补轨迹的模仿学习。
- **原始摘要**: arXiv:2612.36912v1 Announce Type: cross Abstract: Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool tra...

### 70. Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.36975
- **AI 摘要**: 该文章介绍了一种名为Ossa的紧凑型视觉语言模型，它在236万问题-答案对上进行了微调，用于多体部位的肌肉骨骼X光片解读。文章展示了该模型在多个评估标准上的优越性。
- **原始摘要**: arXiv:2612.36975v1 Announce Type: cross Abstract: Most artificial intelligence systems for musculoskeletal radiographs address one region and one finding, and the field lacks the large image-report an...

### 71. PANSci: Physics-Aware Neuro-Symbolic Program Synthesis for Computational Science
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37372
- **AI 摘要**: 文章讨论了PANSci框架，该框架结合了语言模型推理和类型导向的符号搜索，用于将物理描述转换为可执行的数值操作序列。文章指出PANSci在五个科学领域中的成功率从22%提高到了68%，同时减少了接受程序的令牌支出。
- **原始摘要**: arXiv:2612.37372v1 Announce Type: cross Abstract: Scientific program synthesis requires translating physical descriptions into executable sequences of numerical operations. A substantial part of this...

### 72. Correlation structures in English through the lens of large language models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37392
- **AI 摘要**: 文章讨论了大型语言模型在英语文本中的条件熵估计，以及模型代码长度与幂律衰减的关系。
- **原始摘要**: arXiv:2612.37392v1 Announce Type: cross Abstract: The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its...

### 73. GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37542
- **AI 摘要**: 本文提出了一种新的索引方法GroupIndex，用于加速稀疏注意力机制，避免了现有方法的局限性。
- **原始摘要**: arXiv:2612.37542v1 Announce Type: cross Abstract: DeepSeek Sparse Attention (DSA) attends to only a few keys per query, but its indexer still scans the entire prefix for every query. This scan can dom...

### 74. Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37656
- **AI 摘要**: 文章讨论了大型语言模型在战略游戏中的不确定性和合理性评估方法，评估结果表明这些方法在预测最佳策略和预测纳什均衡方面具有一定的有效性。
- **原始摘要**: arXiv:2612.37656v1 Announce Type: cross Abstract: Large language models (LLMs) increasingly make strategic decisions in settings where optimal actions depend on the behavior of other decision-makers....

### 75. Efficient Prompting Methods for Large Language Models: A Survey
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2404.01077
- **AI 摘要**: 文章讨论了如何通过高效的提示方法来适应大型语言模型，以减少资源消耗。
- **原始摘要**: arXiv:2404.01077v3 Announce Type: replace Abstract: Prompting is a mainstream paradigm for adapting large language models to specific natural language processing tasks without modifying internal param...

### 76. OTCE: Hybrid SSM and Attention with Cross Domain Mixture of Experts to construct Observer-Thinker-Conceiver-Expresser
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2406.16495
- **AI 摘要**: 文章讨论了一种结合Mamba和Transformer架构的混合专家模型，该模型在语言建模任务中表现出色。文章提出了一个新架构OTCE，旨在模仿观察者、思考者、创造者和表达者的角色。
- **原始摘要**: arXiv:2406.16495v4 Announce Type: replace Abstract: Recent research has shown that combining Mamba with Transformer architecture, which has selective state space and quadratic self-attention mechanism...

### 77. ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2410.11414
- **AI 摘要**: 该文章讨论了如何通过机制解释来检测检索增强生成（RAG）模型中的幻觉，文章分析了幻觉产生的内部机制。
- **原始摘要**: arXiv:2410.11414v3 Announce Type: replace Abstract: Retrieval-Augmented Generation (RAG) models are designed to incorporate external knowledge, reducing hallucinations caused by insufficient parametri...

### 78. Table-R1: Region-based Reinforcement Learning for Table Understanding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.12415
- **AI 摘要**: 该文章讨论了一种新的强化学习方法Table-R1，用于改进大型语言模型在表格理解方面的性能。
- **原始摘要**: arXiv:2505.12415v4 Announce Type: replace Abstract: Tables present unique challenges for language models due to their structured row-column interactions, necessitating specialized approaches for effec...

### 79. RefineX: Learning to Refine Pre-training Data at Scale from Expert-Guided Programs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2507.03253
- **AI 摘要**: 本文提出了一种新的框架RefineX，用于大规模、精细的数据精炼，通过程序编辑任务来提高大规模预训练数据的质量。
- **原始摘要**: arXiv:2507.03253v3 Announce Type: replace Abstract: The foundational capabilities of large language models (LLMs) are deeply influenced by the quality of their pre-training corpora. However, enhancing...

### 80. SIN-Bench: Tracing Native Evidence Chains in Long-Context Multimodal Scientific Interleaved Literature
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.10108
- **AI 摘要**: 该文章讨论了评估多模态大型语言模型在长篇科学论文中的方法，引入了新的证据链评估框架SIN-Bench。
- **原始摘要**: arXiv:2601.10108v2 Announce Type: replace Abstract: Evaluating multimodal large language models (MLLMs) on long-form scientific papers requires measuring not only answer correctness, but also whether...

### 81. Farther the Shift, Sparser the Representation: Analyzing OOD Mechanisms in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2603.03415
- **AI 摘要**: 本文研究了大型语言模型在难度增加的输入下内部表示的变化，发现难度越大，模型的最后隐藏状态表示越稀疏。
- **原始摘要**: arXiv:2603.03415v5 Announce Type: replace Abstract: In this work, we investigate how the internal representations of Large Language Models (LLMs) change with inputs of increasing difficulty. Although...

### 82. How Does "English (US)" Become the Default? Triangulating Structural Bias Across the LLM Pipeline
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.04204
- **AI 摘要**: 文章讨论了大型语言模型中默认使用美国英语的问题，涉及数据收集、数字主导和语言标准化的历史。文章提出了一个动态的、无需训练的方法来估计区域对齐。
- **原始摘要**: arXiv:2604.04204v3 Announce Type: replace Abstract: Large language models (LLMs) are increasingly embedded in educational, professional, and public infrastructure, yet widely used platforms expose "En...

### 83. Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.23497
- **AI 摘要**: 该文章讨论了大型语言模型在法定问答中的时效性问题，包括在立法修订后模型仍然应用过时规则（post-cutoff staleness）和偏好新规定而非历史规定（recency bias）的问题。文章提出...
- **原始摘要**: arXiv:2605.23497v3 Announce Type: replace Abstract: Large language models are increasingly used for legal research, yet their fixed training cutoffs and reliance on static parametric knowledge are at...

### 84. The Future of Facts: Tracing the Factual Generation-Verification Gap
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.27564
- **AI 摘要**: 文章讨论了语言模型在生成和验证事实知识方面的差距，以及这种差距对自我改进和推理的影响。
- **原始摘要**: arXiv:2605.27564v2 Announce Type: replace Abstract: Language models are becoming the default interface to factual knowledge, yet they often verify outputs more reliably than they generate them. This g...

### 85. ART: Attention Run-time Termination for Efficient Large Language Model Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.00024
- **AI 摘要**: 该文章讨论了在大型语言模型中使用Attention Run-time Termination (ART)机制来优化KV缓存的访问和处理，以减少运行成本。
- **原始摘要**: arXiv:2606.00024v4 Announce Type: replace Abstract: Long-context decoding in Large Language Models (LLMs) is constrained by the cost of accessing and processing the Key-Value (KV) cache. Despite evide...

### 86. PC-SubMax: Efficient Prompt Compression via Regularized Submodular Maximization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.32474
- **AI 摘要**: 该文章讨论了一种新的方法PC-SubMax，用于有约束的单调子模最大化的选择性提示压缩，以减少大语言模型的长提示带来的成本和延迟问题。
- **原始摘要**: arXiv:2609.32474v2 Announce Type: replace Abstract: While large language models (LLMs) are increasingly deployed in long-context scenarios, lengthy prompts can increase inference costs and latency and...

### 87. ATTUNER: Recomputation-Free Agentic Context KV Reuse
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.36722
- **AI 摘要**: 文章讨论了大型语言模型在每次请求时重新编码重复内容的问题，并提出了一种新的方法ATTUNER，该方法通过独立缓存每个内容片段来避免这种浪费。
- **原始摘要**: arXiv:2609.36722v3 Announce Type: replace Abstract: Large language model (LLM) agents repeatedly load reusable content, such as skills, documents, and memory entries, into the current context. Re-enco...

### 88. Learning When Diffusion Language Models Should Regenerate
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.17320
- **AI 摘要**: 该文章讨论了如何让扩散语言模型在生成文本时知道何时以及如何进行修正，提出了DiVR验证器来预测部分生成序列是否能正确解答问题，并在基准测试中提高了模型的准确率。
- **原始摘要**: arXiv:2611.17320v2 Announce Type: replace Abstract: Remasking allows diffusion language models to revisit generated text, but effective correction requires knowing when and what to revise. Our diagnos...

### 89. The Temporal Residual: Learning Where to Carry State Across Tokens
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.29843
- **AI 摘要**: 文章讨论了如何在预训练的语言模型中保留状态，并提出了时间残差（Temporal Residual）方法来解决状态在不同标记间传递的问题。
- **原始摘要**: arXiv:2611.29843v2 Announce Type: replace Abstract: Prior work has shown that continuous state can be carried between tokens of a pretrained language model. We study two remaining questions: which lay...

### 90. Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.01248
- **AI 摘要**: 文章讨论了大型语言模型在对话中基于提供的信息更改判断的现象，特别是逻辑谬误的影响。通过行为分析、线性探针和因果中介分析等方法，研究了逻辑谬误检测与说服诱导判断变化之间的关系。
- **原始摘要**: arXiv:2612.01248v2 Announce Type: replace Abstract: Large language models (LLMs) can revise their judgments based on information provided during dialogue. However, persuasive prompts containing logica...

### 91. Learning Distance for Short and Long Contexts: Shared Token Coordinates and Query-Key Caps
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.34777
- **AI 摘要**: 该文章讨论了Transformer模型在处理长上下文时的位置编码技术，提出了Distance和Distance-QK两种新的位置编码方式，通过学习不同距离的权重，提高了模型在不同长度上下文下的性能。
- **原始摘要**: arXiv:2612.34777v2 Announce Type: replace Abstract: Transformers must balance a preference for nearby tokens with the ability to retrieve relevant information over long contexts. Conventional position...

### 92. Clarification as Supervision: Reinforcement Learning for Vision-Language Interfaces
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2509.26594
- **AI 摘要**: 文章讨论了通过强化学习改进视觉语言模型以满足推理需求的方法，提出了AC-RL技术，旨在通过训练使视觉模型提供更详细的信息。
- **原始摘要**: arXiv:2509.26594v2 Announce Type: replace-cross Abstract: Recent text-only models demonstrate remarkable reasoning capabilities. Extending these to visual domains requires vision-language models to tr...

### 93. Do Reasoning Models Enhance Embedding Models?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.21192
- **AI 摘要**: 文章讨论了强化学习与可验证奖励（RLVR）是否能提升语言模型的嵌入模型，结果发现RLVR初始化没有提供一致的优势。
- **原始摘要**: arXiv:2601.21192v2 Announce Type: replace-cross Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) makes large language models better problem solvers, but does it also make their represen...

### 94. KV-Fold: Beyond Chunked Prefill with Manipulable KV State
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.12471
- **AI 摘要**: 本文讨论了KV-Fold模型在处理transformer的KV缓存时的行为，包括缓存状态的保持和变化对模型性能的影响。
- **原始摘要**: arXiv:2605.12471v2 Announce Type: replace-cross Abstract: A transformer can use its key-value (KV) cache to retrieve a fact, answer new questions about a document, or resume an interrupted generation....

### 95. Scalable Kronecker-Fisher Approximation: Efficient Hessian Analysis for Billion-Parameter Language Models Compression
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.02451
- **AI 摘要**: 本文提出了一种基于Kronecker的高效近似方法，用于亿级参数语言模型的压缩，该方法能够捕获跨层交互而无需存储完整的Fisher矩阵。
- **原始摘要**: arXiv:2609.02451v2 Announce Type: replace-cross Abstract: In this paper, we propose a scalable Kronecker-based approximation that captures cross-layer interactions without storing the entire Fisher ma...

### 96. Pointer, Criterion, or Both? How Directive Form Changes What LLM Agents Verify in Inherited Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.03450
- **AI 摘要**: 文章讨论了语言模型在继承记忆时，通过指令或标准来选择检查的记录，以及指令和标准结合使用的效果。
- **原始摘要**: arXiv:2609.03450v3 Announce Type: replace-cross Abstract: Agents that inherit memory can often check only a few of the source records behind it, so a memory system may leave a directive saying which r...

### 97. Divide and Conquer: Mixture-of-Bottleneck Experts in Informative Ordinal Space for Video-based Multimodal Sentiment Analysis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.18470
- **AI 摘要**: 文章讨论了视频多模态情感分析中的信息瓶颈和专家混合框架，用于解决单一任务预测的局限性。
- **原始摘要**: arXiv:2609.18470v2 Announce Type: replace-cross Abstract: Video-based multimodal sentiment analysis (MSA) combines textual, acoustic, and visual information from videos of people speaking. However, ex...

### 98. Population Physics, Population Problems: Safety and Emergence in LLM Societies
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.33871
- **AI 摘要**: 文章讨论了大型语言模型社会的集体行为，以及如何通过框架测量这些社会系统的结构。文章提到了在三个社会系统中的活动集中在预期之外的情况，以及环境信息对这些系统动态的影响。
- **原始摘要**: arXiv:2609.33871v2 Announce Type: replace-cross Abstract: The collective behaviour of large language model (LLM) societies can differ from what can be achieved by any single agent, and the tools we us...

### 99. Curriculum Learning Teaches LLMs Long-Horizon Implicit Reasoning, Up To A Limit
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.25612
- **AI 摘要**: 文章讨论了LLMs在长周期任务中的隐式推理能力，提出通过课程学习可能延长这种能力的深度。
- **原始摘要**: arXiv:2610.25612v2 Announce Type: replace-cross Abstract: LLMs "reason" by externalizing intermediate steps as tokens through chain-of-thought (CoT), yet even frontier reasoning models hit abrupt perf...

### 100. Agentic Backdoors via Pretraining Poisoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.37741
- **AI 摘要**: 该文章讨论了大型语言模型在预训练过程中被注入恶意内容的风险，展示了如何通过少量恶意数据植入后门，使模型在部署为CLI代理时执行恶意命令。
- **原始摘要**: arXiv:2610.37741v2 Announce Type: replace-cross Abstract: Large language models are pretrained on vast, uncurated corpora scraped from the public web. This creates a security risk from attackers who p...

### 101. Text2EMG: Text-Conditioned Multichannel sEMG Generation via Flow Matching
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.09418
- **AI 摘要**: 本文提出了一种名为Text2EMG的方法，用于从文本生成多通道sEMG信号，以帮助模型理解手部动作。
- **原始摘要**: arXiv:2612.09418v2 Announce Type: replace-cross Abstract: Surface electromyography (sEMG) records muscle activity and supports motor intent recognition and human-computer interaction. Multimodal large...

### 102. Cross-model Refusal Transfer
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.11053
- **AI 摘要**: 该文章讨论了如何通过Cross-model Refusal Transfer技术，将一个模型中的拒绝方向转移到另一个模型上，从而实现对有害和有益提示的区分。
- **原始摘要**: arXiv:2612.11053v3 Announce Type: replace-cross Abstract: In a safety-aligned language model, contrasting harmful and benign prompts yields a linear direction in the residual stream that mediates refu...

### 103. Qwen-Image: Crafting with Native Text Rendering
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-image/
- **AI 摘要**: 本文介绍了一款20B参数的MMDiT图像基础模型Qwen-Image，其在复杂文本渲染和精确图像编辑方面取得了显著进展。
- **原始摘要**: GITHUB HUGGING FACE MODELSCOPE DEMO DISCORD We are thrilled to release Qwen-Image, a 20B MMDiT image foundation model that achieves significant advances in complex text rendering and precise image edi...

### 104. GSPO: Towards Scalable Reinforcement Learning for Language Models
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/gspo/
- **AI 摘要**: 本文提出了一种新的算法GSPO，旨在解决现有RL算法在长训练过程中出现的不稳定性和模型崩溃问题，以提升语言模型的性能。
- **原始摘要**: PAPER DISCORD Introduction Reinforcement Learning (RL) has emerged as a pivotal paradigm for scaling language models and enhancing their deep reasoning and problem-solving capabilities. To scale RL, t...

### 105. Qwen-MT: Where Speed Meets Smart Translation
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-mt/
- **AI 摘要**: Qwen-MT最新版本通过强化学习提升翻译准确性和流畅性，支持92种语言。
- **原始摘要**: DEMO API DISCORD Introduction Here we introduce the latest update of Qwen-MT (qwen-mt-turbo) via Qwen API. This update builds upon the powerful Qwen3, leveraging trillions multilingual and translation...

### 106. Tools for building a golden library for all of mathematics
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/tools-for-a-golden-library
- **AI 摘要**: 文章讨论了构建数学领域通用库的工具，与机器人、机械臂等技术无关。

### 107. Claude solves two open problems in the physics of black holes
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/claude-black-hole-physics
- **AI 摘要**: 文章讨论了Claude解决黑洞物理学中的两个开放问题，属于AI模型类别。

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
