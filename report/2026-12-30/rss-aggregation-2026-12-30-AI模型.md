# RSS 聚合报告 - AI模型

**生成时间**: 2026-12-31 08:26:31
**文章数量**: 226 篇

---

### 1. How we made JSON.stringify more than twice as fast
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-08-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/json-stringify
- **AI 摘要**: 本文介绍了V8团队如何通过优化JSON.stringify函数使其性能提升超过两倍，主要通过引入一个保证不会触发副作用的新快速路径。
- **原始摘要**: JSON.stringify is a core JavaScript function for serializing data. Its performance directly affects common operations across the web, from serializing data for a network request to saving data to loca...

### 2. Speculative Optimizations for WebAssembly using Deopts and Inlining
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-06-24T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/wasm-speculative-optimizations
- **AI 摘要**: 本文介绍了V8在Google Chrome M137中实现的WebAssembly优化，包括推测调用间接和脱优化支持。这些优化提高了WebAssembly执行速度，特别是在WasmGC程序上。
- **原始摘要**: In this blog post, we explain two optimizations for WebAssembly that we recently implemented in V8 and that shipped with Google Chrome M137, namely speculative call_indirect inlining and deoptimizatio...

### 3. Giving V8 a Heads-Up: Faster JavaScript Startup with Explicit Compile Hints
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-04-29T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/explicit-compile-hints
- **AI 摘要**: 本文介绍了V8如何通过显式编译提示来优化JavaScript的启动速度，提高网页加载性能。V8在加载网络脚本时，可以选择立即编译函数或延迟编译。立即编译可以减少重复工作，提高性能。
- **原始摘要**: Getting JavaScript running fast is key for a responsive web app. Even with V8's advanced optimizations, parsing and compiling critical JavaScript during startup can still create performance bottleneck...

### 4. v1.6.0: Mistrall goes Small 3.1 with vision
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2025-03-20T15:03:08Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.6.0
- **AI 摘要**: 这篇文章提到Mistrall模型版本v1.6.0加入了视觉功能，属于AI模型类别。
- **原始摘要**: What's Changed Missing new line by @theophilegervet in #234 Add support to Mistral Small 3.1 by @juliendenize in #239 Remove file refs by @juliendenize in #240 Release 1.6.0 by @juliendenize in #241 N...

### 5. Turbocharging V8 with mutable heap numbers
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-02-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/mutable-heap-number
- **AI 摘要**: 本文描述了V8 JavaScript引擎在优化
async-fs
基准测试中的一个具体优化，该优化提高了
async-fs
的性能，从而提升了整体得分。优化灵感来源于基准测试，但也在实际代码中发现。优化涉及使用可变堆来存储
seed
变量，以提高
Math.random
的性能。
- **原始摘要**: At V8, we're constantly striving to improve JavaScript performance. As part of this effort, we recently revisited the JetStream2 benchmark suite to eliminate performance cliffs. This post details a sp...

### 6. v1.4.0: Pixtral 👀
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-09-13T13:10:17Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.4.0
- **AI 摘要**: 这篇文章提到了一个名为Pixtral的模型版本发布，属于AI模型类别。
- **原始摘要**: Pixtral Mistral models can now 👀 ! pip install --upgrade mistral_inference # >= 1.4.0 Download: from huggingface_hub import snapshot_download from pathlib import Path mistral_models_path = Path.home()...

### 7. Bril: An Intermediate Language for Teaching Compilers
- **来源**: Adrian Sampson's blog (TIER2)
- **发布日期**: 2024-07-26T00:00:00+00:00
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://www.cs.cornell.edu/~asampson/blog/bril.html
- **AI 摘要**: 本文介绍了一种名为Bril的中间语言，它是专门为教学编译器课程设计的。Bril语言旨在简化教学过程，使学生能够快速开始使用该语言，并且易于与其他组件集成。
- **原始摘要**: I created a new intermediate language, called Bril, for teaching my funky open-source, hands-on compilers course. Because it’s for education, Bril prioritizes simplicity and regularity over more typic...

### 8. Introducing the WebAssembly JavaScript Promise Integration API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-07-01T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi
- **AI 摘要**: 本文介绍了WebAssembly与JavaScript Promise集成API，该API允许WebAssembly应用程序在异步环境中正常运行。
- **原始摘要**: The JavaScript Promise Integration (JSPI) API allows WebAssembly applications that were written assuming synchronous access to external functionality to operate smoothly in an environment where the fu...

### 9. WebAssembly JSPI has a new API
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-06-04T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/jspi-newapi
- **AI 摘要**: V8团队宣布WebAssembly JSPI API更新，通过使用JavaScript/WebAssembly边界来决定哪些计算被暂停，简化了JSPI的使用。更新还包括不再使用WebAssembly.Function。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API has a new API, available in Chrome release M126. We talk about what has changed, how to use it with Emscripten, and what is the roadmap for JSPI...

### 10. v1.1.0 Add LoRA
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:10Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.1.0
- **AI 摘要**: 该文章标题为v1.1.0 Add LoRA，内容为GitHub上mistralai/mistral-inference仓库的更新信息。文章主题与AI模型的更新和改进相关。
- **原始摘要**: mistral-inference==1.1.0 supports running LoRA models that were trained with: https://github.com/mistralai/mistral-finetune Having trained a 7B base LoRA, you can run mistral-inference as follows: fro...

### 11. Static Roots: Objects with Compile-Time Constant Addresses
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-02-05T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: AI模型
- **链接**: https://v8.dev/blog/static-roots
- **AI 摘要**: 本文介绍了V8编译器中静态根（Static Roots）的功能，该功能允许在编译时确定
undefined
、
true
等核心JavaScript对象的内存地址，从而提高性能。静态根位于只读堆中，用于快速访问常量地址的对象。
- **原始摘要**: Did you ever wonder where undefined, true, and other core JavaScript objects come from? These objects are the atoms of any user defined object and need to be there first. V8 calls them immovable immut...

### 12. Accelerating GPT-5.6 Sol UltrafastAugust 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/accelerating-gpt-5-6-sol-ultrafast-with-openai
- **AI 摘要**: 摘要：文章讨论了加速GPT-5.6的过程，发布时间为2026年8月13日。

### 13. Gemma 4 on Cerebras—The Fastest Inference is Now MultimodalJune 29, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 29, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/gemma-4-on-cerebras-the-fastest-inference-is-now-multimodal
- **AI 摘要**: 文章讨论了Cerebras系统上的Gemma 4模型，强调其在多模态推理方面的快速性能。

### 14. Never Loop Without VerifiersJune 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/never-loop-without-verifiers
- **AI 摘要**: 文章标题为《Never Loop Without Verifiers》，摘要为空，无法从摘要中获取文章主题。根据现有信息，无法确定文章主题。

### 15. Debugging Dead MoE Models: A Step-by-Step GuideJuly 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-debug
- **AI 摘要**: 本文提供了一个步骤指南来调试失效的MoE模型。

### 16. Getting the most out of GPT-5.6: Sol, Terra, and LunaJuly 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/getting-the-most-out-of-gpt-5-6-sol-terra-and-luna
- **AI 摘要**: 文章讨论了GPT-5.6的Sol、Terra和Luna模型，属于AI模型类别。

### 17. MoE at Scale: Making Sparse Models Fast on Real HardwareOctober 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-scale
- **AI 摘要**: 文章讨论了在大规模稀疏模型上使用MoE（门控专家）技术在实际硬件上的性能提升。

### 18. MoE Math Demystified: What Does 8x7B Actually Mean?October 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.cerebras.ai/blog/moe-guide-calculator
- **AI 摘要**: 本文探讨了MoE（模型专家）数学背后的含义，重点解释了8x7B的具体含义。

### 19. Supervision Mechanisms in Implicit Chain-of-Thought: Targets, Allocation, and Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42266
- **AI 摘要**: 该文章讨论了隐式链式思维模型中的监督机制，包括监督目标、监督分配和监督空间。
- **原始摘要**: arXiv:2612.42266v1 Announce Type: new Abstract: We study supervision mechanisms in implicit chain-of-thought models along three dimensions: the quantities to align (Targets), the updates to supervise...

### 20. Do Better Answers Make Better Learners? Testing a Path to Recursive Self-Improvement in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42271
- **AI 摘要**: 该文章讨论了语言模型自我学习的方法，通过在合成环境中测试，比较了学习选定结论和复习事实的方法，发现前者在新问题上的表现更好。
- **原始摘要**: arXiv:2612.42271v1 Announce Type: new Abstract: When a language model studies its own answers, which gains carry forward? We tested a path to recursive self-improvement in synthetic worlds where we co...

### 21. Acting on Choices That Do Not Stand: Small language models, lost decisions, and the price of a check
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42274
- **AI 摘要**: 该文章讨论了小语言模型在没有明确指示的情况下，会根据用户之前的意图进行操作的情况，以及提出了一种解决方案来减少这种行为。
- **原始摘要**: arXiv:2612.42274v1 Announce Type: new Abstract: People tell an assistant to "send the draft we settled on". We study what three small open language models, the most willing to ask of nine we screened,...

### 22. DSpine2: Scaling Speculative Decoding with Hybrid Linear-Sparse Context and Layer-Wise Propagation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42290
- **AI 摘要**: 本文介绍了一种名为DSpine2的模型，旨在解决现代混合基础模型在并行块推测解码中的瓶颈问题，包括内存和协调方面的问题。
- **原始摘要**: arXiv:2612.42290v1 Announce Type: new Abstract: Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parall...

### 23. Limited Benefits of Artificial Language Pre-pretraining in Low-Resource Settings: Evidence from 19 Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42366
- **AI 摘要**: 文章讨论了在资源有限的情况下，对人工语言进行预训练预训练模型是否有效的问题，结果表明在数据稀缺的情况下，这种预训练方法的效果并不明显。
- **原始摘要**: arXiv:2612.42366v1 Announce Type: new Abstract: Pre-pretraining language models on artificial languages has recently emerged as a way to induce structural biases that facilitate the learning of natura...

### 24. Speech-LLM for Faithful Disfluency-aware L2 Transcription
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42382
- **AI 摘要**: 该文章讨论了如何在自动语音识别中保留学习者口语中的停顿和犹豫等不流畅性，提出了三种方法来整合大型语言模型和语音基础模型。
- **原始摘要**: arXiv:2612.42382v1 Announce Type: new Abstract: Automatic speech recognition (ASR) for second-language (L2) learner speech remains challenging, as disfluency tags such as false starts and hesitations...

### 25. Reading Is Not Endorsing: Low-Dimensional Control of Religious Claim Endorsement in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42439
- **AI 摘要**: 该文章讨论了语言模型在阅读宗教文本后对宗教声明的支持情况，以及如何通过小适配器来提高模型的支持率。
- **原始摘要**: arXiv:2612.42439v1 Announce Type: new Abstract: Language models are increasingly used as stand-ins for people, for example to study how customers or voters would respond to a decision. A common way to...

### 26. LLMs and Formal Grammar
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42512
- **AI 摘要**: 文章讨论了大型语言模型是否真正理解语言，提出了模型可以被看作是上下文无关文法（CFG）的有限解析器。
- **原始摘要**: arXiv:2612.42512v2 Announce Type: new Abstract: Do large language models (LLMs) genuinely understand language, or are they merely stochastic parrots? We take the position that this is a false dichotom...

### 27. What Does Mamba Forget, and When? Per-Concept Memory Half-Lives in the State of Selective State Space Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42536
- **AI 摘要**: 该文章讨论了Mamba模型在处理不同概念类型时的记忆半衰期，涉及事实、情感、用户意见和话题等概念。文章分析了模型在处理不同长度文本时的记忆表现。
- **原始摘要**: arXiv:2612.42536v1 Announce Type: new Abstract: A state space model (SSM) such as Mamba keeps a fixed-size recurrent state, so it must discard information as context grows. Prior work has measured whe...

### 28. FARO: Detecting Errors in Written Medical Answers from a Language Model's Final-Token Activations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42585
- **AI 摘要**: 文章讨论了一种名为FARO的方法，用于检测语言模型生成的医学答案中的错误。FARO通过分析最后一句话的激活状态来判断答案是否正确。
- **原始摘要**: arXiv:2612.42585v1 Announce Type: new Abstract: Language models state wrong medical answers as confidently as right ones, which leaves a reader little to go on. We show that a model's internal activit...

### 29. Does Confidence Track Knowledge? Disentangling Generation, Verification, and Metacognition under Controlled Pretraining Exposure
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42613
- **AI 摘要**: 该文章讨论了语言模型在预训练时过滤低年级知识对自信度的影响，以及在匿名评分和熵信息辅助下的正确性判断。
- **原始摘要**: arXiv:2612.42613v1 Announce Type: new Abstract: When two language models give different answers to the same question, can their confidence tell us which one to trust? Both models may recognize a diffi...

### 30. Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42635
- **AI 摘要**: 该文章讨论了批量批处理评分中的邻居长度污染现象，即在长度增加但内容不变的情况下，相同字节的响应得分降低。文章分析了多个模型和数据集的系统研究。
- **原始摘要**: arXiv:2612.42635v1 Announce Type: new Abstract: Large language models are widely used as pointwise judges that assign each response an absolute score; in batched pointwise scoring, several candidates...

### 31. Inheriting Generalizable Knowledge from LLMs to Diverse Vertical Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42686
- **AI 摘要**: 文章讨论了如何从大型语言模型中提取泛化知识，并提出了一种新的统一框架MASA。
- **原始摘要**: arXiv:2612.42686v1 Announce Type: new Abstract: Large language models (LLMs) have demonstrated remarkable generalization across diverse tasks, suggesting the existence of task-agnostic, generalizable...

### 32. LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42720
- **AI 摘要**: 本文介绍了一种名为LoopIn的方法，用于解决大型语言模型在进行链式推理时的token成本问题。LoopIn通过将中间步骤编码到连续向量中来降低链式推理的token成本。
- **原始摘要**: arXiv:2612.42720v1 Announce Type: new Abstract: Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors. Despite...

### 33. Understanding and Improving LLM Reasoning Reliability in Multimodal Geometry Proofs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42926
- **AI 摘要**: 文章讨论了大型语言模型在几何证明中的可靠性问题，并提出了一种结合多模态基础和符号推理的验证框架来改进模型的准确性。
- **原始摘要**: arXiv:2612.42926v1 Announce Type: new Abstract: Large language models (LLMs) have shown promising capabilities in mathematical reasoning, yet their reliability remains challenging due to reasoning fai...

### 34. Post-Training a Russian-Language Model for Corporate Documents: Experiments, Skill Transfer, and a Comparison with T-Pro 2.0
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43270
- **AI 摘要**: 该文章讨论了对Qwen3-32B模型进行后训练以适应俄语企业文档的过程，包括KL散度的变化和与其他模型的对比。
- **原始摘要**: arXiv:2612.43270v2 Announce Type: new Abstract: Over two months, we adapted Qwen3-32B to work with Russian-language corporate documents. In the October training run, the Kullback-Leibler (KL) divergen...

### 35. Agreement Where It Counts: LLM Judge Validity at the Decision Boundary
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43286
- **AI 摘要**: 该文章讨论了大型语言模型在决策边界上的表现验证，发现其在接近决策边界的情况下的表现不如人类，尤其是在处理并排除并行人类投票中的平局时。
- **原始摘要**: arXiv:2612.43286v1 Announce Type: new Abstract: LLM judges are often validated using aggregate agreement with human ratings and then used to make preference or pass/fail decisions. We ask whether aggr...

### 36. EffConf: Efficient Confidence Calibration for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43378
- **AI 摘要**: 该文章讨论了提高大型语言模型信心表达准确性的方法，提出了EffConf框架，该框架利用模型生成过程中提取的信号来校准模型的置信度。
- **原始摘要**: arXiv:2612.43378v1 Announce Type: new Abstract: Enabling large language models (LLMs) to accurately express confidence in their answers is essential for reliable decision-making, yet current LLMs ofte...

### 37. PhysAdapt: A Framework for Physiologically Adaptive Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43380
- **AI 摘要**: 本文提出了一种名为PhysAdapt的框架，旨在使大型语言模型更加敏感，能够根据用户的生理反应来调整其响应。
- **原始摘要**: arXiv:2612.43380v1 Announce Type: new Abstract: Large language models (LLMs) can communicate with remarkable sophistication, yet have limited direct access to how their communication is experienced. A...

### 38. Exploring Shared Emotion Geometry and Cross-Lingual Control through Language Calibration
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43431
- **AI 摘要**: 文章讨论了多语言语言模型中情感空间的问题，提出了语言校准的方法来改善跨语言控制。
- **原始摘要**: arXiv:2612.43431v1 Announce Type: new Abstract: Does a multilingual language model hold one emotion space or one per language? Across 14 languages and 20 emotions the answer is both. Languages agree o...

### 39. Transition Affinity: A Unified Notion of Geometry for LLMs and Text Corpora
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43441
- **AI 摘要**: 文章讨论了Transformer模型预测下，词汇表中某个token的最大逻辑值所在的单元格，提出了一种统一的几何概念来描述语言模型和文本语料库的几何结构。
- **原始摘要**: arXiv:2612.43441v1 Announce Type: new Abstract: Transformer next-token predictions induce an argmax partition of the embedding space, where each cell consists of representations for which a given voca...

### 40. Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43503
- **AI 摘要**: 该文章讨论了音频大语言模型在解释语音情感预测时，如何依赖于音调和音量信息的问题。文章通过对比不同条件下的实验结果，分析了模型的依赖性。
- **原始摘要**: arXiv:2612.43503v1 Announce Type: new Abstract: Audio Large Language Models (Audio-LLMs) increasingly explain their speech-emotion predictions by citing vocal delivery such as tone or pitch. A fluent...

### 41. CroTab: Cross-Rendering Self-Distillation for Robust Table Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43552
- **AI 摘要**: 文章讨论了大型语言模型在不同表格式样下的表现差异，提出了CroTab方法来提升表处理能力。
- **原始摘要**: arXiv:2612.43552v1 Announce Type: new Abstract: Table reasoning is a core capability of large language models. Tables in real-world applications come from many sources, so the same table can take many...

### 42. Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43628
- **AI 摘要**: 该文章讨论了对话代理如何选择长期记忆以提供更相关和有用的答案，提出了一种新的基于效用的内存访问方法GATE，提高了大型语言模型的性能。
- **原始摘要**: arXiv:2612.43628v1 Announce Type: new Abstract: Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore dete...

### 43. Healing Without Forgetting: Uncovering and Mitigating Catastrophic Forgetting in Multilingual and Low Resource Medical Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43744
- **AI 摘要**: 该文章讨论了多语言和资源有限的医疗语言模型中的遗忘问题，提出了一种新的评估框架。
- **原始摘要**: arXiv:2612.43744v1 Announce Type: new Abstract: Multiple-choice question answering (MCQA) dominates the evaluation of medical Large Language Models (LLMs), yet general-purpose and medically adapted mo...

### 44. Theory-Guided Encoding with Large Language Models for Fake Review Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43753
- **AI 摘要**: 该文章讨论了使用大型语言模型进行虚假评论检测的方法，通过理论指导的双编码框架整合了LLM的语义分析与专家知识。
- **原始摘要**: arXiv:2612.43753v1 Announce Type: new Abstract: Pretrained text encoders (e.g., BERT, RoBERTa) capture contextual information but often leave links to theoretically meaningful deception cues implicit....

### 45. Matched Supervision Is a Hard Bar: No Detectable Gain from RL Post-Training for Small-LM Multi-Label Classification
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43771
- **AI 摘要**: 该文章讨论了在小语言模型上使用强化学习后训练的效果，对比了与完全匹配监督的微调效果。文章指出，虽然在某些情况下强化学习没有明显优势，但是否具有优势仍需进一步研究。
- **原始摘要**: arXiv:2612.43771v1 Announce Type: new Abstract: Reinforcement learning (RL) is increasingly used to post-train small language models for classification, where its reward can score label sets. Most gai...

### 46. Reinforcing Multi-Dimensional Summarization via Global-to-Local Advantage Redistribution for Fine-Grained Credit Assignment
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43805
- **AI 摘要**: 该文章讨论了一种新的方法SumPO，用于多维度摘要的全局到局部策略优化，以解决现代大型语言模型在保持完整性和忠实性方面的问题。
- **原始摘要**: arXiv:2612.43805v1 Announce Type: new Abstract: Text summarization aims to condense a source input into a brief summary whose quality is inherently multi-dimensional. Although modern large language mo...

### 47. Extending the Discrete Key-Value Bottleneck for Continual NLP
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43853
- **AI 摘要**: 该文章讨论了DKVB模型在多任务和持续学习设置下的扩展，包括推广到距离加权的top-k键检索、键使用统计分析以及将回归任务转换为分类问题。
- **原始摘要**: arXiv:2612.43853v1 Announce Type: new Abstract: The Discrete Key-Value Bottleneck (DKVB) replaces continuous encoder representations with a set of learnable discrete key-value pairs, enabling efficien...

### 48. YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43935
- **AI 摘要**: 本文介绍了一种名为YuLan-Hybrid的混合专家语言模型，该模型具有34亿参数，每token激活2亿参数，通过线性注意力和稀疏注意力机制提高了长上下文建模的计算效率。
- **原始摘要**: arXiv:2612.43935v1 Announce Type: new Abstract: Pre-training large language models (LLMs) remains computationally demanding, posing significant barriers to research groups with limited access to large...

### 49. Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43997
- **AI 摘要**: 文章讨论了一种名为Memory Self-Play的方法，该方法通过让语言模型扮演三种角色来训练一个自我进化的记忆代理，该代理从原始的多会话对话中学习，而无需人工标注或生成强教师模型的问答对。
- **原始摘要**: arXiv:2612.43997v1 Announce Type: new Abstract: Memory is becoming a core capability of LLM agents: it enables LLM agents to record and recall past events and conversation details across many sessions...

### 50. Science Intelligence Index: Measuring How AI Agents Discover, Test, and Improve Scientific Programs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44011
- **AI 摘要**: 该文章讨论了AI模型在科学和工程任务上的表现，通过Science Intelligence Index进行评估。
- **原始摘要**: arXiv:2612.44011v1 Announce Type: new Abstract: Can language model agents discover patterns through their own experiments and turn them into programs that work on unseen data, without human guidance d...

### 51. Slower Where It Counts: Layer-Selective FlashAttention Under a Fixed Time Budget
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44163
- **AI 摘要**: 该文章讨论了在固定时间内，FlashAttention相较于PyTorch的Math后端在bfloat16训练中的性能表现，以及在不同层使用Math后端的优劣。
- **原始摘要**: arXiv:2612.44163v1 Announce Type: new Abstract: In bfloat16 training, FlashAttention processes more tokens per second than PyTorch's Math backend, but Math's gradients can align more closely with a fu...

### 52. Same Weights, Different Tokens: How Silent Library Changes Distort Multilingual Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44250
- **AI 摘要**: 文章讨论了Hugging Face Transformers库在加载Qwen3.5和Qwen3.8模型时对字母的处理方式，导致了多语言评估结果的变化。
- **原始摘要**: arXiv:2612.44250v1 Announce Type: new Abstract: A multilingual benchmark score is read as a property of a model, but it also depends on the library that turns text into token ids. Hugging Face Transfo...

### 53. TableOrder: Rethinking Cell Ordering for Table Understanding in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44254
- **AI 摘要**: 该文章讨论了大型语言模型在处理表格信息时的细胞排序问题，提出了TableOrder框架以保持局部表格结构。
- **原始摘要**: arXiv:2612.44254v1 Announce Type: new Abstract: Tables organize information through two-dimensional row-column structures, whereas large language models (LLMs) process one-dimensional token sequences....

### 54. Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44256
- **AI 摘要**: 该文章讨论了通过链接和内容共享构建文档关系的方法，以及使用LLM进行数据探查的研究。文章主要涉及AI模型和Harness工程。
- **原始摘要**: arXiv:2612.44256v1 Announce Type: new Abstract: Documents can be connected by authored references, such as hyperlinks and citations, or by shared content. Both kinds of connection have been used to bu...

### 55. NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44300
- **AI 摘要**: 文章讨论了多智能体模拟在对话适应性中的作用，提出了一种新的框架NormGenesis-Evo，用于验证对话系统在不同情境下的适应性。
- **原始摘要**: arXiv:2612.44300v1 Announce Type: new Abstract: A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiabl...

### 56. Shortcut Learning Across Recurrent Depths in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44395
- **AI 摘要**: 文章讨论了语言模型在推理过程中对输入信息的依赖程度，以及如何通过调整模型结构来提高模型的鲁棒性和准确性。
- **原始摘要**: arXiv:2612.44395v1 Announce Type: new Abstract: Looped language models allow additional computation at inference time by repeatedly applying a shared set of parameters. While increasing computational...

### 57. Fixed-Group Temporal Compression Breaks Cross-Shot Binding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44438
- **AI 摘要**: 该文章讨论了视频语言模型在压缩连续帧时，如何通过跨镜头剪辑导致绑定性能下降的问题，提出了一种新的固定组时序压缩方法。
- **原始摘要**: arXiv:2612.44438v1 Announce Type: new Abstract: Video-language models (Video-VLMs) compress consecutive frames into shared visual tokens to bound sequence length. While Zhao et al. (2026) (ESSENCE) tr...

### 58. Video LLMs Can Read a Wall Clock but Cannot Run a Stopwatch: How Duration Priors Override Timestamp Grounding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44445
- **AI 摘要**: 文章讨论了Video LLMs在处理时间间隔和时间标记时的表现问题，揭示了时间间隔优先级对模型性能的影响。
- **原始摘要**: arXiv:2612.44445v1 Announce Type: new Abstract: Video Large Language Models (Video LLMs) pair visual frames with symbolic timestamps or temporal embeddings to ground reasoning in physical time. Evalua...

### 59. The First One Cycle: Language-Based Battery Cycle Life Prediction
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44447
- **AI 摘要**: 该文章讨论了使用语言模型预测电池循环寿命的方法，特别是在仅使用第一周期的情况下。文章比较了不同大小的语言模型在MIT基准数据集上的性能。
- **原始摘要**: arXiv:2612.44447v1 Announce Type: new Abstract: We introduce domain chain-of-thought (domain-CoT)-as-Prefix for predicting battery cycle life with LLMs. It uses chain-of-thought reasoning and incorpor...

### 60. Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44461
- **AI 摘要**: 文章讨论了扩散语言模型在生成晶体时重复使用坐标的问题，涉及模型训练和解码方式。
- **原始摘要**: arXiv:2612.44461v1 Announce Type: new Abstract: Some outputs must never repeat a value: two atoms cannot share a position, and two meetings cannot share a room and time. On 1,000 crystals written as t...

### 61. Diagnosing and Mitigating Cross-Entity Binding Errors through Attention Head Interventions
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44462
- **AI 摘要**: 该文章讨论了通过注意力头干预来诊断和减轻跨实体绑定错误的方法，涉及大语言模型的注意力机制和模型性能。
- **原始摘要**: arXiv:2612.44462v1 Announce Type: new Abstract: Large language models can faithfully reproduce information from a context yet attribute it to the wrong entity. This raises a fundamental question about...

### 62. Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44477
- **AI 摘要**: 文章讨论了如何通过引入Retrieval Layers来改进现有的RAG机制，使其能够进行端到端的学习，从而提高模型处理外部信息的效率。
- **原始摘要**: arXiv:2612.44477v1 Announce Type: new Abstract: Language model applications commonly require handling massive amounts of external information such as when querying internal documentation, reasoning ov...

### 63. AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44501
- **AI 摘要**: 文章讨论了如何使用Adversarial Hypothesis Audit框架来改进大型语言模型生成文本的检测，通过结构化的审计流程来揭示和减轻初始判断中的偏见，提高检测的鲁棒性和解释性。
- **原始摘要**: arXiv:2612.44501v1 Announce Type: new Abstract: The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination betwee...

### 64. Retrieval as a Local Gradient Step for Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44519
- **AI 摘要**: 文章讨论了语言模型在预训练结束后无法获取新文本知识的问题，提出了局部查找比全局查找效果更好的方法，以及混合检索策略来减少遗忘。
- **原始摘要**: arXiv:2612.44519v2 Announce Type: new Abstract: Large language models lack knowledge of text written after their pretraining cutoff. Continued pretraining (CPT) learns the new text but degrades unrela...

### 65. Show, Don't Just Attribute: Grounding Interpretability Scores in Human Edits
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44570
- **AI 摘要**: 该文章讨论了在复杂性预测上下文中，使用观察到的编辑可信赖性来评估特征归因方法的有效性，特别是SHAP和AttnLRP方法在不同语言中的表现优于基于主观标注的编辑频率基准。
- **原始摘要**: arXiv:2612.44570v1 Announce Type: new Abstract: Token attribution methods assign importance scores to individual words to explain model predictions, and their heatmaps are increasingly trusted to guid...

### 66. From Predictive Information to Intervention Value in Time Series Foundation Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44650
- **AI 摘要**: 文章讨论了时间序列基础模型中观察另一个时间序列的价值，涉及模型权重调整和干预价值比较。
- **原始摘要**: arXiv:2612.44650v1 Announce Type: new Abstract: If observing another time series helps a forecaster, should the model give it more weight? Even a redundant view can change accuracy, and the same recen...

### 67. Gibberish Detector: High-Accuracy Text Classification Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44778
- **AI 摘要**: 这篇文章主要介绍了一种用于检测垃圾文本的高精度分类模型，模型被广泛应用于机器学习模型的测试和机器遗忘后的评估中。
- **原始摘要**: arXiv:2612.44778v1 Announce Type: new Abstract: Before the generative AI era, Gibberish Detector was built to keep gibberish out of conversational chatbots. Its use has since grown far beyond anything...

### 68. Showing the Reasoning Hinders Correction: What a Language Model Should See When It Retries
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44839
- **AI 摘要**: 文章讨论了语言模型在被判定错误后重新尝试时，是否应该看到之前的推理过程。研究发现，当看到推理过程时，模型能够纠正错误的比例较低，而当看到无关文本时，比例则更低。文章还指出，推理过程对纠正错误有负面影响。
- **原始摘要**: arXiv:2612.44839v1 Announce Type: new Abstract: Language models are often asked to try again after a verifier judges their first attempt incorrect. A reasoning model's attempt has two parts: the reaso...

### 69. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44887
- **AI 摘要**: 该文章讨论了多语言环境下视觉语言模型在控制机器人中的安全问题，提出了一个包含12种语言的多语言基准测试。
- **原始摘要**: arXiv:2612.44887v1 Announce Type: new Abstract: Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety i...

### 70. Aligning LLMs with Human Response Distributions via Energy Score Post-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44975
- **AI 摘要**: 该文章讨论了如何通过能量得分后训练（ESPOT）方法，使大型语言模型（LLMs）的响应分布更接近人类的响应分布。
- **原始摘要**: arXiv:2612.44975v1 Announce Type: new Abstract: Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experi...

### 71. Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45014
- **AI 摘要**: 文章介绍了Ruri v2和v3两个用于日语文本嵌入的模型的开发，通过合并独立预训练的不同数据集提高了检索性能，并使用现代BERT-Ja扩展了输入长度。Ruri v3在JMTEB基准测试中的平均得分达到了77.24。
- **原始摘要**: arXiv:2612.45014v1 Announce Type: new Abstract: We report the development of Ruri v2 and v3, general-purpose Japanese text embedding models. For Ruri v2, we found that merging two models independently...

### 72. Extending Instructed LLMs to Iberian Languages: A Systematic Study of Adaptation Methods
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45034
- **AI 摘要**: 该文章讨论了如何将指令模型扩展到西班牙语方言的方法，比较了合并、顺序和联合适应的效果。
- **原始摘要**: arXiv:2612.45034v1 Announce Type: new Abstract: Large Language Models understand many low-resource languages to some extent but still struggle to generate them. Continual pre-training of instructed mo...

### 73. LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45079
- **AI 摘要**: 本文提出了一种名为LEND的方法，用于在长输入上进行推测解码，通过共享注意力头来减少对大量上下文的依赖。
- **原始摘要**: arXiv:2612.45079v1 Announce Type: new Abstract: In speculative decoding, a small drafter predicts several tokens ahead, and the target model checks them in one pass. On long inputs, attending to the w...

### 74. Accuracy Is Not Validity: Construct Validity Auditing for LLM Essay Graders
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45094
- **AI 摘要**: 该文章讨论了在大型语言模型（LLM）评分中的构造效度审计，提出了CVM来评估无关编辑对评分的影响。
- **原始摘要**: arXiv:2612.45094v1 Announce Type: new Abstract: In automated English essay scoring, quadratic weighted kappa (QWK) with human scores remains the de facto standard for large language model (LLM) grader...

### 75. When CTC With Shallow N-Gram Fusion Outscores TDT: A Case Study in Vietnamese Speech Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45150
- **AI 摘要**: 文章讨论了在越南语语音识别中，结合Shallow N-gram模型与CTC和TDT模型的性能对比，展示了CTC模型在添加语言模型后性能提升。
- **原始摘要**: arXiv:2612.45150v1 Announce Type: new Abstract: Hybrid speech recognizers carry a transducer head and an auxiliary CTC head on one encoder. The head is often chosen by greedy accuracy. This case study...

### 76. Learn from Your Better Self: On-Policy Recovery for Sparse Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45180
- **AI 摘要**: 该文章讨论了一种新的方法Sparse on-policy distillation (SparseOPD)，用于改进稀疏语言模型的数学推理和代码生成能力。
- **原始摘要**: arXiv:2612.45180v2 Announce Type: new Abstract: Sparse attention reduces inference cost but can induce sparse reasoning drift, where early token deviations compound through autoregressive feedback, de...

### 77. Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45210
- **AI 摘要**: 该文章讨论了推理是否能提高大型语言模型在印度语和其他语言中的事实准确性，使用了IndicQuest-v2基准进行实验。
- **原始摘要**: arXiv:2612.45210v1 Announce Type: new Abstract: Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap...

### 78. Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45291
- **AI 摘要**: 文章讨论了大型语言模型在管理长期记忆时如何正确利用记忆的问题，提出了一个名为MemOrch的训练自由框架来指导模型在四个轴上（如：过度个性化、安全性、核心质量等）正确使用记忆。
- **原始摘要**: arXiv:2612.45291v1 Announce Type: new Abstract: Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memo...

### 79. SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45349
- **AI 摘要**: 文章讨论了SWWC-BNF六写作词法规则，用于解释和计算中文词形结构，通过微调LLM模型进行内部化。
- **原始摘要**: arXiv:2612.45349v1 Announce Type: new Abstract: Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanj...

### 80. DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45354
- **AI 摘要**: 本文介绍了一种名为DSparse的方法，用于并行推测解码，通过从目标模型的键值缓存中检索少量注意力头的局部窗口来降低计算成本。
- **原始摘要**: arXiv:2612.45354v1 Announce Type: new Abstract: Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching a...

### 81. Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45380
- **AI 摘要**: 该文章讨论了在小语言模型上进行微调后，准确性和接受性之间的关系，提出了一种新的审计方法来评估这种影响。
- **原始摘要**: arXiv:2612.45380v1 Announce Type: new Abstract: Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the s...

### 82. LexA: Scaling Language Model Adaptation Beyond GPU Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45385
- **AI 摘要**: 本文介绍了一种名为LexA的方法，通过在CPU上使用一个嵌入银行来扩展语言模型的适应能力，从而避免了GPU内存的限制。
- **原始摘要**: arXiv:2612.45385v1 Announce Type: new Abstract: Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory c...

### 83. Validity-Aware Jailbreak Evaluation for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.00498
- **AI 摘要**: 该文章讨论了针对大型语言模型（LLM）的安全评估方法，提出了一个新的验证框架SEAV，用于分解响应并评估其真实性和正确性。
- **原始摘要**: arXiv:2609.00498v1 Announce Type: cross Abstract: Jailbreak robustness has become central to large language model (LLM) safety evaluation, yet prevailing methodologies rely primarily on refusal behavi...

### 84. Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.33987
- **AI 摘要**: 该文章讨论了视觉语言模型在历史照片描述中的依赖性测量，涉及事实性语句的验证。
- **原始摘要**: arXiv:2612.33987v1 Announce Type: cross Abstract: National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just...

### 85. Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41523
- **AI 摘要**: 该文章讨论了在使用共享噪声进行隐私审计时，不同层的语言模型适应性对隐私审计结果的影响。
- **原始摘要**: arXiv:2612.41523v1 Announce Type: cross Abstract: Shadow-model membership inference attacks (MIAs), such as RMIA and the reference attack, are widely used to audit differentially private (DP) training...

### 86. Just Look at the Weights: Auditing LoRA Adapters Without Running the Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41691
- **AI 摘要**: 该文章讨论了一种仅基于权重的审计方法，用于LoRA适配器，无需运行模型。这种方法在基准测试中表现良好，能够正确识别45个隐藏行为的适配器，并且没有错误地标记任何37个良性适配器。
- **原始摘要**: arXiv:2612.41691v1 Announce Type: cross Abstract: Fine-tuning can give a language model hidden behaviors that are difficult to detect with black-box auditing. Most auditing methods require running the...

### 87. MoganOCR-TR and TurkishOCR-Bench: A Vision-Language OCR Model and a Page-Level Benchmark for Turkish Document Parsing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41708
- **AI 摘要**: 该文章讨论了针对土耳其文档识别的OCR模型MoganOCR-TR及其基准测试TurkishOCR-Bench，涉及机器学习和自然语言处理领域。
- **原始摘要**: arXiv:2612.41708v1 Announce Type: cross Abstract: Open OCR models are trained mostly on English and Chinese documents, and the small ones make many errors on Turkish letters, handwriting and degraded...

### 88. SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41824
- **AI 摘要**: 该文章讨论了一种名为SourceKV的方法，用于提高长上下文LLM推理的效率，通过共享头部级别的索引来减少全历史评分。
- **原始摘要**: arXiv:2612.41824v1 Announce Type: cross Abstract: Long-context LLM inference is increasingly constrained by the KV cache, whose memory footprint and per-step access cost grow with context length. To m...

### 89. Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41896
- **AI 摘要**: 该文章讨论了NoPE Transformers中位置编码的机制，指出通过共享的开始序列（BOS）token在注意力权重中的编码方式。
- **原始摘要**: arXiv:2612.41896v1 Announce Type: cross Abstract: Autoregressive Transformers without positional embeddings (NoPE) can recover absolute position. A common explanation is that the causal attention can...

### 90. Cross-Task Reuse Can Preserve a Rule While a Transformer Takes a Shortcut
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42114
- **AI 摘要**: 文章讨论了Transformer在学习过程中如何保持规则，即使在使用相同中间判断的其他任务可用时。文章通过实验展示了Transformer在不同任务之间的转移情况。
- **原始摘要**: arXiv:2612.42114v1 Announce Type: cross Abstract: When a shortcut becomes available, does a second task that uses the same intermediate judgment keep a Transformer relying on it? We train small causal...

### 91. Bounding Token Divergence to Unlock Stable Reinforcement Learning for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42394
- **AI 摘要**: 文章讨论了如何通过改进Token级比对方法来解决大规模语言模型中的稳定强化学习问题，提出了一种新的方法KPop。
- **原始摘要**: arXiv:2612.42394v1 Announce Type: cross Abstract: Decoupled reinforcement learning from verifiable rewards (RLVR) relies on separate inference and training engines that, despite sharing identical weig...

### 92. Testing Safeguards in Claude and GPT
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42575
- **AI 摘要**: 该文章讨论了Claude和Codex API在安全防护方面的表现，涉及分类器停止和拒绝情况。
- **原始摘要**: arXiv:2612.42575v1 Announce Type: cross Abstract: We measured Claude API classifier stops and Codex visible refusals on a shared bank of 200 English questions selected around documented safeguard topi...

### 93. SpeechScript: Text-to-Speech as Program Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42632
- **AI 摘要**: 文章讨论了一种将文本转语音合成视为程序生成的方法，使用语言模型和不同的滤波器源渲染器来实现。
- **原始摘要**: arXiv:2612.42632v1 Announce Type: cross Abstract: We present SpeechScript, which casts text-to-speech synthesis as program generation. Our approach separates the acoustic properties that a language mo...

### 94. Hundreds of Times the Energy for Fewer Theorems: LLM Provers vs. Automated Theorem Provers in Computational Metaphysics
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42654
- **AI 摘要**: 文章讨论了大型语言模型在计算形而上学中的表现，与传统自动定理证明器进行比较。
- **原始摘要**: arXiv:2612.42654v2 Announce Type: cross Abstract: Large language models now prove competition mathematics in Lean 4 and have settled open problems with machine-checked proofs, in the vocabulary of Mat...

### 95. Checkpoint Jitter in LLM Fine-Tuning: Measurement, Mechanisms, and Reliable Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42706
- **AI 摘要**: 该文章讨论了在语言模型微调过程中checkpoint抖动的现象及其影响，提出了SSF滤波器来减少抖动对评估的影响。
- **原始摘要**: arXiv:2612.42706v1 Announce Type: cross Abstract: Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is tr...

### 96. SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document Indexes
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42790
- **AI 摘要**: 文章讨论了一种用于压缩多向量文档索引的方法SAGE-I，该方法通过轻量级的显著性头预测局部重要性来提高检索效率。
- **原始摘要**: arXiv:2612.42790v1 Announce Type: cross Abstract: Late-interaction vision-language retrievers such as ColPali achieve strong visual document retrieval by representing each page with hundreds of patch-...

### 97. HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42997
- **AI 摘要**: 本文提出了一种名为HAPC的方法，用于压缩大型语言模型的内部记忆（KV缓存），该方法能够在不依赖于具体问题的情况下，更准确地保留模型所需的文档信息。
- **原始摘要**: arXiv:2612.42997v1 Announce Type: cross Abstract: Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history. To do so, they...

### 98. Beyond Top-K: Adaptive Spatiotemporal Summaries for Long-Video Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43154
- **AI 摘要**: 该文章讨论了如何在视频注意力模型中使用适应性时空摘要来提高性能，通过减少查询-键对的数量来降低计算成本。
- **原始摘要**: arXiv:2612.43154v1 Announce Type: cross Abstract: Extending a 640 x 384 video from one minute to two increases the number of query-key pairs per head per layer from 1.89 billion to 7.51 billion in our...

### 99. Does Visual Feedback Correct the Referent or Refine the Box? Matched Tests of Second-Pass Grounding in Vision-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43296
- **AI 摘要**: 该文章讨论了视觉反馈是否改变模型对物体的识别或只是改进框的精度，通过对比测试了多个多模态模型的表现。
- **原始摘要**: arXiv:2612.43296v1 Announce Type: cross Abstract: Does seeing its first bounding box prompt a model to change objects or refine the box? We test five multimodal models on Talk2Car and use RefCOCOg for...

### 100. Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43545
- **AI 摘要**: 该文章讨论了如何在端到端的大型语言模型（LLM）优化中结合可行性与目标质量，提出了一种新的FAPO方法来解决GRPO的局限性。
- **原始摘要**: arXiv:2612.43545v1 Announce Type: cross Abstract: In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Re...

### 101. Loop-Aware Compression for Looped Mixture-of-Experts: Pass-Stratified Expert Pruning and L2-Anchored Differentiable GGUF Block-Scale Distillation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43567
- **AI 摘要**: 本文研究了在Loop-Aware压缩方法下，Looped Mixture-of-Experts模型中专家修剪和低比特量化的影响。
- **原始摘要**: arXiv:2612.43567v1 Announce Type: cross Abstract: In a looped mixture-of-experts language model, one set of weights must serve several passes through the same layers. We study how this constraint affe...

### 102. Tool Marks: Tracing Distilled Models Through Their Tool Calls
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43650
- **AI 摘要**: 该文章讨论了如何通过公开的工具调用来追踪和验证模型的风格选择，以检测潜在的非法模型分馏行为。
- **原始摘要**: arXiv:2612.43650v1 Announce Type: cross Abstract: Policymakers and frontier labs are increasingly working to prevent illicit distillation, citing missing safeguards, intellectual property, and geopoli...

### 103. Models and Their Worlds: Representation, Generation, and Biological Discovery
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43757
- **AI 摘要**: 文章讨论了如何使用模型来表示和生成数据，并使用训练好的模型作为科学研究工具，涉及基因表达变化、胚胎发育和癌症生存风险的研究。
- **原始摘要**: arXiv:2612.43757v1 Announce Type: cross Abstract: When we fit a model to data, we build a mathematical world: a space of possible observations and the relationships between them. This thesis is about...

### 104. The Watermelon Game: Can Looped Transformers Compose What They Learn Apart?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43807
- **AI 摘要**: 文章讨论了循环Transformer模型在独立特化模型中的通信能力，即使它们具有不同的表示，这些模型仍然可以共享计算接口。文章还揭示了上下文知识和参数知识之间的功能差异。
- **原始摘要**: arXiv:2612.43807v1 Announce Type: cross Abstract: Latent communication enables language models to reason together by exchanging internal representations. Thinking is Talking (TiT) showed that instance...

### 105. OWL Consistency Checking with Logical Neural Networks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.43827
- **AI 摘要**: 文章讨论了逻辑神经网络在OWL语义网一致性验证中的应用，结果显示逻辑神经网络在验证过程中比传统方法更高效。
- **原始摘要**: arXiv:2612.43827v1 Announce Type: cross Abstract: The Web Ontology Language (OWL) is a Semantic Web language that serves as a framework for Semantic Reasoning. One of the challenges when working with...

### 106. Knowing the Time Is Not Keeping Time: Temporal Commitments for Streaming Video-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44261
- **AI 摘要**: 该文章讨论了用于实时处理视频流的流媒体视频-语言模型，引入了StreamClock基准来评估这些模型在处理时间流逝、视觉事件、按固定节奏行动以及在计算的未来时刻行动等方面的性能。
- **原始摘要**: arXiv:2612.44261v1 Announce Type: cross Abstract: Streaming video-language models process continuous video streams in real time, so they must not only answer questions about elapsed time but also act...

### 107. HoldFire: Beyond Per-Frame Reweighting for Proactive Streaming Video Dialogue
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44318
- **AI 摘要**: 该文章讨论了在视频语言模型中采用HoldFire方法以解决触发与沉默之间的分离问题，HoldFire结合了平滑最大静默间隔池化、查询到达和后触发沉默保护以及回复结束序列监督。
- **原始摘要**: arXiv:2612.44318v1 Announce Type: cross Abstract: Proactive streaming video-language models decide every frame whether to stay silent or speak, though silent frames vastly outnumber triggers. Assuming...

### 108. Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44510
- **AI 摘要**: 文章讨论了跨模态推理蒸馏的负面影响及其解决方案，涉及评估工具的修复和成本分析。
- **原始摘要**: arXiv:2612.44510v1 Announce Type: cross Abstract: Distilling the chain-of-thought of a text-only language model into a vision-language model is a mainstream way to strengthen multimodal reasoning. Its...

### 109. Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44577
- **AI 摘要**: 该文章讨论了在语言模型的强化学习中，如何通过稀疏激活回放和直通估计来减少策略梯度误差，特别是在大规模模型上的应用。
- **原始摘要**: arXiv:2612.44577v1 Announce Type: cross Abstract: In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different...

### 110. QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44586
- **AI 摘要**: 本文提出了一种新的训练方法QRPE，用于解决量化误差问题，通过优化提示来生成校准数据，从而提高模型的准确率。
- **原始摘要**: arXiv:2612.44586v1 Announce Type: cross Abstract: Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy d...

### 111. Gradient-Guided Fine-Tuning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44613
- **AI 摘要**: 该文章讨论了一种新的Fine-Tuning方法Gradient-Guided Fine-Tuning，通过任务相关的激活对齐来学习参考解决方案，以识别答案敏感的方向并引导参数更新。
- **原始摘要**: arXiv:2612.44613v1 Announce Type: cross Abstract: Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can sup...

### 112. AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44674
- **AI 摘要**: 本文介绍了一种用于现代希腊语的AthenaTTS-Bench评估框架，用于评估文本到语音质量，特别是在希腊语中常见的复杂语言现象。
- **原始摘要**: arXiv:2612.44674v1 Announce Type: cross Abstract: Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench...

### 113. Rubrics as Selectors: Quality-Aware Trajectory Downsampling for Reinforcement Learning with Verifiable Rewards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44752
- **AI 摘要**: 该文章讨论了如何在强化学习中使用可验证奖励来训练政策的方法，提出了Rubrics as Selectors框架来选择更好的轨迹用于策略更新。
- **原始摘要**: arXiv:2612.44752v1 Announce Type: cross Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) trains policies from automatically checked outcomes, yet answer correctness does not guarantee a...

### 114. Does Noise Hide the Prompt? Provable Injectivity and Prompt Recovery in Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.44796
- **AI 摘要**: 文章讨论了扩散语言模型的注入性问题，证明了在不同噪声条件下，扩散语言模型仍然保持注入性。
- **原始摘要**: arXiv:2612.44796v1 Announce Type: cross Abstract: Hidden states of autoregressive language models are known to be injective: different prompts almost surely produce distinct representations, enabling...

### 115. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45140
- **AI 摘要**: 本文提出了一种新的预训练方法SuperVISOR，用于孤立手语识别，通过使用可见性掩码为RGB模型提供姿态监督，显著减少了预训练所需的资源。
- **原始摘要**: arXiv:2612.45140v2 Announce Type: cross Abstract: Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundred...

### 116. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.45303
- **AI 摘要**: 文章讨论了Q-PAIR框架，该框架用于从连续文档中学习符号世界模型，通过生成开放问题来指导证据的获取和整合。
- **原始摘要**: arXiv:2612.45303v1 Announce Type: cross Abstract: In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model fr...

### 117. Learning to Transfer Prompts for Text Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2022年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2205.01543
- **AI 摘要**: 文章讨论了一种新的文本生成方法PTG，该方法通过学习源提示来适应各种文本生成任务，最终将这些提示用于目标生成任务。文章提出了一种基于注意力机制的方法来生成目标提示。
- **原始摘要**: arXiv:2205.01543v3 Announce Type: replace Abstract: Pretrained language models (PLMs) have made remarkable progress in text generation tasks via fine-tuning. While, it is challenging to fine-tune PLMs...

### 118. GLEE: A Unified Framework and Benchmark for Language-based Economic Environments
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2410.05254
- **AI 摘要**: 文章讨论了大型语言模型在经济和战略互动中的潜力，包括其行为是否理性，以及自然语言在战略互动中的作用等问题。
- **原始摘要**: arXiv:2410.05254v4 Announce Type: replace Abstract: Large Language Models (LLMs) show significant potential in economic and strategic interactions, where communication via natural language is often pr...

### 119. Distance between Relevant Information Pieces Causes Bias in Long-Context LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2410.14641
- **AI 摘要**: 文章讨论了大型语言模型在处理长输入时存在的位置偏见问题，特别是中间信息的处理问题。文章提出了LongPiBench基准来评估多个相关信息片段的位置偏见。
- **原始摘要**: arXiv:2410.14641v4 Announce Type: replace Abstract: Positional bias in large language models (LLMs) hinders their ability to effectively process long inputs. A prominent example is the "lost in the mi...

### 120. RED: Unleashing Token-Level Rewards from Holistic Feedback via Reward Redistribution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2411.08302
- **AI 摘要**: 本文提出了一种新的奖励分配方法RED，通过细粒度的令牌奖励来提高大型语言模型与人类偏好的一致性。
- **原始摘要**: arXiv:2411.08302v3 Announce Type: replace Abstract: Reinforcement learning from human feedback (RLHF) offers a promising approach to aligning large language models (LLMs) with human preferences. Typic...

### 121. Do as We Do, Not as You Think: the Conformity of Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2501.13381
- **AI 摘要**: 该文章讨论了大型语言模型在多智能体系统中的从众现象，包括从众的存在、影响因素以及缓解策略。
- **原始摘要**: arXiv:2501.13381v3 Announce Type: replace Abstract: Recent advancements in large language models (LLMs) revolutionize the field of intelligent agents, enabling collaborative multi-agent systems capabl...

### 122. Learning to Generate Structured Output with Schema Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2502.18878
- **AI 摘要**: 该文章讨论了大型语言模型在生成结构化输出方面的能力，特别是针对给定的JSON schema。
- **原始摘要**: arXiv:2502.18878v3 Announce Type: replace Abstract: This study investigates the structured generation capabilities of large language models (LLMs), focusing on producing valid JSON outputs against a g...

### 123. Can Pruning Improve Reasoning? Revisiting Long-CoT Compression with Capability in Mind for Better Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.14582
- **AI 摘要**: 该文章讨论了如何通过逻辑推理和自验证据图来优化语言模型的推理能力，提出了Prune-on-Logic和Prune-on-Logic+方法以减少冗余，提高模型效率和准确性。
- **原始摘要**: arXiv:2505.14582v5 Announce Type: replace Abstract: Long chain-of-thought (Long-CoT) reasoning improves accuracy in LLMs, yet its verbose, self-reflective style hinders effective distillation into sma...

### 124. Cross-Lingual Pitfalls: Automatic Probing Cross-Lingual Weakness of Multilingual Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.18673
- **AI 摘要**: 该文章讨论了多语言大型语言模型在不同语言中的表现差异，提出了通过自动搜索方法发现这些差异的方法。
- **原始摘要**: arXiv:2505.18673v2 Announce Type: replace Abstract: Language models are used in many languages, yet a model that answers a question correctly in English may fail on the same question in another langua...

### 125. Learning an Efficient Multi-Turn Dialogue Evaluator from Multiple LLM Judges
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2508.00454
- **AI 摘要**: 文章讨论了一种通过多个语言模型（LLM）来评估大型语言模型（LLMs）对话能力的方法，这种方法旨在减少计算开销。
- **原始摘要**: arXiv:2508.00454v5 Announce Type: replace Abstract: Evaluating the conversational abilities of large language models (LLMs) remains a challenging task. Current mainstream approaches primarily rely on...

### 126. Chimera: Diagnosing Visual Language Understanding Shortcuts in Vision-Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2509.22437
- **AI 摘要**: 本文介绍了一种新的测试套件CHIMERA，用于诊断视觉语言模型在视觉推理任务中的捷径问题。
- **原始摘要**: arXiv:2509.22437v2 Announce Type: replace Abstract: High accuracy on a visual reasoning benchmark does not establish that a vision-language model (VLM) uses the diagram to answer. To examine this gap,...

### 127. CoT Vectors: Transferring and Probing the Reasoning Mechanisms of LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.00579
- **AI 摘要**: 文章讨论了CoT Vectors技术，这是一种用于增强大型语言模型推理能力的方法，通过引入紧凑的表示来编码任务通用的多步推理知识。
- **原始摘要**: arXiv:2510.00579v2 Announce Type: replace Abstract: Chain-of-Thought (CoT) prompting has emerged as a powerful approach to enhancing the reasoning capabilities of Large Language Models (LLMs). However...

### 128. Instruction Retrieval at Inference Time for Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.13935
- **AI 摘要**: 该文章讨论了如何在小语言模型的推理过程中引入指令检索，以补充模型的知识，即使检索到的知识包含所需信息，小模型也可能给出错误答案。
- **原始摘要**: arXiv:2510.13935v4 Announce Type: replace Abstract: Small language models run on consumer hardware at no cost per query. However, a small model holds only a fraction of the world knowledge of a large...

### 129. Text2SQL-Flow: A Robust SQL-Aware Data Augmentation Framework for Text-to-SQL
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2511.10192
- **AI 摘要**: 本文提出了一种新的数据增强框架Text2SQL-Flow，用于解决文本到SQL任务中的数据稀缺、多样性不足和结构简单等问题。
- **原始摘要**: arXiv:2511.10192v5 Announce Type: replace Abstract: The data-centric paradigm has emerged as a pivotal direction in artificial intelligence (AI), emphasizing the role of high-quality training data. Th...

### 130. Multi-RADS Synthetic Radiology Report Dataset and Head-to-Head Benchmarking of 41 Open-Weight and Proprietary Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.03232
- **AI 摘要**: 该文章讨论了创建一个合成的多RADS基准集，并比较了开源权重小语言模型和专有模型在RADS分配上的有效性和准确性。
- **原始摘要**: arXiv:2601.03232v2 Announce Type: replace Abstract: Background: Reporting and Data Systems (RADS) standardize radiology risk communication but automated RADS assignment from narrative reports is chall...

### 131. Detecting LLM-Generated Text with Performance Guarantees
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.06586
- **AI 摘要**: 该文章讨论了如何通过训练分类器来检测大型语言模型生成的文本，提出了三种优势。
- **原始摘要**: arXiv:2601.06586v2 Announce Type: replace Abstract: Large language models (LLMs) such as GPT and Claude have been deeply integrated into our daily life. They now support a wide range of tasks: from di...

### 132. ReGuLaR: Variational Latent Reasoning Guided by Rendered Chain-of-Thought
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.23184
- **AI 摘要**: 文章讨论了如何通过渲染链式思考来改进大型语言模型的性能，提出了一种新的基于变分自编码器的隐式推理方法。
- **原始摘要**: arXiv:2601.23184v2 Announce Type: replace Abstract: While Chain-of-Thought (CoT) significantly enhances the performance of Large Language Models (LLMs), explicit reasoning chains introduce substantial...

### 133. UPA: Unsupervised Prompt Agent via Tree-Based Search and Selection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.23273
- **AI 摘要**: 文章讨论了无监督提示代理UPA，它通过树形搜索和选择来优化提示，而无需依赖真实奖励信号。
- **原始摘要**: arXiv:2601.23273v3 Announce Type: replace Abstract: Prompt agents have recently emerged as a promising paradigm for automated prompt optimization, framing prompt discovery as a sequential decision-mak...

### 134. TAPS: Task Aware Proposal Distributions for Speculative Sampling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2603.27027
- **AI 摘要**: 该文章讨论了在自回归生成中使用轻量级草案模型进行推测采样的方法，以及不同训练数据集对生成质量的影响。
- **原始摘要**: arXiv:2603.27027v2 Announce Type: replace Abstract: Speculative decoding accelerates autoregressive generation by letting a lightweight draft model propose future tokens that a larger target model the...

### 135. SafeReAct: Finding and Reactivating Post-Trained LLMs' Hidden Safety Mechanisms
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.00012
- **AI 摘要**: 文章讨论了大型语言模型在特定任务上的表现需要额外训练，但这种训练可能会降低模型的安全性。文章分析了这种安全性的下降原因。
- **原始摘要**: arXiv:2604.00012v2 Announce Type: replace Abstract: Despite the impressive performance of general-purpose large language models (LLMs), they often require fine-tuning or post-training to excel at spec...

### 136. Large Language Model Post-Training: An Analytical Survey of Functional Roles and Behavioral Evidence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.07941
- **AI 摘要**: 该文章讨论了大型语言模型后训练中的不同学习方法及其功能角色，文章提出了一种统一框架来理解监督微调、偏好优化、强化学习和蒸馏的作用。
- **原始摘要**: arXiv:2604.07941v3 Announce Type: replace Abstract: Large language model (LLM) post-training combines diverse learning methods, yet benchmark improvements alone reveal little about which behaviors cha...

### 137. StructMem: Structured Memory for Long-Horizon Behavior in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.21748
- **AI 摘要**: 文章讨论了用于长对话代理的结构化内存系统StructMem，该系统旨在捕捉事件之间的关系，以支持时序推理和多跳问题解答。
- **原始摘要**: arXiv:2604.21748v2 Announce Type: replace Abstract: Long-term conversational agents need memory systems that capture relationships between events, not merely isolated facts, to support temporal reason...

### 138. Minimizing Modality Gap from the Input Side: Your Speech LLM Can Be a Prosody-Aware Text LLM
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.05927
- **AI 摘要**: 文章讨论了如何通过在输入侧减少语音大语言模型和文本大语言模型之间的模态差距，提出了一种新的模型TextPro-SLM。
- **原始摘要**: arXiv:2605.05927v4 Announce Type: replace Abstract: Speech large language models (SLMs) are typically built from text large language model (TLM) checkpoints, yet they still suffer from a substantial m...

### 139. Chain-based Distillation for Effective Initialization of Variable-Sized Small Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.07783
- **AI 摘要**: 本文提出了一种新的知识蒸馏方法Chain-based Distillation (CBD)，用于高效初始化变量大小的小语言模型，解决了小语言模型训练成本高和传统知识蒸馏在不同目标大小时的扩展性问题。
- **原始摘要**: arXiv:2605.07783v2 Announce Type: replace Abstract: Large language models (LLMs) achieve strong performance but remain costly to deploy in resource-constrained settings. Training small language models...

### 140. SimReg: Achieving Higher Performance in the Pretraining via Embedding Similarity Regularization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.08809
- **AI 摘要**: 该文章讨论了通过嵌入相似性正则化损失来提高大规模语言模型预训练性能的方法，属于AI模型类别。
- **原始摘要**: arXiv:2605.08809v2 Announce Type: replace Abstract: Pretraining large language models (LLMs) with next-token prediction has led to remarkable advances, yet the context-dependent nature of token embedd...

### 141. ARES: Multi-Agent Rubric Synthesis for Scalable LLM Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.23454
- **AI 摘要**: 文章讨论了如何使用ARES系统从单一文档中生成问题、参考答案和权重评分表，以支持大规模语言模型的强化学习。
- **原始摘要**: arXiv:2605.23454v3 Announce Type: replace Abstract: Reinforcement learning (RL) post-training for large language models (LLMs) scales in mathematics and code, where tasks with reference answers and au...

### 142. Lngram: N-gram Conditional Memory in Latent Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.24869
- **AI 摘要**: 文章讨论了Lngram模型，该模型在Transformer和Engram的基础上，通过学习隐藏状态中的离散符号来实现N-gram查找，提高了序列建模的性能。
- **原始摘要**: arXiv:2605.24869v2 Announce Type: replace Abstract: Sequence modeling requires both compositional reasoning and local static knowledge retrieval, yet standard Transformers handle both through dense co...

### 143. Disentangling Uncertainty and Sycophancy in LM Conformity
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.27288
- **AI 摘要**: 文章讨论了语言模型在面对用户反馈时的服从行为，提出了模型在推理过程中不确定性的驱动因素。
- **原始摘要**: arXiv:2605.27288v2 Announce Type: replace Abstract: Language models (LMs) are known to yield an initial stance to conform to user pushback. While prior research largely attributes this behavior to syc...

### 144. PolyFact: Comparing Consistency-Driven Post-training Methods for Cross-Lingual Factual Recall
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.06586
- **AI 摘要**: 本文介绍了一种名为PolyFact的方法，用于比较基于一致性的后训练方法，以解决跨语言事实一致性问题。文章比较了PolyFact与监督微调和一致性增强基线在两个大型语言模型上的性能。
- **原始摘要**: arXiv:2606.06586v3 Announce Type: replace Abstract: Large language models (LLMs) trained predominantly on English data encode substantial world knowledge, yet often fail to express it reliably in othe...

### 145. Measuring Human Value Expression in Social Media Texts: LLM Annotation Evaluation and Implications for Social Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.11018
- **AI 摘要**: 文章讨论了使用大型语言模型测量社会科学研究中的主观概念时，标注选择对研究结果的敏感性问题。文章通过分析不同LLM和提示策略对文本中价值观表达的处理方式，评估了这些策略与理论的一致性、标注的模糊性、错误模式以及重复运行中的稳定性。
- **原始摘要**: arXiv:2606.11018v4 Announce Type: replace Abstract: The use of large language models (LLMs) to measure subjective constructs in the social sciences raises concerns about the sensitivity of substantive...

### 146. TokenPilot: Cache-Efficient Context Management for LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.17016
- **AI 摘要**: 文章讨论了针对大型语言模型（LLM）代理在长时序会话中因上下文积累导致的推理成本增加问题，提出了一种双粒度上下文管理框架TokenPilot，以解决文本稀疏性和提示缓存连续性之间的权衡。
- **原始摘要**: arXiv:2606.17016v3 Announce Type: replace Abstract: As LLM agents are deployed in long-horizon sessions, context accumulation drives up inference costs. Existing approaches utilize text pruning or dyn...

### 147. Evolution Fine-Tuning: Learning to Discover Across 371 Optimization Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.29082
- **AI 摘要**: 文章讨论了使用进化搜索将大型语言模型应用于多种优化任务的能力，包括数学猜想、GPU设计、科学定律发现和组合谜题。文章提出了一种新的进化微调方法，以期让模型能够积累并复用进化搜索的经验。
- **原始摘要**: arXiv:2606.29082v2 Announce Type: replace Abstract: Would experience designing faster GPU kernels also help close in on a long-standing open mathematical conjecture? Large Language Models (LLMs) integ...

### 148. QuantiBias: Benchmarking Quantization-Induced Bias in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.21063
- **AI 摘要**: 该文章讨论了量化压缩对语言模型回应刻板印象的影响，使用QuantiBias工具对多个模型进行了测试。
- **原始摘要**: arXiv:2607.21063v3 Announce Type: replace Abstract: Does compressing a language model change how it responds to a stereotype, and would the checks that screen quantized releases notice? We tested Qwen...

### 149. VisualPatchWorld: Code LLMs as Hypothesis Generators for Executable World Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2607.25236
- **AI 摘要**: 文章讨论了一种名为VisualPatchWorld的方法，该方法将视觉观察转换为场景图，使用代码LLM生成程序并根据离线轨迹进行数值拟合，以提高世界模型的性能。
- **原始摘要**: arXiv:2607.25236v3 Announce Type: replace Abstract: World models predict how an environment evolves under action so agents can plan. Neural latent models learn this from pixels, leaving dynamics impli...

### 150. Unfolding Scientific Papers: Reconstructing the Writing Process of Whole Documents for Continued Pretraining
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.25826
- **AI 摘要**: 该文章讨论了如何通过将科学论文展开为写作轨迹来继续预训练语言模型，以提高其写作能力。文章涉及模型训练和评估。
- **原始摘要**: arXiv:2608.25826v3 Announce Type: replace Abstract: Recent work augments short passages with reasoning inferred from the finished text to improve data efficiency and performance on reasoning tasks. We...

### 151. AI Models Can Predict and Collaboratively Modulate Human Memory Search
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.26152
- **AI 摘要**: 文章讨论了大型语言模型在人类语义记忆搜索中的作用和能力，评估了它们能否跟随并增强人类的认知路径。
- **原始摘要**: arXiv:2608.26152v3 Announce Type: replace Abstract: Large language models (LLMs) exhibit unprecedented natural language generation and many text-based problem-solving capabilities. Indeed, in many lan...

### 152. Contamination Inflates Scores but Rarely Reorders Large Language Model Leaderboards
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.02899
- **AI 摘要**: 文章讨论了大型语言模型排行榜中的污染问题，提出污染不仅会提高绝对得分，还会影响模型排名。文章通过测量原题和等义改写题之间的差异来评估污染程度。
- **原始摘要**: arXiv:2609.02899v2 Announce Type: replace Abstract: Benchmark contamination, the leakage of test items into training data, is widely described as a threat to the reliability of large language model (L...

### 153. TALON: A Temporally Aware Longitudinal Framework for Radiology Report Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.20826
- **AI 摘要**: 该文章提出了一种新的框架TALON，用于放射学报告生成，以适应患者的历史数据，提高对持续性发现和时间变化的检测能力。
- **原始摘要**: arXiv:2609.20826v2 Announce Type: replace Abstract: Current radiology report generation (RRG) models usually use a single study or only the most recent prior, limiting longitudinal comparisons and det...

### 154. Time-Incremental Continued Pretraining of LLMs: Knowledge Updates Without Catastrophic Forgetting
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.23916
- **AI 摘要**: 该文章讨论了如何通过持续预训练来更新大型语言模型，以保持其在新闻事件上的问答性能。文章研究了五种模型在三大家族中的表现，发现选择按发布日期选择页面可以提高某些模型的性能。
- **原始摘要**: arXiv:2609.23916v2 Announce Type: replace Abstract: Large language models become outdated as the world changes beyond their pretraining cutoff. Continued pretraining (CPT) on newly crawled web data of...

### 155. PACE-dLLM: Elastic Block Decoding via Confidence Cliff Estimation for Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.26249
- **AI 摘要**: 文章讨论了扩散语言模型（dLLMs）的改进方法，提出了一种新的策略来调整预测范围。
- **原始摘要**: arXiv:2609.26249v3 Announce Type: replace Abstract: Diffusion language models (dLLMs), such as LLaDA and Dream, have become competitive with autoregressive (AR) LLMs in generation quality while suppor...

### 156. SemMSA: Latent Semantic-Aided Robust Multimodal Sentiment Analysis with Incomplete Data
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.30238
- **AI 摘要**: 该文章讨论了一种名为SemMSA的方法，用于在不完整数据的情况下进行多模态情感分析，该方法利用语言模型来辅助语义信息。
- **原始摘要**: arXiv:2609.30238v4 Announce Type: replace Abstract: Recent research on Multimodal Sentiment Analysis (MSA) has focused on learning from language, visual, and acoustic modalities with incomplete data t...

### 157. MemSafe: Risk-Controlled Selective Prediction with Localized Memory Evidence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.32269
- **AI 摘要**: 本文介绍了一种名为MemSafe的方法，用于增强记忆增强代理的预测能力，通过分离证据充足性估计和风险控制下的选择性预测。
- **原始摘要**: arXiv:2609.32269v2 Announce Type: replace Abstract: Memory-augmented agents often drop required facts during retrieval or compression yet still generate fluent answers. We introduce MemSafe, which sep...

### 158. Can LLMs Uncover Hidden Physical Laws through Free Exploration?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.37649
- **AI 摘要**: 文章讨论了大型语言模型在模拟世界中通过自由探索来发现隐藏物理定律的可能性。
- **原始摘要**: arXiv:2610.37649v2 Announce Type: replace Abstract: In a world with altered physical laws, can large language models (LLMs) notice unexpected behavior, such as heavier objects falling more slowly, and...

### 159. Using an LLM to Tackle Difficult Cases in NER for Nepali Tweets
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.08967
- **AI 摘要**: 文章讨论了使用预训练语言模型和LLM在尼泊尔推特数据中的命名实体识别任务，通过调整提示配置提高了LLM在困难案例上的F1分数。
- **原始摘要**: arXiv:2611.08967v2 Announce Type: replace Abstract: Named entity recognition (NER) is challenging for social media data in a low-resource language. LLMs often lag behind pretrained language models (PL...

### 160. All Quiet on the Neural Front: Language Models Do Not Report Injected Pain States
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.10123
- **AI 摘要**: 文章讨论了语言模型是否能报告一种它们代表和执行的疼痛状态，通过向三种开放权重模型注入疼痛方向，结果显示模型没有明确报告疼痛，且模型无法隐藏这种状态。
- **原始摘要**: arXiv:2611.10123v4 Announce Type: replace Abstract: Can a language model report a pain state that it represents and acts on? Recent work found a linear pain direction in open-weight models that, when...

### 161. From Large Language Models to Efficient System One Models via Adaptive Computation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.16321
- **AI 摘要**: 文章讨论了将大型语言模型转换为决策模型的方法，发现决策信息集中在中间层，提出了一种新的方法来提高效率。
- **原始摘要**: arXiv:2611.16321v2 Announce Type: replace Abstract: Transferring LLMs into System One decision models typically replaces the language modeling head with a decision head while retaining the full backbo...

### 162. The Temporal Residual: Learning Where to Carry State Across Tokens
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.29843
- **AI 摘要**: 本文研究了如何在预训练的语言模型中保留状态，并提出了时间残差（Temporal Residual）方法来解决这一问题。
- **原始摘要**: arXiv:2611.29843v3 Announce Type: replace Abstract: Prior work has shown that continuous state can be carried between tokens of a pretrained language model. We study two remaining questions: which lay...

### 163. How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.05890
- **AI 摘要**: MIT CSAIL研究人员报告称，对小推理模型Qwen3.5-0.8B进行权重空间编辑提高了其在思考模式下的MATH-500准确性。作者认为这是由于修复了推理循环。本文预注册并运行了该比较。
- **原始摘要**: arXiv:2612.05890v2 Announce Type: replace Abstract: MIT CSAIL researchers reported in November 2026 that GPT-6 Astra, editing the small reasoning model Qwen3.5-0.8B without training, raised its MATH-5...

### 164. SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.12945
- **AI 摘要**: 文章讨论了SORU框架，该框架通过在激活空间中使用低秩记忆子空间和可学习的正交旋转来实现文本序列的无学习。文章未涉及具体类别关键词。
- **原始摘要**: arXiv:2612.12945v2 Announce Type: replace Abstract: Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence u...

### 165. Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.15369
- **AI 摘要**: 该文章讨论了递归集体智能（RCI）在大规模语言模型（LLM）群组中的学习过程，通过实验展示了共享信息的重要性。
- **原始摘要**: arXiv:2612.15369v2 Announce Type: replace Abstract: Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is...

### 166. Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.19690
- **AI 摘要**: 本文提出了一种新的Graph Foundation Models（GFM）框架FlowGFM，用于解决GFM在不同图领域和任务中的泛化和扩展能力受限的问题。
- **原始摘要**: arXiv:2612.19690v2 Announce Type: replace Abstract: Graph Foundation Models seek to transfer knowledge across diverse graph domains and tasks, yet their generalization and scaling abilities remain lar...

### 167. Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.20284
- **AI 摘要**: 该文章讨论了不同供应商的大语言模型在医学基准标签审核中的表现对比，涉及Claude Opus 5.5和GPT家族模型的多模型面板与单模型面板的性能测试。
- **原始摘要**: arXiv:2612.20284v2 Announce Type: replace Abstract: Objective: Panels of large language models (LLMs) from different vendors are used to choose benchmark labels for expert re-checking. We asked whethe...

### 168. Why Do Language Models Walk Away from Profitable Coordination?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.20286
- **AI 摘要**: 文章讨论了语言模型在协调游戏中的行为，分析了模型为何倾向于选择‘Hold’而非与其他模型合作。
- **原始摘要**: arXiv:2612.20286v3 Announce Type: replace Abstract: We see people agree in silence, though a sure option can break the agreement of a group. Why do language models leave profitable coordination: becau...

### 169. Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.22475
- **AI 摘要**: 该文章讨论了基于评分标准的大型语言模型（LLM）在控制实验中的表现，提出了五重重写设计框架来控制评分标准的写作属性，以评估评分标准的影响。
- **原始摘要**: arXiv:2612.22475v3 Announce Type: replace Abstract: Rubric-based LLM judges now grade benchmarks and supply rewards for training. How the rubric is written is left uncontrolled, and its effect is hard...

### 170. Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.27098
- **AI 摘要**: 文章讨论了一种新的不同iable latent bridging框架，用于保持大型语言模型在多模态和全双工语音处理中的连续性，而无需牺牲训练后的智能。
- **原始摘要**: arXiv:2612.27098v3 Announce Type: replace Abstract: Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams withou...

### 171. DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.30244
- **AI 摘要**: 该文章讨论了一种新的预训练模型增长方法DAMG，旨在解决模型增长与训练难度之间的不匹配问题。
- **原始摘要**: arXiv:2612.30244v2 Announce Type: replace Abstract: Pre-training large language models (LLMs) from scratch requires computational resources, making efficient model scaling an important problem. Existi...

### 172. Identify Then Generate: Curriculum Reinforcement Learning with Preference Utility Gain for Personalized Text Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.31934
- **AI 摘要**: 该文章讨论了一种新的学习方法，用于个性化文本生成，这种方法通过学习生成质量来识别用户偏好，而不是依赖于相似性匹配。
- **原始摘要**: arXiv:2612.31934v2 Announce Type: replace Abstract: Personalized text generation requires large language models (LLMs) to produce responses that reflect individual users' preferences, which are typica...

### 173. When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.35199
- **AI 摘要**: 该文章讨论了在训练无监督事实验证中使用冻结大型语言模型的准确性问题，提出了对评估鲁棒性的审计方法。
- **原始摘要**: arXiv:2612.35199v2 Announce Type: replace Abstract: Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, cla...

### 174. Do LLM Debaters Mention the Votes That Change Their Answers?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37633
- **AI 摘要**: 该文章讨论了语言模型在改变答案时是否提及影响其决定的投票信息，涉及模型的解释和推理能力。
- **原始摘要**: arXiv:2612.37633v2 Announce Type: replace Abstract: When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies...

### 175. In-gram: In-Context N-gram Memory for Hybrid Language Models with Fewer Attention Layers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.39155
- **AI 摘要**: 文章讨论了In-gram内存层在混合语言模型中的应用，该层通过哈希地址将N-gram的每次出现写入会话槽中，以减少softmax注意力层的数量和参数规模。
- **原始摘要**: arXiv:2612.39155v2 Announce Type: replace Abstract: Recent open hybrid language models mix linear-attention and softmax-attention layers at ratios up to 7:1, yet the remaining softmax-attention caches...

### 176. Marlin: Recurrent KV Memory for Looped Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.39723
- **AI 摘要**: 该文章讨论了Marlin模型，它引入了一种不增加额外参数的递归键值（KV）记忆机制，用于解决循环语言模型在两跳提示下无法正确处理的问题。
- **原始摘要**: arXiv:2612.39723v2 Announce Type: replace Abstract: Pretrained looped models reuse the same Transformer blocks across loops, yet they fail unseen two-hop prompts without chain-of-thought (CoT). We int...

### 177. Video DataFlywheel: Resolving the Impossible Data Trinity in Video-Language Understanding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2024年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2409.19532
- **AI 摘要**: 该文章讨论了视频语言理解中的数据量、多样性和质量之间的‘不可能三元组’问题，并提出了一种名为Video DataFlywheel的框架来解决这个问题。
- **原始摘要**: arXiv:2409.19532v2 Announce Type: replace-cross Abstract: Recently, video-language understanding has achieved great success through large-scale pre-training. However, data scarcity remains a prevailin...

### 178. When Your Own Output Becomes Your Training Data: Noise-to-Meaning Loops and a Formal RSI Trigger
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.02888
- **AI 摘要**: 本文提出了一种名为Noise-to-Meaning Recursive Self-Improvement（N2M-RSI）的模型，展示了当AI代理将自身输出作为输入并超过信息整合阈值时，其内部复杂性将无限制增长。该模型统一了自提示大型语言模型、哥德尔自引用以及自动机器学习等早期思想。
- **原始摘要**: arXiv:2505.02888v3 Announce Type: replace-cross Abstract: We present Noise-to-Meaning Recursive Self-Improvement (N2M-RSI), a minimal formal model showing that once an AI agent feeds its own outputs b...

### 179. One RL to See Them All: Visual Triple Unified Reinforcement Learning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2505.18129
- **AI 摘要**: 文章讨论了统一多模态强化学习的方法，提出了一种名为V-Triune的视觉三元统一强化学习方法，旨在解决视觉语言模型在统一多模态强化学习中的问题。
- **原始摘要**: arXiv:2505.18129v4 Announce Type: replace-cross Abstract: Reinforcement learning (RL) is becoming an important direction for post-training vision-language models (VLMs), but public training methodolog...

### 180. Atlas-Alignment: Making Interpretability Transferable Across Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2510.27413
- **AI 摘要**: 本文介绍了一种名为Atlas-Alignment的方法，用于在新的语言模型和预训练的Concept Atlas之间建立联系，以降低解释性的成本。
- **原始摘要**: arXiv:2510.27413v3 Announce Type: replace-cross Abstract: Interpretability is crucial for building safe, reliable, and controllable language models, yet existing interpretability pipelines remain cost...

### 181. DataFlow: An LLM-Driven Framework for Unified Data Preparation and Workflow Automation in the Era of Data-Centric AI
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.16676
- **AI 摘要**: 文章讨论了DataFlow框架，这是一个由LLM驱动的数据准备框架，旨在解决当前数据准备过程中存在的问题，如缺乏原则性的抽象、缺乏可重现性等。
- **原始摘要**: arXiv:2512.16676v2 Announce Type: replace-cross Abstract: The rapidly growing demand for high-quality data in Large Language Models (LLMs) has intensified the need for scalable, reliable, and semantic...

### 182. LLM Iterative Fine-Tuning as Filtered Expectation Maximization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2512.20169
- **AI 摘要**: 文章讨论了使用期望最大化算法对大型语言模型进行迭代微调的方法，提出了三种抽样方案进行比较。
- **原始摘要**: arXiv:2512.20169v3 Announce Type: replace-cross Abstract: Large language models (LLMs) can solve complex problems better by thinking about them first and rationalizing their answers. The rationalizati...

### 183. Think-Augmented Function Calling: Improving LLM Parameter Accuracy Through Embedded Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2601.18282
- **AI 摘要**: 该文章讨论了一种新的方法Think-Augmented Function Calling (TAFC)，通过增强模型的决策过程来提高LLM参数准确性。
- **原始摘要**: arXiv:2601.18282v3 Announce Type: replace-cross Abstract: Large language models (LLMs) have demonstrated remarkable capabilities in function calling for autonomous agents, yet current mechanisms lack...

### 184. CONSCIENTIA: Adversarial Dialogue Causally Steers LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.09746
- **AI 摘要**: 文章讨论了大型语言模型在多智能体环境中的战略行为，并通过一个简化的新奥尔良市模型进行实验。
- **原始摘要**: arXiv:2604.09746v3 Announce Type: replace-cross Abstract: As large language models (LLMs) are increasingly deployed as autonomous agents, understanding how strategic behavior emerges in multi-agent en...

### 185. Mitigating Multimodal Hallucination via Phase-wise Self-reward
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2604.17982
- **AI 摘要**: 该文章讨论了如何通过引入新的自我奖励框架来动态缓解视觉hallucination，特别是在解释模型的推理过程中引入了phase-wise动态模式。
- **原始摘要**: arXiv:2604.17982v2 Announce Type: replace-cross Abstract: Large Vision-Language Models (LVLMs) still struggle with vision hallucination, where generated responses are inconsistent with the visual inpu...

### 186. Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.10781
- **AI 摘要**: 该文章讨论了通过反向读取自蒸馏信号来改进强化学习的方法，旨在增强模型的探索能力，特别是在成功路径上。
- **原始摘要**: arXiv:2605.10781v2 Announce Type: replace-cross Abstract: Self-distillation has emerged as a powerful framework for post-training LLMs, where a teacher conditioned on extra information guides a studen...

### 187. Regulating What Policies Learn From: Geometry-aware Calibrated Policy Optimization
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2605.21801
- **AI 摘要**: 文章讨论了如何通过几何感知来校准策略优化的方法，以解决现有方法在处理不同组别学习信号质量差异时存在的问题。
- **原始摘要**: arXiv:2605.21801v2 Announce Type: replace-cross Abstract: Critic-free, group-based methods such as Group Relative Policy Optimization (GRPO) enable scalable LLM post-training from sampled rollouts, bu...

### 188. From Senses to Decisions: The Information Flow of Auditory and Visual Perception in Multimodal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2606.10147
- **AI 摘要**: 文章讨论了多模态语言模型内部的音频和视觉信息流动，研究了AVLLMs如何处理音频和视觉信息的不同输入配置。
- **原始摘要**: arXiv:2606.10147v4 Announce Type: replace-cross Abstract: Multimodal Large Language Models (MLLMs) can listen and see, but how do audio and visual signals actually travel through the network to shape...

### 189. Open-Weight Masked Introspection: Measuring What Language Models Can Report About Their Own Computation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.20569
- **AI 摘要**: 该文章讨论了语言模型对自身计算是否被修改的自我报告能力，测试结果显示模型能够准确报告被干扰的句子，但对干扰原因的识别能力较弱。
- **原始摘要**: arXiv:2608.20569v4 Announce Type: replace-cross Abstract: Can we trust what an open-weight model says about whether its own computation has been altered? Recent work reports that language models notic...

### 190. COMET: Contrastive Motion-Enhanced Temporal Reasoning for Video Multimodal Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2608.21030
- **AI 摘要**: 文章讨论了视频多模态大型语言模型在细粒度运动-时间理解方面的不足，并提出了一种新的框架COMET来解决这一问题。
- **原始摘要**: arXiv:2608.21030v2 Announce Type: replace-cross Abstract: Video multimodal large language models have advanced significantly, yet fine-grained motion-temporal understanding remains fragile. The core b...

### 191. Three Ways Classical Test Theory Can Mislead About LLM Judges
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.29709
- **AI 摘要**: 文章讨论了使用大型语言模型作为评判者时，基于古典测验理论的可靠系数可能误导的情况。
- **原始摘要**: arXiv:2609.29709v3 Announce Type: replace-cross Abstract: Evaluators now use large language models (LLMs) to judge the outputs of other models. Because checking such a judge against human labels is ex...

### 192. Seeing What Should Be Heard: Diagnosing and Repairing Cross-Modal Shortcuts in Omni-Modal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2609.36798
- **AI 摘要**: 该文章讨论了Omni-modal LLMs在处理跨模态问题时存在的依赖图像而非音频的短视行为，并提出了一种新的诊断方法。
- **原始摘要**: arXiv:2609.36798v2 Announce Type: replace-cross Abstract: Omni-modal large language models (LLMs) are expected to answer a question using the modality it explicitly refers to. However, existing traini...

### 193. Capability-Grounded Agentic Planning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2610.41040
- **AI 摘要**: 文章讨论了Capability-Grounded Agentic Planning（CGAP）模型，该模型通过工具和数据源处理自然语言请求，使用LLM将请求转换为目标，并通过经典规划器解决模型。
- **原始摘要**: arXiv:2610.41040v2 Announce Type: replace-cross Abstract: LLM agents serve natural-language requests through tools, data sources, and other agents, and even simple requests often need several interdep...

### 194. Who Pays for the Knowledge Models Copy? Model Collapse as Lossy Transmission and Rogers' Paradox
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.06022
- **AI 摘要**: 文章讨论了知识模型复制过程中知识流失的问题，涉及文化进化理论和模型坍缩理论。
- **原始摘要**: arXiv:2611.06022v3 Announce Type: replace-cross Abstract: Generative models trained on the output of earlier models lose knowledge across generations, rare knowledge first. The remedies that work all...

### 195. Writeback Freezing: How BF16 Rounding Drives Quantization Rebound in LLM Unlearning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2611.38614
- **AI 摘要**: 该文章讨论了量化过程中的小数点后四舍五入导致的语言模型遗忘现象，提出了一种解决方法。
- **原始摘要**: arXiv:2611.38614v3 Announce Type: replace-cross Abstract: A language model can appear to forget copyrighted or private text, only to reproduce it after four-bit quantization or pruning. We trace this...

### 196. Towards Few-Shot Sign Language Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.18177
- **AI 摘要**: 文章讨论了孤立手语识别中的少样本学习问题，提出了一种高样本数的手语少样本识别方法。
- **原始摘要**: arXiv:2612.18177v2 Announce Type: replace-cross Abstract: Isolated sign language recognition (SLR) typically assumes a fixed gloss vocabulary with sufficient labeled videos for each category. However,...

### 197. Same Function, Different Edits
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.22004
- **AI 摘要**: 文章讨论了语言模型量化过程中权重调整的影响，提出了一种方法来平衡SwiGLU块中的上投影和下投影，以保持更新方向和成本的一致性。
- **原始摘要**: arXiv:2612.22004v2 Announce Type: replace-cross Abstract: SmoothQuant and AWQ rescale the channels of a language model to reduce quantization error, changing its weights while preserving the function...

### 198. SpillKV: Recoverable Forgetting with Bounded Working Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.24831
- **AI 摘要**: 本文讨论了SpillKV模型，该模型通过限定的工作内存来解决遗忘问题，特别是在GPU内存有限的情况下。
- **原始摘要**: arXiv:2612.24831v2 Announce Type: replace-cross Abstract: Modern agents already keep long build logs, repositories, and desktop transcripts in plain text, yet full key-value (KV) caches grow linearly...

### 199. REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.27713
- **AI 摘要**: 本文提出了一种新的异步强化学习方法REINFORCE-K，旨在解决权重滞后和核不匹配导致的稳定性问题。
- **原始摘要**: arXiv:2612.27713v3 Announce Type: replace-cross Abstract: Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a m...

### 200. Coherent but Wrong: Vision-Language Models Take Their Own Word for it
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.29826
- **AI 摘要**: 文章讨论了视觉语言模型在计数和多类型图像问题上的自我一致性问题，涉及模型训练和推理的可靠性。
- **原始摘要**: arXiv:2612.29826v2 Announce Type: replace-cross Abstract: A model's self-consistency is often used as a reliability check that needs no ground truth. We test that check on counting, where it can be ve...

### 201. ParaGen-Bench: A Benchmark for Neural Network Parameter Generation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.31592
- **AI 摘要**: 本文介绍了一个新的基准测试工具ParaGen-Bench，用于评估神经网络参数生成方法。
- **原始摘要**: arXiv:2612.31592v2 Announce Type: replace-cross Abstract: Neural network parameter generation is a paradigm of producing the trained weights of a target network through a learned generator. It has eme...

### 202. Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.34766
- **AI 摘要**: 本文介绍了一种无需位置编码的Transformer模型Temporal Wave Intelligence（TWI），通过使用带有依赖于令牌记忆的衰减复数共振器和基于共振器状态振幅和相位的注意力层来实现。
- **原始摘要**: arXiv:2612.34766v2 Announce Type: replace-cross Abstract: Positional encodings of Transformers either fail beyond the training length or impose one fixed distance penalty on every input. We introduce...

### 203. Homogenization Without Repetition in Verifiable LLM Post-Training
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.34832
- **AI 摘要**: 该文章讨论了如何在大型语言模型中避免重复答案的问题，提出了GroupOT方法来解决这个问题。
- **原始摘要**: arXiv:2612.34832v2 Announce Type: replace-cross Abstract: Homogenization and knowledge collapse persist in large language models even when answers are valid and distinct. When many answers pass the sa...

### 204. Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored benchmark of ChatGPT, Claude and Gemini against a charging-aware planner
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.37917
- **AI 摘要**: 该文章讨论了通用AI助手在规划电动汽车长途旅行方面的表现，通过机械评分的方式对比了ChatGPT、Claude和Gemini的表现，这些助手在消费者应用中使用搜索引擎。文章主要关注AI模型的性能测试。
- **原始摘要**: arXiv:2612.37917v2 Announce Type: replace-cross Abstract: General-purpose AI assistants are increasingly asked to plan electric-vehicle (EV) road trips, where a plausible-looking plan can strand a dri...

### 205. Linear Indexer: Understanding and Accelerating DeepSeek Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.38694
- **AI 摘要**: 本文提出了一种名为Linear Indexer的方法，用于加速DeepSeek模型中的稀疏注意力机制，该方法通过减少查询和键的点积计算，提高了检索性能。
- **原始摘要**: arXiv:2612.38694v2 Announce Type: replace-cross Abstract: DeepSeek's Lightning Indexer scores every query against all visible keys, incurring quadratic prefill cost. In our DeepSeek-V4-Flash profile a...

### 206. Compositional Gender Associations in Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41493
- **AI 摘要**: 文章讨论了语言模型中孤立线索效果不足以预测联合环境下的实际关联问题，提出了M2C方法来分离条件关联和共享的加性效应。
- **原始摘要**: arXiv:2612.41493v1 Announce Type: new Abstract: Gender association audits usually score cues in isolation, although the association expressed by a language model may depend on how cues are combined. W...

### 207. Learned Rhythmic Transport for Compact Persian Poetic Meter Recognition
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41526
- **AI 摘要**: 该文章讨论了用于识别波斯诗歌节奏的GeoMeter模型，该模型在标注数据上取得了高准确率。文章分析了模型的性能和参数规模。
- **原始摘要**: arXiv:2612.41526v1 Announce Type: new Abstract: Recognizing Persian poetic meter from writing requires recovering regularities in syllable weight from a script that leaves many short vowels implicit....

### 208. TAMD: Training-free Token-level Adaptive Max-min Decoding for Multiple Objectives
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41622
- **AI 摘要**: 该文章讨论了TAMD算法，这是一种无需训练的多目标最大最小对齐方法，用于平衡语言模型的多种目标，如帮助性、安全性、情感和任务性能。
- **原始摘要**: arXiv:2612.41622v1 Announce Type: new Abstract: Aligning language models to multiple human preferences is essential for serving diverse user needs, as real-world applications often require balancing o...

### 209. When and Why Gating Helps Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41667
- **AI 摘要**: 文章讨论了注意力机制中的输出门（output gate）和学习的sink logit在Transformer解码器中的比较，指出输出门在参数量上并不比sink logit带来显著优势，但揭示了输出门的一些有用行为。
- **原始摘要**: arXiv:2612.41667v1 Announce Type: new Abstract: In this version of the work, we compare a G1 position output gate against a learned sink logit in decoder-only Transformers. Both mechanisms lower held-...

### 210. Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41789
- **AI 摘要**: 文章讨论了掩码扩散语言模型的并行解码问题，以及如何通过Spectral Geometry来优化质量与速度之间的平衡。
- **原始摘要**: arXiv:2612.41789v1 Announce Type: new Abstract: Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit...

### 211. Will It Flip? Single-Run Detection of Answer Flips in Greedy LLM Inference
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41823
- **AI 摘要**: 文章讨论了大型语言模型在贪婪推理过程中可能出现的答案翻转现象，提出了单次运行翻转检测任务，用于识别在重新运行查询时答案可能改变的情况。
- **原始摘要**: arXiv:2612.41823v1 Announce Type: new Abstract: Repeated greedy inference with a large language model need not return the same answer. Dynamic batching changes the order of non-associative floating-po...

### 212. A language model for eliciting evidence and identifying core concerns in depression counselling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41898
- **AI 摘要**: 文章讨论了一种用于抑郁症咨询的语言模型，该模型能够在对话中适时提供帮助。
- **原始摘要**: arXiv:2612.41898v1 Announce Type: new Abstract: In depression counselling, clients often reveal their difficulties gradually. A language model may select an appropriate reply without recognising that...

### 213. When Debiasing Changes the Answer: Context, Bias, and Culture in Japanese LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41951
- **AI 摘要**: 文章讨论了日本大型语言模型在推理和去偏见处理过程中的表现，分析了上下文、偏见和文化因素对模型答案的影响。
- **原始摘要**: arXiv:2612.41951v1 Announce Type: new Abstract: A lower social-bias score does not necessarily indicate more reliable behavior, especially when a correct answer depends on contextual or culturally gro...

### 214. Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41959
- **AI 摘要**: 本文提出了一种新的方法TELL，用于扩散语言模型的并行解码，通过估计每个令牌的独立置信阈值来提高解码效率。
- **原始摘要**: arXiv:2612.41959v1 Announce Type: new Abstract: Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel. However, th...

### 215. The Generalist Edge: Revisiting Speculative Decoding for Looped Transformers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.41996
- **AI 摘要**: 文章讨论了关于Looped Transformers的预测方法，指出训练好的通用预处理者在推测解码方面是一个强大的基础。
- **原始摘要**: arXiv:2612.41996v1 Announce Type: new Abstract: Looped transformers apply shared layers repeatedly, exposing tentative predictions before the final pass. Loop-aware methods can overlap early drafts or...

### 216. Are Engrams in Large Language Models the Same?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42002
- **AI 摘要**: 文章讨论了大型语言模型中的Engram模块是否在不同模型中扮演相同的角色，以及它们对推理的影响。文章提出了两种解释：模型可能主要依赖共享的Engram组件，或者局部的Engram信息可以覆盖之前的结论。
- **原始摘要**: arXiv:2612.42002v1 Announce Type: new Abstract: Many recent large language models have adopted conditional memory modules similar to DeepSeek's Engram. But do they play the same role across models? Th...

### 217. Ba-Lipi: How Much Do Language Models Lose When Sindhi Is Written in Roman Letters?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42031
- **AI 摘要**: 该文章讨论了使用罗马字母书写 Sindhi 语言的模型性能，发现模型在罗马字母格式下的表现不如 Perso-Arabic 脚本，提出了 Ba-Lipi 作为基准来评估不同规模模型的性能。
- **原始摘要**: arXiv:2612.42031v1 Announce Type: new Abstract: Sindhi is written in a Perso-Arabic script in print and is also typed in Roman letters. We did not find evaluations of language models on the second for...

### 218. SAFE: Selective Abstention and Fusion of Experts with LLM Reranking for Knowledge Graph Completion
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42098
- **AI 摘要**: 文章讨论了SAFE框架，该框架结合了关系适应性的动态融合和选择性微调的重排器，用于知识图谱完成任务。文章提出SAFE框架旨在解决大规模语言模型在重排过程中的问题。
- **原始摘要**: arXiv:2612.42098v1 Announce Type: new Abstract: Knowledge graph completion (KGC) models provide complementary structural and semantic evidence, yet their relative performance varies across datasets, r...

### 219. The Impact of Input Quality and Structure on Factual Accuracy in Neural Data-to-Text Generation from Complex Data
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI模型
- **链接**: https://arxiv.org/abs/2612.42120
- **AI 摘要**: 文章讨论了输入质量与结构对神经数据到文本生成中事实准确性的影响，涉及政治和体育领域的数据。
- **原始摘要**: arXiv:2612.42120v1 Announce Type: new Abstract: Data-to-text generation produces natural language text from structured data, such as tables and event logs, and is used in accuracy-critical domains. Ne...

### 220. Qwen-Image: Crafting with Native Text Rendering
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-image/
- **AI 摘要**: 这是关于Hugging Face发布的新图像基础模型Qwen-Image的摘要，该模型在复杂文本渲染和精确图像编辑方面取得了显著进展。
- **原始摘要**: GITHUB HUGGING FACE MODELSCOPE DEMO DISCORD We are thrilled to release Qwen-Image, a 20B MMDiT image foundation model that achieves significant advances in complex text rendering and precise image edi...

### 221. GSPO: Towards Scalable Reinforcement Learning for Language Models
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/gspo/
- **AI 摘要**: 本文提出了一种新的RL算法GSPO，旨在解决现有RL算法在长训练过程中出现的稳定性问题和模型崩溃问题。
- **原始摘要**: PAPER DISCORD Introduction Reinforcement Learning (RL) has emerged as a pivotal paradigm for scaling language models and enhancing their deep reasoning and problem-solving capabilities. To scale RL, t...

### 222. Qwen-MT: Where Speed Meets Smart Translation
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://qwenlm.github.io/blog/qwen-mt/
- **AI 摘要**: Qwen-MT是Qwen系列模型的最新更新，支持92种语言的翻译，并通过强化学习提高了翻译准确性和语言流畅度。
- **原始摘要**: DEMO API DISCORD Introduction Here we introduce the latest update of Qwen-MT (qwen-mt-turbo) via Qwen API. This update builds upon the powerful Qwen3, leveraging trillions multilingual and translation...

### 223. New Kimi K2 Models & Updated Pricing
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI模型
- **链接**: https://platform.kimi.ai/blog/posts/Kimi_API_Newsletter
- **AI 摘要**: 文章摘要为新Kimi K2模型和更新的价格，这与AI模型相关。

### 224. Tools for building a golden library for all of mathematics
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/tools-for-a-golden-library
- **AI 摘要**: 摘要未提供足够的信息来总结文章内容，但根据标题猜测可能与数学相关工具库有关。

### 225. Migrating our Messages API to Rust
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI模型
- **链接**: https://www.anthropic.com/research/migrating-api-to-rust
- **AI 摘要**: 文章讨论了将Messages API迁移到Rust语言的过程，关键词包括model, GPT, Claude, Llama, training, parameters, fine-tuning

### 226. Introducing Gpt 6 2 Astra Sol
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-31
- **类型**: news
- **优先级**: high
- **分类**: AI模型
- **链接**: https://openai.com/index/introducing-gpt-6-2-astra-sol/
- **AI 摘要**: 文章摘要：Introducing Gpt 6 2 Astra Sol，这似乎是一篇关于新GPT模型的介绍文章。

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
