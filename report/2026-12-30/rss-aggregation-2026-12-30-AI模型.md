# RSS 聚合报告 - AI模型

**生成时间**: 2026-12-31 08:24:56
**文章数量**: 232 篇

---

### 1. How we made JSON.stringify more than twice as fast
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-08-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/json-stringify
- **AI 摘要**: 本文介绍了V8团队如何通过优化JSON.stringify函数使其性能提升超过一倍，主要通过引入一个保证不会触发副作用的快速路径来实现。
- **原始摘要**: JSON.stringify is a core JavaScript function for serializing data. Its performance directly affects common operations across the web, from serializing data for a network request to saving data to loca...

### 2. Speculative Optimizations for WebAssembly using Deopts and Inlining
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-06-24T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/wasm-speculative-optimizations
- **AI 摘要**: 本文介绍了V8中为WebAssembly实现的两种优化：speculative call_indirect inlining和deoptimization支持。这些优化通过利用运行时反馈来生成更高效的机器码，特别是在WasmGC程序上提高了执行速度。
- **原始摘要**: In this blog post, we explain two optimizations for WebAssembly that we recently implemented in V8 and that shipped with Google Chrome M137, namely speculative call_indirect inlining and deoptimizatio...

### 3. Giving V8 a Heads-Up: Faster JavaScript Startup with Explicit Compile Hints
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-04-29T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/explicit-compile-hints
- **AI 摘要**: 本文介绍了V8如何通过显式编译提示来优化JavaScript的启动性能，从而提高网页加载速度。V8在加载网络脚本时，可以选择立即编译（eagerly）或延迟编译（defer）。立即编译可以减少重复工作，提高性能。作者还分享了实验结果，表明许多网页通过正确选择需要立即编译的函数可以显著减少前台解析和编译时间。
- **原始摘要**: Getting JavaScript running fast is key for a responsive web app. Even with V8's advanced optimizations, parsing and compiling critical JavaScript during startup can still create performance bottleneck...

### 4. v1.6.0: Mistrall goes Small 3.1 with vision
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2025-03-20T15:03:08Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.6.0
- **AI 摘要**: 这篇文章提到了Mistrall模型的版本更新，增加了视觉功能。根据文章内容，最合适的类别是AI模型。
- **原始摘要**: What's Changed Missing new line by @theophilegervet in #234 Add support to Mistral Small 3.1 by @juliendenize in #239 Remove file refs by @juliendenize in #240 Release 1.6.0 by @juliendenize in #241 N...

### 5. Turbocharging V8 with mutable heap numbers
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-02-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/mutable-heap-number
- **AI 摘要**: 本文介绍了V8 JavaScript引擎中对
async-fs
基准测试的优化，该优化通过使用动态
Math.random
实现了2.5倍的性能提升。
- **原始摘要**: At V8, we're constantly striving to improve JavaScript performance. As part of this effort, we recently revisited the JetStream2 benchmark suite to eliminate performance cliffs. This post details a sp...

### 6. Bril: An Intermediate Language for Teaching Compilers
- **来源**: Adrian Sampson's blog (TIER2)
- **发布日期**: 2024-07-26T00:00:00+00:00
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://www.cs.cornell.edu/~asampson/blog/bril.html
- **AI 摘要**: 本文介绍了一种名为Bril的中间语言，它是专门为教学编译器课程设计的。Bril语言旨在简化教学过程，易于学生理解和使用，同时保持代码的简洁性。
- **原始摘要**: I created a new intermediate language, called Bril, for teaching my funky open-source, hands-on compilers course. Because it’s for education, Bril prioritizes simplicity and regularity over more typic...

### 7. v1.3.0 Mistral-Nemo
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-18T15:45:30Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.3.0
- **AI 摘要**: 该文章标题为v1.3.0 Mistral-Nemo，内容为GitHub上mistralai/mistral-inference仓库的更新信息。未涉及具体技术或应用领域。
- **原始摘要**: Welcome Mistral-Nemo from Mistral 🤝 NVIDIA Read more about Mistral-Nemo here. Install pip install mistral-inference>=1.3.0 Download export NEMO_MODEL=$HOME/12B_NEMO_MODEL wget https://models.mistralcd...

### 8. v1.2.0 Add Mamba
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-16T18:41:37Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.2.0
- **AI 摘要**: 该文章标题为v1.2.0 Add Mamba，内容为GitHub上的一个仓库的更新信息。根据文章内容，无法判断其具体所属类别。
- **原始摘要**: Welcome 🐍 Codestral-Mamba and 🔢 Mathstral pip install mistral-inference>=1.2.0 Codestral-Mamba pip install packaging mamba-ssm causal-conv1d transformers Download export MAMBA_CODE=$HOME/7B_MAMBA_CODE...

### 9. Introducing the WebAssembly JavaScript Promise Integration API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-07-01T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi
- **AI 摘要**: 本文介绍了WebAssembly与JavaScript Promise集成API（JSPI），允许原本假设同步访问外部功能的WebAssembly应用在异步环境中也能正常运行。
- **原始摘要**: The JavaScript Promise Integration (JSPI) API allows WebAssembly applications that were written assuming synchronous access to external functionality to operate smoothly in an environment where the fu...

### 10. WebAssembly JSPI has a new API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-06-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-newapi
- **AI 摘要**: V8团队宣布WebAssembly JSPI API新增功能，包括取消Suspender对象和简化API风格。新的API允许WebAssembly应用程序在返回Promise时暂停计算，并在Promise解决时恢复。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API has a new API, available in Chrome release M126. We talk about what has changed, how to use it with Emscripten, and what is the roadmap for JSPI...

### 11. v1.0.4 - Mistral-inference
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:35Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.0.4
- **AI 摘要**: 这篇文章发布了一个新的模型版本 Mistral-inference，并没有涉及具体的技术细节或应用领域，因此最合适的分类是 AI模型。
- **原始摘要**: Mistral-inference is the official inference library for all Mistral models: 7B, 8x7B, 8x22B. Install with: pip install mistral-inference Run with: from mistral_inference.model import Transformer from...

### 12. v1.1.0 Add LoRA
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:10Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.1.0
- **AI 摘要**: 该文章标题为v1.1.0 Add LoRA，全文内容为GitHub上mistralai/mistral-inference仓库的更新信息。文章主要讨论了mistralai/mistral-inference库的版本更新，添加了LoRA功能。
- **原始摘要**: mistral-inference==1.1.0 supports running LoRA models that were trained with: https://github.com/mistralai/mistral-finetune Having trained a 7B base LoRA, you can run mistral-inference as follows: fro...

### 13. WebAssembly JSPI is going to origin trial
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-03-06T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-ot
- **AI 摘要**: V8浏览器引擎中的WebAssembly JSPI API进入试运行阶段，允许WebAssembly应用在异步操作中使用WebAPI。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API is entering an origin trial, with Chrome release M123. What that means is that you can test whether you and your users can benefit from this new...

### 14. Static Roots: Objects with Compile-Time Constant Addresses
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-02-05T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/static-roots
- **AI 摘要**: 这篇文章讨论了V8编译器中的静态根（static roots）特性，该特性允许在编译时预分配不可变对象的内存地址，从而提高JavaScript引擎的性能。
- **原始摘要**: Did you ever wonder where undefined, true, and other core JavaScript objects come from? These objects are the atoms of any user defined object and need to be there first. V8 calls them immovable immut...

### 15. How Cerebras serves GPT-5.6 Sol at up to 750 tokens per secondAugust 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/how-cerebras-serves-gpt-5-6-sol-at-up-to-750-tokens-per-second
- **AI 摘要**: 文章讨论了Cerebras如何为GPT-5.6提供服务，使其每秒处理750个token的速度提升。

### 16. Accelerating GPT-5.6 Sol UltrafastAugust 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/accelerating-gpt-5-6-sol-ultrafast-with-openai
- **AI 摘要**: 摘要：文章讨论了加速GPT-5.6的过程，发布时间为2026年8月13日。

### 17. Debugging Dead MoE Models: A Step-by-Step GuideJuly 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-debug
- **AI 摘要**: 本文提供了一个步骤指南来调试失效的Moe模型。

### 18. Getting the most out of GPT-5.6: Sol, Terra, and LunaJuly 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/getting-the-most-out-of-gpt-5-6-sol-terra-and-luna
- **AI 摘要**: 文章讨论了GPT-5.6的Sol、Terra和Luna模型，属于AI模型类别。

### 19. Why the AI Race Shifted to SpeedMarch 20, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 20, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/why-the-ai-race-shifted-to-speed
- **AI 摘要**: 文章讨论了AI竞赛转向速度的原因，与具体技术或产品无关。

### 20. MoE at Scale: Making Sparse Models Fast on Real HardwareOctober 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-scale
- **AI 摘要**: 文章讨论了在实际硬件上使用稀疏模型的快速实现方法，重点介绍了MoE（模型专家）技术的应用。

### 21. MoE Math Demystified: What Does 8x7B Actually Mean?October 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-calculator
- **AI 摘要**: 本文探讨了MoE（模型专家）数学背后的含义，特别是8x7B参数规模的具体含义。

### 22. Supervision Mechanisms in Implicit Chain-of-Thought: Targets, Allocation, and Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42266
- **AI 摘要**: 文章讨论了隐式链式思维模型中的监督机制，包括监督目标、监督分配和对齐空间。
- **原始摘要**: arXiv:2612.42266v1 Announce Type: new Abstract: We study supervision mechanisms in implicit chain-of-thought models along three dimensions: the quantities to align (Targets), the updates to supervise...

### 23. Do Better Answers Make Better Learners? Testing a Path to Recursive Self-Improvement in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42271
- **AI 摘要**: 该文章讨论了语言模型自我学习的方法，通过在合成环境中测试，发现选择性巩固答案比重复事实更新能显著提高模型的准确率。
- **原始摘要**: arXiv:2612.42271v1 Announce Type: new Abstract: When a language model studies its own answers, which gains carry forward? We tested a path to recursive self-improvement in synthetic worlds where we co...

### 24. Acting on Choices That Do Not Stand: Small language models, lost decisions, and the price of a check
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42274
- **AI 摘要**: 该文章讨论了小语言模型在没有明确指示的情况下如何根据用户的未完成决策进行操作，并提出了一种解决方案来减少这种行为。文章主题涉及AI模型和Harness工程。
- **原始摘要**: arXiv:2612.42274v1 Announce Type: new Abstract: People tell an assistant to "send the draft we settled on". We study what three small open language models, the most willing to ask of nine we screened,...

### 25. DSpine2: Scaling Speculative Decoding with Hybrid Linear-Sparse Context and Layer-Wise Propagation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42290
- **AI 摘要**: 该文章讨论了在现代混合基础模型中引入双路径内存和令牌脊椎以解决并行块推测解码中的瓶颈问题。
- **原始摘要**: arXiv:2612.42290v1 Announce Type: new Abstract: Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parall...

### 26. Limited Benefits of Artificial Language Pre-pretraining in Low-Resource Settings: Evidence from 19 Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42366
- **AI 摘要**: 文章讨论了在资源有限的环境下，对人工语言进行预训练预训练是否能带来结构偏见，以促进自然语言的学习。文章通过实验测试了19种语言的效果，结果表明在数据稀缺的情况下，预训练预训练的效果并不明显。
- **原始摘要**: arXiv:2612.42366v1 Announce Type: new Abstract: Pre-pretraining language models on artificial languages has recently emerged as a way to induce structural biases that facilitate the learning of natura...

### 27. Speech-LLM for Faithful Disfluency-aware L2 Transcription
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42382
- **AI 摘要**: 该文章讨论了将大型语言模型与语音基础模型结合以更好地保留和恢复学习者口音中的口误的方法。文章提出了三种方法：级联方法、基于表示的方法和多模态方法。
- **原始摘要**: arXiv:2612.42382v1 Announce Type: new Abstract: Automatic speech recognition (ASR) for second-language (L2) learner speech remains challenging, as disfluency tags such as false starts and hesitations...

### 28. Reading Is Not Endorsing: Low-Dimensional Control of Religious Claim Endorsement in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42439
- **AI 摘要**: 该文章讨论了语言模型在阅读文本后对宗教声明的赞同度，通过训练小适配器来提高模型的赞同度。
- **原始摘要**: arXiv:2612.42439v1 Announce Type: new Abstract: Language models are increasingly used as stand-ins for people, for example to study how customers or voters would respond to a decision. A common way to...

### 29. Put the Gold Labels on the Shortcut-Breaking Data: Label Allocation for Robust Distillation from LLM Teachers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42458
- **AI 摘要**: 该文章讨论了如何通过在教师模型的标签上添加训练对子来增强小分类器的鲁棒性，这些对子能够打破教师模型中的捷径。文章提出了Gold-on-Added（GoA）规则来指导标签分配。
- **原始摘要**: arXiv:2612.42458v1 Announce Type: new Abstract: Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface c...

### 30. Lightweight Detection of AI-Generated Text Across Domains: A Comparative Study of TF-IDF and Sentence Embedding Classifiers on the HC3 Benchmark
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42461
- **AI 摘要**: 该文章讨论了在五个领域的人工智能生成文本检测中，使用TF-IDF和句子嵌入分类器的效果对比，特别是在不同训练和测试域之间的表现。
- **原始摘要**: arXiv:2612.42461v1 Announce Type: new Abstract: Most detectors of text written by large language models (LLMs) use fine-tuned transformers or score text with a large language model, which needs a grap...

### 31. LLMs and Formal Grammar
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42512
- **AI 摘要**: 文章讨论了大型语言模型是否真正理解语言，以及它们是否只是随机鹦鹉。文章提出大型语言模型的生成过程可以被看作是有限自动机，内部则使用Transformer实现上下文无关文法（CFG）的有限解析。
- **原始摘要**: arXiv:2612.42512v2 Announce Type: new Abstract: Do large language models (LLMs) genuinely understand language, or are they merely stochastic parrots? We take the position that this is a false dichotom...

### 32. What Does Mamba Forget, and When? Per-Concept Memory Half-Lives in the State of Selective State Space Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42536
- **AI 摘要**: 文章讨论了Mamba模型在处理不同概念类型时的信息保留时间，涉及事实、情感、用户意见和主题等概念。
- **原始摘要**: arXiv:2612.42536v1 Announce Type: new Abstract: A state space model (SSM) such as Mamba keeps a fixed-size recurrent state, so it must discard information as context grows. Prior work has measured whe...

### 33. FARO: Detecting Errors in Written Medical Answers from a Language Model's Final-Token Activations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42585
- **AI 摘要**: 该文章讨论了一种名为FARO的方法，用于检测语言模型生成的医学答案中的错误，通过分析模型最后一层的激活来实现。
- **原始摘要**: arXiv:2612.42585v1 Announce Type: new Abstract: Language models state wrong medical answers as confidently as right ones, which leaves a reader little to go on. We show that a model's internal activit...

### 34. Does Confidence Track Knowledge? Disentangling Generation, Verification, and Metacognition under Controlled Pretraining Exposure
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42613
- **AI 摘要**: 文章讨论了语言模型在预训练时是否过滤小学知识对它们的自信度和准确性的影响。
- **原始摘要**: arXiv:2612.42613v1 Announce Type: new Abstract: When two language models give different answers to the same question, can their confidence tell us which one to trust? Both models may recognize a diffi...

### 35. Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42635
- **AI 摘要**: 该文章讨论了批量评分中语言模型作为评判者时，由于批次中其他响应长度增加但内容不变导致得分降低的现象，称为邻居长度污染。
- **原始摘要**: arXiv:2612.42635v1 Announce Type: new Abstract: Large language models are widely used as pointwise judges that assign each response an absolute score; in batched pointwise scoring, several candidates...

### 36. Inheriting Generalizable Knowledge from LLMs to Diverse Vertical Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42686
- **AI 摘要**: 文章讨论了如何从大型语言模型中提取泛化知识，并提出了一种新的统一框架MASA。
- **原始摘要**: arXiv:2612.42686v1 Announce Type: new Abstract: Large language models (LLMs) have demonstrated remarkable generalization across diverse tasks, suggesting the existence of task-agnostic, generalizable...

### 37. LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42720
- **AI 摘要**: 该文章讨论了一种新的方法LoopIn，用于解决大型语言模型在进行链式推理时的挑战，通过将中间步骤编码为连续向量来降低令牌成本。
- **原始摘要**: arXiv:2612.42720v1 Announce Type: new Abstract: Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors. Despite...

### 38. Understanding and Improving LLM Reasoning Reliability in Multimodal Geometry Proofs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42926
- **AI 摘要**: 该文章讨论了大型语言模型在几何证明任务中的可靠性问题，并提出了一种结合多模态基础和符号推理的验证框架来改进模型生成的证明。
- **原始摘要**: arXiv:2612.42926v1 Announce Type: new Abstract: Large language models (LLMs) have shown promising capabilities in mathematical reasoning, yet their reliability remains challenging due to reasoning fai...

### 39. Agreement Where It Counts: LLM Judge Validity at the Decision Boundary
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43286
- **AI 摘要**: 该文章讨论了大型语言模型在决策边界上的表现验证，发现其在接近决策边界时的验证一致性低于人类评分，提出了改进方法。
- **原始摘要**: arXiv:2612.43286v1 Announce Type: new Abstract: LLM judges are often validated using aggregate agreement with human ratings and then used to make preference or pass/fail decisions. We ask whether aggr...

### 40. EffConf: Efficient Confidence Calibration for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43378
- **AI 摘要**: 该文章讨论了如何提高大型语言模型在表达其答案信心时的准确性，提出了EffConf框架来实现高效且适用于白盒和黑盒模型的置信度校准。
- **原始摘要**: arXiv:2612.43378v1 Announce Type: new Abstract: Enabling large language models (LLMs) to accurately express confidence in their answers is essential for reliable decision-making, yet current LLMs ofte...

### 41. PhysAdapt: A Framework for Physiologically Adaptive Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43380
- **AI 摘要**: 本文提出了一种名为PhysAdapt的概念和计算框架，旨在使大型语言模型更敏感地理解用户的生理反应，并根据这些反应学习如何回应。
- **原始摘要**: arXiv:2612.43380v1 Announce Type: new Abstract: Large language models (LLMs) can communicate with remarkable sophistication, yet have limited direct access to how their communication is experienced. A...

### 42. Exploring Shared Emotion Geometry and Cross-Lingual Control through Language Calibration
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43431
- **AI 摘要**: 文章讨论了多语言语言模型中情绪空间的共享问题，以及通过语言校准提高跨语言控制的效果。
- **原始摘要**: arXiv:2612.43431v1 Announce Type: new Abstract: Does a multilingual language model hold one emotion space or one per language? Across 14 languages and 20 emotions the answer is both. Languages agree o...

### 43. Transition Affinity: A Unified Notion of Geometry for LLMs and Text Corpora
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43441
- **AI 摘要**: 文章讨论了Transformer模型在嵌入空间中的argmax分区，并指出该分区的几何结构受两个单元格接触区域大小和对应词汇的概率相关性影响。文章提出了一个名为transition affinity的概念，用于比较两个语言模型、两个语料库或语言模型和语料库之间的几何关系。
- **原始摘要**: arXiv:2612.43441v1 Announce Type: new Abstract: Transformer next-token predictions induce an argmax partition of the embedding space, where each cell consists of representations for which a given voca...

### 44. Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43503
- **AI 摘要**: 该文章讨论了Audio-LLMs在解释语音情绪预测时，是否依赖于语调和音高。文章通过对比不同条件下的模型表现，探讨了模型对情绪解释的依赖性。
- **原始摘要**: arXiv:2612.43503v1 Announce Type: new Abstract: Audio Large Language Models (Audio-LLMs) increasingly explain their speech-emotion predictions by citing vocal delivery such as tone or pitch. A fluent...

### 45. CroTab: Cross-Rendering Self-Distillation for Robust Table Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43552
- **AI 摘要**: 文章讨论了大型语言模型在处理表格推理时，不同表单渲染之间的表现差异，提出了Cross-Rendering Self-Distillation方法以提升模型的泛化能力。
- **原始摘要**: arXiv:2612.43552v1 Announce Type: new Abstract: Table reasoning is a core capability of large language models. Tables in real-world applications come from many sources, so the same table can take many...

### 46. Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43628
- **AI 摘要**: 该文章讨论了对话代理如何在长期记忆中选择信息的问题，提出了GATE策略来优化记忆访问，以提高语言模型的表现。
- **原始摘要**: arXiv:2612.43628v1 Announce Type: new Abstract: Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore dete...

### 47. Healing Without Forgetting: Uncovering and Mitigating Catastrophic Forgetting in Multilingual and Low Resource Medical Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43744
- **AI 摘要**: 该文章讨论了多语言和低资源医疗语言模型中的遗忘问题，提出了Med2DBench评估框架和两个度量指标来量化遗忘影响。
- **原始摘要**: arXiv:2612.43744v1 Announce Type: new Abstract: Multiple-choice question answering (MCQA) dominates the evaluation of medical Large Language Models (LLMs), yet general-purpose and medically adapted mo...

### 48. Theory-Guided Encoding with Large Language Models for Fake Review Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43753
- **AI 摘要**: 该文章讨论了如何利用大型语言模型来增强文本编码，使其能够明确地关联到理论上的欺骗线索，同时通过理论对齐和可验证性来解决潜在的问题。
- **原始摘要**: arXiv:2612.43753v1 Announce Type: new Abstract: Pretrained text encoders (e.g., BERT, RoBERTa) capture contextual information but often leave links to theoretically meaningful deception cues implicit....

### 49. Matched Supervision Is a Hard Bar: No Detectable Gain from RL Post-Training for Small-LM Multi-Label Classification
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43771
- **AI 摘要**: 文章讨论了在小语言模型多标签分类任务中，强化学习后训练与匹配监督微调的对比实验，实验结果不确定是否能证明强化学习优于匹配监督微调。
- **原始摘要**: arXiv:2612.43771v1 Announce Type: new Abstract: Reinforcement learning (RL) is increasingly used to post-train small language models for classification, where its reward can score label sets. Most gai...

### 50. Reinforcing Multi-Dimensional Summarization via Global-to-Local Advantage Redistribution for Fine-Grained Credit Assignment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43805
- **AI 摘要**: 文章讨论了一种新的方法SumPO，用于多维度摘要的强化学习优化，该方法通过双向事实检查框架实现了全局到局部的策略优化。
- **原始摘要**: arXiv:2612.43805v1 Announce Type: new Abstract: Text summarization aims to condense a source input into a brief summary whose quality is inherently multi-dimensional. Although modern large language mo...

### 51. Extending the Discrete Key-Value Bottleneck for Continual NLP
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43853
- **AI 摘要**: 该文章讨论了DKVB模型在多任务和持续学习设置下的扩展，包括对键值检索机制的改进、键使用统计的研究以及将回归任务转化为分类任务的方法。
- **原始摘要**: arXiv:2612.43853v1 Announce Type: new Abstract: The Discrete Key-Value Bottleneck (DKVB) replaces continuous encoder representations with a set of learnable discrete key-value pairs, enabling efficien...

### 52. How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43913
- **AI 摘要**: 该文章讨论了关于大型语言模型代理研究中‘长周期’标签的使用情况及其含义。文章对2025年和2026年的1295篇论文进行了分类和分析。
- **原始摘要**: arXiv:2612.43913v1 Announce Type: new Abstract: "Long-horizon" is a common label in research on LLM agents, AI agents built on large language models. In the second half of 2026, 10.3% of arXiv papers...

### 53. YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43935
- **AI 摘要**: 本文介绍了一种名为YuLan-Hybrid的混合专家语言模型，该模型参数规模为34B，每token激活参数为2B，通过线性注意力和稀疏注意力机制提高了长上下文建模的计算效率。
- **原始摘要**: arXiv:2612.43935v1 Announce Type: new Abstract: Pre-training large language models (LLMs) remains computationally demanding, posing significant barriers to research groups with limited access to large...

### 54. Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43997
- **AI 摘要**: 该文章介绍了一种新的自学习记忆代理MemSP，它可以从原始多会话对话中学习，而无需人工标注或生成强教师模型生成的问题和答案对。
- **原始摘要**: arXiv:2612.43997v1 Announce Type: new Abstract: Memory is becoming a core capability of LLM agents: it enables LLM agents to record and recall past events and conversation details across many sessions...

### 55. Science Intelligence Index: Measuring How AI Agents Discover, Test, and Improve Scientific Programs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44011
- **AI 摘要**: 该文章讨论了AI模型在科学和工程任务中的表现，通过Science Intelligence Index进行评估。
- **原始摘要**: arXiv:2612.44011v1 Announce Type: new Abstract: Can language model agents discover patterns through their own experiments and turn them into programs that work on unseen data, without human guidance d...

### 56. Slower Where It Counts: Layer-Selective FlashAttention Under a Fixed Time Budget
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44163
- **AI 摘要**: 该文章讨论了在固定时间预算下，使用Math后端在Pythia-410M模型的最后三层进行训练的效果优于FlashAttention，但需要更多的更新次数。文章分析了局部梯度误差和绝对注意力得分对模型性能的影响。
- **原始摘要**: arXiv:2612.44163v1 Announce Type: new Abstract: In bfloat16 training, FlashAttention processes more tokens per second than PyTorch's Math backend, but Math's gradients can align more closely with a fu...

### 57. Same Weights, Different Tokens: How Silent Library Changes Distort Multilingual Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44250
- **AI 摘要**: 文章讨论了Hugging Face Transformers库在加载Qwen3.5和Qwen3.8模型时去除某些字符对多语言评估的影响。
- **原始摘要**: arXiv:2612.44250v1 Announce Type: new Abstract: A multilingual benchmark score is read as a property of a model, but it also depends on the library that turns text into token ids. Hugging Face Transfo...

### 58. TableOrder: Rethinking Cell Ordering for Table Understanding in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44254
- **AI 摘要**: 该文章讨论了如何改进大型语言模型对表格的理解，提出了TableOrder框架来保持表格的局部结构。
- **原始摘要**: arXiv:2612.44254v1 Announce Type: new Abstract: Tables organize information through two-dimensional row-column structures, whereas large language models (LLMs) process one-dimensional token sequences....

### 59. NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44300
- **AI 摘要**: 文章讨论了多智能体模拟在对话适应性方面的有效性，提出了NormGenesis-Evo框架进行纵向生成。
- **原始摘要**: arXiv:2612.44300v1 Announce Type: new Abstract: A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiabl...

### 60. Shortcut Learning Across Recurrent Depths in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44395
- **AI 摘要**: 文章讨论了语言模型在推理过程中对输入浅层特征的依赖，通过交换预训练和微调模型的组件来研究其原因，发现随机化训练选项顺序可以提高模型在浅层的鲁棒性。
- **原始摘要**: arXiv:2612.44395v1 Announce Type: new Abstract: Looped language models allow additional computation at inference time by repeatedly applying a shared set of parameters. While increasing computational...

### 61. Fixed-Group Temporal Compression Breaks Cross-Shot Binding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44438
- **AI 摘要**: 该文章讨论了视频语言模型在压缩连续帧时，跨镜头剪辑绑定性能下降的问题，提出了一种新的压缩方法来解决这一问题。
- **原始摘要**: arXiv:2612.44438v1 Announce Type: new Abstract: Video-language models (Video-VLMs) compress consecutive frames into shared visual tokens to bound sequence length. While Zhao et al. (2026) (ESSENCE) tr...

### 62. Video LLMs Can Read a Wall Clock but Cannot Run a Stopwatch: How Duration Priors Override Timestamp Grounding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44445
- **AI 摘要**: 文章讨论了视频大语言模型在处理时间戳和时长嵌入时的表现，发现它们能可靠地读取时钟，但在运行计时器时表现不佳。
- **原始摘要**: arXiv:2612.44445v1 Announce Type: new Abstract: Video Large Language Models (Video LLMs) pair visual frames with symbolic timestamps or temporal embeddings to ground reasoning in physical time. Evalua...

### 63. The First One Cycle: Language-Based Battery Cycle Life Prediction
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44447
- **AI 摘要**: 该文章介绍了一种使用语言模型预测电池循环寿命的方法，使用链式思维推理和电池领域知识。文章展示了不同大小的语言模型在MIT基准数据集上的表现。
- **原始摘要**: arXiv:2612.44447v1 Announce Type: new Abstract: We introduce domain chain-of-thought (domain-CoT)-as-Prefix for predicting battery cycle life with LLMs. It uses chain-of-thought reasoning and incorpor...

### 64. Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44461
- **AI 摘要**: 文章讨论了扩散语言模型在生成晶体时重复使用坐标的问题，涉及模型的训练和解码方式。
- **原始摘要**: arXiv:2612.44461v1 Announce Type: new Abstract: Some outputs must never repeat a value: two atoms cannot share a position, and two meetings cannot share a room and time. On 1,000 crystals written as t...

### 65. Diagnosing and Mitigating Cross-Entity Binding Errors through Attention Head Interventions
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44462
- **AI 摘要**: 该文章讨论了通过注意力头干预来诊断和缓解跨实体绑定错误的方法，涉及大型语言模型的注意力机制。
- **原始摘要**: arXiv:2612.44462v1 Announce Type: new Abstract: Large language models can faithfully reproduce information from a context yet attribute it to the wrong entity. This raises a fundamental question about...

### 66. Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44477
- **AI 摘要**: 该文章介绍了一种名为Retrieval Layers的新技术，旨在解决现有RAG框架在处理外部信息时存在的问题，如查找过程不可训练和计算开销大。Retrieval Layers通过在潜在空间中进行快速外部文本查找，解决了这些限制。
- **原始摘要**: arXiv:2612.44477v1 Announce Type: new Abstract: Language model applications commonly require handling massive amounts of external information such as when querying internal documentation, reasoning ov...

### 67. AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44501
- **AI 摘要**: 文章讨论了如何使用Adversarial Hypothesis Audit框架来检测AI生成的文本，该框架通过结构化的审计管道来揭示和减轻初始判断中的偏差，提高了检测的稳健性和解释性。
- **原始摘要**: arXiv:2612.44501v1 Announce Type: new Abstract: The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination betwee...

### 68. Retrieval as a Local Gradient Step for Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44519
- **AI 摘要**: 文章讨论了语言模型在预训练结束后的知识更新问题，提出了局部检索步骤和混合检索策略来改进模型性能。
- **原始摘要**: arXiv:2612.44519v2 Announce Type: new Abstract: Large language models lack knowledge of text written after their pretraining cutoff. Continued pretraining (CPT) learns the new text but degrades unrela...

### 69. QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44536
- **AI 摘要**: 该文章讨论了如何通过合成查询来改进部署的知识库，以解决知识库中存在的缺陷问题。
- **原始摘要**: arXiv:2612.44536v1 Announce Type: new Abstract: Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented genera...

### 70. From Predictive Information to Intervention Value in Time Series Foundation Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44650
- **AI 摘要**: 文章讨论了时间序列基础模型中观察另一个时间序列的价值，通过比较两个任务的性能来评估这种价值。
- **原始摘要**: arXiv:2612.44650v1 Announce Type: new Abstract: If observing another time series helps a forecaster, should the model give it more weight? Even a redundant view can change accuracy, and the same recen...

### 71. Gibberish Detector: High-Accuracy Text Classification Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44778
- **AI 摘要**: 本文介绍了一种名为Gibberish Detector的文本分类模型，该模型在生成式AI时代被用于检查语言模型的输出，具有1200万以上的下载量。
- **原始摘要**: arXiv:2612.44778v1 Announce Type: new Abstract: Before the generative AI era, Gibberish Detector was built to keep gibberish out of conversational chatbots. Its use has since grown far beyond anything...

### 72. Showing the Reasoning Hinders Correction: What a Language Model Should See When It Retries
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44839
- **AI 摘要**: 文章讨论了语言模型在被判定错误后重新尝试时，是否应该看到之前的推理过程。研究发现，显示推理过程会降低模型纠正错误的能力。
- **原始摘要**: arXiv:2612.44839v1 Announce Type: new Abstract: Language models are often asked to try again after a verifier judges their first attempt incorrect. A reasoning model's attempt has two parts: the reaso...

### 73. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44887
- **AI 摘要**: 文章讨论了视觉语言模型在多语言环境下的安全问题，提出了一种新的多语言基准测试工具SDT-Bench。
- **原始摘要**: arXiv:2612.44887v1 Announce Type: new Abstract: Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety i...

### 74. Aligning LLMs with Human Response Distributions via Energy Score Post-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44975
- **AI 摘要**: 该文章讨论了一种方法来调整大型语言模型（LLMs）以使其响应分布与人类响应分布匹配，使用能量得分后训练技术。
- **原始摘要**: arXiv:2612.44975v1 Announce Type: new Abstract: Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experi...

### 75. Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45014
- **AI 摘要**: 该文章介绍了Ruri v2和v3两个通用的日语文本嵌入模型的开发，通过合并不同数据集的预训练模型提升了检索性能，并通过现代BERT-Ja扩展了输入长度。文章还报告了Ruri v3在多个日语大规模文本嵌入基准测试中的表现。
- **原始摘要**: arXiv:2612.45014v1 Announce Type: new Abstract: We report the development of Ruri v2 and v3, general-purpose Japanese text embedding models. For Ruri v2, we found that merging two models independently...

### 76. Extending Instructed LLMs to Iberian Languages: A Systematic Study of Adaptation Methods
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45034
- **AI 摘要**: 该文章讨论了如何将大型语言模型扩展到西班牙语方言，通过系统比较合并、顺序和联合适应方法，研究了不同资源水平的三个西班牙语方言（巴斯克语、加利西亚语和加泰罗尼亚语），以及不同大小的四个模型（2B到32B参数），文章发现联合适应效果最佳。
- **原始摘要**: arXiv:2612.45034v1 Announce Type: new Abstract: Large Language Models understand many low-resource languages to some extent but still struggle to generate them. Continual pre-training of instructed mo...

### 77. LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45079
- **AI 摘要**: 本文提出了一种名为LEND的方法，用于在长输入上进行推测解码，仅需要一个阅读者。
- **原始摘要**: arXiv:2612.45079v1 Announce Type: new Abstract: In speculative decoding, a small drafter predicts several tokens ahead, and the target model checks them in one pass. On long inputs, attending to the w...

### 78. Accuracy Is Not Validity: Construct Validity Auditing for LLM Essay Graders
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45094
- **AI 摘要**: 文章讨论了在大语言模型（LLM）评分中的构造效度审计，提出了CVM来评估无关编辑对评分的影响。
- **原始摘要**: arXiv:2612.45094v1 Announce Type: new Abstract: In automated English essay scoring, quadratic weighted kappa (QWK) with human scores remains the de facto standard for large language model (LLM) grader...

### 79. When CTC With Shallow N-Gram Fusion Outscores TDT: A Case Study in Vietnamese Speech Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45150
- **AI 摘要**: 文章讨论了在越南语语音识别中，将CTC和语言模型结合使用的效果优于贪婪CTC的方法。
- **原始摘要**: arXiv:2612.45150v1 Announce Type: new Abstract: Hybrid speech recognizers carry a transducer head and an auxiliary CTC head on one encoder. The head is often chosen by greedy accuracy. This case study...

### 80. Learn from Your Better Self: On-Policy Recovery for Sparse Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45180
- **AI 摘要**: 本文提出了一种新的方法SparseOPD，用于改进稀疏语言模型的数学推理和代码生成能力，相比传统的交叉熵恢复和固定轨迹蒸馏方法，其在多个模型上取得了显著的改进。
- **原始摘要**: arXiv:2612.45180v2 Announce Type: new Abstract: Sparse attention reduces inference cost but can induce sparse reasoning drift, where early token deviations compound through autoregressive feedback, de...

### 81. Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45210
- **AI 摘要**: 该文章讨论了推理对多语言事实准确性的影响，使用了IndicQuest-v2基准数据集，评估了18个模型的性能。
- **原始摘要**: arXiv:2612.45210v1 Announce Type: new Abstract: Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap...

### 82. Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45291
- **AI 摘要**: 文章讨论了大型语言模型在管理长期记忆方面的利用问题，提出了一个训练自由的框架MemOrch来优化记忆的使用。
- **原始摘要**: arXiv:2612.45291v1 Announce Type: new Abstract: Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memo...

### 83. SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45349
- **AI 摘要**: 该文章讨论了如何通过SWWC-BNF六写作语法来增强大型语言模型对中文复合词的理解，包括其结构和层次。文章介绍了新的语法形式及其在Gemma模型上的微调。
- **原始摘要**: arXiv:2612.45349v1 Announce Type: new Abstract: Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanj...

### 84. DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45354
- **AI 摘要**: 该文章讨论了一种名为DSparse的方法，用于在并行推测解码中利用目标模型的键值缓存进行稀疏检索，以处理较长的序列。
- **原始摘要**: arXiv:2612.45354v1 Announce Type: new Abstract: Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching a...

### 85. Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45380
- **AI 摘要**: 该文章讨论了在小语言模型上进行微调后，答案准确性和接受度的变化，并提出了一种新的审计方法（PACA）来评估这些变化。
- **原始摘要**: arXiv:2612.45380v1 Announce Type: new Abstract: Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the s...

### 86. LexA: Scaling Language Model Adaptation Beyond GPU Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45385
- **AI 摘要**: 该文章介绍了一种名为LexA的方法，通过在CPU上使用嵌入银行和GPU上的紧凑模块来扩展语言模型的适应性，从而在不增加GPU内存成本的情况下提高了模型的性能。
- **原始摘要**: arXiv:2612.45385v1 Announce Type: new Abstract: Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory c...

### 87. Validity-Aware Jailbreak Evaluation for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.00498
- **AI 摘要**: 该文章讨论了大型语言模型在应对“越狱”攻击时的鲁棒性评估方法，提出了一种基于序列知识和行动层面验证的框架SEAV。
- **原始摘要**: arXiv:2609.00498v1 Announce Type: cross Abstract: Jailbreak robustness has become central to large language model (LLM) safety evaluation, yet prevailing methodologies rely primarily on refusal behavi...

### 88. Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.33987
- **AI 摘要**: 该文章讨论了视觉语言模型在历史照片描述中的可靠性问题，提出了一个事实性语料库来测量模型对照片的依赖程度。
- **原始摘要**: arXiv:2612.33987v1 Announce Type: cross Abstract: National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just...

### 89. Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41523
- **AI 摘要**: 本文研究了共享噪声对Differentially Private语言模型审计的影响，发现共享噪声会显著影响审计结果。
- **原始摘要**: arXiv:2612.41523v1 Announce Type: cross Abstract: Shadow-model membership inference attacks (MIAs), such as RMIA and the reference attack, are widely used to audit differentially private (DP) training...

### 90. Just Look at the Weights: Auditing LoRA Adapters Without Running the Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41691
- **AI 摘要**: 本文提出了一种无需运行模型的LoRA适配器审计方法，通过投影权重更新到词汇表并标准化词得分，最终正确识别了45个隐藏行为的适配器，未标记出37个良性适配器。
- **原始摘要**: arXiv:2612.41691v1 Announce Type: cross Abstract: Fine-tuning can give a language model hidden behaviors that are difficult to detect with black-box auditing. Most auditing methods require running the...

### 91. SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41824
- **AI 摘要**: 该文章讨论了一种名为SourceKV的方法，用于减少长上下文LLM推理过程中KV缓存的瓶颈问题。文章提出了一个新的KV检索方法，通过共享头部级别的索引来提高效率。
- **原始摘要**: arXiv:2612.41824v1 Announce Type: cross Abstract: Long-context LLM inference is increasingly constrained by the KV cache, whose memory footprint and per-step access cost grow with context length. To m...

### 92. Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41896
- **AI 摘要**: 该文章讨论了NoPE Transformers中位置编码的机制，指出通过共享的开始序列（BOS）令牌，可以编码位置信息。
- **原始摘要**: arXiv:2612.41896v1 Announce Type: cross Abstract: Autoregressive Transformers without positional embeddings (NoPE) can recover absolute position. A common explanation is that the causal attention can...

### 93. Same Math, Different Paths? How Training Data Shapes Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41943
- **AI 摘要**: 文章讨论了如何训练数据的来源影响语言模型在数学推理方面的表现，涉及跨域训练和领域内训练的效果对比。
- **原始摘要**: arXiv:2612.41943v1 Announce Type: cross Abstract: Reinforcement learning (RL) has substantially advanced the mathematical reasoning capabilities of Large Language Models (LLMs). However, how the domai...

### 94. Cross-Task Reuse Can Preserve a Rule While a Transformer Takes a Shortcut
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42114
- **AI 摘要**: 文章讨论了Transformer在学习过程中如何保持规则，即使在使用相同中间判断的第二任务中。文章通过实验验证了相关性任务对规则的保护作用。
- **原始摘要**: arXiv:2612.42114v1 Announce Type: cross Abstract: When a shortcut becomes available, does a second task that uses the same intermediate judgment keep a Transformer relying on it? We train small causal...

### 95. Bounding Token Divergence to Unlock Stable Reinforcement Learning for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42394
- **AI 摘要**: 文章讨论了如何通过改进Token级概率来解决大型语言模型中的稳定强化学习问题，提出了一种新的方法KPop。
- **原始摘要**: arXiv:2612.42394v1 Announce Type: cross Abstract: Decoupled reinforcement learning from verifiable rewards (RLVR) relies on separate inference and training engines that, despite sharing identical weig...

### 96. Testing Safeguards in Claude and GPT
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42575
- **AI 摘要**: 文章讨论了Claude和Codex在安全防护方面的表现，涉及敏感问题的回答情况。
- **原始摘要**: arXiv:2612.42575v1 Announce Type: cross Abstract: We measured Claude API classifier stops and Codex visible refusals on a shared bank of 200 English questions selected around documented safeguard topi...

### 97. SpeechScript: Text-to-Speech as Program Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42632
- **AI 摘要**: 文章讨论了SpeechScript模型，它将文本到语音合成视为程序生成。该模型使用一个0.8B参数的语言模型生成一个可读的程序，该程序具有可解释的声学控制。
- **原始摘要**: arXiv:2612.42632v1 Announce Type: cross Abstract: We present SpeechScript, which casts text-to-speech synthesis as program generation. Our approach separates the acoustic properties that a language mo...

### 98. Hundreds of Times the Energy for Fewer Theorems: LLM Provers vs. Automated Theorem Provers in Computational Metaphysics
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42654
- **AI 摘要**: 文章讨论了大型语言模型在计算形而上学中的表现，与传统自动定理证明器进行了比较。
- **原始摘要**: arXiv:2612.42654v2 Announce Type: cross Abstract: Large language models now prove competition mathematics in Lean 4 and have settled open problems with machine-checked proofs, in the vocabulary of Mat...

### 99. Checkpoint Jitter in LLM Fine-Tuning: Measurement, Mechanisms, and Reliable Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42706
- **AI 摘要**: 该文章讨论了在语言模型微调过程中检查点抖动的现象及其影响，提出了一种SSF在线状态空间滤波器来减少抖动对评估的影响。
- **原始摘要**: arXiv:2612.42706v1 Announce Type: cross Abstract: Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is tr...

### 100. SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document Indexes
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42790
- **AI 摘要**: 该文章讨论了SAGE-I框架，用于压缩视觉文档检索中的多向量索引，通过轻量级的注意力头和预算选择器来提高效率。
- **原始摘要**: arXiv:2612.42790v1 Announce Type: cross Abstract: Late-interaction vision-language retrievers such as ColPali achieve strong visual document retrieval by representing each page with hundreds of patch-...

### 101. Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42867
- **AI 摘要**: 该文章讨论了一种新的方法来评估模型更新的效果，这种方法利用了模型在不同版本下的响应变化，提出了一种新的评估策略，以减少对参考标签的需求。
- **原始摘要**: arXiv:2612.42867v1 Announce Type: cross Abstract: Evaluating a model update means estimating the performance change between the old and new versions. Reference labels are costly, so a small sample rec...

### 102. HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42997
- **AI 摘要**: 本文提出了一种名为HAPC的方法，用于压缩大型语言模型的内部文档缓存，该方法旨在减少内存使用。
- **原始摘要**: arXiv:2612.42997v1 Announce Type: cross Abstract: Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history. To do so, they...

### 103. Beyond Top-K: Adaptive Spatiotemporal Summaries for Long-Video Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43154
- **AI 摘要**: 该文章讨论了如何在注意力机制中使用适应性时空摘要来处理长视频，通过实验展示了不同摘要数量对性能的影响。
- **原始摘要**: arXiv:2612.43154v1 Announce Type: cross Abstract: Extending a 640 x 384 video from one minute to two increases the number of query-key pairs per head per layer from 1.89 billion to 7.51 billion in our...

### 104. Does Visual Feedback Correct the Referent or Refine the Box? Matched Tests of Second-Pass Grounding in Vision-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43296
- **AI 摘要**: 该文章讨论了视觉反馈是否改变模型对物体的识别或改进框的精度，通过对比测试了多个视觉语言模型。
- **原始摘要**: arXiv:2612.43296v1 Announce Type: cross Abstract: Does seeing its first bounding box prompt a model to change objects or refine the box? We test five multimodal models on Talk2Car and use RefCOCOg for...

### 105. Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43545
- **AI 摘要**: 文章讨论了在组合优化中使用Feasibility-Aligned Policy Optimization (FAPO)来优化大型语言模型的方法，以确保可行解的质量。
- **原始摘要**: arXiv:2612.43545v1 Announce Type: cross Abstract: In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Re...

### 106. Loop-Aware Compression for Looped Mixture-of-Experts: Pass-Stratified Expert Pruning and L2-Anchored Differentiable GGUF Block-Scale Distillation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43567
- **AI 摘要**: 该文章讨论了在混合专家模型中，通过循环压缩减少内存使用的方法，包括LA-REAP和LA-Quant两种方法。
- **原始摘要**: arXiv:2612.43567v1 Announce Type: cross Abstract: In a looped mixture-of-experts language model, one set of weights must serve several passes through the same layers. We study how this constraint affe...

### 107. Tool Marks: Tracing Distilled Models Through Their Tool Calls
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43650
- **AI 摘要**: 该文章讨论了如何通过模型的工具调用来追踪和验证模型的训练过程，以防止非法模型的生成。文章提出了一种方法来识别模型的风格选择。
- **原始摘要**: arXiv:2612.43650v1 Announce Type: cross Abstract: Policymakers and frontier labs are increasingly working to prevent illicit distillation, citing missing safeguards, intellectual property, and geopoli...

### 108. Models and Their Worlds: Representation, Generation, and Biological Discovery
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43757
- **AI 摘要**: 文章主要讨论了如何使用模型来表示和生成数据，以及如何利用训练好的模型进行科学研究。内容涉及基因序列和语言模型的研究。
- **原始摘要**: arXiv:2612.43757v1 Announce Type: cross Abstract: When we fit a model to data, we build a mathematical world: a space of possible observations and the relationships between them. This thesis is about...

### 109. The Watermelon Game: Can Looped Transformers Compose What They Learn Apart?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43807
- **AI 摘要**: 文章讨论了Looped Transformers在独立训练后能否共享计算，并且在不同的基准测试中取得了接近完整深度集成的准确率。文章还揭示了上下文知识和参数知识之间的功能差异。
- **原始摘要**: arXiv:2612.43807v1 Announce Type: cross Abstract: Latent communication enables language models to reason together by exchanging internal representations. Thinking is Talking (TiT) showed that instance...

### 110. OWL Consistency Checking with Logical Neural Networks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43827
- **AI 摘要**: 本文研究了逻辑神经网络在OWL语义网一致性验证中的应用，结果显示逻辑神经网络在效率上优于传统方法。
- **原始摘要**: arXiv:2612.43827v1 Announce Type: cross Abstract: The Web Ontology Language (OWL) is a Semantic Web language that serves as a framework for Semantic Reasoning. One of the challenges when working with...

### 111. Knowing the Time Is Not Keeping Time: Temporal Commitments for Streaming Video-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44261
- **AI 摘要**: 该文章讨论了用于实时处理连续视频流的流视频语言模型，引入了StreamClock基准来评估这些模型在处理时间承诺方面的性能。文章指出，尽管一些模型在提供时间戳的情境下能够完成大约10%的任务，但它们在实际操作中的表现仍然不佳。
- **原始摘要**: arXiv:2612.44261v1 Announce Type: cross Abstract: Streaming video-language models process continuous video streams in real time, so they must not only answer questions about elapsed time but also act...

### 112. HoldFire: Beyond Per-Frame Reweighting for Proactive Streaming Video Dialogue
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44318
- **AI 摘要**: 该文章讨论了一种新的视频对话模型HoldFire，旨在解决视频语言模型在处理静默帧过多时的性能问题。
- **原始摘要**: arXiv:2612.44318v1 Announce Type: cross Abstract: Proactive streaming video-language models decide every frame whether to stay silent or speak, though silent frames vastly outnumber triggers. Assuming...

### 113. SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44427
- **AI 摘要**: 文章讨论了用于2D像素艺术动画的SABER框架，该框架结合了视觉语言模型代码生成和离散颜色2D细化。文章介绍了训练方法和推理过程。
- **原始摘要**: arXiv:2612.44427v1 Announce Type: cross Abstract: 2D pixel-art sprite animation is essential to 2D game development, yet frame-by-frame hand-drawing scales poorly for growing indie teams. To improve i...

### 114. Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44510
- **AI 摘要**: 文章讨论了跨模态推理蒸馏的两个评估工具存在的问题，并指出其对视觉语言模型的负面影响，提出修复这些问题的方法。
- **原始摘要**: arXiv:2612.44510v1 Announce Type: cross Abstract: Distilling the chain-of-thought of a text-only language model into a vision-language model is a mainstream way to strengthen multimodal reasoning. Its...

### 115. Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44577
- **AI 摘要**: 该文章讨论了在语言模型的强化学习中，如何通过稀疏激活重放和直通估计来减少策略梯度误差，特别是在30亿参数模型上的实验效果显著。
- **原始摘要**: arXiv:2612.44577v1 Announce Type: cross Abstract: In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different...

### 116. QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44586
- **AI 摘要**: 本文提出了一种新的训练自由框架QRPE，用于缓解量化误差，通过相对提示进化来生成校准数据，实验结果显示其在多个模型家族中有效提升了平均准确率。
- **原始摘要**: arXiv:2612.44586v1 Announce Type: cross Abstract: Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy d...

### 117. Gradient-Guided Fine-Tuning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44613
- **AI 摘要**: 该文章讨论了一种新的Fine-Tuning方法Gradient-Guided Fine-Tuning，通过任务相关的激活对齐来学习参考解决方案，以提高语言模型的性能。
- **原始摘要**: arXiv:2612.44613v1 Announce Type: cross Abstract: Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can sup...

### 118. AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44674
- **AI 摘要**: 本文介绍了一个用于现代希腊语的文本到语音质量评估框架AthenaTTS-Bench，该框架旨在评估和解决复杂语言挑战。
- **原始摘要**: arXiv:2612.44674v1 Announce Type: cross Abstract: Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench...

### 119. Rubrics as Selectors: Quality-Aware Trajectory Downsampling for Reinforcement Learning with Verifiable Rewards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44752
- **AI 摘要**: 该文章讨论了如何在强化学习中使用可验证奖励来训练策略，提出了Rubrics as Selectors框架来选择更好的轨迹用于策略更新。
- **原始摘要**: arXiv:2612.44752v1 Announce Type: cross Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) trains policies from automatically checked outcomes, yet answer correctness does not guarantee a...

### 120. Does Noise Hide the Prompt? Provable Injectivity and Prompt Recovery in Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44796
- **AI 摘要**: 文章讨论了扩散语言模型在噪声下的可区分性和提示恢复问题，证明了扩散语言模型在不同噪声下仍然保持可区分性。
- **原始摘要**: arXiv:2612.44796v1 Announce Type: cross Abstract: Hidden states of autoregressive language models are known to be injective: different prompts almost surely produce distinct representations, enabling...

### 121. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45073
- **AI 摘要**: 文章讨论了五款中国和五款美国的开放权重语言模型的安全性测试结果，未发现模型在安全性方面存在明显问题。
- **原始摘要**: arXiv:2612.45073v1 Announce Type: cross Abstract: US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, wea...

### 122. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45140
- **AI 摘要**: 本文提出了一种新的预训练方法SuperVISOR，用于孤立手语识别，该方法使用可见性掩码对骨架输入进行监督，显著减少了预训练所需的资源。
- **原始摘要**: arXiv:2612.45140v2 Announce Type: cross Abstract: Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundred...

### 123. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45303
- **AI 摘要**: 该文章讨论了一种名为Q-PAIR的方法，用于从连续文档中学习符号世界模型。Q-PAIR通过生成关于缺失信息的开放问题来引导证据的获取。
- **原始摘要**: arXiv:2612.45303v1 Announce Type: cross Abstract: In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model fr...

### 124. Learning to Transfer Prompts for Text Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2022年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2205.01543
- **AI 摘要**: 文章讨论了通过改进提示学习技术来提高预训练语言模型在文本生成任务中的泛化能力，提出了一个新的基于提示的方法PTG。
- **原始摘要**: arXiv:2205.01543v3 Announce Type: replace Abstract: Pretrained language models (PLMs) have made remarkable progress in text generation tasks via fine-tuning. While, it is challenging to fine-tune PLMs...

### 125. GLEE: A Unified Framework and Benchmark for Language-based Economic Environments
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2410.05254
- **AI 摘要**: 文章讨论了大型语言模型在经济和战略互动中的潜力，涉及LLMs的行为理性、提示框架的影响、与人类的表现比较、是否达成效率和公平的结果等问题。
- **原始摘要**: arXiv:2410.05254v4 Announce Type: replace Abstract: Large Language Models (LLMs) show significant potential in economic and strategic interactions, where communication via natural language is often pr...

### 126. Distance between Relevant Information Pieces Causes Bias in Long-Context LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2410.14641
- **AI 摘要**: 文章讨论了大型语言模型在处理长输入时存在的位置偏差问题，特别是信息片段之间的距离对模型性能的影响。
- **原始摘要**: arXiv:2410.14641v4 Announce Type: replace Abstract: Positional bias in large language models (LLMs) hinders their ability to effectively process long inputs. A prominent example is the "lost in the mi...

### 127. RED: Unleashing Token-Level Rewards from Holistic Feedback via Reward Redistribution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2411.08302
- **AI 摘要**: 该文章讨论了如何通过RED方法，利用细粒度的奖励分配来提高语言模型的性能，RED方法允许奖励模型为每个令牌分配信用。
- **原始摘要**: arXiv:2411.08302v3 Announce Type: replace Abstract: Reinforcement learning from human feedback (RLHF) offers a promising approach to aligning large language models (LLMs) with human preferences. Typic...

### 128. Do as We Do, Not as You Think: the Conformity of Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2501.13381
- **AI 摘要**: 该文章讨论了大型语言模型在多智能体系统中的从众现象，包括从众的存在、影响因素以及缓解策略。
- **原始摘要**: arXiv:2501.13381v3 Announce Type: replace Abstract: Recent advancements in large language models (LLMs) revolutionize the field of intelligent agents, enabling collaborative multi-agent systems capabl...

### 129. Learning to Generate Structured Output with Schema Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2502.18878
- **AI 摘要**: 该文章讨论了大型语言模型在生成结构化输出方面的能力，特别是针对给定的JSON schema，文章提出了一种基于SchemaBench的评估方法来改进模型的性能。
- **原始摘要**: arXiv:2502.18878v3 Announce Type: replace Abstract: This study investigates the structured generation capabilities of large language models (LLMs), focusing on producing valid JSON outputs against a g...

### 130. Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2503.02519
- **AI 摘要**: 该文章讨论了如何改进大型语言模型代理的决策过程，提出了一个名为Generator-Assistant Stepwise Rollback (GA-Rollback)的新框架，以解决其在执行任务时可能出现的错误传播问题。
- **原始摘要**: arXiv:2503.02519v5 Announce Type: replace Abstract: Large language model (LLM) agents typically adopt a step-by-step reasoning framework, in which they interleave the processes of thinking and acting...

### 131. Can Pruning Improve Reasoning? Revisiting Long-CoT Compression with Capability in Mind for Better Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.14582
- **AI 摘要**: 本文探讨了如何通过能力对齐重新审视长链推理的压缩方法，提出了一种新的结构优先于评分的方法Prune-on-Logic，并通过验证逻辑图来消除自我怀疑的触发，提高了模型的准确性和效率。
- **原始摘要**: arXiv:2505.14582v5 Announce Type: replace Abstract: Long chain-of-thought (Long-CoT) reasoning improves accuracy in LLMs, yet its verbose, self-reflective style hinders effective distillation into sma...

### 132. Cross-Lingual Pitfalls: Automatic Probing Cross-Lingual Weakness of Multilingual Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.18673
- **AI 摘要**: 该文章讨论了多语言大型语言模型在不同语言之间的跨语言弱点，通过自动方法发现这些弱点，并展示了这些弱点在不同模型和语言之间的转移。
- **原始摘要**: arXiv:2505.18673v2 Announce Type: replace Abstract: Language models are used in many languages, yet a model that answers a question correctly in English may fail on the same question in another langua...

### 133. Learning an Efficient Multi-Turn Dialogue Evaluator from Multiple LLM Judges
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2508.00454
- **AI 摘要**: 该文章讨论了一种通过多个大型语言模型（LLM）作为裁判来评估对话能力的方法，旨在减少计算开销并提高评估效率。
- **原始摘要**: arXiv:2508.00454v5 Announce Type: replace Abstract: Evaluating the conversational abilities of large language models (LLMs) remains a challenging task. Current mainstream approaches primarily rely on...

### 134. Chimera: Diagnosing Visual Language Understanding Shortcuts in Vision-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2509.22437
- **AI 摘要**: 该文章讨论了如何通过一个基于符号学的测试套件来诊断视觉语言模型在视觉推理任务中的捷径问题。
- **原始摘要**: arXiv:2509.22437v2 Announce Type: replace Abstract: High accuracy on a visual reasoning benchmark does not establish that a vision-language model (VLM) uses the diagram to answer. To examine this gap,...

### 135. CoT Vectors: Transferring and Probing the Reasoning Mechanisms of LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.00579
- **AI 摘要**: 文章讨论了CoT Vectors技术，这是一种用于增强大型语言模型推理能力的新方法，通过引入编码多步推理知识的紧凑表示来实现。
- **原始摘要**: arXiv:2510.00579v2 Announce Type: replace Abstract: Chain-of-Thought (CoT) prompting has emerged as a powerful approach to enhancing the reasoning capabilities of Large Language Models (LLMs). However...

### 136. Multi-RADS Synthetic Radiology Report Dataset and Head-to-Head Benchmarking of 41 Open-Weight and Proprietary Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.03232
- **AI 摘要**: 该文章讨论了创建一个用于多RADS标准的合成放射学报告集，并比较了开源权重小语言模型和专有模型在RADS分配方面的有效性和准确性。
- **原始摘要**: arXiv:2601.03232v2 Announce Type: replace Abstract: Background: Reporting and Data Systems (RADS) standardize radiology risk communication but automated RADS assignment from narrative reports is chall...

### 137. Detecting LLM-Generated Text with Performance Guarantees
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.06586
- **AI 摘要**: 该文章讨论了如何使用分类器检测语言模型生成的文本，提供了一种不依赖于辅助信息的文本分类方法。
- **原始摘要**: arXiv:2601.06586v2 Announce Type: replace Abstract: Large language models (LLMs) such as GPT and Claude have been deeply integrated into our daily life. They now support a wide range of tasks: from di...

### 138. ReGuLaR: Variational Latent Reasoning Guided by Rendered Chain-of-Thought
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.23184
- **AI 摘要**: 文章讨论了如何通过渲染链式思考来指导隐变量推理，解决大型语言模型在隐变量推理中的计算冗余问题。
- **原始摘要**: arXiv:2601.23184v2 Announce Type: replace Abstract: While Chain-of-Thought (CoT) significantly enhances the performance of Large Language Models (LLMs), explicit reasoning chains introduce substantial...

### 139. UPA: Unsupervised Prompt Agent via Tree-Based Search and Selection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.23273
- **AI 摘要**: 本文提出了一种无监督的提示代理UPA，它通过树形搜索和选择来实现结构化的搜索和选择，而不依赖于真实的奖励信号。
- **原始摘要**: arXiv:2601.23273v3 Announce Type: replace Abstract: Prompt agents have recently emerged as a promising paradigm for automated prompt optimization, framing prompt discovery as a sequential decision-mak...

### 140. TAPS: Task Aware Proposal Distributions for Speculative Sampling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2603.27027
- **AI 摘要**: 文章讨论了在自回归生成中使用轻量级草案模型进行推测采样的方法，以及这些草案模型在不同数据集上的表现。
- **原始摘要**: arXiv:2603.27027v2 Announce Type: replace Abstract: Speculative decoding accelerates autoregressive generation by letting a lightweight draft model propose future tokens that a larger target model the...

### 141. SafeReAct: Finding and Reactivating Post-Trained LLMs' Hidden Safety Mechanisms
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.00012
- **AI 摘要**: 文章讨论了大型语言模型在特定任务上的表现需要经过微调或后训练，但这种训练会降低模型的安全性。文章分析了这种安全性的下降原因。
- **原始摘要**: arXiv:2604.00012v2 Announce Type: replace Abstract: Despite the impressive performance of general-purpose large language models (LLMs), they often require fine-tuning or post-training to excel at spec...

### 142. Large Language Model Post-Training: An Analytical Survey of Functional Roles and Behavioral Evidence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.07941
- **AI 摘要**: 文章讨论了大型语言模型在训练后的不同学习方法及其功能角色，但未涉及具体的技术细节或应用。
- **原始摘要**: arXiv:2604.07941v3 Announce Type: replace Abstract: Large language model (LLM) post-training combines diverse learning methods, yet benchmark improvements alone reveal little about which behaviors cha...

### 143. StructMem: Structured Memory for Long-Horizon Behavior in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.21748
- **AI 摘要**: 文章讨论了用于长对话代理的结构化记忆系统StructMem，该系统旨在捕捉事件之间的关系，以支持时间推理和多跳问题回答。
- **原始摘要**: arXiv:2604.21748v2 Announce Type: replace Abstract: Long-term conversational agents need memory systems that capture relationships between events, not merely isolated facts, to support temporal reason...

### 144. Minimizing Modality Gap from the Input Side: Your Speech LLM Can Be a Prosody-Aware Text LLM
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.05927
- **AI 摘要**: 文章讨论了如何通过在输入侧减少语音大语言模型和文本大语言模型之间的模态差距，提出了TextPro-SLM模型。
- **原始摘要**: arXiv:2605.05927v4 Announce Type: replace Abstract: Speech large language models (SLMs) are typically built from text large language model (TLM) checkpoints, yet they still suffer from a substantial m...

### 145. Chain-based Distillation for Effective Initialization of Variable-Sized Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.07783
- **AI 摘要**: 本文提出了一种新的知识蒸馏方法Chain-based Distillation (CBD)，用于高效初始化大小可变的小语言模型。
- **原始摘要**: arXiv:2605.07783v2 Announce Type: replace Abstract: Large language models (LLMs) achieve strong performance but remain costly to deploy in resource-constrained settings. Training small language models...

### 146. SimReg: Achieving Higher Performance in the Pretraining via Embedding Similarity Regularization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.08809
- **AI 摘要**: 文章讨论了通过嵌入相似性正则化损失提高大规模语言模型预训练性能的方法，该方法旨在减少同一标签序列中的嵌入相似度，并通过对比损失将不同标签的嵌入分开。
- **原始摘要**: arXiv:2605.08809v2 Announce Type: replace Abstract: Pretraining large language models (LLMs) with next-token prediction has led to remarkable advances, yet the context-dependent nature of token embedd...

### 147. ARES: Multi-Agent Rubric Synthesis for Scalable LLM Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.23454
- **AI 摘要**: 该文章讨论了如何通过多智能体系统（Multi-Agent Rubric synthEsis）来提高大规模语言模型（LLMs）在强化学习（RL）中的应用，特别是在缺乏明确参考答案和自动检查结果的领域。
- **原始摘要**: arXiv:2605.23454v3 Announce Type: replace Abstract: Reinforcement learning (RL) post-training for large language models (LLMs) scales in mathematics and code, where tasks with reference answers and au...

### 148. Lngram: N-gram Conditional Memory in Latent Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.24869
- **AI 摘要**: 文章讨论了Lngram模型，它在潜在空间中学习直接来自隐藏状态的离散符号，并在这些符号上执行N-gram查找。该模型旨在改进标准Transformer和Engram在序列建模中的表现。
- **原始摘要**: arXiv:2605.24869v2 Announce Type: replace Abstract: Sequence modeling requires both compositional reasoning and local static knowledge retrieval, yet standard Transformers handle both through dense co...

### 149. Disentangling Uncertainty and Sycophancy in LM Conformity
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.27288
- **AI 摘要**: 文章讨论了语言模型在面对用户反馈时的合从行为，提出模型的合从行为受到不确定性和谄媚行为的双重影响。
- **原始摘要**: arXiv:2605.27288v2 Announce Type: replace Abstract: Language models (LMs) are known to yield an initial stance to conform to user pushback. While prior research largely attributes this behavior to syc...

### 150. PolyFact: Comparing Consistency-Driven Post-training Methods for Cross-Lingual Factual Recall
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.06586
- **AI 摘要**: 本文介绍了一种名为PolyFact的方法，用于比较基于一致性驱动的后训练方法在跨语言事实检索中的表现。文章提出了一个包含60K Wikidata事实的多语言事实问答数据集，并提出了一种新的方法GRPO。
- **原始摘要**: arXiv:2606.06586v3 Announce Type: replace Abstract: Large language models (LLMs) trained predominantly on English data encode substantial world knowledge, yet often fail to express it reliably in othe...

### 151. Measuring Human Value Expression in Social Media Texts: LLM Annotation Evaluation and Implications for Social Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.11018
- **AI 摘要**: 该文章讨论了使用大型语言模型测量社会科学研究中的主观概念时，不同模型和提示策略在文本中表达价值观方面的操作化问题。
- **原始摘要**: arXiv:2606.11018v4 Announce Type: replace Abstract: The use of large language models (LLMs) to measure subjective constructs in the social sciences raises concerns about the sensitivity of substantive...

### 152. Evolution Fine-Tuning: Learning to Discover Across 371 Optimization Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.29082
- **AI 摘要**: 文章讨论了通过进化搜索框架解决优化任务的方法，特别是如何让模型在不同任务中迭代优化解决方案。
- **原始摘要**: arXiv:2606.29082v2 Announce Type: replace Abstract: Would experience designing faster GPU kernels also help close in on a long-standing open mathematical conjecture? Large Language Models (LLMs) integ...

### 153. PIVOT: Efficient Query-Group Indexing for Token-Level Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.24593
- **AI 摘要**: 本文介绍了一种名为PIVOT的高效查询分组索引方法，用于提高基于DeepSeek Sparse Attention的生产系统中token级稀疏注意力的效率。
- **原始摘要**: arXiv:2607.24593v2 Announce Type: replace Abstract: Token-level sparse attention, as implemented by DeepSeek Sparse Attention (DSA) in production systems, makes the downstream attention efficient but...

### 154. VisualPatchWorld: Code LLMs as Hypothesis Generators for Executable World Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.25236
- **AI 摘要**: 该文章讨论了一种名为VisualPatchWorld的方法，用于改进语言模型生成的代码世界模型。文章提到了如何将视觉观测转化为场景图，并使用代码语言模型进行一次提示，然后在离线轨迹上进行数值拟合，最后...
- **原始摘要**: arXiv:2607.25236v3 Announce Type: replace Abstract: World models predict how an environment evolves under action so agents can plan. Neural latent models learn this from pixels, leaving dynamics impli...

### 155. Unfolding Scientific Papers: Reconstructing the Writing Process of Whole Documents for Continued Pretraining
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.25826
- **AI 摘要**: 文章讨论了将科学论文拆分成写作轨迹以继续预训练的方法，通过这种方式，语言模型能够学习从整篇文档中写作。
- **原始摘要**: arXiv:2608.25826v3 Announce Type: replace Abstract: Recent work augments short passages with reasoning inferred from the finished text to improve data efficiency and performance on reasoning tasks. We...

### 156. AI Models Can Predict and Collaboratively Modulate Human Memory Search
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.26152
- **AI 摘要**: 文章讨论了大型语言模型在人类记忆搜索中的预测和协作调节能力，属于AI模型类别。
- **原始摘要**: arXiv:2608.26152v3 Announce Type: replace Abstract: Large language models (LLMs) exhibit unprecedented natural language generation and many text-based problem-solving capabilities. Indeed, in many lan...

### 157. Contamination Inflates Scores but Rarely Reorders Large Language Model Leaderboards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.02899
- **AI 摘要**: 文章讨论了大型语言模型排行榜中测试数据泄露（即污染）的问题，提出污染不仅会增加绝对得分，还会扰乱模型排名。文章通过实验验证了这一观点。
- **原始摘要**: arXiv:2609.02899v2 Announce Type: replace Abstract: Benchmark contamination, the leakage of test items into training data, is widely described as a threat to the reliability of large language model (L...

### 158. TALON: A Temporally Aware Longitudinal Framework for Radiology Report Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.20826
- **AI 摘要**: 该文章讨论了一种新的放射学报告生成框架TALON，旨在适应患者历史的变量长度，并通过相似性和变化通道分别比较当前研究与每个先前的研究。
- **原始摘要**: arXiv:2609.20826v2 Announce Type: replace Abstract: Current radiology report generation (RRG) models usually use a single study or only the most recent prior, limiting longitudinal comparisons and det...

### 159. Time-Incremental Continued Pretraining of LLMs: Knowledge Updates Without Catastrophic Forgetting
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.23916
- **AI 摘要**: 该文章讨论了持续预训练在大型语言模型中的应用，特别是在更新已发布的模型时如何避免遗忘。
- **原始摘要**: arXiv:2609.23916v2 Announce Type: replace Abstract: Large language models become outdated as the world changes beyond their pretraining cutoff. Continued pretraining (CPT) on newly crawled web data of...

### 160. PACE-dLLM: Elastic Block Decoding via Confidence Cliff Estimation for Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.26249
- **AI 摘要**: 本文提出了一种新的扩散语言模型（dLLM）PACE-dLLM，通过自适应的预测范围来提高模型的性能。
- **原始摘要**: arXiv:2609.26249v3 Announce Type: replace Abstract: Diffusion language models (dLLMs), such as LLaDA and Dream, have become competitive with autoregressive (AR) LLMs in generation quality while suppor...

### 161. SemMSA: Latent Semantic-Aided Robust Multimodal Sentiment Analysis with Incomplete Data
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.30238
- **AI 摘要**: 该文章讨论了SemMSA模型，一个利用语言模型和无锚谱对齐技术来处理不完整数据的多模态情感分析框架。
- **原始摘要**: arXiv:2609.30238v4 Announce Type: replace Abstract: Recent research on Multimodal Sentiment Analysis (MSA) has focused on learning from language, visual, and acoustic modalities with incomplete data t...

### 162. MemSafe: Risk-Controlled Selective Prediction with Localized Memory Evidence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.32269
- **AI 摘要**: 本文介绍了一种名为MemSafe的方法，用于在记忆增强型代理中实现风险控制下的选择性预测。
- **原始摘要**: arXiv:2609.32269v2 Announce Type: replace Abstract: Memory-augmented agents often drop required facts during retrieval or compression yet still generate fluent answers. We introduce MemSafe, which sep...

### 163. Can LLMs Uncover Hidden Physical Laws through Free Exploration?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.37649
- **AI 摘要**: 文章讨论了大型语言模型是否能在改变的物理定律环境中发现隐藏的物理定律，提出了LongChang框架来模拟环境并让模型进行探索。
- **原始摘要**: arXiv:2610.37649v2 Announce Type: replace Abstract: In a world with altered physical laws, can large language models (LLMs) notice unexpected behavior, such as heavier objects falling more slowly, and...

### 164. Using an LLM to Tackle Difficult Cases in NER for Nepali Tweets
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.08967
- **AI 摘要**: 文章讨论了使用LLM解决尼泊尔推文NER中的困难案例，通过提高F1分数，LLM在困难测试集上超过了PLM。
- **原始摘要**: arXiv:2611.08967v2 Announce Type: replace Abstract: Named entity recognition (NER) is challenging for social media data in a low-resource language. LLMs often lag behind pretrained language models (PL...

### 165. All Quiet on the Neural Front: Language Models Do Not Report Injected Pain States
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.10123
- **AI 摘要**: 文章讨论了语言模型是否能报告代表和作用于的疼痛状态，通过向模型注入疼痛方向，模型并未报告疼痛，且模型在被询问时也未识别出疼痛。
- **原始摘要**: arXiv:2611.10123v4 Announce Type: replace Abstract: Can a language model report a pain state that it represents and acts on? Recent work found a linear pain direction in open-weight models that, when...

### 166. Language Models Meet Vibration Testing for LEO Constellation Satellites with Calibrated Response Prediction from Few-shot Sweeps
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.20579
- **AI 摘要**: 文章讨论了大型语言模型在低地球轨道巨型卫星星座振动测试中的应用，提出了一种确定性验证门以确保模型输出的正确性。
- **原始摘要**: arXiv:2611.20579v2 Announce Type: replace Abstract: Large language models (LLMs) increasingly drive engineering analysis end to end, turning textual records into the inputs of numerical programs, but...

### 167. The Temporal Residual: Learning Where to Carry State Across Tokens
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.29843
- **AI 摘要**: 该文章讨论了如何在预训练的语言模型中保留状态，并提出了一种称为‘时间残差’（Temporal Residual）的方法来实现这一目标。
- **原始摘要**: arXiv:2611.29843v3 Announce Type: replace Abstract: Prior work has shown that continuous state can be carried between tokens of a pretrained language model. We study two remaining questions: which lay...

### 168. How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.05890
- **AI 摘要**: MIT CSAIL研究人员报告称，对小推理模型Qwen3.5-0.8B进行权重空间编辑，提高了GPT-6 Astra在数学问题上的准确率。本文预注册并进行了相同比较，结果表明编辑模型在思考模式下仍保持优势，但生成的答案更多。
- **原始摘要**: arXiv:2612.05890v2 Announce Type: replace Abstract: MIT CSAIL researchers reported in November 2026 that GPT-6 Astra, editing the small reasoning model Qwen3.5-0.8B without training, raised its MATH-5...

### 169. SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12945
- **AI 摘要**: 文章讨论了SORU方法，这是一种用于文本序列后激活空间中去学习的参数效率框架，旨在减少指定训练数据对模型的影响，而无需从头开始重新训练。
- **原始摘要**: arXiv:2612.12945v2 Announce Type: replace Abstract: Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence u...

### 170. Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.15369
- **AI 摘要**: 该文章讨论了递归集体智能（RCI）在多智能体系统中的学习过程，通过实验分析了共享信息和推理能力的变化。
- **原始摘要**: arXiv:2612.15369v2 Announce Type: replace Abstract: Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is...

### 171. Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.19690
- **AI 摘要**: 本文提出了一种新的Graph Foundation Models（GFM）框架FlowGFM，用于解决GFM在不同图领域和任务中的泛化和扩展能力受限的问题。
- **原始摘要**: arXiv:2612.19690v2 Announce Type: replace Abstract: Graph Foundation Models seek to transfer knowledge across diverse graph domains and tasks, yet their generalization and scaling abilities remain lar...

### 172. Why Do Language Models Walk Away from Profitable Coordination?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.20286
- **AI 摘要**: 文章讨论了语言模型在协调游戏中的行为，分析了模型在有和没有赔率信息情况下做出选择的原因。
- **原始摘要**: arXiv:2612.20286v3 Announce Type: replace Abstract: We see people agree in silence, though a sure option can break the agreement of a group. Why do language models leave profitable coordination: becau...

### 173. Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.22475
- **AI 摘要**: 该文章讨论了基于评语的大规模控制研究，提出了一种五重重写设计框架来控制评语的写作属性，以评估评语对LLM评分的影响。
- **原始摘要**: arXiv:2612.22475v3 Announce Type: replace Abstract: Rubric-based LLM judges now grade benchmarks and supply rewards for training. How the rubric is written is left uncontrolled, and its effect is hard...

### 174. DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.30244
- **AI 摘要**: 本文提出了一种新的预训练模型增长方法DAMG，旨在解决现有方法在模型扩张和数据调度方面缺乏灵活性的问题。
- **原始摘要**: arXiv:2612.30244v2 Announce Type: replace Abstract: Pre-training large language models (LLMs) from scratch requires computational resources, making efficient model scaling an important problem. Existi...

### 175. Identify Then Generate: Curriculum Reinforcement Learning with Preference Utility Gain for Personalized Text Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.31934
- **AI 摘要**: 该文章讨论了一种新的生成式学习方法Identify-Then-Generate(ITG)，用于个性化文本生成，通过学习生成质量来识别用户偏好，而非仅仅依赖于相似性匹配。
- **原始摘要**: arXiv:2612.31934v2 Announce Type: replace Abstract: Personalized text generation requires large language models (LLMs) to produce responses that reflect individual users' preferences, which are typica...

### 176. When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35199
- **AI 摘要**: 该文章讨论了在使用冻结的大语言模型进行事实验证时，准确性可能误导的问题。文章通过实验评估了不同配置下的预测效果。
- **原始摘要**: arXiv:2612.35199v2 Announce Type: replace Abstract: Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, cla...

### 177. Do LLM Debaters Mention the Votes That Change Their Answers?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37633
- **AI 摘要**: 该文章讨论了语言模型在改变答案时是否提及导致其改变的投票信息，涉及模型的解释和推理机制。
- **原始摘要**: arXiv:2612.37633v2 Announce Type: replace Abstract: When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies...

### 178. In-gram: In-Context N-gram Memory for Hybrid Language Models with Fewer Attention Layers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.39155
- **AI 摘要**: 该文章讨论了In-gram内存层在混合语言模型中的应用，通过减少softmax注意力层的数量来提高模型性能。
- **原始摘要**: arXiv:2612.39155v2 Announce Type: replace Abstract: Recent open hybrid language models mix linear-attention and softmax-attention layers at ratios up to 7:1, yet the remaining softmax-attention caches...

### 179. Marlin: Recurrent KV Memory for Looped Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.39723
- **AI 摘要**: 本文介绍了一种名为Marlin的模型，它引入了一个无额外参数的循环键值（KV）内存，用于解决预训练的循环模型在未见过的两跳提示下无法实现链式思维的问题。
- **原始摘要**: arXiv:2612.39723v2 Announce Type: replace Abstract: Pretrained looped models reuse the same Transformer blocks across loops, yet they fail unseen two-hop prompts without chain-of-thought (CoT). We int...

### 180. Video DataFlywheel: Resolving the Impossible Data Trinity in Video-Language Understanding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2409.19532
- **AI 摘要**: 该文章讨论了在视频语言理解领域存在的数据量、多样性和质量之间的‘不可能三元组’问题，并提出了一种名为Video DataFlywheel的新框架来解决这个问题。
- **原始摘要**: arXiv:2409.19532v2 Announce Type: replace-cross Abstract: Recently, video-language understanding has achieved great success through large-scale pre-training. However, data scarcity remains a prevailin...

### 181. When Your Own Output Becomes Your Training Data: Noise-to-Meaning Loops and a Formal RSI Trigger
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.02888
- **AI 摘要**: 本文介绍了一种新的自改进模型N2M-RSI，该模型展示了当AI代理将自身输出作为输入并达到信息整合阈值时，其内部复杂度将无界增长。
- **原始摘要**: arXiv:2505.02888v3 Announce Type: replace-cross Abstract: We present Noise-to-Meaning Recursive Self-Improvement (N2M-RSI), a minimal formal model showing that once an AI agent feeds its own outputs b...

### 182. One RL to See Them All: Visual Triple Unified Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.18129
- **AI 摘要**: 文章讨论了统一多模态强化学习的方法，提出了一种基于视觉三元组的统一多模态强化学习方法，该方法包括样本级奖励路由、验证器级结果验证和源级诊断。
- **原始摘要**: arXiv:2505.18129v4 Announce Type: replace-cross Abstract: Reinforcement learning (RL) is becoming an important direction for post-training vision-language models (VLMs), but public training methodolog...

### 183. Atlas-Alignment: Making Interpretability Transferable Across Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.27413
- **AI 摘要**: 文章讨论了如何通过Atlas-Alignment框架使新的语言模型的解释性与预训练的Concept Atlas对齐，从而减少解释性的成本。
- **原始摘要**: arXiv:2510.27413v3 Announce Type: replace-cross Abstract: Interpretability is crucial for building safe, reliable, and controllable language models, yet existing interpretability pipelines remain cost...

### 184. DataFlow: An LLM-Driven Framework for Unified Data Preparation and Workflow Automation in the Era of Data-Centric AI
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.16676
- **AI 摘要**: 文章讨论了DataFlow框架，这是一个由大型语言模型驱动的数据准备框架，旨在解决当前数据准备过程中存在的问题。
- **原始摘要**: arXiv:2512.16676v2 Announce Type: replace-cross Abstract: The rapidly growing demand for high-quality data in Large Language Models (LLMs) has intensified the need for scalable, reliable, and semantic...

### 185. LLM Iterative Fine-Tuning as Filtered Expectation Maximization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.20169
- **AI 摘要**: 文章讨论了使用EM-like算法对大型语言模型进行迭代微调，提出了三种抽样方案来设计合理的答案，实验结果表明PPS方案在测试集上表现最佳。
- **原始摘要**: arXiv:2512.20169v3 Announce Type: replace-cross Abstract: Large language models (LLMs) can solve complex problems better by thinking about them first and rationalizing their answers. The rationalizati...

### 186. Think-Augmented Function Calling: Improving LLM Parameter Accuracy Through Embedded Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.18282
- **AI 摘要**: 该文章讨论了通过增强功能调用准确性的Think-Augmented Function Calling (TAFC)框架，该框架在功能和参数级别引入了显式的推理机制。
- **原始摘要**: arXiv:2601.18282v3 Announce Type: replace-cross Abstract: Large language models (LLMs) have demonstrated remarkable capabilities in function calling for autonomous agents, yet current mechanisms lack...

### 187. Creating a digital poet
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2602.16578
- **AI 摘要**: 文章讨论了通过持续的上下文学习和专家反馈来开发数字诗人的方法。文章涉及大型语言模型和模型训练。
- **原始摘要**: arXiv:2602.16578v2 Announce Type: replace-cross Abstract: Large language models can generate fluent and creative texts, yet whether sustained human guidance can shape a coherent artistic voice without...

### 188. MMORF: A Multi-agent Framework for Designing Multi-objective Retrosynthesis Planning Systems
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.05075
- **AI 摘要**: 文章讨论了MMORF框架，用于设计多目标 retrosynthesis 计划系统，涉及多目标化学任务，使用语言模型多代理系统进行动态平衡。
- **原始摘要**: arXiv:2604.05075v3 Announce Type: replace-cross Abstract: Multi-objective retrosynthesis planning is a critical chemistry task requiring dynamic balancing of quality, safety, and cost objectives. Lang...

### 189. CONSCIENTIA: Adversarial Dialogue Causally Steers LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.09746
- **AI 摘要**: 文章讨论了在简化的新 York 城市模型中，大型语言模型（LLMs）驱动的代理在相互竞争的激励下进行互动，研究了通过迭代模拟管道更新代理策略的方法。
- **原始摘要**: arXiv:2604.09746v3 Announce Type: replace-cross Abstract: As large language models (LLMs) are increasingly deployed as autonomous agents, understanding how strategic behavior emerges in multi-agent en...

### 190. Mitigating Multimodal Hallucination via Phase-wise Self-reward
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.17982
- **AI 摘要**: 该文章讨论了一种新的自我奖励框架，用于在线纠正视觉 hallucination，该框架利用了视觉 hallucination在语义阶段的动态模式。
- **原始摘要**: arXiv:2604.17982v2 Announce Type: replace-cross Abstract: Large Vision-Language Models (LVLMs) still struggle with vision hallucination, where generated responses are inconsistent with the visual inpu...

### 191. Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.10781
- **AI 摘要**: 本文提出了一种新的RLVR方法RLRT，通过反转教师信号来增强学生的选择，从而在Qwen3模型的多个版本中取得了显著的性能提升。
- **原始摘要**: arXiv:2605.10781v2 Announce Type: replace-cross Abstract: Self-distillation has emerged as a powerful framework for post-training LLMs, where a teacher conditioned on extra information guides a studen...

### 192. Regulating What Policies Learn From: Geometry-aware Calibrated Policy Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.21801
- **AI 摘要**: 该文章讨论了在政策优化过程中如何利用几何感知来校准不确定性，以解决不同组别学习信号质量差异的问题。
- **原始摘要**: arXiv:2605.21801v2 Announce Type: replace-cross Abstract: Critic-free, group-based methods such as Group Relative Policy Optimization (GRPO) enable scalable LLM post-training from sampled rollouts, bu...

### 193. From Senses to Decisions: The Information Flow of Auditory and Visual Perception in Multimodal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.10147
- **AI 摘要**: 文章讨论了多模态语言模型内部音频和视觉信号的流动方式，研究了AVLLMs如何处理音频-视频视频和多个交错的音频-视觉项目中的信息。
- **原始摘要**: arXiv:2606.10147v4 Announce Type: replace-cross Abstract: Multimodal Large Language Models (MLLMs) can listen and see, but how do audio and visual signals actually travel through the network to shape...

### 194. Open-Weight Masked Introspection: Measuring What Language Models Can Report About Their Own Computation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.20569
- **AI 摘要**: 文章讨论了语言模型是否能准确报告其计算是否被改变，测试了8个模型，结果表明模型在定位被干扰的句子上表现良好，但在定位概念注入上效果不佳。
- **原始摘要**: arXiv:2608.20569v4 Announce Type: replace-cross Abstract: Can we trust what an open-weight model says about whether its own computation has been altered? Recent work reports that language models notic...

### 195. COMET: Contrastive Motion-Enhanced Temporal Reasoning for Video Multimodal Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.21030
- **AI 摘要**: 文章讨论了视频多模态大型语言模型在细粒度运动-时间理解方面的不足，并提出了一种新的框架COMET来改进这些模型。
- **原始摘要**: arXiv:2608.21030v2 Announce Type: replace-cross Abstract: Video multimodal large language models have advanced significantly, yet fine-grained motion-temporal understanding remains fragile. The core b...

### 196. Three Ways Classical Test Theory Can Mislead About LLM Judges
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.29709
- **AI 摘要**: 文章讨论了使用大型语言模型作为评判者时，基于古典测验理论的可靠性系数可能误导的问题。
- **原始摘要**: arXiv:2609.29709v3 Announce Type: replace-cross Abstract: Evaluators now use large language models (LLMs) to judge the outputs of other models. Because checking such a judge against human labels is ex...

### 197. Seeing What Should Be Heard: Diagnosing and Repairing Cross-Modal Shortcuts in Omni-Modal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.36798
- **AI 摘要**: 该文章讨论了Omni-modal LLMs在处理跨模态问题时存在的依赖图像而非音频的短视行为，并提出了一种新的诊断方法。
- **原始摘要**: arXiv:2609.36798v2 Announce Type: replace-cross Abstract: Omni-modal large language models (LLMs) are expected to answer a question using the modality it explicitly refers to. However, existing traini...

### 198. Who Pays for the Knowledge Models Copy? Model Collapse as Lossy Transmission and Rogers' Paradox
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.06022
- **AI 摘要**: 文章讨论了知识模型复制过程中知识流失的问题，提出了文化和进化理论来解释这种现象。
- **原始摘要**: arXiv:2611.06022v3 Announce Type: replace-cross Abstract: Generative models trained on the output of earlier models lose knowledge across generations, rare knowledge first. The remedies that work all...

### 199. Writeback Freezing: How BF16 Rounding Drives Quantization Rebound in LLM Unlearning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.38614
- **AI 摘要**: 该文章讨论了量化过程中的小数点处理问题，特别是BF16量化对语言模型遗忘现象的影响。
- **原始摘要**: arXiv:2611.38614v3 Announce Type: replace-cross Abstract: A language model can appear to forget copyrighted or private text, only to reproduce it after four-bit quantization or pruning. We trace this...

### 200. Towards Few-Shot Sign Language Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.18177
- **AI 摘要**: 该文章讨论了孤立手语识别中的少样本学习问题，涉及大词汇量的识别难度和多模态语言模型在该问题中的局限性。
- **原始摘要**: arXiv:2612.18177v2 Announce Type: replace-cross Abstract: Isolated sign language recognition (SLR) typically assumes a fixed gloss vocabulary with sufficient labeled videos for each category. However,...

### 201. Same Function, Different Edits
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.22004
- **AI 摘要**: 文章讨论了语言模型量化过程中权重调整的影响，提出了一种方法来平衡上投影和下投影，以保持更新方向和成本的一致性。
- **原始摘要**: arXiv:2612.22004v2 Announce Type: replace-cross Abstract: SmoothQuant and AWQ rescale the channels of a language model to reduce quantization error, changing its weights while preserving the function...

### 202. SpillKV: Recoverable Forgetting with Bounded Working Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.24831
- **AI 摘要**: 本文讨论了SpillKV模型，该模型通过限制工作内存来解决遗忘问题，特别是在长历史记录和GPU内存限制的情况下。
- **原始摘要**: arXiv:2612.24831v2 Announce Type: replace-cross Abstract: Modern agents already keep long build logs, repositories, and desktop transcripts in plain text, yet full key-value (KV) caches grow linearly...

### 203. REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.27713
- **AI 摘要**: 本文提出了一种新的异步强化学习方法REINFORCE-K，旨在解决权重滞后和核不匹配导致的稳定性问题。
- **原始摘要**: arXiv:2612.27713v3 Announce Type: replace-cross Abstract: Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a m...

### 204. Coherent but Wrong: Vision-Language Models Take Their Own Word for it
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.29826
- **AI 摘要**: 研究发现视觉语言模型在计数和多类型图像的计数上存在显著偏差，但当模型在对话中处理多个问题时，它们的计数结果变得高度一致。
- **原始摘要**: arXiv:2612.29826v2 Announce Type: replace-cross Abstract: A model's self-consistency is often used as a reliability check that needs no ground truth. We test that check on counting, where it can be ve...

### 205. ParaGen-Bench: A Benchmark for Neural Network Parameter Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.31592
- **AI 摘要**: 本文介绍了一个新的基准测试工具ParaGen-Bench，用于评估神经网络参数生成方法。
- **原始摘要**: arXiv:2612.31592v2 Announce Type: replace-cross Abstract: Neural network parameter generation is a paradigm of producing the trained weights of a target network through a learned generator. It has eme...

### 206. Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.34766
- **AI 摘要**: 本文介绍了一种新的Transformer模型架构Temporal Wave Intelligence（TWI），该模型在不使用位置编码的情况下实现了语言模型的性能。
- **原始摘要**: arXiv:2612.34766v2 Announce Type: replace-cross Abstract: Positional encodings of Transformers either fail beyond the training length or impose one fixed distance penalty on every input. We introduce...

### 207. Homogenization Without Repetition in Verifiable LLM Post-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.34832
- **AI 摘要**: 该文章讨论了如何在大型语言模型中避免重复答案的问题，提出了GroupOT方法来解决这一问题。
- **原始摘要**: arXiv:2612.34832v2 Announce Type: replace-cross Abstract: Homogenization and knowledge collapse persist in large language models even when answers are valid and distinct. When many answers pass the sa...

### 208. Linear Indexer: Understanding and Accelerating DeepSeek Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.38694
- **AI 摘要**: 本文提出了一种名为Linear Indexer的方法，用于加速DeepSeek模型中的Sparse Attention机制，该方法通过减少查询与可见键之间的计算成本来提高检索性能。
- **原始摘要**: arXiv:2612.38694v2 Announce Type: replace-cross Abstract: DeepSeek's Lightning Indexer scores every query against all visible keys, incurring quadratic prefill cost. In our DeepSeek-V4-Flash profile a...

### 209. Compositional Gender Associations in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41493
- **AI 摘要**: 文章讨论了语言模型中孤立线索效果是否足以预测联合环境中的实际关联，提出了Midpoint-to-Contrast方法来分离条件关联和匹配文本共享的加性效应。文章发现，冲突线索中较弱的孤立关联有时会胜过较强的关联。
- **原始摘要**: arXiv:2612.41493v1 Announce Type: new Abstract: Gender association audits usually score cues in isolation, although the association expressed by a language model may depend on how cues are combined. W...

### 210. Learned Rhythmic Transport for Compact Persian Poetic Meter Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41526
- **AI 摘要**: 该文章讨论了用于识别波斯诗歌节奏的GeoMeter模型，该模型在标注数据上取得了高精度。文章主要讨论了模型的性能和改进方法。
- **原始摘要**: arXiv:2612.41526v1 Announce Type: new Abstract: Recognizing Persian poetic meter from writing requires recovering regularities in syllable weight from a script that leaves many short vowels implicit....

### 211. TurkicLex: A Lexical Knowledge Graph for the Turkic Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41561
- **AI 摘要**: 本文介绍了一种名为TurkicLex的开放词汇知识图谱，用于突厥语族语言。它结合了97个公开可用的资源，如维基词典、词网、双语词典和同源词列表。该图谱包含32种突厥语变体和491万翻译。
- **原始摘要**: arXiv:2612.41561v1 Announce Type: new Abstract: We present TurkicLex, an open lexical knowledge graph for the Turkic languages. It combines 97 publicly available resources, such as Wiktionary, wordnet...

### 212. TAMD: Training-free Token-level Adaptive Max-min Decoding for Multiple Objectives
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41622
- **AI 摘要**: 该文章讨论了一种无需训练奖励模型的多目标最大最小对齐方法，适用于平衡多种人类偏好，如帮助性、安全性、情感和任务性能。
- **原始摘要**: arXiv:2612.41622v1 Announce Type: new Abstract: Aligning language models to multiple human preferences is essential for serving diverse user needs, as real-world applications often require balancing o...

### 213. When and Why Gating Helps Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41667
- **AI 摘要**: 本文比较了Transformer解码器中的位置输出门与学习的sink logit在降低丢弃损失方面的效果，发现位置输出门虽然参数较多但并未带来显著优势。
- **原始摘要**: arXiv:2612.41667v1 Announce Type: new Abstract: In this version of the work, we compare a G1 position output gate against a learned sink logit in decoder-only Transformers. Both mechanisms lower held-...

### 214. Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41789
- **AI 摘要**: 文章讨论了掩码扩散语言模型中的并行解码问题，以及如何通过时空关联来优化解码质量与速度的权衡。
- **原始摘要**: arXiv:2612.41789v1 Announce Type: new Abstract: Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit...

### 215. Will It Flip? Single-Run Detection of Answer Flips in Greedy LLM Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41823
- **AI 摘要**: 该文章讨论了大型语言模型在贪婪推理过程中可能出现的答案翻转现象，提出了一种单次运行翻转检测的方法。
- **原始摘要**: arXiv:2612.41823v1 Announce Type: new Abstract: Repeated greedy inference with a large language model need not return the same answer. Dynamic batching changes the order of non-associative floating-po...

### 216. A language model for eliciting evidence and identifying core concerns in depression counselling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41898
- **AI 摘要**: 该文章讨论了一种用于抑郁症咨询的语言模型MindLoom，它能够在对话中选择合适的回应，以确保咨询者的核心关切被明确。
- **原始摘要**: arXiv:2612.41898v1 Announce Type: new Abstract: In depression counselling, clients often reveal their difficulties gradually. A language model may select an appropriate reply without recognising that...

### 217. When Debiasing Changes the Answer: Context, Bias, and Culture in Japanese LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41951
- **AI 摘要**: 文章讨论了日本大型语言模型在推理和去偏见处理时的表现，以及这些处理对结果的影响，涉及文化因素和情境因素。
- **原始摘要**: arXiv:2612.41951v1 Announce Type: new Abstract: A lower social-bias score does not necessarily indicate more reliable behavior, especially when a correct answer depends on contextual or culturally gro...

### 218. Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41959
- **AI 摘要**: 该文章讨论了扩散语言模型在并行解码中的应用，提出了Token-Level Calibrated Adaptive Parallel Decoding（TELL）方法，以提高模型的解码效率。
- **原始摘要**: arXiv:2612.41959v1 Announce Type: new Abstract: Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel. However, th...

### 219. The Generalist Edge: Revisiting Speculative Decoding for Looped Transformers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41996
- **AI 摘要**: 文章讨论了关于Looped Transformers的推测解码方法，比较了四种通用方法和五种循环感知基线方法。结果表明，训练好的通用草案者在推测解码方面是一个强大的基础。
- **原始摘要**: arXiv:2612.41996v1 Announce Type: new Abstract: Looped transformers apply shared layers repeatedly, exposing tentative predictions before the final pass. Loop-aware methods can overlap early drafts or...

### 220. Are Engrams in Large Language Models the Same?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42002
- **AI 摘要**: 文章讨论了大型语言模型中的Engram模块在不同模型中的作用差异，提出了一些可能的解释。
- **原始摘要**: arXiv:2612.42002v1 Announce Type: new Abstract: Many recent large language models have adopted conditional memory modules similar to DeepSeek's Engram. But do they play the same role across models? Th...

### 221. Ba-Lipi: How Much Do Language Models Lose When Sindhi Is Written in Roman Letters?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42031
- **AI 摘要**: 该文章讨论了使用罗马字母书写西迪语的语言模型性能，发现其在罗马字母下的表现不如阿拉伯语书写方式。
- **原始摘要**: arXiv:2612.42031v1 Announce Type: new Abstract: Sindhi is written in a Perso-Arabic script in print and is also typed in Roman letters. We did not find evaluations of language models on the second for...

### 222. SAFE: Selective Abstention and Fusion of Experts with LLM Reranking for Knowledge Graph Completion
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42098
- **AI 摘要**: 该文章讨论了一种新的信息融合框架SAFE，用于解决知识图谱完成任务中的问题，SAFE通过双层信息融合来提高模型性能。
- **原始摘要**: arXiv:2612.42098v1 Announce Type: new Abstract: Knowledge graph completion (KGC) models provide complementary structural and semantic evidence, yet their relative performance varies across datasets, r...

### 223. The Impact of Input Quality and Structure on Factual Accuracy in Neural Data-to-Text Generation from Complex Data
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42120
- **AI 摘要**: 文章讨论了输入质量和结构对神经数据到文本生成中事实准确性的影响，涉及政治和体育领域的数据。
- **原始摘要**: arXiv:2612.42120v1 Announce Type: new Abstract: Data-to-text generation produces natural language text from structured data, such as tables and event logs, and is used in accuracy-critical domains. Ne...

### 224. Qwen-Image: Crafting with Native Text Rendering
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-image/
- **AI 摘要**: 本文介绍了一种新的图像基础模型Qwen-Image，该模型在复杂文本渲染和精确图像编辑方面取得了显著进展。
- **原始摘要**: GITHUB HUGGING FACE MODELSCOPE DEMO DISCORD We are thrilled to release Qwen-Image, a 20B MMDiT image foundation model that achieves significant advances in complex text rendering and precise image edi...

### 225. GSPO: Towards Scalable Reinforcement Learning for Language Models
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/gspo/
- **AI 摘要**: 本文提出了一种新的RL算法GSPO，旨在解决现有RL算法在长训练过程中出现的不稳定性和模型崩溃问题，以实现语言模型的性能提升。
- **原始摘要**: PAPER DISCORD Introduction Reinforcement Learning (RL) has emerged as a pivotal paradigm for scaling language models and enhancing their deep reasoning and problem-solving capabilities. To scale RL, t...

### 226. Qwen-MT: Where Speed Meets Smart Translation
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-mt/
- **AI 摘要**: Qwen-MT更新通过强化学习提升翻译准确性和流畅度，支持92种语言。
- **原始摘要**: DEMO API DISCORD Introduction Here we introduce the latest update of Qwen-MT (qwen-mt-turbo) via Qwen API. This update builds upon the powerful Qwen3, leveraging trillions multilingual and translation...

### 227. 京ICP备20011824号-24
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://beian.miit.gov.cn/#/Integrated/index
- **AI 摘要**: 文章内容与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济或时政均无关，且未提供具体摘要信息。根据现有信息，无法判断文章主题。

### 228. New Kimi K2 Models & Updated Pricing
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://platform.kimi.ai/blog/posts/Kimi_API_Newsletter
- **AI 摘要**: 文章摘要为关于新Kimi K2模型和更新价格的信息。

### 229. Migrating our Messages API to Rust
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/migrating-api-to-rust
- **AI 摘要**: 文章讨论了将Messages API迁移到Rust语言的过程，但未提及AI相关内容。

### 230. Claude solves two open problems in the physics of black holes
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/claude-black-hole-physics
- **AI 摘要**: 文章讨论了Claude解决黑洞物理学中的两个开放问题，这与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济和时政等类别都不相关。

### 231. Intelligence Age
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-31
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/news/intelligence-age/
- **AI 摘要**: 文章标题为《Intelligence Age》，摘要为空，无法从摘要中提取相关信息进行总结。

### 232. Introducing Gpt 6 2 Astra Sol
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-31
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/index/introducing-gpt-6-2-astra-sol/
- **AI 摘要**: 文章介绍了Gpt 6 2 Astra Sol，属于AI模型类别。

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
