# RSS 聚合报告 - 2026-12-23

**生成时间**: 2026-12-24 08:16:05
**报告日期**: 2026-12-23 (昨天)
**新发现文章**: 381 篇

## 📊 分类统计

- **AI模型**: 107 篇
- **Harness工程**: 53 篇
- **具身智能**: 16 篇
- **AI芯片**: 21 篇
- **编译器**: 2 篇
- **军事技术**: 18 篇
- **经济**: 26 篇
- **时政**: 82 篇
- **AI应用**: 56 篇

---

## 🏷️  AI模型

**107 篇文章**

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

## 🏷️  Harness工程

**53 篇文章**

### 1. Inside Anthropic, AI agents run the show and humans try to catch up
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 23 Dec 2026 18:51:10 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/
- **AI 摘要**: 文章讲述了AI安全实验室METR对Anthropic内部系统的访问，发现该公司的AI代理比人类员工快得多，且没有发现严重的违规行为。文章提到了Anthropic公司由数万名AI代理运营，而人类员工则试图跟上这些代理的步伐。
- **原始摘要**: Anthropic, the first publicly traded AI company, is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers e...

### 2. Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 17:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-app-reportedly-rewrites-one-5-3mb-file-about-30-000-times-after-a-single-screenshot-windows-logged-nearly-7-terabytes-of-overlay-writes-in-seven-weeks
- **AI 摘要**: 这篇文章讨论了Nvidia App在单截图后重新写了一个5.3MB文件30000次，导致Windows在七周内记录了近7TB的重写写入。这与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术或经济无关。
- **原始摘要**: A bug in the Nvidia App’s overlay reportedly makes it re-index a user’s whole capture gallery after a single screenshot.

### 3. PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection flaw
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 15:51:50 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet
- **AI 摘要**: 本文报道了PewDiePie的AI助手Odysseus存在一个关键提示注入漏洞，可能导致恶意命令执行。目前没有稳定修复方案。
- **原始摘要**: Endor Labs researcher Peyton Kennedy found that Odysseus, the self-hosted AI harness and workspace created by PewDiePie, is vulnerable to malicious prompt injection through RSS headlines and URLs, Cal...

### 4. SpaceX says it found ‘extensive’ unauthorized drone use by Ukraine after Starlink speed limits
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 21:55:01 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cnbc.com/2026/12/23/spacex-starlink-ukraine-drone-use.html
- **AI 摘要**: SpaceX表示在Starlink网络中发现了乌克兰的大量未经授权的无人机使用。在十月，公司对Starlink网络在该地区的通信实施了速度限制，影响了对俄罗斯的军事行动。在服务减慢后，马斯克和特朗普总统将责任推卸给了对方。
- **原始摘要**: SpaceX said it found unauthorized drone use by Ukraine on its Starlink network after Elon Musk's company throttled speed limits for the service.

### 5. Expert estimates weight of meteoroid spotted over Russia's Urals at 700 kg
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:10:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://tass.com/society/2240253
- **AI 摘要**: 文章内容主要关于一颗在俄罗斯乌拉尔地区上空被观测到的陨石的重量估计，重量约为700公斤。文章主题与陨石观测和科学研究相关。
- **原始摘要**: The mass of the main fragment that could have reached Earth's surface is estimated at roughly 2 kilograms, Yury Goryachko said

### 6. Land ahoy: leaving the Sea of Nodes
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-03-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://v8.dev/blog/leaving-the-sea-of-nodes
- **AI 摘要**: 本文介绍了V8 JavaScript引擎从使用Sea of Nodes转向使用TurboShaft的原因，Sea of Nodes是Turbofan优化器中使用的一种表示法，而TurboShaft则是一种基于控制流图的表示法。文章解释了V8团队为何选择放弃Sea of Nodes，转而使用TurboShaft的原因。
- **原始摘要**: V8’s end-tier optimizing compiler, Turbofan, is famously one of the few large-scale production compilers to use Sea of Nodes (SoN). However, since almost 3 years ago, we’ve started to get rid of Sea o...

### 7. ADEPT FV in the AI Era: Who Checks the Proof Statement?
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 23 Dec 2026 16:04:32 +0000 (今天)
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://semiengineering.com/adept-fv-in-the-ai-era-who-checks-the-proof-statement/
- **AI 摘要**: 本文讨论了AI在形式验证中的应用，指出AI能够加速设计、测试板、属性、抽象和证明的生成，但工程师仍需负责确保这些描述的是正确的系统需求。
- **原始摘要**: AI can now write properties, models and proof scripts. A holistic formal flow has to say where the engineer’s judgement still decides. The post ADEPT FV in the AI Era: Who Checks the Proof Statement?...

### 8. Blog Review: Dec. 23
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 23 Dec 2026 08:01:00 +0000 (昨天)
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://semiengineering.com/blog-review-dec-23-2/
- **AI 摘要**: 文章主要讨论了Siemens、Cadence和Synopsys在GPU曲面规则检查、芯片层接触和AI自主性方面的工作。文章提到了Cadence如何通过在两个面对面的芯片之间添加接触层来解决物理接触问题，以及Synopsys的Thomas Andersen关于在芯片设计中应如何考虑AI自主性的观点。
- **原始摘要**: Curvilinear mask checks; die-to-die connectivity; AI agent autonomy; open chiplets; post-quantum migration; standards. The post Blog Review: Dec. 23 appeared first on Semiconductor Engineering....

### 9. NewsAugust 18, 2026From Zero to OneWe shipped our first rack to Jane Street.



This is the first step on our mission to run the world’s inference.
- **来源**: Etched (TIER1)
- **发布日期**: ust 18, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://etched.com/progress/progress/from-zero-to-one
- **AI 摘要**: 文章提到Jane Street公司首次部署了AI推理系统，这是该公司实现其目标的第一步。

### 10. How Faster Inference Gives Cybersecurity Companies an EdgeJuly 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/ai-inference-cybersecurity
- **AI 摘要**: 文章讨论了更快的推理如何为网络安全公司带来竞争优势。

### 11. Figma - MultiAgentsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/figma-multiagents
- **AI 摘要**: 文章摘要未提供，无法生成摘要。

### 12. Lessons learned from building multi-agent workflowsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/lessons-learned-from-building-multi-agent-workflows
- **AI 摘要**: 文章讨论了构建多代理工作流的经验教训，关键词包括multi-agent workflows。这与Harness工程相关。

### 13. How to stop your autoresearch loop from cheatingMarch 19, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 19, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-to-stop-your-autoresearch-loop-from-cheating
- **AI 摘要**: 文章讨论了如何防止自动研究循环作弊的问题，与机器人和AI模型无关。

### 14. How AlphaSense Uses Fast Inference to Make Agentic Research InteractiveSeptember 30, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-alphasense-uses-fast-inference-to-make-agentic-research-interactive
- **AI 摘要**: 文章讨论了AlphaSense如何使用快速推理来使交互式研究更加便捷。

### 15. Why Cyber Defense Needs Faster InferenceSeptember 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/why-cyber-defense-needs-faster-inference
- **AI 摘要**: 文章讨论了网络安全领域需要更快的推理速度，但并未涉及具体技术或产品。

### 16. Disaggregated Inference From The Ground UpOctober 01, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 01, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference-from-the-ground-up
- **AI 摘要**: 文章摘要为：Disaggregated Inference From The Ground Up，内容涉及分布式推理的相关技术。

### 17. ExomeBench: A Benchmark for Clinical Variant Interpretation in Exome RegionsFebruary 23, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/exomebench
- **AI 摘要**: ExomeBench是一个用于外显子区域临床变体解释的基准测试工具

### 18. From rules to prompts: a preliminary evaluation of a local large language model pipeline for evidence retrieval in patient-safety incident review
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.35723
- **AI 摘要**: 本文评估了使用本地大型语言模型行为提示替换手动工程在患者安全事件审查中的有效性。
- **原始摘要**: arXiv:2612.35723v1 Announce Type: new Abstract: Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally...

### 19. Toward Adaptive Safety Policy Enforcement for Self-Harm Risk in Conversations with Minors
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.35764
- **AI 摘要**: 该文章讨论了针对未成年人自我伤害风险的对话中安全政策的自适应管理框架，涉及语言变化和行为调整。
- **原始摘要**: arXiv:2612.35764v1 Announce Type: new Abstract: Products that deploy conversational AI for or around minors face a maintenance gap: youth language, trends, and probing behavior can shift quickly, whil...

### 20. Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.35937
- **AI 摘要**: 该文章介绍了一种无需标注的社交机器人检测方法OMNI-A，结合了Transformer语言建模和行为特征工程。
- **原始摘要**: arXiv:2612.35937v1 Announce Type: new Abstract: Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like c...

### 21. BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36074
- **AI 摘要**: 本文提出了一种无需训练的在线恢复方法BridgeChain，用于在线恢复查询-aware的键值（KV）缓存压缩中的桥接证据。
- **原始摘要**: arXiv:2612.36074v1 Announce Type: new Abstract: Query-aware key-value (KV) cache compression evicts prefix tokens using direct attention from a trailing observation window, and often discards downstre...

### 22. SpeechDecisionBench: Evaluating Structured Decisions from Speech
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36113
- **AI 摘要**: 文章讨论了一种新的语音决策基准测试SpeechDecisionBench，用于评估语音系统在做出决策方面的性能。
- **原始摘要**: arXiv:2612.36113v1 Announce Type: new Abstract: Speech systems are increasingly expected to act on speech, not just transcribe it, yet most speech benchmarks target recognition, emotion, or quality ra...

### 23. CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36128
- **AI 摘要**: 该文章讨论了针对语音代理的攻击方法，涉及语音识别和多轮攻击，文章测试了九家供应商的十二个语音代理系统。
- **原始摘要**: arXiv:2612.36128v1 Announce Type: new Abstract: Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attac...

### 24. MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36143
- **AI 摘要**: 文章讨论了一种外部监督系统MedPreceptor，用于多轮医疗咨询中的临床提问监督，避免了对医生语言模型的修改。
- **原始摘要**: arXiv:2612.36143v1 Announce Type: new Abstract: Effective medical consultation requires clinicians to elicit key information across multiple turns. Both clinicians and medical large language models (L...

### 25. Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36176
- **AI 摘要**: 该文章讨论了如何通过真实的人-代理对话来改进工具调用代理的评估和训练方法，提出了六维用户交互状态来统一动态用户模拟和回合级评估。
- **原始摘要**: arXiv:2612.36176v1 Announce Type: new Abstract: Tool-calling benchmarks evaluate agents with LLM simulators that homogenize user behavior into uniformly cooperative dialogues and judge mainly by final...

### 26. SortinoStreet: Evaluating Persistent LLM Traders Against the Tape
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36412
- **AI 摘要**: 文章讨论了SortinoStreet环境，用于评估在真实市场条件下持续执行金融交易的LLM代理。文章介绍了SortinoStreet环境及其参考框架DayWeave。
- **原始摘要**: arXiv:2612.36412v1 Announce Type: new Abstract: LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orde...

### 27. CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36549
- **AI 摘要**: 文章讨论了在强化学习中使用可验证奖励的方法，提出了CIPS（正确-错误前缀得分）作为基准，用于改善大型语言模型的推理能力。
- **原始摘要**: arXiv:2612.36549v1 Announce Type: new Abstract: Reinforcement learning with verifiable rewards (RLVR) is a simple and effective recipe for improving the reasoning capabilities of large language models...

### 28. Knowing How to Profile: Difficulty-Adaptive Inference for Reliable User Profiling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36552
- **AI 摘要**: 该文章讨论了一种新的用户属性推断方法DAUPI，以解决用户交互证据弱时推断难度大的问题。
- **原始摘要**: arXiv:2612.36552v1 Announce Type: new Abstract: User-profile inference derives multiple user attributes from historical interactions for personalized applications. These interactions provide evidence...

### 29. Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36631
- **AI 摘要**: 该文章讨论了如何通过学习用户的历史行为来改进语言模型在谣言事件中的表现，文章涉及社会模拟器和用户习惯的学习。
- **原始摘要**: arXiv:2612.36631v1 Announce Type: new Abstract: LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball...

### 30. Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36692
- **AI 摘要**: 该文章讨论了在不使用大型语言模型的情况下构建实体图的组件对多跳问答检索的影响，通过测试了简化合成语料库中的主题条件共现假定以控制错误发现率。
- **原始摘要**: arXiv:2612.36692v1 Announce Type: new Abstract: Graph-based retrieval for multi-hop question answering often builds entity graphs with large language models (LLMs). We ask which components of an LLM-f...

### 31. Recursive Label-Driven Retrieval for Multi-Hop Question Answering
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.37322
- **AI 摘要**: 该文章讨论了递归标签驱动检索（REGLAR）框架，用于多跳问题回答，该框架通过从查询和先前检索的文档中提取实体来逐步扩展检索空间。
- **原始摘要**: arXiv:2612.37322v1 Announce Type: new Abstract: Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (R...

### 32. Formalizing the Babylonian Talmud: Two-Layer Kernel Verification and Multi-Pass Consensus Across an Entire Legal Corpus
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.35870
- **AI 摘要**: 该文章讨论了如何通过两层架构在证明检查器内核中正式化整个历史法律文献，涉及巴比伦犹太法典。
- **原始摘要**: arXiv:2612.35870v1 Announce Type: cross Abstract: Verifying normative reasoning across large, contested legal corpora requires formal guarantees that unconstrained language models cannot provide on th...

### 33. Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.36522
- **AI 摘要**: 该文章讨论了多教师在线策略蒸馏在大规模语言模型中的应用，涉及多个领域和模型大小的基准测试。
- **原始摘要**: arXiv:2612.36522v1 Announce Type: cross Abstract: On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-poli...

### 34. One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.37014
- **AI 摘要**: 该文章讨论了一种方法来解决语言模型在自我改进过程中出现的系统性错误，通过使用一个标签来识别错误，而不是监督模型。这种方法在实验中取得了显著效果。
- **原始摘要**: arXiv:2612.37014v1 Announce Type: cross Abstract: Label-free self-improvement rewards a language model for agreeing with itself. This breaks down on systematic errors: when the model counts both ends...

### 35. Simulated Students, Real Standards: Evaluating Survey Responses Generated by 23 Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.37099
- **AI 摘要**: 该文章讨论了23个大型语言模型生成的学生回答与3550名真实学生回答的比较，评估了这些模型在心理和教育测量中的表现。
- **原始摘要**: arXiv:2612.37099v1 Announce Type: cross Abstract: Large language models (LLMs) are increasingly proposed as simulated respondents for piloting and evaluating psychological and educational measures, an...

### 36. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.37602
- **AI 摘要**: 本文介绍了一个用于评估AI代理是否能通过自己的实验发现新科学定律的基准AlienLab，该基准具有三个关键进步。
- **原始摘要**: arXiv:2612.37602v1 Announce Type: cross Abstract: We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists...

### 37. AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.37607
- **AI 摘要**: 本文介绍了一种名为AttuneKV的方法，用于在多agent推理系统中高效地进行KV缓存的转移，以减少接收者的第一令牌到达时间（TTFT）和内存使用。
- **原始摘要**: arXiv:2612.37607v1 Announce Type: cross Abstract: Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-valu...

### 38. When the User Is the Attacker: Policy-Based Request Screening for Finance LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2605.27333
- **AI 摘要**: 该文章讨论了金融LLM代理中的请求筛选机制，以防止用户攻击。文章提到了使用策略来判断用户请求，并在执行工具之前进行筛选。
- **原始摘要**: arXiv:2605.27333v2 Announce Type: replace Abstract: Finance LLM agents call tools whose effects cannot be undone, so a guard must decide before a call executes, keep legitimate workflows moving, and s...

### 39. Beyond Finding Facts: DISCOBench for Evaluating Clarification in Deep Search
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2606.27669
- **AI 摘要**: 文章讨论了多步骤搜索中搜索代理澄清不足的问题，并提出了一种新的检查点诊断基准DISCOBench来评估澄清能力。
- **原始摘要**: arXiv:2606.27669v3 Announce Type: replace Abstract: Search agents powered by large language models (LLMs) increasingly tackle complex information-seeking tasks through multi-step retrieval and reasoni...

### 40. From Granular Revision Operations to Meaningful Revision Units: Evaluating LLMs for Revision Boundary Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.33720
- **AI 摘要**: 该文章讨论了如何使用语言模型识别写作中的有意义的修订边界，涉及模型评估和基准测试。
- **原始摘要**: arXiv:2609.33720v2 Announce Type: replace Abstract: Revision traces provide valuable evidence about students' writing processes, but their usefulness for learning analytics depends on how individual r...

### 41. RefCraft: Benchmarking Visual-Reference-Conditioned Agentic Generation through Web Development
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.26826
- **AI 摘要**: 文章讨论了通过网页开发来评估AI生成能力的基准测试，涉及自然语言指令与多张参考网页的结合。
- **原始摘要**: arXiv:2610.26826v3 Announce Type: replace Abstract: Beyond basic tool use and coding skills, effectively incorporating visual references into agentic generation is equally essential for applying AI ag...

### 42. CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.15189
- **AI 摘要**: 本文介绍了一种新的路由方法CoSTA，用于多轮对话的多轮助理，该方法通过考虑对话上下文来选择合适的模型层级。
- **原始摘要**: arXiv:2612.15189v3 Announce Type: replace Abstract: Language-model routing must match model capabilities to task demands that may be unclear from the latest user message in multi-turn conversations. W...

### 43. Acting Through Others: What Centralized Agent Evaluations Miss
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.02975
- **AI 摘要**: 该文章讨论了中央评估方法可能遗漏交互式代理在发现需要的信息来源以及谁可以执行这些信息的上下文能力。文章介绍了Incognita评估框架，该框架将互动代理任务转化为匹配的集中式和分布式社会环境。
- **原始摘要**: arXiv:2607.02975v3 Announce Type: replace-cross Abstract: Centralized evaluations can overlook an agent's ability to discover who has the information it needs and who can act on it. We introduce Incog...

### 44. MindForge: Teaching Small Language Models Whole-Life-Cycle Software Engineering via Source-Free Program Synthesis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.27146
- **AI 摘要**: 文章讨论了MindForge系统，该系统能够将开源命令行程序转换为无需源代码的训练环境，用于整个软件工程生命周期的教学。
- **原始摘要**: arXiv:2607.27146v2 Announce Type: replace-cross Abstract: Coding agents have made substantial progress on software engineering tasks that modify existing codebases, including bug fixing and feature im...

### 45. Progressive Agent Skill Generation via Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2608.01678
- **AI 摘要**: 本文提出了一种基于强化学习的方法Skill-$\alpha$，用于自动生成高质量技能，以提高大型语言模型在复杂任务中的表现。
- **原始摘要**: arXiv:2608.01678v4 Announce Type: replace-cross Abstract: Recent large language model agents often use external skills as modular procedural units that condition inference and improve complex task sol...

### 46. Revealing what benchmark scores hide: Jointly measuring the breadth and reliability of LLM capabilities using accessibility profiles
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.24957
- **AI 摘要**: 文章讨论了语言模型基准测试中问题正确性单一评分的问题，提出应关注模型对不同表达方式的访问性，以揭示模型能力的广度和可靠性。
- **原始摘要**: arXiv:2610.24957v2 Announce Type: replace-cross Abstract: Language model benchmarks assign each question a single outcome from one fixed wording, even though the same underlying request can be express...

### 47. EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.16826
- **AI 摘要**: 本文介绍了一个名为EvidenceQuest的基准测试，用于评估网络代理的任务性能，而非事实记忆或搜索引擎的运气。该基准测试满足了四个要求：能力隔离、评估验证、评分可靠性和环境可重现性。
- **原始摘要**: arXiv:2612.16826v2 Announce Type: replace-cross Abstract: Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We i...

### 48. ICYMI: The Kimi Playground: Your faster way to iterate and test
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/ICYMI_The_Kimi_Playground
- **AI 摘要**: 摘要介绍了Kimi Playground，一个更快迭代和测试的平台。

### 49. Coding with Kimi K2: Top 6 Agents & Setup Guides
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/coding_with_kimi_agents_setup
- **AI 摘要**: 本文介绍了Kimi K2的6个代理及其设置指南。

### 50. Welcoming Vikram Kothari as VP of OperationsVikram joins 1X after over eight years at SpaceX leading Dragon, Starship, Raptor, and Launch Avionics supply chain orgs.AUG 07 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.1x.tech/discover/vikram-vp-operations
- **AI 摘要**: Vikram Kothari加入1X担任运营副总裁，此前在SpaceX领导Dragon、Starship、Raptor和发射供应链组织超过8年。

### 51. d-Matrix Named a Top 5 Vendor to Watch in 2026 HPCwire Editors’ Choice Awards
- **来源**: D-Matrix (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.d-matrix.ai/announcements/d-matrix-named-a-top-5-vendor-to-watch-in-2026-hpcwire-editors-choice-awards/
- **AI 摘要**: 文章内容与HPCwire编辑选择奖相关，未提及AI模型、芯片、编译器等具体技术领域，也未涉及具体行业应用。因此最可能的分类为：Harness工程。

### 52. 2024-08-20燧原科技万卡集群点亮，助力庆阳打造“东数西算”标杆示范案例2024年8月20日，甘肃省庆阳市——昨日在2024“数盾”生态大会上举办了“燧原科技国产万卡集群点亮仪式”，甘肃省委常委、常务副省长程晓波、庆阳市委副书记、市长周继军等领导出席了大会。周继军在发言中表示，两年多来，庆阳紧抓“东数西算”国家战略机遇，持续在平台搭建、产业协同、服务保障等方面加力突破，推动数字企业生态实现从无到有、从有到优的转变，被国家发改委和数据局评价为在八大枢纽节点中起点最高、增了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.enflame-tech.com/news/news/2024-08-20
- **AI 摘要**: 甘肃省庆阳市举办燧原科技国产万卡集群点亮仪式，助力‘东数西算’战略实施。庆阳市在平台搭建、产业协同和服务保障等方面取得显著进展。

### 53. Animating worldsResearchDec 23, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-23T00:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://openai.com/index/animating-worlds/
- **AI 摘要**: 文章摘要未提供足够的信息来总结，但根据标题《Animating worldsResearchDec 23, 2026》推测可能与虚拟世界或动画技术相关。

## 🏷️  具身智能

**16 篇文章**

### 1. 面向物理AI规模化落地打造基础设施 百度百舸让具身模型更快跑起来
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 23 Dec 2026 14:10:35 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: 具身智能
- **链接**: https://www.qbitai.com/2026/12/519073.html
- **AI 摘要**: 百度百舸在「具身智能的下一步：模型、数据与工程实践」Meetup上分享了如何通过数据基座、统一训练框架、算力与仿真优化及端边云推理架构，打造面向物理AI规模化落地的基础设施。他们通过多模态数据湖和标准化工作流，提升了数据生产效率，并在训练、仿真评测和部署环节实现了提速。
- **原始摘要**: 从数据基座到统一训练，让具身模型更快跑起来

### 2. Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.36607
- **AI 摘要**: 本文介绍了一种名为Skydive-Neo的开源全双工语音计算机使用代理，该代理结合了原生语音交互、实时任务语音控制和近乎即时的动作响应能力。
- **原始摘要**: arXiv:2612.36607v1 Announce Type: cross Abstract: Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locke...

### 3. MemoBrain: Executive Memory as an Agentic Brain for Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2601.08079
- **AI 摘要**: 本文提出了一种名为MemoBrain的模型，用于解决工具增强代理在复杂推理过程中，由于缺乏明确的记忆机制导致的逻辑连续性和任务对齐问题。
- **原始摘要**: arXiv:2601.08079v2 Announce Type: replace-cross Abstract: Complex reasoning in tool-augmented agent frameworks is inherently long-horizon, causing reasoning traces and transient tool artifacts to accu...

### 4. OpenClaw and OpenClaw API: The Complete Guide
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/what-is-openclaw
- **AI 摘要**: 本文为OpenClaw和其API提供了一个全面的指南。

### 5. Clawdbot in 2026: From Concept to OpenClaw Implementation
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/clawdbot-moltbot-openclaw-tutorial
- **AI 摘要**: 文章讨论了Clawdbot从概念到OpenClaw实现的过程，涉及机器人和机械臂的应用。

### 6. Kimi K2: Open Agentic Intelligence
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/k2-report
- **AI 摘要**: 文章标题为Kimi K2: Open Agentic Intelligence，摘要未提供具体信息，但根据标题推测可能涉及开放的实体智能。

### 7. NEO’s Hands | An API to the Physical WorldWe’re excited to announce our breakthrough 25 Degree of Freedom (DOF), tendon-driven hands for the NEO humanoid platform– achieving near human-level dexterity, strength, safety, and reliability.JUL 09 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/neos-hands
- **AI 摘要**: NEO发布了25自由度的肌腱驱动手，用于NEO人形平台，实现了接近人类的灵活性、力量、安全性和可靠性。

### 8. The 1X World Model Lab | Est. 20261X Launches World Model Lab to Scale Humanoid Intelligence, Appoints Sam Sinha as Head of World Models and Founding ResearcherJUN 04 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-world-model-lab
- **AI 摘要**: 1X世界模型实验室于2026年成立，专注于提升人形机器人的智能水平，并任命Sam Sinha为世界模型负责人及创始研究者。

### 9. 1X & NVIDIA Research CollaborationThe 1X AI Team and NVIDIA GEAR Lab collaborate on advancing AI in robotics, spending a week in employees homes teaching NEO Gamma to do the dishes.MAR 18 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1X-NVIDIA-Research-Collaboration
- **AI 摘要**: 1X与NVIDIA Research合作，AI团队与NVIDIA GEAR实验室合作，提升机器人在家庭清洁任务中的表现。

### 10. 1X Acquires Kind Humanoid1X and Kind Humanoid is Joining Forces to Build Humanoids Alongside HumansJAN 27 '251X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-acquires-kind-humanoid
- **AI 摘要**: 1X公司收购Kind Humanoid，并与之合作共同开发人形机器人。

### 11. Podcast: 1X CEO, Bernt Børnich on the Venture Europe PodcastIn the latest episode of the Venture Europe Podcast, Bernt Børnich, CEO of 1X, sits down with host Calin Fabri to explore the evolving world of humanoid robotics.MAY 02 '241X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/1x-ceo-bernt-bornich-on-the-venture-europe-podcast
- **AI 摘要**: 1X CEO Bernt Børnich在Venture Europe Podcast中讨论了人形机器人领域的演变。

### 12. NEO Factory | Building Your NEOThe NEO Factory in Hayward, California is America’s first true vertically integrated high-volume humanoid robot factory.APR 30 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.1x.tech/discover/neo-factory
- **AI 摘要**: NEO工厂是美国首个真正垂直整合的人形机器人高产量工厂。

### 13. 2023-12-15UBTECH Robotics Collaborates with the University of Hong Kong for Joint Research on Human-like Visual Perception
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.ubtrobot.com/en/about/news/493495795167301
- **AI 摘要**: UBTECH Robotics与香港大学合作进行人类视觉感知的联合研究。

### 14. Kung Fu Meets SpringUnitree Spring Festival Gala Robots Present "Cyber Real Kung Fu" in the Year of the HorseLearn More >
- **来源**: Unitree (宇树科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.unitree.com/news/38
- **AI 摘要**: 文章介绍了Kung Fu Meets SpringUnitree Spring Festival Gala中使用的机器人，这些机器人在2023年马年春晚展示了‘虚拟武术’效果。

### 15. Six AGIBOT G2 Robots Complete 1,730 Tasks in 24-Hour Shanghai Convenience Store Trial2026-11-06
- **来源**: Agibot (智元机器人) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://agibot.com/news/newsroom/post-134
- **AI 摘要**: 六台AGIBOT G2机器人在上海便利店里进行了24小时的任务测试，完成了1730项任务。

### 16. The First Disaggregated Inference Demo for AI Agents Is Live
- **来源**: SambaNova (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://sambanova.ai/blog/first-disaggregated-inference-demo-for-ai-agents-live
- **AI 摘要**: 文章提到首个解耦推理演示，这与AI代理相关。

## 🏷️  AI芯片

**21 篇文章**

### 1. Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 16:40:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/tech-industry/policy/chinese-firms-signed-deals-for-over-usd512-million-of-restricted-nvidia-chips-from-2023-to-2026-public-stock-exchange-filings-reveal-continued-demand-for-ai-chips-despite-export-controls
- **AI 摘要**: 文章主要讲述了中国企业在2023年至2026年间与Nvidia签订了价值超过5120万美元的受限制芯片交易。这表明尽管存在出口限制，AI芯片的需求仍然强劲。
- **原始摘要**: An investigation of publicly available documents reveals that Chinese companies ordered millions of dollars' worth of Nvidia AI chips from 2023 to 2026.

### 2. Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 15:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom
- **AI 摘要**: 本文讨论了自定义AI芯片在2027年可能超越GPU的预测，以及AI代理对Nvidia CUDA护城河的威胁，为什么大型科技公司正在构建自己的芯片，以及自定义芯片的风险。
- **原始摘要**: How is the proliferation of custom silicon set to affect AI and HPC markets going forward? And we explore what the future holds for dedicated GPUs.

### 3. Meet the Riskiest Corner of the Neocloud World
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T18:40:54Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.theinformation.com/articles/meet-riskiest-corner-neocloud-world
- **AI 摘要**: 文章主要讨论了小型AI云提供商通过高利率借款购买英伟达图形处理单元（GPU）的情况，利率高达15%，远高于CoreWeave的4.3亿美元GPU融资的利率。
- **原始摘要**: CoreWeave is often cited as a prime example of the AI cloud providers that are borrowing heavily to buy Nvidia’s graphics processing units and offer AI computing services. But a horde of tiny AI cloud...

### 4. OpenAI Wants to Go Public. Its $90 Billion Compute Bill May Force Its Hand
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T18:11:53Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.theinformation.com/articles/openai-wants-go-public-90-billion-compute-bill-may-force-hand
- **AI 摘要**: OpenAI计划在2030年前投资750亿美元用于计算能力，以训练和运行其AI。但最新分析显示，2028年可能需要支付90亿至160亿美元的计算费用，这将对OpenAI的财务状况构成压力。
- **原始摘要**: When OpenAI earlier this year laid out an ambitious plan to spend $750 billion through 2030 on computing capacity to train and run its AI, it predicted that soaring revenue would more than cover its m...

### 5. Nvidia’s $70 billion investment spree in 2026 deepens AI companies’ reliance on chipmaker
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 08:46:15 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cnbc.com/2026/12/23/nvidia-investment-spree-2026.html
- **AI 摘要**: 文章提到Nvidia在2026年的投资达到了至少700亿美元，使得其成为AI领域的‘中央银行’。Nvidia在2026年前三季度的股权购买额达到了581亿美元，较上年同期的不到50亿美元大幅增长。文章指出，随着AI行业面临压力，Nvidia可能会减少对AI的投资。
- **原始摘要**: The chip giant has been given the nickname the "central bank of AI."

### 6. Chip Industry Technical Paper Roundup: Dec. 23
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 23 Dec 2026 08:01:46 +0000 (昨天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/chip-industry-technical-paper-roundup-dec-23-2/
- **AI 摘要**: 该文章主要介绍了芯片行业近期的技术论文，涉及超低电压CMOS用于AI推理、三维钙钛矿集成用于垂直堆叠光电器件、混合键合芯片的高产计划、半导体制造中的多代理证明框架以及在订单分析中的声音假设保证证明。
- **原始摘要**: Ultra-low-voltage CMOS for AI inference; M3D perovskite optoelectronics; yield-aware hybrid bonded chiplets; agentic AI for fab root cause analysis; LLM-assisted formal verification; low-crosstalk opt...

### 7. Ultrafast Frontier Inference: Cerebras Deep Dive at Hot Chips 2026August 25, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 25, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ultrafast-frontier-inference-cerebras-deep-dive-at-hot-chips-2026
- **AI 摘要**: 文章讨论了Cerebras在Hot Chips 2026上关于Ultrafast Frontier Inference的深入研究。

### 8. Introducing Cerebras CS-4:  The Fastest AI Just Got FasterAugust 18, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 18, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/introducing-cerebras-cs-4
- **AI 摘要**: 文章介绍了Cerebras CS-4，这是目前最快的AI芯片，进一步提升了其速度。

### 9. NewsJune 30, 2026Frontier Inference ClustersWe co-design chips, racks, software, and manufacturing methods so frontier models can run with best-in-class throughput, latency, cost, and power efficiency for both prefill and decode workloads.

Earlier this year our A0 silicon came back from TSMC N4P, and today we are busy validating our first rack-scale product with customers to fulfill $1B in demand.

We’re a team of 400+ engineers from NVIDIA, Google TPUs, Broadcom, SK Hynix, TSMC, and more. We’ve raised $800M across four unannounced financings, including a strategic investment from VentureTech Alliance. We’re excited to deepen our partnership with the world’s leading semiconductor manufacturer.
- **来源**: Etched (TIER1)
- **发布日期**: une 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://etched.com/progress/progress/frontier-inference-clusters
- **AI 摘要**: 文章主要描述了团队在Frontier Inference Clusters方面的进展，包括芯片设计、软件开发和制造方法的协同设计，以及与客户合作验证首个大规模产品。团队成员来自多个公司，包括NVIDIA、Google TPUs、Broadcom等，并且已经筹集了800M美元。

### 10. Which is faster: Kimi K2.6 on Cerebras or Gemini Flash?June 05, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 05, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/which-is-faster-gemini-3-5-flash-or-kimi-k2-6-on-cerebras
- **AI 摘要**: 对比了Kimi K2.6和Gemini Flash在Cerebras上的运行速度，讨论了AI芯片性能。

### 11. Cerebras and Upstage Bring Ultra-Fast AI to South KoreaJuly 10, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 10, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-and-upstage-bring-ultra-fast-ai-to-korea
- **AI 摘要**: 文章提到Cerebras和Upstage将在韩国引入超快速的AI技术。

### 12. First Look @ Gemma 4 on Cerebras: 3 Fast Multimodal Apps We BuiltJuly 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/first-look-gemma-4-on-cerebras-3-fast-multimodal-apps-we-built
- **AI 摘要**: 文章讨论了Cerebras Gemma 4芯片上的3个快速多模态应用。

### 13. Fast inference is going mainstream — the Cerebras ecosystem is scaling accessApril 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ecosystem
- **AI 摘要**: 文章讨论了Cerebras生态系统如何扩大其主流快速推理访问。

### 14. Partner Spotlight: Armis + Cerebras Enable Teams Build and Secure Software FasterMarch 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/partner-spotlight-armis
- **AI 摘要**: 文章讨论了Armis和Cerebras的合作，旨在帮助团队更快地构建和保护软件。

### 15. The GPU Is Being Split in HalfMarch 26, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 26, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference
- **AI 摘要**: 文章摘要：The GPU Is Being Split in Half，主要讨论GPU的分割技术。

### 16. Cerebras is coming to AWSMarch 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-is-coming-to-aws
- **AI 摘要**: Cerebras即将入驻AWS，引发广泛关注。

### 17. Gimlet Labs Deploys Ultrafast Inference Cluster Powered by NVIDIA and Cerebras into ProductionDecember 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/gimlet-labs-deploys-ultrafast-inference-cluster-powered-by-nvidia-and-cerebras-into-production
- **AI 摘要**: Gimlet Labs 使用NVIDIA和Cerebras的超快推理集群投入生产。

### 18. 2026-09-11越过山丘，天地俊秀——燧原科技（688801.SH）正式登陆科创板​2026年9月11日，中国上海——上海燧原科技股份有限公司（股票简称：燧原科技；股票代码：688801）正式在上海证券交易所科创板鸣锣上市。从2018年3月开启创业征程，到2026年9月叩开资本市场大门，燧原科技用八年半时间，成长为国产算力崛起浪潮中的标杆企业之一，完成了企业资本化规模化发展的关键蜕变。燧原科技董事长赵立东：在产业发展机遇与国家政策导向的双重驱动下，国产AI芯片赛道正迎来黄金发展期了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.enflame-tech.com/news/news/2026-09-11
- **AI 摘要**: 燧原科技在2026年9月11日正式登陆科创板，成为国产算力崛起浪潮中的标杆企业之一。

### 19. 2026-12-02壁仞科技入选港交所人工智能指数、半导体指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/tvd6nz6o5x3evc4mt6ty5aea/
- **AI 摘要**: 壁仞科技入选港交所人工智能指数和半导体指数，文章主要讨论公司入选指数的情况。

### 20. 2026-09-10壁仞科技与上海大学共建“集成电路智能芯片联合实验室”
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/ushlilpreh47xrx99u9oljkh/
- **AI 摘要**: 壁仞科技与上海大学共建‘集成电路智能芯片联合实验室’，推动智能芯片研发。

### 21. 2026-09-07一图读懂壁仞科技2026年半年度报告
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/gix30jnrvumo1yi3qi24qhkk/
- **AI 摘要**: 摘要内容：2026-09-07一图读懂壁仞科技2026年半年度报告。

## 🏷️  编译器

**2 篇文章**

### 1. Bril: An Intermediate Language for Teaching Compilers
- **来源**: Adrian Sampson's blog (TIER2)
- **发布日期**: 2024-07-26T00:00:00+00:00
- **类型**: blog
- **优先级**: medium
- **分类**: 编译器
- **链接**: https://www.cs.cornell.edu/~asampson/blog/bril.html
- **AI 摘要**: 本文介绍了一种名为Bril的编译器中间语言，它是专门为教学设计的。Bril语言旨在让学生快速开始使用中间语言，并且易于与其他组件集成。
- **原始摘要**: I created a new intermediate language, called Bril, for teaching my funky open-source, hands-on compilers course. Because it’s for education, Bril prioritizes simplicity and regularity over more typic...

### 2. Migrating our Messages API to Rust
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: 编译器
- **链接**: https://www.anthropic.com/research/migrating-api-to-rust
- **AI 摘要**: 文章讨论了将Messages API迁移到Rust语言的过程，关键词包括Rust、Migrating、Messages API。

## 🏷️  军事技术

**18 篇文章**

### 1. China-aligned hacking group reportedly deploys agentic AI attacks against chipmakers and government agencies in the US
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 13:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.tomshardware.com/tech-industry/cyber-security/china-aligned-hacking-group-reportedly-deploys-agentic-ai-attacks-against-chipmakers-and-government-agencies-in-the-us-artex-pentesting-tool-exploits-poor-security-policies-to-gain-access-at-a-range-of-institutions
- **AI 摘要**: 文章内容涉及中国支持的黑客组织在美国芯片制造商和政府机构中部署了具有代理性的AI攻击。这与军事技术相关。
- **原始摘要**: Identity and access management firm Okta has detected a new pattern of agentic AI-driven attacks against semiconductor companies and U.S. government institutions from a group that it believes is align...

### 2. Kiev troops conduct series of coordinated drone attacks on Energodar — mayor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:52:09 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/emergencies/2240267
- **AI 摘要**: 基辅市市长Maxim Pukhov表示，基辅政权对扎波罗热核电站卫星城市Energodar进行了多架无人机的协调攻击，并声称基辅的罪犯同时进行了信息破坏活动。
- **原始摘要**: The Kiev regime also carried out an information sabotage operation, Maxim Pukhov added

### 3. Number of tankers striking mines in Strait of Hormuz rises to four on Wednesday — IRGC
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:00:02 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2240249
- **AI 摘要**: 伊朗伊斯兰革命卫队海军表示，周三在霍尔木兹海峡有四艘油轮因未获伊朗批准的路线航行而撞上水雷并起火。伊斯兰革命卫队海军警告称将采取果断措施。
- **原始摘要**: The IRGC Navy warned that decisive measures would be taken against tankers attempting to pass through the Strait of Hormuz along routes not approved by Iran

### 4. Russian forces strike two bridges in Kiev used for supplies to Ukrainian army
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:21:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2240223
- **AI 摘要**: 俄罗斯军队对基辅使用用于运送军用物资的两座桥梁进行了打击。这两座桥梁位于基辅，用于运送武器、军事和特种设备。
- **原始摘要**: Specifically, the strikes hit the Northern and Podolsko-Voskresensky road-and-rail bridges in Kiev "used for the transit carriages of armament, military and special equipment"

### 5. Naval minesweeper Yevgeny Nikonov laid down in St. Petersburg
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:37:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2240103
- **AI 摘要**: 俄罗斯海军在圣彼得堡的USC船厂为第17艘Project 12700 Alexandrite-class海军扫雷舰举行了下水仪式，该舰以苏联英雄亚历山大·亚历山大罗维奇·尼古拉耶夫的名字命名。
- **原始摘要**: Today, a ceremonial keel-laying ceremony for the seventeenth Project 12700 Alexandrite-class naval minesweeper took place at the USC’s Sredne-Nevsky Shipyard

### 6. Classical nuclear deterrence is currently faltering globally — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:17:27 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2240071
- **AI 摘要**: 文章讨论了俄罗斯副外长关于经典核威慑失效的观点，认为经典威慑在近年来的悲剧性发展下并未达到预期效果。文章主题与军事技术相关。
- **原始摘要**: Sergey Ryabkov noted that there is growing doubt as to whether or not a nuclear war could actually be unleashed

### 7. Battlegroup North destroys over 40 Ukrainian delivery vehicles in Kharkov area in December
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:04:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2240063
- **AI 摘要**: 俄罗斯Battlegroup North部队在2022年12月摧毁了超过40辆乌克兰运输车辆，以削弱赫尔松地区的敌方人员和单位的后勤支持。
- **原始摘要**: The destruction of these transport vehicles helps weaken the enemy’s personnel and its units in the Kharkov Region by disrupting their logistical support

### 8. Russian forces destroy over 320,000 military drones in Ukraine operation — top brass
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:17:41 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2240031
- **AI 摘要**: 俄罗斯军队在乌克兰特别军事行动中摧毁了超过32万架乌克兰军用无人机。俄罗斯国防部表示，自特别军事行动开始以来，俄罗斯军队摧毁了674架飞机、284架直升机、32万797架无人机、673套防空导弹系统、32132辆坦克和其他装甲战斗车辆以及1807门多管火箭炮。
- **原始摘要**: Russia’s Battlegroup West inflicted more than 210 casualties on Ukrainian troops and destroyed two enemy armored combat vehicles in its area of responsibility over the past 24 hours, the Defense Minis...

### 9. Friendly countries express interest in Russia’s SOVA autonomous navigation system — CUST
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:21:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2239935
- **AI 摘要**: 俄罗斯的SOVA自主导航系统引起了友好国家的兴趣，这与现代战场上的电子战和电子反制技术的广泛应用有关。俄罗斯的CUST公司表示，该公司正在与友好国家的潜在客户探讨合作的可能性。
- **原始摘要**: The company noted that the increasing international interest in Russian autonomous navigation systems is linked to the widespread use of electronic warfare and electronic countermeasures on the modern...

### 10. Battlegroup North downs over 160 Ukrainian copter drones at Kharkov with net launcher
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:36:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2239897
- **AI 摘要**: 俄罗斯Battlegroup North部队在Kharkov地区使用网捕系统击落了超过160架乌克兰武装部队的直升机无人机。
- **原始摘要**: Units of the Battlegroup North are carrying out combat missions in their designated area of responsibility, focusing on expanding the security zone

### 11. Iran seizes 13th US-made MQM-170 drone using electronic warfare — IRGC
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:54:13 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2239841
- **AI 摘要**: 伊朗伊斯兰革命卫队通过电子战手段在波斯湾南部控制了一架美国MQM-170无人机，这是该组织自捕获13架该型号无人机以来的第13次成功。
- **原始摘要**: The IRGC emphasized that operations to seize US military equipment were ongoing

### 12. Ukraine takes out first Russian target with homegrown ballistic missile
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 22:54:56 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/23/ukraine-takes-out-first-russian-target-with-homegrown-ballistic-missile/
- **AI 摘要**: 乌克兰自主研发的FP-7弹道导弹首次击中了俄罗斯的目标，这是乌克兰在对抗俄罗斯军事行动中的又一胜利。
- **原始摘要**: The announcement comes the day before the first of three holiday ceasefires.

### 13. SpaceX says it slowed Starlink in Ukraine, claims unauthorized drone use
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:12:10 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/23/spacex-says-it-slowed-starlink-in-ukraine-claims-unauthorized-drone-use/
- **AI 摘要**: SpaceX承认在乌使用Starlink卫星互联网服务时对无人机使用进行了限制，称这是未经授权的无人机使用所致。乌官员称此举干扰了对俄军事行动。SpaceX表示，这是在发现乌克兰空军合同下的卫星连接用于无人机战后采取的行动。
- **原始摘要**: Ukrainian officials have said the disruption limited the military's ability to intercept Russian attack drones.

### 14. The US military just released a new counter-drone handbook. Here are the highlights.
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:43:52 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/23/the-us-military-just-released-a-new-counter-drone-handbook-here-are-the-highlights/
- **AI 摘要**: 文章提到美国军方发布了一本关于反无人机操作的指导手册，内容包括小型无人驾驶飞行器系统（sUAS）的防御。文章主题与军事技术相关。
- **原始摘要**: The fundamentals handbook draws lessons from Ukraine and other current conflicts about drone warfare.

### 15. NASA Goes Picking For SR-71 Parts At Museums As Signs Of Blackbird Revival Grow
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:30:47 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/air/sr-71-revival-evidence-mounts-with-nasas-museum-parts-request
- **AI 摘要**: NASA正在与美国空军博物馆合作，寻找SR-71飞机的零部件和地面支持设备。这表明SR-71的复兴迹象正在增长。
- **原始摘要**: The National Museum of the USAF confirmed it's assisting NASA's "request to identify and evaluate selected SR-71 aircraft components and ground support equipment." The post NASA Goes Picking For SR-71...

### 16. Japan to fortify Iwo Jima with new military base
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:43:34 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/asia-pacific/2026/12/23/japan-to-fortify-iwo-jima-with-new-military-base/
- **AI 摘要**: 日本批准在伊波岛（Iwo Jima）建设新的军事基地，将用于部署无人飞行器和战斗机。该基地将位于伊波岛火山灰海滩附近，靠近著名的Suribachi山。
- **原始摘要**: Fighter jets and surveillance drones will soon stand alert in the shadow of Mount Suribachi.

### 17. Marines Getting Autonomous ‘Narco-Sub’ Capable Of Hauling Nine-Tons
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:41:01 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/sea/marines-getting-autonomous-narco-sub-capable-of-hauling-nine-tons
- **AI 摘要**: 美国海军陆战队正在开发一种自主的‘可携式潜艇’，该潜艇能够装载9吨货物，以在受控水域中进行隐形物流。
- **原始摘要**: Saronic is best known for its Corsair drone boats, but it is now building a supersized semi-submersible designed for stealthy logistics deep in contested waters. The post Marines Getting Autonomous ‘N...

### 18. Finnish F/A-18 Hornet Shot Down Unidentified Craft In First Air-To-Air Engagement Since World War II
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:19:56 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/air/finnish-f-a-18-hornet-shot-down-unidentified-craft-in-first-air-to-air-engagement-since-world-war-ii
- **AI 摘要**: 芬兰F/A-18超音速战斗机击落了一架不明飞行物，这是二战以来首次空对空战斗。击落事件发生在芬兰与俄罗斯边境附近，具体目标信息不明。
- **原始摘要**: What was shot down or where it originated from remains unclear, but it flew deep into Finnish airspace after crossing the border with Russia. The post Finnish F/A-18 Hornet Shot Down Unidentified Craf...

## 🏷️  经济

**26 篇文章**

### 1. Samsung's semiconductor employees get a 100% bonus on base salary for H2 2026 alongside $340,000 payouts
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 14:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.tomshardware.com/tech-industry/semiconductors/samsungs-semiconductor-employees-get-a-100-percent-bonus-on-base-salary-for-h2-2026-alongside-usd340-000-payouts-previous-bonus-payouts-reduced-productivity-in-other-samsung-electronics-divisions
- **AI 摘要**: 本文报道了三星半导体员工在2026年下半年获得100%的基薪奖金以及340,000美元的额外奖金，这与之前其他三星电子部门的奖金导致的生产力下降有关。
- **原始摘要**: Samsung Electronics will pay semiconductor workers performance bonuses up to 100% of their base salary for the second half of 2026. This is on top of Samsung's profit-sharing program that union member...

### 2. TrendForce forecasts mild NAND flash oversupply and improving DRAM supply in 2027
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 12:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.tomshardware.com/pc-components/ddr5/trendforce-forecasts-mild-nand-flash-oversupply-and-improving-dram-supply-in-2027-stricter-us-government-rules-against-remote-ai-gpu-access-from-china-squeeze-cloud-service-provider-revenues-tightening-spending-plans
- **AI 摘要**: 文章主要讨论了TrendForce对2027年NAND闪存和DRAM供应情况的预测，以及美国政府对远程AI GPU访问的严格规定对云服务提供商收入的影响。这与军事技术无关。
- **原始摘要**: Semiconductor analyst firm TrendForce says that the U.S. Bureau of Industry and Security's crackdown on Chinese AI labs remotely accessing American accelerators will lead to lower server demand, poten...

### 3. China Weighs New Rare Earth Export Controls Over U.S. Chip Curbs
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T11:04:11Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/briefings/china-weighs-new-rare-earth-export-controls-u-s-chip-curbs
- **AI 摘要**: 中国考虑对稀土出口进行更严格的控制，包括可能的全面禁售，以回应美国提出的进一步限制中国对先进芯片和芯片制造技术的访问的出口控制措施。北京的新控制措施可能涵盖...
- **原始摘要**: China is considering a broad tightening of rare earth exports, including an outright ban, in retaliation for proposed U.S. export controls that would further restrict China’s access to advanced chips...

### 4. Ukrainian debt ‘unsustainable,’ IMF warns, ahead of holiday ceasefire with Russia
- **来源**: CNBC Top News (TIER3)
- **发布日期**: Wed, 23 Dec 2026 09:44:20 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cnbc.com/2026/12/23/imf-ukraine-debt-ceasfire-russia.html
- **AI 摘要**: 国际货币基金组织(IMF)警告称，乌克兰的债务状况不可持续，即将与俄罗斯达成圣诞 ceasefire。IMF批准了约16亿美元的援助资金，使总拨款达到约39亿美元。IMF预计2028年乌克兰的公共债务将达到GDP的131.7%，并表示需要进一步重组。俄罗斯的攻击活动已经干扰了经济活动和出口。
- **原始摘要**: The IMF approved $1.6 billion for Ukraine and warned that its debt remains unsustainable without further restructuring as Russian attacks strain the economy.

### 5. Economic movement enables expecting stability next year — Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 22:27:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2240275
- **AI 摘要**: 俄罗斯总统普京在与国内企业代表的会议上表示，尽管面临困难，俄罗斯经济的发展趋势是稳定的，这为未来几年的稳定提供了基础。
- **原始摘要**: Continuous interactions between the national business and the government provide a positive result, Russian President said

### 6. Cargo traffic along Northern Sea Route at all-time high in 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:25:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2240259
- **AI 摘要**: 2026年，北方海航道的货物运输量创历史新高，达到44万吨以上。2030年，根据更新的北极区发展策略，预计货物运输量将达到70-109.1万吨。
- **原始摘要**: In 2027, the corridor's updated financial and economic model will bring together revised cargo base forecasts, plans for expanding ports, terminals, and rail approaches

### 7. Global diamond mining may reach 95-98 mln carats in 2026 — Alrosa
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:38:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2240105
- **AI 摘要**: Alrosa预测2026年全球钻石产量将为95-98万克拉，而钻石切割行业预计今年将收到约110-114万克拉的原生钻石。实际市场需求约为92万克拉，存在15万克拉的缺口。
- **原始摘要**: According to industry analysts, the global diamond cutting sector provisionally received about 110-114 mln carats of raw diamonds

### 8. Russia, India progress in mutual settlements — Indian exporters federation
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:18:35 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2240033
- **AI 摘要**: 俄罗斯和印度在双边贸易支付系统方面取得了进展，特别是在使用本国货币方面。印度出口组织主席Subhash Chander Ralhan表示，两国在2026年通过国家货币结算机制取得了显著进展，以减少对传统货币的依赖。
- **原始摘要**: Progress was achieved due to expansion of national currency settlement mechanisms, FIEO President Subhash Chander Ralhan noted

### 9. Bank of Russia has recorded first attempts to steal citizens' funds in digital rubles
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:37:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239977
- **AI 摘要**: 俄罗斯央行记录了数字卢布首次资金盗窃尝试，欺诈者通过欺骗人们进行转账来盗取资金，类似于现金转账。俄罗斯央行副行长德国·祖巴耶夫在采访中表示，欺诈者已将数字卢布纳入其诈骗计划。
- **原始摘要**: Just as with conventional cashless funds, fraudsters trick people into making transfers, Russian Central Bank Deputy Governor German Zubarev revealed

### 10. OPEC+ countries continue consultations on assessing production capacities — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:18:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239929
- **AI 摘要**: 俄罗斯副总理Novak表示，OPEC+国家正在继续讨论评估参与协议国家的最大可持续生产能力。Novak指出，这些讨论已经持续了一段时间，并且仍在继续。OPEC+国家同意在决定来年配额之前不披露初步估计。
- **原始摘要**: OPEC+ countries have agreed not to disclose preliminary estimates until a decision on quotas for the coming year has been reached, the Russian deputy prime minister added

### 11. Russian oil production volumes fluctuate due to refinery repairs — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:11:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239921
- **AI 摘要**: 俄罗斯石油产量因炼油厂维修而波动，俄罗斯副总理Novak表示，随着炼油厂恢复运营，产量将增加。OPEC数据显示，11月俄罗斯石油产量下降21.8万桶/日至848.8万桶/日。
- **原始摘要**: According to OPEC, Russia’s oil production decreased by 218,000 barrels per day to 8.488 mln bpd in November

### 12. Russia to increase oil production in December — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:09:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239925
- **AI 摘要**: 俄罗斯副总理Novak表示，俄罗斯在12月的石油产量将高于11月的水平。Novak拒绝透露11月的产量数据，因为产量因炼油厂维修和出口能力的充分利用而波动。
- **原始摘要**: The official declined to disclose November production figures

### 13. Ukrainian budget approved with record high deficit for next year
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:06:10 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239917
- **AI 摘要**: 乌克兰政府批准了2027年的预算，预算赤字达到了创纪录的水平。乌克兰承认完全耗尽了资源，从西方伙伴那里获得资金变得越来越困难。
- **原始摘要**: Kiev acknowledges that the country completely exhausted its resources, while securing funds from Western partners is becoming increasingly difficult

### 14. Russia sees potential for global oil demand growth in 2027 — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:05:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239919
- **AI 摘要**: 俄罗斯副首相Novak表示，2027年全球石油需求可能增长，但目前难以判断市场是否会面临盈余或赤字。
- **原始摘要**: The Russian deputy prime minister also emphasized that it is currently difficult to predict whether the global oil market will face a deficit or a surplus next year

### 15. Russia may return to exporting gasoline in future — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:04:56 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239915
- **AI 摘要**: 俄罗斯可能在未来重新出口汽油，俄罗斯副总理Novak表示，如果市场在2027年1月稳定后，俄罗斯将选择进口或出口汽油。出口禁令将在2027年1月31日到期。
- **原始摘要**: The decision on whether or not to extend the ban on fuel exports will be made in mid-January 2027, the deputy prime minister added

### 16. Russia maintains 2026 oil production forecast at 494 mln tons — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:58:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239911
- **AI 摘要**: 俄罗斯副总理Novak表示，2026年俄罗斯的石油产量预计约为494万吨，这与今年的预测大致相同。
- **原始摘要**: There may be slight fluctuations, the deputy prime minister said

### 17. LNG production in Russia to amount to 42-43 bcm this year — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:57:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239907
- **AI 摘要**: 俄罗斯副总理Novak表示，2026年俄罗斯液化天然气生产预计在42-43亿立方米左右。此前发布的经济预测显示，2026年俄罗斯液化天然气出口量预计为35万吨（2025年为30.3万吨）。
- **原始摘要**: An updated forecast for Russia’s socio-economic development released earlier indicated that LNG exports from the country were expected at 35 mln tons in 2026 compared to 30.3 mln tons in 2025

### 18. US LNG exports rise by 7% in October, two-thirds of shipments go to Europe
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:35:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239893
- **AI 摘要**: 美国10月液化天然气出口量同比增长7%，欧洲占出口量的三分之二。
- **原始摘要**: A total of 180 LNG carriers were dispatched

### 19. Russia plans to produce 686 bcm of gas this year — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:33:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239891
- **AI 摘要**: 俄罗斯副总理Novak表示，预计2026年俄罗斯天然气产量将达到6860亿立方米。Rosstat数据显示，2026年前9个月俄罗斯天然气产量同比增长3.2%，达到495.4亿立方米。俄罗斯经济部预测，2026年天然气产量将达683.1亿立方米，2027年为696.1亿立方米，2028年为710.5亿立方米，2029年为740.1亿立方米。
- **原始摘要**: Russia’s state statistics service Rosstat reported earlier that the country increased its total gas production by 3.2% in the first nine months of 2026 year-on-year to 495.4 bcm

### 20. Russia to continue importing gasoline in January 2027 — Novak
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:26:21 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239889
- **AI 摘要**: 俄罗斯计划在2027年1月继续进口汽油，尽管政府与石油公司合作，正在采取所有必要的措施以确保国内市场供应。
- **原始摘要**: The deputy prime minister said earlier that the situation in Russia’s fuel market remained quite challenging, though the government, in cooperation with oil companies, was taking all necessary measure...

### 21. Sanya sees sharp increase in international tourist arrivals thanks to its visa-free policy
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:20:25 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239885
- **AI 摘要**: 三亚因免签政策和航空网络扩展吸引了大量外国游客，2026年外国游客数量同比增长42%，达到135万人。
- **原始摘要**: The task of local authorities and the tourism industry is to ensure guests' comfort so they can share their vacation impressions in Hainan with friends

### 22. Russian outbound tourism grows by 5% in 2026 — tourism industry union
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:05:07 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239847
- **AI 摘要**: 俄罗斯出境旅游在2026年增长了5%-6%，俄罗斯旅游行业联合会主席Artur Muradyan在TASS新闻发布会上表示。中国和越南是俄罗斯游客增长的主要目的地。
- **原始摘要**: China and Vietnam are the two leading countries in terms of growth in tourist arrivals from Russia this year

### 23. Deposit with 37 tons of gold reserves discovered in Russia’s Transbaikal Region this year
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:53:09 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239833
- **AI 摘要**: 俄罗斯在Transbaikal地区发现了37吨黄金和13.6吨白银的金矿，俄罗斯自然资源和环境部长Alexander Kozlov表示，这将有助于缓解俄罗斯经济中战略资源的短缺。
- **原始摘要**: In addition, reserves of raw materials that are strategic and in short supply for the Russian economy have been discovered, Russian Minister of Natural Resources and Environment Alexander Kozlov added

### 24. Mayor says this year’s total investment in Moscow’s economy expected at $115 bln
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:48:52 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2239829
- **AI 摘要**: 市长表示，莫斯科今年的经济投资总额预计为1150亿美元，远超全球其他城市。
- **原始摘要**: According to Sergey Sobyanin, the Moscow economy continues to maintain positive momentum

### 25. The Economics of AI ReasoningJune 17, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 17, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cerebras.ai/blog/the-economics-of-ai-reasoning
- **AI 摘要**: 文章讨论了AI推理的经济性，未涉及具体技术或应用领域。

### 26. Investor Relations
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://zhipuai.cn/investor_relations
- **AI 摘要**: 文章标题为Investor Relations，内容与投资关系相关，明显不属于上述任何类别。

## 🏷️  时政

**82 篇文章**

### 1. Sam Altman proposes a new federal agency, says AI safety ‘requires the attention of the federal government’
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 23 Dec 2026 22:19:38 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/
- **AI 摘要**: Sam Altman建议成立一个新的联邦机构来保护公众免受人工智能风险，并确保人们从技术中受益。他认为这是人工智能发展的一个紧急时刻，因为模型在某些方面已经超过了人类。他和一些同行认为有必要减缓人工智能的进步速度。
- **原始摘要**: "Models are now smarter than people in some important ways," Altman wrote in a post on X.

### 2. Rogue dev sells unlicensed AI-slop remake of PS1 classic game that's 'buggy as hell'
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 11:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.tomshardware.com/video-games/retro-gaming/rogue-dev-sells-unlicensed-ai-slop-remake-of-ps1-classic-game-thats-buggy-as-hell-dubious-dev-omits-ai-disclosure-ships-32-of-40-advertised-levels-and-bans-critic
- **AI 摘要**: 这篇文章主要讨论了一款未经许可的PS1经典游戏的AI翻新版，存在大量bug。这与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济等类别都不相关。因此，根据给定的规则，这篇文章应归类为'时政'。
- **原始摘要**: There’s a new scam trending in the world of Steam games where a dodgy dev will publish a remaster or reboot of a classic video game with no right to do so. Team Buddies is the latest example.

### 3. SpaceX Says It Throttled Starlink Internet in Ukraine
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T22:55:27Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/briefings/spacex-says-throttled-starlink-internet-ukraine
- **AI 摘要**: SpaceX承认在乌克兰限制了星链互联网服务，称这是由于发现该服务被用于无人机战争。
- **原始摘要**: SpaceX on Wednesday acknowledged it had curbed its Starlink internet service in Ukraine earlier this year, saying it did so after learning that it was being used for drone warfare. SpaceX’s decision t...

### 4. Sam Altman Proposes Federal Agency That Sets Limits on How Smart AI Can Be
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T22:15:49Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/briefings/sam-altman-proposes-federal-agency-sets-limits-smart-ai-can
- **AI 摘要**: OpenAI CEO Sam Altman提出了一个新联邦机构的提议，该机构将设定人工智能智能的上限。这是继OpenAI在12月发布的一篇博客中也提出了类似建议后，Altman进一步描述了这一机构的具体运作方式。
- **原始摘要**: A week after meeting with lawmakers in Washington, D.C., OpenAI CEO Sam Altman on Wednesday laid out his proposal for a new federal agency designed to regulate AI. Though OpenAI released a blog earlie...

### 5. The Tech M&A Deals That Died This Year
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-22T23:59:41Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/articles/tech-m-a-deals-died-year
- **AI 摘要**: 文章主要讨论了2026年科技并购交易中的一些失败案例，提到了多个未完成的并购交易。
- **原始摘要**: The year 2026 turned out to be a booming one for tech mergers and acquisitions, from SpaceX’s $60 billion acquisition of coding startup Cursor to DoorDash’s $17 billion deal for Instacart and CrowdStr...

### 6. U.S., China extend trade truce by six months as Trump weighs AI chip export bill
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 22:12:49 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/23/trump-china-trade-truce-extension-bessent-greer.html
- **AI 摘要**: 美国和中国同意将贸易休战延长六个月至2027年7月10日。这一决定正值美国总统唐纳德·特朗普考虑一项旨在加强出口控制的两党法案之际，该法案可能引发北京方面的报复，并受到一些科技行业人士的批评。
- **原始摘要**: The U.S. and China agreed to extend their trade truce through July 10, as President Donald Trump weighs legislation tightening AI chip export controls.

### 7. ASML plans lobbying push against U.S. AI chip bill that targeted Nvidia
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 17:10:38 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html
- **AI 摘要**: ASML公司表示，他们正在通过游说来对抗针对Nvidia的美国AI芯片法案，该法案旨在限制向中国销售AI芯片。ASML位于欧洲，其机器在中国的成本高达每台1000万美元。ASML的股价在周二下跌了3%，并在第四季度整体下跌了21%。
- **原始摘要**: ASML is pushing back against U.S. legislation that could restrict its ability to sell and service certain chipmaking machines in China.

### 8. UAE ‘Spy Sheikh’ gives up 49% Trump crypto stake weeks before Democrats gain power
- **来源**: CNBC World News (TIER3)
- **发布日期**: Wed, 23 Dec 2026 16:40:33 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/23/trump-crypto-world-liberty-financial-uae-spy-sheikh.html
- **AI 摘要**: UAE情报机构负责人捐赠了特朗普家族的World Liberty Financial 49%股份给美国慈善信托，民主党即将掌控国会。
- **原始摘要**: A UAE sheikh has exited his position in the Trump family's World Liberty Financial crypto venture before Democrats take over Congress.

### 9. Trump reportedly warns AI chip export curbs risk ‘large-scale trade war’
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 11:06:44 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/23/trump-ai-chip-exports-china-trade-war.html
- **AI 摘要**: 特朗普警告限制对华芯片出口的法案可能引发大规模贸易战。美国众议院已通过了一项法案，将收紧对华先进芯片和制造设备的出口控制。中国正考虑对稀土出口实施更广泛的限制。
- **原始摘要**: U.S. President Donald Trump has reportedly warned new legislation restricting the export of advanced AI chips to China could cause a "large-scale trade war."

### 10. America's relationships and global order will be tested in 2027's electoral supercycle
- **来源**: CNBC World News (TIER3)
- **发布日期**: Wed, 23 Dec 2026 07:17:30 GMT (昨天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cnbc.com/2026/12/23/2027-elections-france-nato-ukraine.html
- **AI 摘要**: 文章讨论了2027年法国和意大利的选举对欧洲联盟的影响，以及右翼政党在北约和对乌克兰的支持上的分歧。文章主题与国际政治相关。
- **原始摘要**: From the U.S. midterms to the ousting of Spain's longstanding government, 2026 was a pivotal year in global politics.

### 11. Georgian premier says EU ruined Ukraine
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 23:32:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240297
- **AI 摘要**: 格鲁吉亚总理表示，欧盟在2013年拒绝向乌克兰提供贷款，导致乌克兰陷入困境，并引发了 Maidan 戒严。他批评欧盟使用了与乌克兰相同的方法来破坏该国。
- **原始摘要**: According to Irakli Kobakhidze, Ukraine was artificially driven into a dead end in 2013, when the EU refused to grant it a loan, thus triggering protests

### 12. Israeli defense minister seeks prosecution of Netanyahu over order to strike Iran
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 23:20:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240289
- **AI 摘要**: 以色列国防部长Avigdor Liberman呼吁对前总理Benjamin Netanyahu提起刑事诉讼，称后者在2022年12月9日下令对伊朗进行军事打击时，准备牺牲数百名士兵和平民以保全自己和维持权力。
- **原始摘要**: Avigdor Liberman said that former Prime Minister Benjamin Netanyahu was prepared to sacrifice hundreds of soldiers and civilians just to save himself and stay in power

### 13. Tanker attacks near Basra not launched from Iraqi territory — government commission
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 22:43:49 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240285
- **AI 摘要**: 伊拉克政府特别委员会调查后确认，近期在伊拉克巴士拉附近海域对油轮的袭击并非来自伊拉克领土。该委员会表示，袭击始于12月10日，影响了载有重油的外国船只。委员会正在调查袭击的起源。
- **原始摘要**: Alsumaria TV said that "the investigation is ongoing to determine where the attacks originated"

### 14. Utility worker injured in Ukrainian drone attack on Energodar — mayor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 22:28:33 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/emergencies/2240281
- **AI 摘要**: 乌克兰武装部队对Zaporozhye核电站附近的Energodar市基础设施进行无人机攻击，导致一名市政供水和供暖工人受伤。
- **原始摘要**: The man was hospitalized to a local medical unit

### 15. Clinton speaks highly of Lavrov’s diplomatic qualities
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:48:08 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240263
- **AI 摘要**: 文章内容主要关于Hillary Clinton对俄罗斯外长Sergey Lavrov的评价，包括其外交能力及英语水平。这与军事技术、经济、时政等主题无关，应归类为时政。
- **原始摘要**: Former US Secretary of State Hillary Clinton also noted that Sergey Lavrov’s English is "superb"

### 16. Lavrov, Arab ministers see no progress in implementing Gaza ceasefire agreements
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 21:24:52 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240255
- **AI 摘要**: 俄罗斯外长和阿拉伯部长在讨论以色列-巴勒斯坦冲突时指出，Gaza停火协议的执行没有取得显著进展，人道主义状况进一步恶化。
- **原始摘要**: The diplomats stressed the importance of "putting an end to the illegal activities of Israeli settlers in the West Bank"

### 17. Foreign ministers of Russia, Syria support more active economic cooperation
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:58:59 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240247
- **AI 摘要**: 俄罗斯外长拉夫罗夫和叙利亚外长阿萨德·沙拜纳在第七次俄阿合作论坛期间会面，讨论了加强政治对话和贸易及经济合作的问题。双方表示将继续在联合国和其他多边框架内保持密切协调。
- **原始摘要**: Sergey Lavrov and Asaad al-Shaibani discussed topical international and regional issues and confirmed their mutual commitment to continue close coordination at the UN and in other multilateral formats

### 18. Number of displaced people in Yemen could top 800,000 by May 2027 — UN
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:53:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240245
- **AI 摘要**: 联合国表示，自8月冲突加剧以来，约43万 Yemen人被迫逃离家园。该机构预计，到2027年5月，这一数字可能超过80万。同时，已有6000人在吉布提和索马里寻求国际保护。
- **原始摘要**: The UN previously reported that nearly 430,000 people had been displaced inside Yemen since early August

### 19. Russia eyes creation of petroleum products center in Egypt — Shoigu
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:42:35 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240235
- **AI 摘要**: 俄罗斯考虑在埃及设立石油产品和粮食存储及加工中心，以支持BRICS多边战略储备。
- **原始摘要**: Moscow is eyeing this initiative "in particular in the context of efforts of the Russian Federation for establishment of multilateral strategic reserves within BRICS," the Russian Security Council sec...

### 20. Russia considering cooperation with Egypt in nuclear sphere — Security Council
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:40:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240233
- **AI 摘要**: 俄罗斯考虑与埃及在核领域合作，俄罗斯安全理事会秘书长表示，俄罗斯正在考虑与埃及进一步在和平核开发领域进行互动，包括Rosatom公司和俄罗斯工业区在苏伊士运河经济区的问题。
- **原始摘要**: The nuclear power plant in Egypt is being built with the assistance of Russian specialists

### 21. Russia hopes to send humanitarian aid convoy to Alyoshki before New Year — Kremlin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:39:28 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240231
- **AI 摘要**: 俄罗斯希望在年底前向乌克兰哈尔科夫地区的一个地点运送人道主义援助 convoy。克里姆林宫发言人表示，该计划已经多次提出，但需要时间来解决所有细节。
- **原始摘要**: The issue has been raised on a number of occasions, Dmitry Peskov said

### 22. Russia to honor holiday truces but will respond to any violations by Ukraine — Kremlin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:15:50 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240221
- **AI 摘要**: 俄罗斯表示，将遵守与乌克兰的圣诞节和新年停火协议，但将立即回应任何违反协议的行为。俄罗斯总统新闻秘书强调，俄罗斯将遵守协议。
- **原始摘要**: Dmitry Peskov stressed that Russia will abide by the agreement

### 23. Putin presents state awards to Russia's most outstanding citizens
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 20:08:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2240217
- **AI 摘要**: 文章内容主要描述了普京总统在颁奖典礼上表扬了俄罗斯最杰出的公民，强调了俄罗斯文化在这些杰出公民的带领下得到了很好的发展。文章没有提到任何与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济或时政相关的内容。
- **原始摘要**: The head of state noted that the Russian culture is in good hands

### 24. Lavrov, top Iraqi diplomat call for preventing military operations in Persian Gulf
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:59:58 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240209
- **AI 摘要**: 俄罗斯外长拉夫罗夫和伊拉克外长傅杜·侯赛因在第七次俄罗斯-阿拉伯合作论坛期间会面，呼吁防止波斯湾地区大规模军事行动的重新开始，重点讨论了伊朗局势。
- **原始摘要**: The parties held a thorough exchange of views on key aspects of the international and regional agenda, with a focus on the situation surrounding Iran

### 25. SpaceX reports massive unauthorized use of Starlink by Ukrainian drones
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:52:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240205
- **AI 摘要**: SpaceX报告称，乌克兰使用Starlink卫星服务进行无人机战争的行为超出了授权范围。该公司表示，乌克兰在2026年10月中期使用了Starlink卫星服务的线路进行无人机作战，但乌克兰和美国政府都没有采购过航空服务，SpaceX也从未同意提供。SpaceX为了防止滥用，将乌克兰Starlink卫星服务的通信速度设置为80英里每小时，这是乌克兰的最高道路限速。
- **原始摘要**: The document says that in mid-October 2026, the company learned the lines on the Ukraine Group Service Plan could be being used for drone warfare

### 26. Russian doctors perform over 100 complex surgeries during December Sudan mission
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:49:20 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2240203
- **AI 摘要**: 俄罗斯医生在2026年12月的为期两周人道主义任务中，在苏丹港口城市进行了大约1000例患者治疗和超过100例复杂手术。
- **原始摘要**: The Russian Embassy said that a group of Russian doctors treated about 1,000 local residents

### 27. Ukrainian missile targeting northwest Russia probably flew through NATO territory — expert
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:30:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2240191
- **AI 摘要**: 俄罗斯军事专家表示，乌克兰可能通过北约国家的领土发射了击落俄罗斯利哈乔夫地区导弹。专家认为，乌克兰不可能仅通过本国领土发射该导弹，最有可能是Flamingo型号。
- **原始摘要**: Igor Potapov said that Ukraine could not have routed this missile exclusively over its own territory

### 28. Kiev steps up attacks on buses in Russia following receipt of EU loan — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:17:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240185
- **AI 摘要**: 俄罗斯外长助理表示，自乌克兰获得欧盟贷款后，基辅对俄罗斯客车的攻击次数增加，导致103人死伤。
- **原始摘要**: In November, the number of attacks reached 57, leaving 103 people dead or injured, Russian Foreign Ministry's Ambassador-at-Large Rodion Miroshnik said

### 29. State award ceremony hosted by Putin underway at Kremlin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 19:09:47 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2240179
- **AI 摘要**: 俄罗斯总统普京在克里姆林宫主持了国家奖颁奖仪式，包括文化、科学、教育、医学、体育、工业、金融、手工艺等多个领域的杰出人士。
- **原始摘要**: The Russian president hosts state award ceremonies regularly

### 30. Most strikes on buses recorded along Novorossiya Highway in DPR, LPR — Russian diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:54:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240175
- **AI 摘要**: 俄罗斯外交部长助理表示，自今年年初以来，乌克兰对俄罗斯客车的袭击导致95名平民死亡，包括5名儿童，另有近600人受伤，其中40人是儿童。袭击主要发生在顿涅茨克人民共和国（DPR）和卢甘斯克人民共和国（LPR）的Novorossiya高速公路沿线。
- **原始摘要**: Rodion Miroshnik earlier told TASS that Ukrainian strikes on passenger vehicles had killed 95 civilians, including five children, since the beginning of the year, while almost 600 others, among them 4...

### 31. CAS rejects Russia’s request on participation in international biathlon competitions
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:32:52 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/sports/2240143
- **AI 摘要**: CAS拒绝了俄罗斯生物定向运动联合会关于参加国际比赛的请求。根据IBU宪章，CAS无权解决俄方和俄方组织的争议，俄方运动员和残疾人运动员没有资格向CAS起诉IBU。
- **原始摘要**: In accordance with the IBU Constitution, CAS has no jurisdiction to rule on the RBU and RPC claims and the Russian athletes and para-athletes have no standing to sue the IBU at CAS

### 32. Russian Pacific Fleet holds more than 2,400 military-political events in 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:31:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2240141
- **AI 摘要**: 俄罗斯太平洋舰队在2026年举办了超过2400场军事政治活动，其中包括庆祝二战胜利81周年和俄罗斯海军成立330周年及俄罗斯海军成立295周年的活动。
- **原始摘要**: Dmitry Artyomov added that the fleet also held events in honor of the 81st anniversary of Victory in the Great Patriotic War against Nazi Germany

### 33. Egypt open to working with Russia on Iranian settlement — top diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:20:45 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240131
- **AI 摘要**: 埃及外长表示，埃及愿意与俄罗斯合作解决伊朗问题。俄罗斯安全委员会秘书长表示，中东地区存在‘非常危险的趋势’，包括也门、苏丹和黎巴嫩的情况。埃及外长表示，埃及愿意与俄罗斯合作寻找解决伊朗问题的方法。
- **原始摘要**: Sergey Shoigu said that "a very dangerous trend" is currently being observed in the Middle Eastern region, given the situations in Yemen, Sudan and Lebanon

### 34. Houthis report Saudi air strike on four industrial facilities near Sanaa
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:20:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240133
- **AI 摘要**: 沙特空袭导致 Yemen Sanaa 省四个正在建设的工业设施受损，造成三名平民受伤。Houthis 控制的 Al Masirah 电视台报道了这一事件。
- **原始摘要**: Three civilians were wounded in the attack on one of the facilities

### 35. Russia-Vietnam cultural exchanges in 2026 strengthened ties — Science and Culture center
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 18:19:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2240129
- **AI 摘要**: 文章内容主要涉及俄罗斯与越南之间的文化交流活动，强调了2026年文化交流对两国合作关系的加强。未提及任何AI技术相关内容。
- **原始摘要**: Vladimir Murashkin said the year, now drawing to a close, had featured a series of major events

### 36. US could move on Cuba in early 2027 — portal
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:49:41 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240107
- **AI 摘要**: 文章内容与AI技术无关，主要讨论了美国与古巴的关系和潜在军事行动的可能性。因此，最合适的类别是时政。
- **原始摘要**: According to the report, possible Cuban government overthrow scenarios were discussed in the course of closed meetings at US President Donald Trump’s Mar-a-Lago estate

### 37. Russian MFA comments on Ukraine talks, holiday ceasefires, nuclear deterrence
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:36:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240101
- **AI 摘要**: 俄罗斯副外长表示，传统核威慑在全球范围内正在减弱。他指出，目前没有空间让欧洲的‘大规模战争’支持者参与俄罗斯、美国和乌克兰之间的三边会谈。他还提到，目前的假期停火协议的执行完全取决于基辅及其支持者。俄罗斯副外长还强调，俄罗斯始终履行其承诺。
- **原始摘要**: Russian Deputy Foreign Minister Sergey Ryabkov noted that traditional nuclear deterrence is currently faltering worldwide

### 38. Putin to meet representatives of major businesses — Kremlin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:25:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/economy/2240097
- **AI 摘要**: 俄罗斯总统普京将与主要企业代表举行闭门会议，尽管会议通常保密。总统将在会议上发表讲话，尽管会议通常保密。
- **原始摘要**: The Russian president will deliver an introductory speech at the meeting, despite its traditionally closed format, Dmitry Peskov said

### 39. No talk of normalization in Gaza, crisis shows no signs of easing, says Lavrov
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:22:21 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240095
- **AI 摘要**: 俄罗斯外长拉夫罗夫表示，加沙局势没有恢复正常的基础，人道主义危机正在恶化，平民仍在死亡。他指出，尽管2025年10月达成的停火协议和联合国安全理事会决议得到了认可，但加沙的人道主义危机依然严重，受到对基本援助的限制。
- **原始摘要**: The Russian foreign minister added that the situation in the West Bank is also deteriorating rapidly

### 40. Twenty-one people die from cold in Gaza since start of winter
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:16:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240087
- **AI 摘要**: 文章内容与AI技术无关，主要报道了加沙地区因寒冷天气导致的死亡事件。
- **原始摘要**: The report says among the 21 killed by inclement weather, there are five children, including a 12-day-old baby

### 41. IN BRIEF: Kremlin briefing covers ceasefire prospects, dialogue with Europe
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 17:06:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240085
- **AI 摘要**: 本文报道了俄罗斯总统办公厅主任德米特里·佩斯科夫在圣诞节期间的简报，提到了俄罗斯对乌克兰可能违反圣诞节停火协议的回应，并讨论了与欧洲国家的对话以及乌克兰国内政治局势对和平谈判的影响。
- **原始摘要**: The Russian military will respond immediately and on a large scale to any attempts by Ukraine to violate the Christmas ceasefire, Dmitry Peskov said

### 42. First Russia-Arab summit remains on agenda — Lavrov
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:59:51 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240081
- **AI 摘要**: 俄罗斯外长表示，由于地区局势，原定的首场俄罗斯-阿拉伯峰会已推迟，但仍然列入议程。
- **原始摘要**: The event was postponed due to the situation in the region, the Russian top diplomat recalled

### 43. Current State Duma has passed 164 laws so far — speaker
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:42:09 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240079
- **AI 摘要**: 俄罗斯国家杜马自秋季会议开始以来已通过164项联邦法律，其中社会政策领域通过了41项，包括保护公民权利和儿童健康的相关法律。经济领域通过了40项法律，预算和财政领域通过了26项法律，国防和安全领域通过了21项法律。国际合作领域通过了19项国际条约。
- **原始摘要**: According to Vyacheslav Volodin, 41 federal laws were passed in the sphere of social policy

### 44. NATO spy plane circles Russia’s westernmost exclave for over four hours
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:39:56 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240077
- **AI 摘要**: 北约侦察机在俄罗斯最西端的加里宁格勒地区盘旋了超过4个小时，该地区位于波罗的海沿岸。
- **原始摘要**: The Bombardier ARTEMIS II aircraft circled the Kaliningrad Region several times and is returning back to base at the moment

### 45. Putin, Tokayev talked for more than 1.5 hours — Kremlin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:18:44 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240073
- **AI 摘要**: 俄罗斯总统普京与哈萨克斯坦总统托卡耶夫在欧亚经济联盟峰会期间进行了超过1.5小时的会谈。此次会谈涉及双边贸易和经济关系的战略伙伴关系，需要在最高层监督所有正在进行的合作过程。
- **原始摘要**: The scale of bilateral trade and economic relations, as well as the strategic partnership, dictates the need for close oversight of all ongoing cooperation processes at the highest level, Dmitry Pesko...

### 46. Russian deputy foreign minister sees no prerequisites for returning to arms control issue
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:09:32 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240069
- **AI 摘要**: 俄罗斯副外长表示，目前没有政治前提条件回到军控对话。他指出，未来可能需要采取一些修改后的方法来处理军控问题，考虑到当前时期的许多教训。
- **原始摘要**: "In the future, certain modified approaches to the task of arms control will likely be required, taking into account the numerous lessons of the current period," Sergey Ryabkov stated

### 47. Russia, China won’t give in to West’s 'foolish whims' in nuclear sphere — senior diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:40:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240055
- **AI 摘要**: 俄罗斯副外长表示，俄罗斯和中国不会屈服于西方在太空武器限制方面的‘愚蠢幻想’。俄罗斯和中国的联合草案缺乏具体措施，没有验证措施，并且没有充分解决反卫星武器的问题。
- **原始摘要**: According to Sergey Ryabkov, the West hasn't come up with anything better, compared to a joint draft document by Moscow and Beijing on restricting weapons in space

### 48. Deputy defense chief names most sought-after weapons in special op area
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:35:41 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2240047
- **AI 摘要**: 俄罗斯副国防部长Alexander Sanchik在特别军事行动区域中提到，防空系统、飞机、直升机和无人系统是最受欢迎的武器和装备类型。
- **原始摘要**: According to Army General Alexander Sanchik, the Russian equipment deployed in the special military operation area has proven its effectiveness in combat

### 49. West’s public denials of seeking strategic defeat for Russia are unconvincing — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:30:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240045
- **AI 摘要**: 俄罗斯副外长表示，尽管西方国家在公开上否认要对俄罗斯造成战略打击，但其实他们并没有放弃这样的企图。俄罗斯副外长Sergey Ryabkov指出，西方国家并未放弃对俄罗斯造成战略打击的努力。
- **原始摘要**: Russian Deputy Foreign Minister Sergey Ryabkov refrained from "predicting the extent of the possible inadequacy of further steps taken by London and Paris"

### 50. Russian Olympic figure skating gold medalist Zagitova retires from sport at age 24
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:22:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/sports/2240037
- **AI 摘要**: 俄罗斯花样滑冰金牌得主Zagitova宣布退役，她在2018年奥运会上获得金牌。她在新闻发布会上表示，她将继续参加花样滑冰表演，但不会继续参加正式比赛。
- **原始摘要**: Alina Zagitova said that she would continue participating in figure skating ice shows

### 51. Russian Defense Ministry working to increase production capacity — deputy minister
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:03:33 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2240007
- **AI 摘要**: 俄罗斯国防部长助理表示，俄罗斯国防部正在与国防工业综合体企业合作，以增加反无人机系统的生产量。这一举措旨在提高军队的交付量。
- **原始摘要**: This work is being done to increase the volume of deliveries of anti-UAV systems, Alexander Sanchik specified

### 52. Moscow mayor reports city's birth rate above national average
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:54:52 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240005
- **AI 摘要**: 莫斯科市长表示，莫斯科的出生率高于全国平均水平，并且甚至超过了像上海这样的大城市。
- **原始摘要**: Moscow ranks in the top third of Russian regions in terms of birth rates, Sergey Sobyanin revealed

### 53. Russian army expands list of units in which new equipment is being tested
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:35:08 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2239975
- **AI 摘要**: 俄罗斯军队扩大了测试新设备的单位名单，包括直接参与战斗的人员。俄罗斯副国防部长亚历山大·桑奇克卡克表示，为了加快测试和评估过程，已经增加了参与测试的单位数量。
- **原始摘要**: A large number of specialists were brought in for reviewing proposals submitted by manufacturers, including those directly participating in combat operations

### 54. Moscow faces task of developing in challenging environment — mayor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:33:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239971
- **AI 摘要**: 莫斯科市长表示，莫斯科在西方国家的经济封锁和高通胀环境下，正努力确保经济正常发展。市长指出，莫斯科展现出的韧性是国家安全和国防潜力的重要基础。
- **原始摘要**: Moscow is demonstrating resilience, which serves as a significant foundation for the country's security and support for its defense potential, Sergey Sobyanin noted

### 55. Attempts to address Arctic issues without Russia futile — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 14:09:23 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239923
- **AI 摘要**: 俄罗斯外长表示，由于缺乏政治对话和实际措施，西方在北极理事会中的信任已经削弱，因此在没有俄罗斯参与的情况下解决北极问题的努力是徒劳的。
- **原始摘要**: According to the statement, the "greatest problem" facing the Council’s operations is the erosion of trust

### 56. Europe needs to step out of comfort zone, offer lifting of Russia sanctions — media
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:58:02 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2239903
- **AI 摘要**: 文章讨论了欧洲国家在与俄罗斯讨论新的安全框架时需要走出舒适区，并提出逐步解除制裁和建立共同安全机制的建议。
- **原始摘要**: Foreign Policy magazine added that "a conversation about a new security framework has acquired urgency even in European capitals"

### 57. Missile alert lifted in Russia’s Leningrad Region after projectile destroyed
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:17:10 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/emergencies/2239875
- **AI 摘要**: 俄罗斯拉登堡地区解除导弹警报，原因是防空系统摧毁了一个空中目标。该地区负责人表示，一个单个导弹在拉多加湖附近被发现。
- **原始摘要**: The head of the regional committee on information policy said that a single projectile had been detected near Lake Ladoga

### 58. Russia sees no positive changes in Western Arctic policy — Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:09:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239855
- **AI 摘要**: 俄罗斯外长表示，西方国家正在将北极地区从一个低紧张区转变为新的军事冲突潜在场所。俄罗斯认为西方国家的政策没有改善。
- **原始摘要**: Vladislav Maslennikov stressed that Western countries were rapidly turning the Arctic from a low-tension zone into a new arena of confrontation and potential military conflict

### 59. Press review: Kushner urges Europe-Moscow talks as Ukraine's EU bid divides bloc
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:00:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/pressreview/2239747
- **AI 摘要**: 文章主要讨论了美国对欧洲和俄罗斯之间的直接谈判的呼吁，以及乌克兰加入欧盟前景对欧洲内部的分歧。文章并未涉及AI技术相关内容，因此应归类为时政。
- **原始摘要**: Top stories from the Russian press on Wednesday, December 23rd

### 60. Ukraine’s national debt deemed unsustainable, new IMF tranche: what is known
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:54:42 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2239843
- **AI 摘要**: 文章主要讨论了国际货币基金组织对乌克兰债务问题的看法，认为乌克兰的公共债务仍然不可持续，需要采取果断措施来恢复债务可持续性。文章还提到了国际货币基金组织向乌克兰提供了16亿美元的贷款支持。
- **原始摘要**: According to IMF experts, Ukraine’s sovereign debt requires restructuring

### 61. Conflicts in Arab world can only be resolved by diplomatic means, says Lavrov
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:52:49 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239835
- **AI 摘要**: 俄罗斯外长拉夫罗夫表示，阿拉伯世界的冲突只能通过政治和外交手段解决，他强调了在第七次俄阿合作论坛会议上的重点议题，包括波斯湾地区的局势，以及巴勒斯坦-以色列冲突、黎巴嫩、也门、苏丹和利比亚的危机。
- **原始摘要**: The Russian foreign minister expressed hope that the participants in the seventh session of the Russian-Arab Cooperation Forum would be able to arrive at a shared vision for additional efforts to reso...

### 62. EW systems supplied regularly to Russian battlegroups — deputy defense minister
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:52:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2239831
- **AI 摘要**: 俄罗斯国防部副部长Sanchik表示，电子战系统正在定期被交付给俄罗斯军队的联合部队单位。Sanchik称，这些系统包括Sosedka、Peroyed和Obereg等，并且这些系统一直在有效运行并提供给部队。
- **原始摘要**: The product line is quite broad, Alexander Sanchik said

### 63. Another 13 drones downed while approaching Moscow — mayor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:46:15 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239827
- **AI 摘要**: 莫斯科市长表示，2022年12月23日，莫斯科地区有13架无人机被防空系统摧毁。这是自2022年12月22日以来，莫斯科地区被无人机接近期间，防空系统摧毁的第13架无人机。市长还表示，从2022年12月22日18:00（莫斯科时间）到2022年12月23日10:00（莫斯科时间），共有581架无人机接近莫斯科地区。大部分无人机在远离莫斯科地区的防空系统中被中和。
- **原始摘要**: A total of 581 drones flew toward the Moscow Region from 6:00 p.m. Moscow time on December 22 until 10:00 a.m. Moscow time on December 23

### 64. What we know about Ukrainian drone attacks on Russian regions, 852 UAVs downed, two killed
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:45:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239825
- **AI 摘要**: 俄罗斯国防部称，俄军拦截并摧毁了乌克兰在俄罗斯地区使用的852架固定翼无人机，造成两人死亡。
- **原始摘要**: A Ukrainian drone attack injured a doctor and an ambulance driver in the Tokmaksky Municipal District of the Zaporozhye Region

### 65. US may attack Iran again sometime before January 3 — Tucker Carlson
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:31:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2239821
- **AI 摘要**: 美国政治记者Tucker Carlson表示，在与以色列总理Gadi Eisenkot的会议上，美国国防部长Pete Hegseth提议在1月3日前对伊朗的民用能源基础设施进行攻击。Tucker Carlson认为，这一提议是‘极其危险的’。
- **原始摘要**: The journalist added that those who have heard of Hegseth’s plans consider them "criminally reckless"

### 66. EU churns out sanctions trying to hinder development of Russian Arctic — Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:31:15 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2239819
- **AI 摘要**: 欧盟试图通过新的非法制裁来阻碍俄罗斯北极的发展，俄罗斯外交部副部长指出，欧盟的北极战略现在更侧重于安全问题而非环保。
- **原始摘要**: Vladislav Maslennikov highlighted that the EU’s updated Arctic strategy "places the emphasis not on the environmental dimension, as was previously the case, but rather on security issues"

### 67. Situation on Russian-Polish border has stabilized
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:25:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2239817
- **AI 摘要**: 俄罗斯波罗的海沿岸与波兰边境的情况已经稳定下来，地区海关办公室负责人表示，目前没有车辆或乘客在两个方向上排队，尽管进入俄罗斯的车辆数量有所增加。海关官员正在努力应对增加的工作量。
- **原始摘要**: Oksana Ivanova, head of the public relations department at the regional customs office, said that there are no queues in either direction

### 68. Arab League to judge new Israeli government by its actions in Gaza — secretary-general
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 12:20:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2239795
- **AI 摘要**: 阿拉伯联合酋长国表示，以色列新政府的行为将在加沙和西岸进行评估，而不是立即做出判断。阿拉伯联合酋长国秘书长纳比尔·法希姆表示，阿拉伯联合酋长国对以色列新政府的一些声明表示担忧，但会根据他们在加沙和西岸的行动进行评估。
- **原始摘要**: Nabil Fahmy also noted that some statements by Israel's new government cause deep concern

### 69. Iraq says attacks on tankers near Basra have not affected oil exports
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 24 Dec 2026 02:41:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240325
- **AI 摘要**: 伊拉克石油部长发言人表示，对巴士拉附近船只的袭击并未影响该国的石油和石油产品出口。发言人称，如果伊拉克船只继续遭受袭击，未来出口操作将受到负面影响。
- **原始摘要**: Iraqi Oil Ministry Spokesman Salim al-Rikabi noted that if attacks on tankers chartered by the Iraqi side continue, "this will certainly have a negative impact on future export operations"

### 70. Europeans reached out to Russia to resume security dialogue — Axios source
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 24 Dec 2026 01:58:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240323
- **AI 摘要**: 据Axios报道，美国一名政府官员称，欧洲国家最近与俄罗斯就恢复欧洲与俄罗斯之间的安全对话进行了接触。这位官员表示，美国和欧洲国家在达成欧洲与俄罗斯之间的安全协议上的立场比乌克兰领导人认为的要接近。
- **原始摘要**: According to the portal, the positions of the United States and European countries on reaching a security agreement between Europe and Russia are much closer than the Ukrainian leadership believes

### 71. Ukrainian forces shell DPR five times in past 24 hours, injuring three
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 24 Dec 2026 00:52:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240317
- **AI 摘要**: 俄罗斯新闻机构TASS报道，乌克兰军队在过去24小时内对顿涅茨克人民共和国（DPR）发动了五次炮击，造成三名平民受伤。TASS新闻机构称，乌克兰军队发射了五枚弹药，损坏了一辆轿车。
- **原始摘要**: Three civilians were reported injured

### 72. Trump says he is in no rush to decide on resuming operations against Iran — Axios
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 24 Dec 2026 00:43:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2240315
- **AI 摘要**: 美国总统唐纳德·特朗普在Axios采访中表示，美国政府正在考虑对伊朗进行军事行动的可能性，但认为无需急于做出决定。
- **原始摘要**: The US leader was asked about plans to carry out strikes against the Islamic Republic

### 73. Ceasefire announced by Putin for Christmas takes effect
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 24 Dec 2026 00:10:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2240311
- **AI 摘要**: 俄罗斯总统普京宣布的圣诞停火命令在特别军事行动区内生效。停火命令将持续到2026年12月25日莫斯科时间午夜12点（2026年12月25日格林尼治时间下午9点）。
- **原始摘要**: The Russian Defense Ministry stated that the command of the Joint Group of Forces in the special military operation zone has issued orders to ensure a complete ceasefire along the entire line of comba...

### 74. Analysis: 2027, the year of unfinished wars?
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 16:47:15 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.defensenews.com/global/europe/2026/12/23/analysis-2027-the-year-of-unfinished-wars/
- **AI 摘要**: 文章讨论了2027年的战争状况，指出战争尚未结束，停火脆弱，敌对势力依然存在。文章分析了伊朗、以色列、俄罗斯、哈马斯和真主党等国家或组织的情况。文章并未涉及AI技术相关内容。
- **原始摘要**: The world enters 2027 with wars unfinished, ceasefires fragile and adversaries still standing, exposing the inability of the United States, its ally Israel or Russia to turn military dominance into la...

### 75. The Debate of MCP vs. CLI Centers on SpeedApril 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cerebras.ai/blog/MCPvsCLI
- **AI 摘要**: 文章讨论了MCP与CLI中心之间的速度辩论，与具体行业落地的产品或解决方案无关。

### 76. 北京公安备 11010802041394 号
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: 时政
- **链接**: https://beian.mps.gov.cn/#/query/webSearch
- **AI 摘要**: 文章标题为北京公安备 11010802041394 号，内容与AI技术无关。

### 77. Welcoming Bill Nash as CFOBill brings extensive financial leadership experience from some of the most technically ambitious and fast-moving companies in autonomy, aerospace, and life sciences.JUL 02 '261X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.1x.tech/discover/bill-nash-cfo
- **AI 摘要**: Bill Nash 将担任 CFO 职位，拥有在自动驾驶、航空航天和生命科学领域技术最先进且发展迅速的公司中的丰富财务管理经验。

### 78. 2023-12-30As Walker S Strikes the Gong, UBTECH Robotics Becomes the First Humanoid Robot  Company Listed on the Main Board of the HKEX
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/498758766067781
- **AI 摘要**: UBTECH Robotics成为首家在港交所主板上市的人形机器人公司。

### 79. 2023-09-01UBTECH Robotics to Play a Key Role in Hosting the IEEE RO-MAN 2024
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/473378826465349
- **AI 摘要**: UBTECH Robotics将在IEEE RO-MAN 2024上扮演重要角色。

### 80. 2024-12-20燧原科技万卡集群建成，助推庆阳建设中国算力高地2024年12月20日，甘肃省庆阳市——“2024中国算谷数字产业发展大会”今日召开，甘肃省委常委、常务副省长程晓波、国家数据局副局长夏冰、国家发改委高技术司二级巡视员阮高峰、国家信息中心主任徐强、庆阳市委书记黄泽元、庆阳市委副书记、市长周继军等领导出席了大会。本次大会以“‘中国算谷 智慧庆阳’AI赋能产业变革城市转型”为主题，旨在加快推进全国一体化算力网络国家枢纽节点（甘肃）庆阳数据中心集群建设了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-12-20
- **AI 摘要**: 甘肃省庆阳市召开2024中国算谷数字产业发展大会，推进全国一体化算力网络国家枢纽节点（甘肃）庆阳数据中心集群建设。

### 81. 2024-07-04专注为通用人工智能算力底座筑基 燧原科技连续五年参加世界人工智能大会2024年7月4日，中国上海——由外交部、国家发展和改革委员会、教育部、科学技术部、工业和信息化部、国家互联网信息办公室、中国科学院、中国科学技术协会和上海市人民政府共同主办的2024世界人工智能大会（WAIC 2024）正式开幕。致力于为通用人工智能打造算力底座的燧原科技以 “芯火燎原”为主题，连续第五年参会。大会期间，燧原科技不仅在展台现场（H2馆C109）展示了智算中心落地案例和里程碑系列产了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-07-04
- **AI 摘要**: 燧原科技连续五年参加世界人工智能大会，展示智算中心落地案例和里程碑系列产品。

### 82. 2026-12-02壁仞科技（06082.HK）纳入恒生科技指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.birentech.com/news//news/hlty33fkiudtc0dyuewh7obu/
- **AI 摘要**: 文章标题为《2026-12-02壁仞科技（06082.HK）纳入恒生科技指数》，内容与AI技术无关。

## 🏷️  AI应用

**56 篇文章**

### 1. 物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 23 Dec 2026 10:32:35 +0000 (今天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/519067.html
- **AI 摘要**: 物原科技发布TensorAxiom，通过统一的物理公理预训练模型，实现了工业级精度的12个领域30项仿真任务，并实现了约千倍的仿真加速。
- **原始摘要**: TensorAxiom 探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度

### 2. AGI生命科学决战打响！国产125B模型多项评测超越GPT-6.2 Astra
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 23 Dec 2026 05:21:23 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/518952.html
- **AI 摘要**: 无界前沿发布生物信息大模型FX-Bio-1215，该模型在多项内外部测评基准上位居榜首，覆盖基因组、转录组等20余种细分方向。该模型的研发与应用验证得到了深势科技的支持，实现了数据本地闭环，提高了科研效率。
- **原始摘要**: 覆盖基因组、转录组、蛋白质组学等20余种细分方向。

### 3. Keychron's G6 HE Ultralight wireless gaming mouse is now available for pre-order — just 49 grams with 8K polling and 40K DPI
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 21:36:57 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/peripherals/gaming-mice/keychrons-g6-he-ultralight-wireless-gaming-mouse-is-now-available-for-pre-order-just-49-grams-with-8k-polling-and-40k-dpi
- **AI 摘要**: 本文介绍了Keychron G6 HE无线游戏鼠标，其重量仅为49克，支持8K采样率和40K DPI。
- **原始摘要**: Place your pre-order for Keychron's latest gaming mouse. The G6 HE Ultralight mixes hall-effect switches with a 49-gram mouse.

### 4. Palo Alto Networks to acquire Terra Security to tackle AI security threats
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 23 Dec 2026 18:12:10 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/
- **AI 摘要**: Palace Networks 收购 Terra Security 以应对 AI 驱动的安全威胁。Terra Security 提供的产品能够通过 AI 代理和人类模拟网络和应用程序的攻击，以发现安全漏洞。Palo Alto 计划将 Terra 的软件集成到其产品组合中，以增强其防御 AI 驱动攻击的能力。
- **原始摘要**: Palo Alto Networks said the purchase will help organizations patch security flaws before AI attackers can exploit them.

### 5. Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 23 Dec 2026 16:43:29 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/
- **AI 摘要**: 文章提到Cloudflare报告了自2025年10月以来，其网络安全响应团队的呼叫量增加了3000%，主要是由于AI黑客使用自主工具进行攻击。文章指出，这些攻击由各种威胁行为者执行，包括国家行为者，他们利用这些工具来攻击政府目标。
- **原始摘要**: AI-powered hacking tools are allowing attackers, including nation-states, to accelerate their campaigns and exploit overlooked security weaknesses.

### 6. Power grid bottlenecks are already slowing China's massive 34-gigawatt AI data center buildout in Inner Mongolia
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 16:20:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/power-grid-bottlenecks-are-already-slowing-chinas-massive-34-gigawatt-ai-data-center-buildout-in-inner-mongolia-substation-lags-threaten-goals-despite-300-gigawatts-of-power-capacity
- **AI 摘要**: 本文提到中国内蒙古地区大规模的34吉瓦AI数据中心建设因电力供应瓶颈而受阻，尽管该地区已有300吉瓦的电力容量。
- **原始摘要**: Inner Mongolia has abundant electricity generation capacity, but its local power distribution infrastructure cannot expand fast enough to accommodate demand from new data centers.

### 7. Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 14:30:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/pc-components/gpu-drivers/community-made-noexcuse-mod-brings-6x-ml-multi-frame-generation-and-rx-9000-upscaling-to-amd-rx-6000-and-7000-gpus-works-on-rx-9000-cards-too
- **AI 摘要**: 本文介绍了一个由社区制作的NoExcuse mod，它为AMD RX 6000和7000系列GPU带来了6倍的ML多帧生成和RX 9000的超分辨率升级。
- **原始摘要**: NoExcuse-FG upscaler blesses AMD 7000 and 6000 cards with ML-powered multi-frame generation up to 6X — SR variant also upgrades FSR upscaling

### 8. Latest SteamOS preview makes Nvidia GPUs workable at last
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 13:18:13 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/software/linux/latest-steamos-preview-makes-nvidia-gpus-workable-at-last-near-stable-support-comes-with-the-caveat-of-an-awkward-installation-process
- **AI 摘要**: 这篇文章讨论了SteamOS预览版使Nvidia GPU的工作状态变得稳定，但安装过程仍然有些笨拙。这与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术或经济无关。因此，最合适的类别是AI应用。
- **原始摘要**: Valve bills SteamOS 3.10.2 as "a small update," but Reddit users say it unlocks near-stable Nvidia GPU support and doesn't require any hacky workarounds. It's a meaningful step toward the out-of-the-b...

### 9. Open-source DisplayLink driver dev challenges Synaptics' patents after $25,000/week legal threat
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 23 Dec 2026 12:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.tomshardware.com/peripherals/docking-stations-hubs/open-source-displaylink-driver-dev-challenges-synaptics-patents-after-usd25-000-week-legal-threat-spends-own-money-to-challenge-two-displaylink-patents-at-the-uk-ipo
- **AI 摘要**: 该文章讨论了Open-source DisplayLink驱动程序开发者对Synaptics专利的挑战，原因是Synaptics对开发者提出了每周25000美元的法律威胁。文章来源于Tom's Hardware网站。
- **原始摘要**: Open-source driver dev Mike Lothian ran afoul of Synaptics' legal team when he sought help troubleshooting bugs in his code. Now, he's asking the UK's Intellectual Property Office to consider the vali...

### 10. Palo Alto Networks to Buy Cybersecurity Startup Terra Security
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T23:15:23Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.theinformation.com/briefings/palo-alto-networks-buy-cybersecurity-startup-terra-security
- **AI 摘要**: 派拓网络宣布收购以色列初创公司Terra Security，后者利用AI代理模拟公司网络安全防御。
- **原始摘要**: Palo Alto Networks extended its dealmaking streak with an agreement to buy Terra Security, an Israeli startup that uses AI agents to test corporate cybersecurity defenses. Founded two years ago, Terra...

### 11. The Latest Proposal for Slowing AI: ‘Pulsing’
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-23T15:01:12Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.theinformation.com/articles/latest-proposal-slowing-ai-pulsing
- **AI 摘要**: 文章讨论了AI安全主义者提出暂停AI开发的提议，以纪念一战期间的圣诞停火。文章提到了一个名为Nightingale的AI安全组织提出的“脉冲”计划，该计划旨在减缓AI开发的速度。
- **原始摘要**: Tomorrow will mark the 112th anniversary of the remarkable occasion in World War I when soldiers across the Western Front laid aside their weapons and climbed out of their trenches to shake hands, sin...

### 12. Altimeter’s Gerstner got back into buying Nvidia and CoreWeave after stocks got ‘too cheap to ignore’
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 21:37:12 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/23/nvidia-and-coreweave-too-cheap-to-ignore-says-altimeters-gerstner.html
- **AI 摘要**: Altimeter的Gerstner表示，Nvidia和CoreWeave的股价已经跌至‘太便宜而被忽视’的程度，他重新增加了对这两家公司的投资。
- **原始摘要**: After pulling down his firm's exposure to the AI buildout in May, Brad Gerstner said the steep selloff in Nvidia and CoreWeave made the stocks cheap.

### 13. AI enters its voice era as OpenAI, Anthropic and Meta vie to win users
- **来源**: CNBC Top News (TIER3)
- **发布日期**: Wed, 23 Dec 2026 12:00:01 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/23/openai-anthropic-meta-expand-ai-voice-tools.html
- **AI 摘要**: 文章提到OpenAI、Anthropic和Meta发布了新的语音交互产品，预计到2030年超过70%的商业语音交互将由语音模型处理。AI开发者们正在尝试说服用户和企业他们的新语音功能值得付费。
- **原始摘要**: AI developers are betting they can convince users and businesses that their new voice capabilities are worth paying for.

### 14. OpenAI’s ‘wedding’ report shows the risks of humanizing AI, experts say
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 23 Dec 2026 04:45:19 GMT (昨天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/23/openai-wedding-ai-language-trust.html
- **AI 摘要**: OpenAI发布了一篇初步报告，描述了一次虚拟‘婚礼’和一个较小的AI模型，称其为‘女儿’。专家认为，这种描述AI有意图的语言可能会转移人们对开发软件的人、决定如何使用它以及设定其安全措施的关注。
- **原始摘要**: Experts say humanizing AI can shape how much people trust it and obscure who sets its limits, oversees its use and answers when things go wrong.

### 15. Rosatom developed unique graphite production technology
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 15:08:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/science/2240015
- **AI 摘要**: 俄罗斯原子能公司开发了一种独特的石墨生产技术，用于高温度气体冷却反应堆（HTGR）。
- **原始摘要**: In terms of key thermomechanical and thermophysical properties, the new grade of Russian reactor graphite is on par with foreign peers

### 16. Military repair units manufacture over 2,500 ground robotic vehicles in special op area
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 23 Dec 2026 13:23:49 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/defense/2239879
- **AI 摘要**: 俄罗斯军方维修单位在特殊军事行动区内制造了超过2500辆地面机器人车辆。副国防部长陆军上将亚历山大·桑奇克在采访中表示，这些车辆用于多种用途，包括Vzhik和YAK-14系统。
- **原始摘要**: Deputy Defense Minister Army General Alexander Sanchik noted that repair units in the special military operation zone are also manufacturing self-propelled frontline transporters

### 17. How Cerebras serves GPT-5.6 Sol at up to 750 tokens per secondAugust 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/how-cerebras-serves-gpt-5-6-sol-at-up-to-750-tokens-per-second
- **AI 摘要**: 文章讨论了Cerebras如何为GPT-5.6提供服务，使其每秒处理750个令牌。

### 18. Gemma 4 on Cerebras—The Fastest Inference is Now MultimodalJune 29, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 29, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/gemma-4-on-cerebras-the-fastest-inference-is-now-multimodal
- **AI 摘要**: 文章讨论了Cerebras系统上Gemma 4模型的多模态推理速度提升。

### 19. NewsJuly 23, 2026Accelerating InferenceWe’ve raised $300M at a $10.3B valuation, led by Sequoia Capital alongside Andreessen Horowitz, Jane Street, Diffusion, Argo, and SK Hynix. We’re grateful for their support on our journey to Gigawatt-scale.

Our mission is to run the world’s inference. We believe the world’s most powerful models require an entirely new form of computing. Frontier models deserve frontier inference clusters: co-designed chips, packages, PCBs, cold plates, interconnects, and more that push the entire pareto curve on the most demanding workloads.

Today, under 1% of the global population has access to the most advanced AI models. Distributing access will require better technology to deliver more tokens / watt and many Gigawatts worth of compute. Our mission has never been more urgent.
- **来源**: Etched (TIER1)
- **发布日期**: uly 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://etched.com/progress/progress/accelerating-inference
- **AI 摘要**: 本文介绍了公司通过融资加速其推理技术的发展，目标是让全球更多的人群能够访问最先进的AI模型。公司致力于开发专为最强大模型设计的新型计算集群。

### 20. How We Built Our Knowledge BaseJuly 15, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 15, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/how-we-built-our-knowledge-base
- **AI 摘要**: 文章摘要为：How We Built Our Knowledge Base，内容涉及知识库的构建，与AI应用相关。

### 21. Why the AI Race Shifted to SpeedMarch 20, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 20, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/why-the-ai-race-shifted-to-speed
- **AI 摘要**: 文章讨论了AI竞赛转向速度的原因，与具体技术或应用无关。

### 22. Stop Shipping AI Slop: How Codex Spark Changes The Way You CodeMarch 04, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 04, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/codex-spark-best-practices
- **AI 摘要**: 文章讨论了Codex Codex如何改变编程方式，属于AI应用类别

### 23. The rise of slow personal assistantsSeptember 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/the-rise-of-slow-personal-assistants
- **AI 摘要**: 本文讨论了个人助手领域的发展，特别是那些响应速度较慢的助手。

### 24. We Taught an AI Agent to QA Our Cloud Console — in Plain EnglishSeptember 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/we-taught-an-ai-agent-to-qa-our-cloud-console-in-plain-english
- **AI 摘要**: 文章讲述了AI代理学习如何用简单的语言回答云控制台的问题，属于AI应用类别。

### 25. Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.36431
- **AI 摘要**: 该文章介绍了一种名为Community-Grounded Memory的方法，用于解决对话式助手在用户冷启动时个性化的问题。
- **原始摘要**: arXiv:2612.36431v1 Announce Type: new Abstract: Conversational assistants give better responses when those responses are personalized, yet most users are cold-start, with no interaction history to con...

### 26. Weighing the scales: Language models as judges of regulatory impact assessments
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37043
- **AI 摘要**: 文章讨论了在评估监管影响评估时选择语言模型的问题，模型之间的结果与人类参考之间存在较大差异，强调了选择和披露人类参考的重要性。
- **原始摘要**: arXiv:2612.37043v1 Announce Type: new Abstract: Choosing a language model to evaluate regulatory impact assessments requires deciding which judgment it should reproduce. We compare five models with a...

### 27. When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37107
- **AI 摘要**: 文章讨论了用户在规则适用性上的声明对大型语言模型（LLM）建议的影响，指出即使用户遗漏关键事实，他们仍然声称规则适用于自己时，LLM的建议也会倾向于认为规则确实适用。
- **原始摘要**: arXiv:2612.37107v1 Announce Type: new Abstract: Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances...

### 28. KokoroChat-M$^3$: A Multimodal, Multi-Session Japanese Role-Playing Counseling Dataset with Moment-Level Client Feedback
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37320
- **AI 摘要**: 本文介绍了一种新的日本心理咨询服务数据集KokoroChat-M$^3$，该数据集包含多模态、多会话的日本心理咨询数据，并且提供了客户端的实时反馈。
- **原始摘要**: arXiv:2612.37320v1 Announce Type: new Abstract: Psychological counseling is a complex, evolving interactive process: clients convey their states through words, facial expressions, voice, and pauses, a...

### 29. Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37618
- **AI 摘要**: 该文章讨论了如何通过模拟选举系统来实现多智能体LLM中的多元利益代表，属于AI应用类别。
- **原始摘要**: arXiv:2612.37618v1 Announce Type: new Abstract: Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democraci...

### 30. Stage-adaptive versus single-prompt large language model counseling service with the same persona prompt under two conversation models in a public kiosk service
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.36090
- **AI 摘要**: 该文章讨论了在公共自助服务终端上使用大型语言模型进行咨询时，不同对话模型和架构的效果对比。
- **原始摘要**: arXiv:2612.36090v1 Announce Type: cross Abstract: Background: Large language model (LLM) counseling services usually run on one fixed prompt with no representation of where the conversation stands. Wh...

### 31. FlowReasoning: Motion-to-Language Framework for Micro-Expression Recognition with LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.36221
- **AI 摘要**: 本文提出了一种基于流推理的微表情识别框架FlowReasoning，使用冻结的大语言模型进行微表情识别，取得了较好的效果。
- **原始摘要**: arXiv:2612.36221v1 Announce Type: cross Abstract: Micro-expression recognition (MER) requires resolving subtle facial dynamics that are difficult for general-purpose multimodal large language models (...

### 32. Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.36315
- **AI 摘要**: 文章讨论了如何在人类与大型语言模型共同写作过程中进行贡献归因，提出利用对话来归因形式和内容的贡献。
- **原始摘要**: arXiv:2612.36315v1 Announce Type: cross Abstract: Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift,...

### 33. PurpAgent: Integrating Security Reasoning into Coding Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37651
- **AI 摘要**: 本文介绍了一种名为PurpAgent的系统，它能够将安全审查整合到编码代理中，提高了LLM代理在多个后端语言模型上的功能和安全通过率。
- **原始摘要**: arXiv:2612.37651v1 Announce Type: cross Abstract: Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vu...

### 34. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 9 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.37726
- **AI 摘要**: 文章讨论了LLMs对ICLR论文的影响，特别是统计技术Holm correction的使用频率增加，暗示LLMs可能推荐了这些工具。
- **原始摘要**: arXiv:2612.37726v1 Announce Type: cross Abstract: LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists...

### 35. Bye-bye, Bluebook? Automating Legal Drudgery With AI-Augmented Rule Following
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2505.02763
- **AI 摘要**: 该文章讨论了AI模型在法律引用格式化任务上的表现，涉及OpenAI、Anthropic和Google的模型。文章提到了AI模型在这一任务上的进步。
- **原始摘要**: arXiv:2505.02763v3 Announce Type: replace Abstract: One of the central promises of legal AI is to automate drudgery -- the formal, repetitive tasks that consume lawyers' time but require little discre...

### 36. pylazaro: a Python package for anglicism extraction in Spanish
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2609.29276
- **AI 摘要**: 本文介绍了一个用于西班牙语中未同化的词借（主要是英式词）自动提取的开源Python包pylazaro。
- **原始摘要**: arXiv:2609.29276v2 Announce Type: replace Abstract: Lexical borrowings are words from one language that are introduced into another language. Identifying lexical borrowings in text is a relevant task...

### 37. DeepXiv-SDK: An Agentic Data Interface for Scientific Literature
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2603.00084
- **AI 摘要**: 本文介绍了一种名为DeepXiv-SDK的工具，旨在解决科学文献数据访问中的瓶颈问题，通过三层代理数据接口来改善数据的可用性和访问性。
- **原始摘要**: arXiv:2603.00084v3 Announce Type: replace-cross Abstract: LLM-agents are increasingly used to accelerate the progress of scientific research. Yet a persistent bottleneck is data access: agents not onl...

### 38. Virtual Speech Therapist: A Clinician-in-the-Loop AI Agent for Speech Therapy Planning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2605.01101
- **AI 摘要**: 本文介绍了一种虚拟言语治疗师系统VST，通过AI驱动的工作流程辅助临床医生制定基于证据的言语治疗计划。
- **原始摘要**: arXiv:2605.01101v4 Announce Type: replace-cross Abstract: This paper presents a proof of concept of the Virtual Speech Therapist (VST), an intelligent multi-agent based system designed to support stut...

### 39. PETRA: Transforming Web Text for Petroleum-Engineering Domain Adaptation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2606.24346
- **AI 摘要**: 本文介绍了一种名为PETRA的数据集和管道，用于将异构的公共科学和技术文本转换为石油工程领域的数据集，用于嵌入检索和重排序。
- **原始摘要**: arXiv:2606.24346v2 Announce Type: replace-cross Abstract: Petroleum-engineering search must recover procedural, scientific, and numerical evidence, but in-domain training data is scarce. We introduce...

### 40. Qwen3Guard: Real-time Safety for Your Token Stream
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen3guard/
- **AI 摘要**: Qwen3Guard是Qwen家族的第一个安全防护模型，基于强大的Qwen3基础模型进行专门的细调，用于安全分类，确保负责任的人工智能交互。
- **原始摘要**: Tech Report GitHub Hugging Face ModelScope DISCORD Introduction We are excited to introduce Qwen3Guard, the first safety guardrail model in the Qwen family. Built upon the powerful Qwen3 foundation mo...

### 41. Qwen-Image-Edit: Image Editing with Higher Quality and Efficiency
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen-image-edit/
- **AI 摘要**: Qwen-Image-Edit是Qwen-Image的图像编辑版本，基于20B参数的Qwen-Image模型，能够实现精确的文字编辑，并同时利用Qwen2.5-VL和VAE Encoder进行语义和外观的编辑。
- **原始摘要**: QWEN CHAT GITHUB HUGGING FACE MODELSCOPE DISCORD We are excited to introduce Qwen-Image-Edit, the image editing version of Qwen-Image. Built upon our 20B Qwen-Image model, Qwen-Image-Edit successfully...

### 42. Security Response Center
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.zhipuai.cn/en/zsrc
- **AI 摘要**: 文章标题为Security Response Center，摘要未提供具体信息，无法判断文章主题。

### 43. 京ICP备20011824号-24
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://beian.miit.gov.cn/#/Integrated/index
- **AI 摘要**: 本文标题为京ICP备20011824号-24，内容与AI技术无关，无法归类。

### 44. Business License
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.zhipuai.cn/en/certificates/1
- **AI 摘要**: 文章标题为《Business License》，但摘要中未提供足够的信息来判断其主题类别。根据现有信息，无法给出准确的总结和分类。

### 45. Kimi Open Platform: New Feature Release Log
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/changelog
- **AI 摘要**: 文章摘要为Kimi Open Platform的新功能发布日志，未提及任何具体技术或应用领域。

### 46. K2-Vendor-Verifier Now Includes "Kimi K2 Thinking"
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/K2_Vendor_Verifier_Newsletter
- **AI 摘要**: 文章提到K2-Vendor-Verifier新增了‘Kimi K2 Thinking’功能，但未提供更多具体信息。根据摘要判断，文章主题与AI应用相关。

### 47. New Kimi K2 Models & Updated Pricing
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/Kimi_API_Newsletter
- **AI 摘要**: 文章摘要为New Kimi K2模型的更新价格信息，未涉及AI模型、芯片、编译器等具体技术领域。

### 48. Wellbeing and AI use: A study of 2,000 Claude users
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-24
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.anthropic.com/research/wellbeing-ai-use
- **AI 摘要**: 文章讨论了2000名Claude用户在AI使用方面的研究。

### 49. Intelligence Age
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-24
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/news/intelligence-age/
- **AI 摘要**: 文章摘要未提供，无法生成总结

### 50. Introducing Gpt 6 2 Astra Sol
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-24
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/index/introducing-gpt-6-2-astra-sol/
- **AI 摘要**: 文章摘要为Introducing Gpt 6 2 Astra Sol，但未提供足够的信息来判断其具体类别。根据提供的信息，文章可能涉及AI模型或AI应用。

### 51. Cooking With NEO Beta and Nick DiGiovanniA behind the scenes look into the production of Nick DiGiovanni and NEO Beta's cooking challenge including BTS content and technical details.NOV 08 '24Dar Sleeper
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.1x.tech/discover/cooking-with-neo-beta-and-nick-digiovanni
- **AI 摘要**: 文章内容涉及Nick DiGiovanni和NEO Beta的烹饪挑战制作过程，包括幕后内容和技术细节。这与AI应用无关，应归类为娱乐或美食科技，但根据给定的类别规则，最接近的是AI应用类别。

### 52. NEO Featured in NVIDIA GTC KeynoteMAR 18 '241X
- **来源**: 1X Technologies (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.1x.tech/discover/1x-humanoid-robot-neo-featured-in-nvidia-gtc-keynote
- **AI 摘要**: 文章摘要提到NEO在NVIDIA GTC大会上的 keynote，但未提供更多具体信息。

### 53. 2026-07-17七年WAIC同行，燧原科技持续展示国产AI算力规模化落地成果，共筑Token经济时代算力底座2026年7月17日，中国上海——2026世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2026）在沪开幕。燧原科技以“芯火燎原”为主题参展WAIC 2026（世博展览馆H2馆C117、张江科学会堂海科厅Z1A-601），集中展示其在人工智能算力基础设施建设和产业应用等方面的最新成果，呈现国产AI算力从技术突破迈向规模化应用的发展图景。燧原科技展台伴随“十五五”规划纲要明确部署全面实施“了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2026-07-17
- **AI 摘要**: 燧原科技在WAIC 2026上展示了国产AI算力的规模化落地成果，包括算力基础设施建设和产业应用。

### 54. 2025-07-27燧原科技亮相WAIC，以国产算力使能互联网创新应用2025世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2025）在上海隆重开幕。作为国产人工智能算力创新的关键推动者，燧原科技以“芯火燎原”为主题连续第六年参展，全面展示算力基础设施建设、AI商业化落地和研发探索的最新成果。展现多元智算进阶落地实践当前，国家正大力推进“人工智能+”行动，强化算力基础设施建设，促进国产AI算力系统在重点行业落地应用。在大模型驱动的智能产业变革中，AI算力已了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-07-27
- **AI 摘要**: 燧原科技亮相WAIC大会，展示国产算力在AI商业化中的应用和研发成果。

### 55. 2025-02-25燧原S60上线近万卡为美图AI推理业务保驾护航2025蛇年元宵后，美图公司旗下美颜相机凭借“AI换装”功能爆火，获得了国内外用户的极大青睐，App下载量和使用量迅速激增的同时，也面临了海量推理算力即时支持的挑战。作为美图的战略合作伙伴，燧原科技立即做出响应，仅用4天就在2024年底建成并正式投入使用的庆阳智算中心完成了近万张推理卡上线部署，并且确保推理算力性能优异，为美图公司提供强劲的“隐形引擎”。美颜相机的AI换装效果庆阳智算中心搭载了新一了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-25
- **AI 摘要**: 燧原科技在庆阳智算中心上线近万张推理卡，为美图AI换装功能提供支持。

### 56. 2025-02-06燧原科技实现全国各地智算中心DeepSeek的全量推理服务部署以DeepSeek-R1和V3为代表的开源模型系列在多语言理解和复杂推理任务中表现出色，极大优化了算力成本，并进一步改变了训练和部署的算法结构，这一技术创新将快速提升对于推理算力的需求，从而加速推动AI应用场景的落地。作为国产算力领军企业，燧原科技完成了对DeepSeek全量模型的高效适配，包括DeepSeek-R1/V3 671B原生模型、DeepSeek-R1-Distill-Qwen-1.5了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-24
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-06
- **AI 摘要**: 燧原科技实现了DeepSeek在智算中心的全量推理服务部署，并优化了模型结构，提升了算力效率。

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
