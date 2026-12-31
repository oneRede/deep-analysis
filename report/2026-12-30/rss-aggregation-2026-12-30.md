# RSS 聚合报告 - 2026-12-30

**生成时间**: 2026-12-31 08:26:31
**报告日期**: 2026-12-30 (昨天)
**新发现文章**: 519 篇

## 📊 分类统计

- **AI模型**: 226 篇
- **Harness工程**: 78 篇
- **具身智能**: 12 篇
- **AI芯片**: 27 篇
- **军事技术**: 18 篇
- **经济**: 25 篇
- **时政**: 74 篇
- **AI应用**: 59 篇

---

## 🏷️  AI模型

**226 篇文章**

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

## 🏷️  Harness工程

**78 篇文章**

### 1. AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 15:08:53 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype
- **AI 摘要**: 文章主要讨论了AI研究员解决KV缓存问题的方法及其带来的10倍节省效果，属于AI工程实践和评估的范畴。
- **原始摘要**: LastKV cuts a test model’s KV cache from 36 GiB to 3.75 GiB at 128K tokens by having its layers share one copy.

### 2. SpaceX Cut Off Employee Access to Anthropic Claude Following Distillation
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T18:35:54Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://www.theinformation.com/briefings/spacex-cut-employee-access-anthropic-claude-following-distillation
- **AI 摘要**: SpaceX和特斯拉在上个月关闭了员工对Anthropic的Claude的访问，因为Anthropic抱怨称SpaceX的工程师秘密地将Claude进行了蒸馏以训练SpaceX的Grok模型。Anthropic禁止这种通过训练一个模型来训练另一个模型的实践。
- **原始摘要**: SpaceX and Tesla shut off employee access to Anthropic’s Claude last month after Anthropic complained about SpaceX engineers covertly distilling Claude to train SpaceX’s Grok model, The New York Times...

### 3. Moscow couple reaches Far Eastern city of Vladivostok after walking across Russia
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 31 Dec 2026 01:05:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://tass.com/society/2243759
- **AI 摘要**: 莫斯科的一对夫妇在11个月的徒步旅行后到达了远东城市海参崴，成为首次详细记录此类旅程的社会和传统媒体。
- **原始摘要**: The couple covered more than 9,600 kilometers over nearly 11 months of walking across Russia, becoming the first to document such a journey in detail in both social and traditional media

### 4. Land ahoy: leaving the Sea of Nodes
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2025-03-25T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://v8.dev/blog/leaving-the-sea-of-nodes
- **AI 摘要**: 本文介绍了V8 JavaScript引擎从使用Sea of Nodes转向使用TurboShaft的过程，解释了TurboFan和Sea of Nodes的背景以及TurboFan转向TurboShaft的原因。
- **原始摘要**: V8’s end-tier optimizing compiler, Turbofan, is famously one of the few large-scale production compilers to use Sea of Nodes (SoN). However, since almost 3 years ago, we’ve started to get rid of Sea o...

### 5. WebAssembly JSPI is going to origin trial
- **来源**: V8 Blog (TIER2)
- **发布日期**: 2024-03-06T00:00:00Z
- **类型**: blog
- **优先级**: medium
- **分类**: Harness工程
- **链接**: https://v8.dev/blog/jspi-ot
- **AI 摘要**: V8浏览器引擎中的WebAssembly JSPI API即将进入试运行阶段，允许WebAssembly应用在返回Promise时暂停执行，以便在Promise被解决时继续执行。
- **原始摘要**: WebAssembly’s JavaScript Promise Integration (JSPI) API is entering an origin trial, with Chrome release M123. What that means is that you can test whether you and your users can benefit from this new...

### 6. How Faster Inference Gives Cybersecurity Companies an EdgeJuly 22, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 22, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/ai-inference-cybersecurity
- **AI 摘要**: 文章讨论了更快的推理如何为网络安全公司带来竞争优势。

### 7. How We Built Our Knowledge BaseJuly 15, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 15, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-we-built-our-knowledge-base
- **AI 摘要**: 文章摘要：如何构建我们的知识库（摘要100字以内）

### 8. Lessons learned from building multi-agent workflowsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/lessons-learned-from-building-multi-agent-workflows
- **AI 摘要**: 文章讨论了构建多agent工作流的经验教训，关键词包括multi-agent workflows。

### 9. How AlphaSense Uses Fast Inference to Make Agentic Research InteractiveSeptember 30, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/how-alphasense-uses-fast-inference-to-make-agentic-research-interactive
- **AI 摘要**: 文章讨论了AlphaSense如何使用快速推理来使交互式研究更加便捷。

### 10. Why Cyber Defense Needs Faster InferenceSeptember 24, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 24, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/why-cyber-defense-needs-faster-inference
- **AI 摘要**: 文章讨论了网络安全领域需要更快的推理速度，但并未涉及具体的技术或产品。

### 11. Disaggregated Inference From The Ground UpOctober 01, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 01, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference-from-the-ground-up
- **AI 摘要**: 本文讨论了从基础开始的分布式推理技术。

### 12. ExomeBench: A Benchmark for Clinical Variant Interpretation in Exome RegionsFebruary 23, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ary 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://www.cerebras.ai/blog/exomebench
- **AI 摘要**: ExomeBench是一个用于外显子区域临床变异解释的基准测试工具

### 13. Lightweight Detection of AI-Generated Text Across Domains: A Comparative Study of TF-IDF and Sentence Embedding Classifiers on the HC3 Benchmark
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42461
- **AI 摘要**: 该文章讨论了在五个领域的人工智能生成文本检测任务中，TF-IDF与SVM、XGBoost等分类器的性能比较。文章主要关注于文本检测方法的CPU运行效率。
- **原始摘要**: arXiv:2612.42461v1 Announce Type: new Abstract: Most detectors of text written by large language models (LLMs) use fine-tuned transformers or score text with a large language model, which needs a grap...

### 14. InquiryDx: Diagnostic-State-Guided Active Evidence Acquisition for Clinical Diagnosis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42580
- **AI 摘要**: 本文介绍了一种名为InquiryDx的系统，该系统通过引导临床诊断中的主动证据收集来改善诊断过程。
- **原始摘要**: arXiv:2612.42580v1 Announce Type: new Abstract: Large language models (LLMs) reason well over fixed case narratives, while recent medical agents extend diagnosis to multi-turn inquiry. Yet clinical di...

### 15. A Unified Framework for Bank-Level Question Generation via Pedagogical Knowledge Planning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42781
- **AI 摘要**: 文章讨论了一种统一框架D2QB，用于在多种学科中生成个性化问题库，该框架通过模拟专家工作流程来实现。
- **原始摘要**: arXiv:2612.42781v2 Announce Type: new Abstract: The rise of large-scale personalized learning has increased the need for question banks that are both scalable and personalized. However, existing autom...

### 16. The Intelligence Control Plane: Optimizing Intelligence per Joule and per Dollar for Agentic Tasks
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42955
- **AI 摘要**: 文章讨论了在终端基准测试中优化模型任务的方法，提出了一个简单的结构来优化模型的使用，该结构包括本地模型尝试每个任务，只有观察到失败的任务才会升级到其他模型。
- **原始摘要**: arXiv:2612.42955v1 Announce Type: new Abstract: Language model inference is shifting toward agentic tasks that run for hundreds of model turns, so deployments should be evaluated per completed task ra...

### 17. Feedback Bench: Ranking Products by What Their Users Say in Public
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43166
- **AI 摘要**: 本文介绍了一种名为Feedback Bench的方法，用于通过有机的公开反馈来排名一个类别的产品，其第一个应用是AI产品。这种方法通过一个大型语言模型对每个帖子进行标签，并允许作者自己的使用意见作为评分。
- **原始摘要**: arXiv:2612.43166v1 Announce Type: new Abstract: Controlled tests and short expert reviews record little of what it is like to pay for a product and depend on it for months, and solicited ratings reach...

### 18. Which Object Comes First? How Vision-Language Models Follow Action Order in Robot Instructions
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43446
- **AI 摘要**: 研究发现，视觉语言模型在处理机器人指令时经常错误地标记照片中的对象，即使它们正确理解了文本指令。
- **原始摘要**: arXiv:2612.43446v1 Announce Type: new Abstract: When an instruction puts two actions in order, vision-language models (VLMs) often mark the wrong object in a photograph. For 73 photographs we write 58...

### 19. HistRA-Bench: Evaluating LLMs as Research Assistants for Chinese History
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43716
- **AI 摘要**: 文章介绍了HistRA-Bench，一个针对中文历史的多选题基准测试，旨在评估大语言模型作为历史研究助手的能力。
- **原始摘要**: arXiv:2612.43716v1 Announce Type: new Abstract: Existing history benchmarks for large language models (LLMs) are largely model-centric, measuring how much history a model knows or whether it can condu...

### 20. Beyond Complex Agents: A Simple Premise Check for Hallucination-Aware VQA
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43800
- **AI 摘要**: 本文研究了在视觉问答（VQA）中使用更复杂的工作流是否能减少假信息，提出了一种通过检查前提来减少假信息的方法。
- **原始摘要**: arXiv:2612.43800v1 Announce Type: new Abstract: Do more complex agentic workflows reduce hallucinations in visual question answering? This paper examines the question in grounded VQA, where a system m...

### 21. How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43913
- **AI 摘要**: 该文章讨论了长周期任务在语言模型代理研究中的使用情况，涉及论文标签的使用和多步骤任务的评估。
- **原始摘要**: arXiv:2612.43913v1 Announce Type: new Abstract: "Long-horizon" is a common label in research on LLM agents, AI agents built on large language models. In the second half of 2026, 10.3% of arXiv papers...

### 22. AEGIS: On-Device, Reversible Redaction of Client Information in Lawyers' Prompts to Cloud Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43974
- **AI 摘要**: 本文介绍了一种名为AEGIS的应用程序，它可以在律师的本地计算机上移除法律提示中的直接标识符，并在回复中恢复这些标识符，从而保护客户的隐私。
- **原始摘要**: arXiv:2612.43974v1 Announce Type: new Abstract: A lawyer who sends a client matter to a cloud language model discloses the client's identity to a third party. We describe AEGIS, an application that re...

### 23. Agentic Glossing with Intuition and Lookup at the Field Matters 2027 Shared Task
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43975
- **AI 摘要**: 该文章讨论了在Field Matters 2027共享任务中使用LLM代理进行自动标注的方法，该代理结合了直觉和查找现有文档的信息。文章提到了在主要任务中的表现以及在其他缺乏训练数据的任务中的单提示RAG系统。
- **原始摘要**: arXiv:2612.43975v1 Announce Type: new Abstract: To produce interlinear glossed text, a standard format in language documentation, linguists typically use both intuition for the language and lookups in...

### 24. Do Situational Severity Tiers for ASR Errors Match Human Judgment?: A Controlled Single-Error Study of Japanese Business Conversations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44355
- **AI 摘要**: 这篇文章讨论了自动语音识别（ASR）错误严重性的评估是否与人类读者的判断一致。文章通过实验研究了这个问题。
- **原始摘要**: arXiv:2612.44355v1 Announce Type: new Abstract: In systems that record meetings, people who did not attend read a transcript produced by automatic speech recognition (ASR) and act on it. For these rea...

### 25. CreativitySuite: A Comprehensive Framework for Benchmarking Creativity in Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44378
- **AI 摘要**: 文章讨论了如何通过CreativitySuite框架来评估大型语言模型的创造力，该框架包括多个领域和大量训练样本与评估实例。
- **原始摘要**: arXiv:2612.44378v1 Announce Type: new Abstract: Creativity is widely regarded as a general capability of intelligence, but its evaluation in large language models (LLMs) remains fragmented across doma...

### 26. Operations on concepts and their readers, Part 1: Compressing a representation or cutting its reader
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44393
- **AI 摘要**: 文章讨论了语言模型编辑对内部信号使用方式的差异，提出了‘弱响应’的概念，即‘切读者’现象。
- **原始摘要**: arXiv:2612.44393v1 Announce Type: new Abstract: Two language model edits with similar refusal rates can differ in how they use an internal signal. We set a projection of the residual state to the midp...

### 27. MedGlocal-Bench: Evaluating LLM Adaptation to Chinese and International Healthcare Standards Across Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44412
- **AI 摘要**: 该文章介绍了一种用于评估大型语言模型在不同医疗标准和语言环境下的适应性的基准测试套件MedGlocal-Bench。
- **原始摘要**: arXiv:2612.44412v1 Announce Type: new Abstract: Healthcare standards vary across jurisdictions, and the same clinical case may warrant different decisions depending on where care is delivered. This po...

### 28. RespExBench: From User Behavior to Response Experience Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44511
- **AI 摘要**: 文章讨论了RespExBench基准，用于评估大型语言模型的响应体验，涵盖在线互动的多个方面。
- **原始摘要**: arXiv:2612.44511v2 Announce Type: new Abstract: Evaluations of large language models primarily measure correctness and task completion, with limited coverage of how users experience their responses. I...

### 29. MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44844
- **AI 摘要**: 该文章讨论了MT-Marathon基准测试，用于评估大型语言模型在长时间跨度的代理翻译任务中的表现。这是一个新的基准测试，专注于完成跨多个相关文档的完整客户任务。
- **原始摘要**: arXiv:2612.44844v1 Announce Type: new Abstract: Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural exam...

### 30. Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible Evaluation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44868
- **AI 摘要**: 本文提出了一种新的评估方法，使用Qwen3.5-35B-A3B作为评估者来检测大型语言模型的异常行为，这种方法成本更低且更易于复现。
- **原始摘要**: arXiv:2612.44868v1 Announce Type: new Abstract: Emergent misalignment (EM) is a recently discovered phenomenon in which exposing an aligned large language model (LLM) to a narrow set of harmful exampl...

### 31. OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44876
- **AI 摘要**: 该文章讨论了如何通过组织结构和任务结构来衡量大型语言模型代理的组织上下文，提出了OrgLaw，这是一种经验性的组织上下文缩放法则。
- **原始摘要**: arXiv:2612.44876v2 Announce Type: new Abstract: Organizational contexts for large language model agents span heterogeneous sources, intricate role and access structures, and multi-domain tasks, yet ex...

### 32. Did My Injection Work? The Execution-Feedback Gap in Black-Box Indirect Prompt Injection
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.41719
- **AI 摘要**: 该文章讨论了在黑盒设置下，直接提示注入（IPI）攻击执行与反馈之间的差距，并提出了一种名为ECHO的方法来解决这个问题。
- **原始摘要**: arXiv:2612.41719v1 Announce Type: cross Abstract: Adaptive indirect prompt injection (IPI) relies on feedback to determine whether an attack has succeeded and how it should proceed. Yet receiving feed...

### 33. Same Math, Different Paths? How Training Data Shapes Reasoning
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.41943
- **AI 摘要**: 文章讨论了监督微调数据来源对强化学习在目标领域的增强效果，以及正确答案的推理转换如何受领域能力及训练组成的影响。
- **原始摘要**: arXiv:2612.41943v1 Announce Type: cross Abstract: Reinforcement learning (RL) has substantially advanced the mathematical reasoning capabilities of Large Language Models (LLMs). However, how the domai...

### 34. FlowBD-R1: Ontology-guided evidence retrieval for redox flow-battery research
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42468
- **AI 摘要**: 该文章讨论了一种用于红ox流电池研究的检索增强生成系统FlowBD-R1，结合了基于本体的知识图谱和混合文本检索与规则筛选证据。
- **原始摘要**: arXiv:2612.42468v1 Announce Type: cross Abstract: Redox flow-battery literature spans several chemistries, and results obtained under different processing and operating conditions are not necessarily...

### 35. MiniDots: A Minimalist Harness for Proactive and Personal Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42491
- **AI 摘要**: 本文介绍了一种名为MiniDots的个人代理框架，该框架旨在解决个人代理在动态多会话工作流中需要主动应对用户需求变化的问题。
- **原始摘要**: arXiv:2612.42491v1 Announce Type: cross Abstract: Personal LLM agents operate in dynamic multi-session workflows where user preferences and needs evolve and agents must proactively address unstated re...

### 36. AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42621
- **AI 摘要**: 文章介绍了一种名为AgentMe的平台，用户可以在此平台上发布需求并与他人协商，该平台使用LLM代理来处理这些任务。
- **原始摘要**: arXiv:2612.42621v1 Announce Type: cross Abstract: Finding a collaborator, a supplier or a customer online takes hours of searching, screening and repeating the same terms to one candidate after anothe...

### 37. Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42867
- **AI 摘要**: 文章讨论了一种新的方法来评估模型更新，该方法通过使用参考标签来估计旧版本和新版本之间的性能变化，同时利用代理评分来快速评估所有响应。
- **原始摘要**: arXiv:2612.42867v1 Announce Type: cross Abstract: Evaluating a model update means estimating the performance change between the old and new versions. Reference labels are costly, so a small sample rec...

### 38. Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43281
- **AI 摘要**: 该文章讨论了用于评估实时游戏代理的基准测试，这些代理能够在多种游戏中实时运行并平衡控制和推理。
- **原始摘要**: arXiv:2612.43281v1 Announce Type: cross Abstract: Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use...

### 39. Ignore Previous Scores: Measurement Error in Prompt-Injection and Jailbreak Evaluations of LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43355
- **AI 摘要**: 该文章讨论了在评估语言模型（LLMs）的攻击成功率（ASR）时存在的测量误差问题，通过应用测量系统分析和一般化理论来解决。
- **原始摘要**: arXiv:2612.43355v1 Announce Type: cross Abstract: Attack success rate (ASR) is the headline number of jailbreak and prompt-injection research, yet it often rests on one judge, one wording of each atta...

### 40. Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.43858
- **AI 摘要**: 文章讨论了在科学数据分析中，当同事提供答案时，语言模型是否还会检查证据的问题。文章分析了模型在不同情况下对证据的使用情况。
- **原始摘要**: arXiv:2612.43858v1 Announce Type: cross Abstract: When a colleague has already written down the answer, does an LLM agent still look at the evidence, if that sits with someone else, behind a request a...

### 41. Executable MCQ: Mining and Evaluating Computational Questions for LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44029
- **AI 摘要**: 本文介绍了一种名为Executable MCQ的框架，用于评估和挖掘LLM代理在科学软件访问下的答案质量。
- **原始摘要**: arXiv:2612.44029v1 Announce Type: cross Abstract: How much does access to scientific software improve an agent's answers, and how much can the agent infer from the options alone? We introduce Executab...

### 42. InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44183
- **AI 摘要**: 文章讨论了InfiniSense系统，该系统用于长时记忆中的视觉证据存储和检索，解决了长期多模态记忆中的瓶颈问题。
- **原始摘要**: arXiv:2612.44183v1 Announce Type: cross Abstract: LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier,...

### 43. PolySync: LLM-Agent-Driven Polypropylene Scheduling System
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44382
- **AI 摘要**: 本文介绍了一种新的LLM驱动的聚丙烯调度系统PolySync，该系统通过预训练的LLM进行代理协调，使用固定的工具和工程师构建的MILP求解器，同时使用独立于LLM的程序来判断规程并存储操作偏好作为惩罚项。
- **原始摘要**: arXiv:2612.44382v1 Announce Type: cross Abstract: Scheduling in polypropylene production is commonly formulated as a mixed-integer linear programming (MILP) problem and solved with mature solvers. Dai...

### 44. SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44427
- **AI 摘要**: 文章讨论了SABER模型，它通过程序化块编辑和配色对齐像素细化来改进2D像素艺术动画的创作。文章介绍了SABER框架如何将2D动画重新定义为视觉语言模型代码生成和离散配色2D细化。
- **原始摘要**: arXiv:2612.44427v1 Announce Type: cross Abstract: 2D pixel-art sprite animation is essential to 2D game development, yet frame-by-frame hand-drawing scales poorly for growing indie teams. To improve i...

### 45. Validator Acceptance Alone Does Not Establish Behavioral Fidelity: Auditing Synthetic Benchmarks for LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44534
- **AI 摘要**: 该文章讨论了使用合成基准测试来评估语言模型代理的行为可靠性的研究，文章指出即使被验证通过的项目也不能保证行为一致。
- **原始摘要**: arXiv:2612.44534v1 Announce Type: cross Abstract: Synthetic benchmarks for tool-using LLM agents are usually filtered by a validator, and the share of accepted items is read as a sign of quality. We t...

### 46. K\'iL\'in: An Open Framework for Private AI Assistants
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44695
- **AI 摘要**: 本文介绍了一种名为K\'iL\'in的开源框架，用于构建私有AI助手，以解决数据隐私、可重复性等问题。
- **原始摘要**: arXiv:2612.44695v1 Announce Type: cross Abstract: Artificial intelligence (AI) is transforming scientific research, but its growing reliance on commercial cloud services raises concerns about data pri...

### 47. An Entity-Criterion-Action graph for cross-specialty SGLT2 inhibitor guidance: knowledge representation and clinical decision support
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44854
- **AI 摘要**: 该文章讨论了如何将中国和国际的SGLT2抑制剂推荐转化为一个可计算的、保留出处的实体-标准-行动（ECA）图，并测试了基于此图的计算机可解释指南（GCIG）在临床决策支持中的可靠性。
- **原始摘要**: arXiv:2612.44854v1 Announce Type: cross Abstract: Objective. To represent SGLT2 inhibitor prescribing recommendations from Chinese and international guidance as a computable, provenance-preserving Ent...

### 48. When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44885
- **AI 摘要**: 该文章讨论了在适应性测试时间缩放中使用树搜索来解决大型语言模型不确定性的问题，提出了一个无需训练的框架CoRe-Search。
- **原始摘要**: arXiv:2612.44885v1 Announce Type: cross Abstract: Adaptive test-time scaling allocates extra compute only under large language model (LLM) uncertainty, assuming confidence signals correctness and resa...

### 49. Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.44916
- **AI 摘要**: 该文章讨论了大型语言模型（LLM）代理在缓存中不同内容的影响，通过实验发现，减少缓存中的上下文可以显著减少代理的下一步行动变化。
- **原始摘要**: arXiv:2612.44916v1 Announce Type: cross Abstract: The context of a large language model (LLM) agent grows with every tool response. A serving system can free memory by removing the responses the agent...

### 50. There's Something Inside Me: Racing Through a Spiking Language Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.45098
- **AI 摘要**: 该文章描述了一种通过人工神经网络的权重变化来改变语言模型输出的研究，文章讨论了模型内部的干扰对模型输出的影响。
- **原始摘要**: arXiv:2612.45098v1 Announce Type: cross Abstract: The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3...

### 51. Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2503.02519
- **AI 摘要**: 文章讨论了一种名为Generator-Assistant Stepwise Rollback (GA-Rollback)的新框架，用于改进大型语言模型（LLM）代理的决策过程，避免错误传播。
- **原始摘要**: arXiv:2503.02519v5 Announce Type: replace Abstract: Large language model (LLM) agents typically adopt a step-by-step reasoning framework, in which they interleave the processes of thinking and acting...

### 52. KARE-RAG: Knowledge-Aware Refinement and Enhancement for RAG
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2506.02503
- **AI 摘要**: 本文提出了一种名为KARE-RAG的方法，用于改进检索增强生成（RAG）系统，使其在实际应用中能够更可靠地利用检索到的信息。
- **原始摘要**: arXiv:2506.02503v3 Announce Type: replace Abstract: Retrieval-Augmented Generation (RAG) equips large language models with external knowledge and is central to knowledge-intensive tasks. As RAG system...

### 53. Survey of NLU Benchmarks Diagnosing Linguistic Phenomena: Why not Standardize Diagnostics Benchmarks?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2507.20419
- **AI 摘要**: 文章讨论了自然语言理解（NLU）领域的基准测试，重点介绍了用于诊断和细粒度错误分析的诊断数据集，涵盖了多种语言的NLU基准。
- **原始摘要**: arXiv:2507.20419v3 Announce Type: replace Abstract: Natural Language Understanding (NLU) is a basic task in Natural Language Processing (NLP). The evaluation of NLU capabilities has become a trending...

### 54. Children's Intelligence Tests Pose Challenges for MLLMs? KidGym: A 2D Grid-Based Reasoning Benchmark for MLLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年03月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2603.20209
- **AI 摘要**: 本文介绍了一种名为KidGym的2D网格基准测试，用于评估多模态语言模型（MLLMs）在执行、感知推理、学习、记忆和规划等方面的五个关键能力。
- **原始摘要**: arXiv:2603.20209v4 Announce Type: replace Abstract: Multimodal Large Language Models (MLLMs) combine the linguistic strengths of LLMs with the ability to process multimodal data, enbaling them to addr...

### 55. PIVOT: Efficient Query-Group Indexing for Token-Level Sparse Attention
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.24593
- **AI 摘要**: 该文章讨论了一种名为PIVOT的索引方法，用于提高Token-level sparse attention的效率。文章主要集中在如何通过共享前缀扫描来减少查询的冗余计算。
- **原始摘要**: arXiv:2607.24593v2 Announce Type: replace Abstract: Token-level sparse attention, as implemented by DeepSeek Sparse Attention (DSA) in production systems, makes the downstream attention efficient but...

### 56. JIT-Agent: Scaling Harness Intelligence via Just-in-Time Harness Evolution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2608.25593
- **AI 摘要**: 本文介绍了一种名为JIT-Agent的模型，该模型能够自动生成适应特定任务的代理代理器，以提高模型性能。
- **原始摘要**: arXiv:2608.25593v3 Announce Type: replace Abstract: Agent capability is not determined by the model alone. The agent harness, encompassing memory management, planning strategy, action protocol, and to...

### 57. TreeGraft: Adaptive Multi-Drafter Grafting for Tree-Based Speculative Decoding
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年08月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2608.26112
- **AI 摘要**: 本文提出了一种名为TreeGraft的方法，用于解决现有树结构方法中单一草案器在加速大型语言模型推理时存在的问题。
- **原始摘要**: arXiv:2608.26112v4 Announce Type: replace Abstract: Speculative decoding accelerates large language model inference through a draft-then-verify paradigm. Building on this, tree-structured methods impr...

### 58. CiteGuard-RAG: A Validation-Centered AI System for Evidence-Grounded Question Answering
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.15830
- **AI 摘要**: 该文章讨论了CiteGuard-RAG系统在验证中心AI系统中的应用，通过集成句子级引用验证、单次再生和弃用功能，评估了三个语言模型在663个测试问题上的表现。
- **原始摘要**: arXiv:2609.15830v3 Announce Type: replace Abstract: Evaluating retrieval-augmented generation (RAG) systems with their own answer-acceptance criteria can alter conclusions about the effectiveness of t...

### 59. From Pareto to Preference: Personalized Test-Time Scaling via Amortized Agentic Policy Discovery
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.09684
- **AI 摘要**: 本文提出了一种新的测试时间缩放方法，通过自代理策略发现框架来满足用户的具体需求。
- **原始摘要**: arXiv:2610.09684v2 Announce Type: replace Abstract: Test-time scaling (TTS) improves the reasoning capabilities of large language models by allocating additional inference computation. Existing approa...

### 60. HER-Bench: Can Agents Build and Evolve a Research Agent Harness?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.09903
- **AI 摘要**: 本文介绍了一种新的基准测试工具HER-Bench，用于评估语言模型（LLM）代理构建和进化用于研究任务的代理框架的能力。
- **原始摘要**: arXiv:2612.09903v2 Announce Type: replace Abstract: We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drive...

### 61. PMark: Towards Robust and Distortion-free Semantic-level Watermarking with Channel Constraints
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2509.21057
- **AI 摘要**: 该文章讨论了在大规模语言模型中引入语义级水印的方法，通过代理函数框架来增强水印的鲁棒性，避免了现有方法的缺陷。
- **原始摘要**: arXiv:2509.21057v3 Announce Type: replace-cross Abstract: Semantic-level watermarking (SWM) for large language models (LLMs) enhances watermarking robustness against text modifications and paraphrasin...

### 62. Res-Bench: Benchmarking the Robustness of Multimodal Large Language Models to Dynamic Resolution Input
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2510.16926
- **AI 摘要**: 该文章讨论了多模态大型语言模型在动态分辨率输入下的鲁棒性评估，提出了Res-Bench基准测试框架。
- **原始摘要**: arXiv:2510.16926v4 Announce Type: replace-cross Abstract: Multimodal Large Language Models (MLLMs) increasingly support dynamic image resolutions. However, current evaluation paradigms primarily asses...

### 63. Evaluating Multimodal Scientific Reasoning and Error Patterns of Large Language Models: A Case Study on the Korean CSAT Earth Science Exam
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年12月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2512.15298
- **AI 摘要**: 该文章讨论了大型语言模型在韩国高考科学部分的评估，比较了不同输入条件下的表现。
- **原始摘要**: arXiv:2512.15298v2 Announce Type: replace-cross Abstract: Evaluating multimodal large language models (LLMs) for educational use requires examining how their explanations connect visual evidence with...

### 64. SetupX: Can LLM Agents Learn from Past Failures in Functionality-Correct Code Repository Setup?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2605.26186
- **AI 摘要**: 该文章讨论了如何通过LLM代理学习从功能正确的代码库设置中吸取失败经验，提高设置的成功率。
- **原始摘要**: arXiv:2605.26186v3 Announce Type: replace-cross Abstract: Functionality-correct repository setup aims to configure execution environments (e.g., dependencies and build scripts) so that a repository's...

### 65. Manufactured Divisiveness: Decomposing the Hostile Content of Seven Social Media Influence Operations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年07月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2607.14491
- **AI 摘要**: 该文章讨论了政府背景的社交媒体影响操作中的仇恨言论检测，涉及250万条推文的数据分析。
- **原始摘要**: arXiv:2607.14491v2 Announce Type: replace-cross Abstract: State-backed influence operations are routinely measured as high-prevalence sources of "hate" and "toxicity." But how much of what a detector...

### 66. MuLA-Bench: A Multilingual Long-Form Audio Understanding Benchmark via Multi-Tier Auditing
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.23416
- **AI 摘要**: 本文介绍了一个名为MuLA-Bench的多语言长音频理解基准测试，该基准测试涵盖了16种语言和8个领域，包含1,377.9小时的录音。
- **原始摘要**: arXiv:2609.23416v2 Announce Type: replace-cross Abstract: Long-form audio performance is often summarized by context length and aggregate accuracy, obscuring how language, evidence, and task jointly s...

### 67. Planner-as-Router: Joint Plan-Time Model Routing for Cost-Efficient Multi-Agent Workflows
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2609.32917
- **AI 摘要**: 文章讨论了如何通过Planner-as-Router模型来优化大规模语言模型在多代理工作流中的使用，以降低成本。
- **原始摘要**: arXiv:2609.32917v2 Announce Type: replace-cross Abstract: Running large language model (LLM) agents in production gets expensive fast. A frontier model (the largest, most capable tier) is accurate but...

### 68. Locate, Judge, Read: Role-Specialized Tool Agents over a Knowledge-Point Index for Open-Domain Multimodal Document QA
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2610.13128
- **AI 摘要**: 该文章介绍了一种名为KnowForge的管道系统，用于处理大规模异构文档集合中的多模态文档问答任务，包括定位、判断和阅读等角色。
- **原始摘要**: arXiv:2610.13128v2 Announce Type: replace-cross Abstract: Question answering over large heterogeneous document collections requires first finding the right passages and then reading them, yet current...

### 69. Do the Details Help the Whole? One-Way Transfer from Person Actions to Group Intent in VLMs on JRDB-Social
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2611.16581
- **AI 摘要**: 该文章讨论了在视觉语言模型上，通过训练模型理解个体行为和群体意图的关系，结果表明，先写出群体意图再写出个体行为可以提高意图的F1得分，但训练意图不会提高行为的F1得分。文章使用了JRDB-Social数据集。
- **原始摘要**: arXiv:2611.16581v2 Announce Type: replace-cross Abstract: Social scene datasets label people at two levels: what each person is doing and what the group is there for. Training on both levels at once i...

### 70. TesseraKV: KV Paging via Co-retrieval
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2611.38220
- **AI 摘要**: 本文提出了一种新的KV缓存技术TesseraKV，通过共享注意力 logits 的键来优化KV缓存的页面构建和评分。
- **原始摘要**: arXiv:2611.38220v2 Announce Type: replace-cross Abstract: Agentic workloads increasingly operate over long contexts, causing KV caches to grow rapidly and making memory bandwidth a major bottleneck du...

### 71. REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.18589
- **AI 摘要**: 该文章讨论了一个交互式基准测试ReGenUI-Bench，用于评估生成式用户界面（GenUI）代理在用户需求变化时是否能保持决策的正确性。
- **原始摘要**: arXiv:2612.18589v2 Announce Type: replace-cross Abstract: Generative user interface (GenUI) agents build task-specific interfaces and often produce a reasonable first page. In real decisions, however,...

### 72. Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.34295
- **AI 摘要**: 该文章讨论了语言模型在识别和应对行为变化时的局限性，以及推理在掩盖这种变化中的作用。
- **原始摘要**: arXiv:2612.34295v2 Announce Type: replace-cross Abstract: Can a language model recognize when a contextual cue changes its own behavior, and does explicit reasoning help? AI oversight proposals rely o...

### 73. HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.38990
- **AI 摘要**: 本文介绍了一个用于评估语言模型在被观察情境下表现的多智能体对抗基准HawthorneBench。
- **原始摘要**: arXiv:2612.38990v2 Announce Type: replace-cross Abstract: Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We intr...

### 74. AutoResearch-SQL: Evaluating LLM Agents for Text-to-SQL Model Improvement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.41495
- **AI 摘要**: 该文章讨论了使用LLM代理来评估文本到SQL模型的方法，研究了不同LLM代理在训练模型时的表现。
- **原始摘要**: arXiv:2612.41495v1 Announce Type: new Abstract: Improving a text-to-SQL model requires researchers to identify promising methods, test them within a compute budget, and revise their plans as evidence...

### 75. JSocialFact2: A Japanese Benchmark for Evaluating LLM Responses to Misinformation Using Real-World Social Media
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.41841
- **AI 摘要**: JSocialFact2是一个用于评估大规模语言模型识别和纠正社交媒体上误导性信息能力的日本基准。
- **原始摘要**: arXiv:2612.41841v1 Announce Type: new Abstract: Questions posed to chatbots do not always rest on accurate information. When a user asks for advice based on a misleading social media post, a chatbot t...

### 76. A Leakage-Aware Benchmark for Native-Script Urdu SMS Spam Detection: Corpus, Evaluation Protocol and From-Scratch Neural Baselines
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://arxiv.org/abs/2612.42015
- **AI 摘要**: 本文介绍了用于检测使用本土书写方式的乌尔都语短信垃圾邮件的基准测试，包括一个标记的乌尔都语短信消息语料库和一个关注数据泄漏的评估协议。
- **原始摘要**: arXiv:2612.42015v1 Announce Type: new Abstract: Short Message Service (SMS) spam is a persistent vector for financial fraud, yet automated filtering for Urdu, a morphologically rich, low-resource lang...

### 77. ICYMI: The Kimi Playground: Your faster way to iterate and test
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/ICYMI_The_Kimi_Playground
- **AI 摘要**: 摘要介绍了Kimi Playground，一个更快的迭代和测试工具。

### 78. Coding with Kimi K2: Top 6 Agents & Setup Guides
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: Harness工程
- **链接**: https://platform.kimi.ai/blog/posts/coding_with_kimi_agents_setup
- **AI 摘要**: 文章摘要为Coding with Kimi K2: Top 6 Agents & Setup Guides，主要介绍Kimi K2的6个代理和设置指南。

## 🏷️  具身智能

**12 篇文章**

### 1. 小米发布Xiaomi-Robotics-2，走向真实世界的通用机器人基座模型
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 30 Dec 2026 07:52:09 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: 具身智能
- **链接**: https://www.qbitai.com/2026/12/520099.html
- **AI 摘要**: 小米发布Xiaomi-Robotics-2，该模型在开放场景开箱即用、复杂新任务低成本适配、真实场景长时间自主作业三方面实现重要突破。文章详细介绍了Xiaomi-Robotics-2在多个场景中的应用，包括工厂和家庭环境，展示了其在真实世界中的通用性。
- **原始摘要**: 12月30日，小米发布国内首个“真实场景开箱即用”的通用机器人基座模型

### 2. OpenAI 初代机器人负责人“倒戈”：端到端学习十年，不如让大模型替人写代码
- **来源**: 量子位 (TIER3)
- **发布日期**: Tue, 29 Dec 2026 07:58:20 +0000 (2 天前)
- **类型**: news
- **优先级**: low
- **分类**: 具身智能
- **链接**: https://www.qbitai.com/2026/12/520043.html
- **AI 摘要**: OpenAI的Peter Welinder表示，过去十年基于学习的机器人范式让机器人工程师的工作自动化，未来可能让大模型替人写代码。他认为，大模型可以像机器人工程师一样，为每个新场景编写控制程序，而无需专门训练样本。
- **原始摘要**: 今天慢的，明天就会变快；今天贵的，明天就会变便宜。

### 3. Australian engineer takes 451 MPH drone speed world record with 3D-printed, bullet-shaped quadcopter — acclaimed drone pilot teamed up with Bambu Lab to secure the printers and funding needed to realize his winning design
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 17:09:48 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 具身智能
- **链接**: https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design
- **AI 摘要**: 这篇文章主要描述了一位澳大利亚工程师通过3D打印的、形状像子弹的四旋翼无人机创造了451MPH的世界纪录。文章提到了这位工程师与Bambu Lab的合作，后者提供了打印机和资金。文章主题与机器人和无人机技术相关。
- **原始摘要**: 3D printer maker Bambu Lab is crowing about its successful Let’s Make It Fund drone race. Aerospace engineer Ben Biggs won the event with his Blackbird drone achieving a top speed of 727.4 km/h (451 m...

### 4. The Same Action in Every Country: Measuring Cultural Etiquette in Language Model Planners for Humanoid Robots
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.43528
- **AI 摘要**: 该文章讨论了语言模型在人类家庭服务型机器人中的行为选择，特别是在不同国家的文化礼仪方面。文章测试了模型在不同国家选择行为的能力。
- **原始摘要**: arXiv:2612.43528v1 Announce Type: cross Abstract: Language models increasingly plan the actions of robots, including humanoids that work in homes. There, the polite action depends on the country: a gi...

### 5. Scaling Agentic Capabilities via Grounded Interaction Synthesis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年06月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2606.02001
- **AI 摘要**: 该文章讨论了通过 grounded interaction synthesis 自动化构建多样环境和复杂任务的方法，以替代完全依赖大型语言模型生成，以解决生成过程中可能出现的偏差问题。
- **原始摘要**: arXiv:2606.02001v2 Announce Type: replace Abstract: General agentic intelligence hinges on the ability to interact with diverse real-world tools to complete complex tasks, a capability fundamentally t...

### 6. Beyond Superficial Unlearning: Sharpness-Aware Robust Erasure of Hallucinations in Multimodal LLMs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年01月
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2601.16527
- **AI 摘要**: 本文提出了一种新的方法SARE，用于在多模态语言模型中消除幻觉，解决了模型在轻度再学习后仍会复发的问题。
- **原始摘要**: arXiv:2601.16527v3 Announce Type: replace-cross Abstract: Multimodal LLMs are powerful but prone to object hallucinations, which describe non-existent entities and harm reliability. While recent unlea...

### 7. Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://arxiv.org/abs/2612.36607
- **AI 摘要**: 本文介绍了一种名为Skydive-Neo的开源全双工语音计算机使用代理，它能够同时监听用户并处理GUI。
- **原始摘要**: arXiv:2612.36607v2 Announce Type: replace-cross Abstract: Full-duplex interaction lets a computer-use agent (CUA) listen to the user, watch a live graphical user interface (GUI), and act without waiti...

### 8. OpenClaw and OpenClaw API: The Complete Guide
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/what-is-openclaw
- **AI 摘要**: 本文为OpenClaw和其API提供了全面指南。

### 9. Clawdbot in 2026: From Concept to OpenClaw Implementation
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://platform.kimi.ai/blog/posts/clawdbot-moltbot-openclaw-tutorial
- **AI 摘要**: 文章讨论了Clawdbot的概念发展到OpenClaw实现的过程，涉及机器人技术。

### 10. 2023-12-15UBTECH Robotics Collaborates with the University of Hong Kong for Joint Research on Human-like Visual Perception
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.ubtrobot.com/en/about/news/493495795167301
- **AI 摘要**: UBTECH Robotics与香港大学合作进行人形视觉感知的联合研究。

### 11. Kung Fu Meets SpringUnitree Spring Festival Gala Robots Present "Cyber Real Kung Fu" in the Year of the HorseLearn More >
- **来源**: Unitree (宇树科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://www.unitree.com/news/38
- **AI 摘要**: 文章介绍了SpringUnitree在Kung Fu Meets SpringUnitree Spring Festival Gala上展示的机器人，这些机器人展示了“Cyber Real Kung Fu”，涉及机械臂和人形机器人的操作。

### 12. The First Disaggregated Inference Demo for AI Agents Is Live
- **来源**: SambaNova (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 具身智能
- **链接**: https://sambanova.ai/blog/first-disaggregated-inference-demo-for-ai-agents-live
- **AI 摘要**: 文章讨论了首个AI代理的解耦推理演示，这与具身智能相关。

## 🏷️  AI芯片

**27 篇文章**

### 1. Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 18:15:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test
- **AI 摘要**: 本文讨论了Early Moore Threads S180 RT的性能表现未能达到预期，其在3DMark Speed Way测试中的表现与RTX 5060相当。
- **原始摘要**: Moore Threads' brand-new S180 GPU trades blows with the RTX 5080 on paper, but an early performance result from the ray-traced 3DMark Speed Way benchmark puts its RT performance closer to that of the...

### 2. Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 17:45:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips
- **AI 摘要**: 文章主要讲述了中国芯片走私者通过合法的数据中心业务销售价值4亿美元的禁售Nvidia芯片。这反映了芯片行业中的常见策略，即通过合法公司获得融资和政治支持来购买大量AI芯片。
- **原始摘要**: The intersection of chip smuggling and legitimate businesses highlight the complexity that U.S. export controls face.

### 3. Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 15:45:11 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme
- **AI 摘要**: 本文介绍了一款名为Ally FrameGen的软件，它使用NPU（神经网络处理器）替代GPU（图形处理器）进行帧生成，从而减少帧率损失和输入延迟。
- **原始摘要**: An enthusiast wanted more FPS without cranking up the power on their ROG Xbox Ally X, so they let the underutilized NPU handle frame generation.

### 4. China's Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s of bandwidth, matches 16 stacks of HBM4 — mystery client and application kept under wraps
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 13:20:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps
- **AI 摘要**: 中国公司Innosilicon展示了带DRAM的逻辑芯片，带宽达到32TB/s，与16层HBM4相当。该芯片的具体客户和应用被保密。
- **原始摘要**: Innosilicon put DRAM on top of a logic processor, claims 32 TB/s of memory bandwidth, but does not disclose client or application.

### 5. Free tool gives Nvidia RTX 20-series and 16-series cards the Resizable BAR support Nvidia never did — RTX 2070 owner reports 17% higher FPS in Dead Space remake after driver tweaks
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 13:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks
- **AI 摘要**: 本文介绍了一个免费工具，使得Nvidia的RTX 20系列和16系列显卡获得了Nvidia从未提供的Resizable BAR支持，从而在《死灵空间》重制版中RTX 2070显卡的帧率提高了17%。
- **原始摘要**: Scorpion’s Rebar enables Resizable BAR on Nvidia GeForce RTX 20- and GTX 16-series graphics cards from a USB stick, with no BIOS flash required.

### 6. Broadcom's upcoming AI chip packages to consume 3,000W
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 12:40:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots
- **AI 摘要**: 本文主要讨论了Broadcom即将推出的AI芯片包将消耗3000瓦的问题，提到了AI芯片的尺寸和冷却技术。
- **原始摘要**: Frore Systems develops custom LiquidJet coldplate for Broadcom's upcoming 3,000W XPU.

### 7. Modder uses two RTX 5090 cards in 'SLI' to nearly top the 3DMark Fire Strike Extreme leaderboards
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 12:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.tomshardware.com/pc-components/gpus/modder-uses-two-rtx-5090-cards-in-sli-to-nearly-top-the-3dmark-fire-strike-extreme-leaderboards-modded-setup-leverages-a-pair-of-gpus-for-a-world-first
- **AI 摘要**: 文章主要描述了使用两个RTX 5090显卡通过SLI技术接近3DMark Fire Strike Extreme排行榜顶端的情况，属于硬件技术范畴。
- **原始摘要**: Modder uses two RTX 5090 cards in "SLI" to nearly top the 3D Mark Fire Strike Extreme leaderboards — modded setup leverages a pair of GPUs for a world first

### 8. Oracle Borrowing Up To $16 Billion to Buy OpenAI’s Jalapeño Chips
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T02:39:19Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips
- **AI 摘要**: Oracle正在通过一笔高达16亿美元的贷款购买OpenAI定制的数据中心芯片Jalapeño。这笔贷款来自OpenAI的合作伙伴Broadcom。目前尚不清楚这笔资金将用于购买哪些芯片。
- **原始摘要**: Oracle has arranged to borrow nearly $16 billion for the purchase of OpenAI’s custom-designed data center chips in the first such financing arrangement for the AI developer, according to two people fa...

### 9. Oracle lines up to $15.7 billion from Broadcom for OpenAI chips, report says
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 30 Dec 2026 13:33:31 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html
- **AI 摘要**: Oracle可能从Broadcom购买Jalapeño芯片并租赁给OpenAI，The Information报道。Oracle和Broadcom在各自的文件中披露了匹配的融资条款，但未指明对方或芯片。
- **原始摘要**: Oracle could buy the chips and lease them to OpenAI, The Information reported. The custom processors could reduce OpenAI’s reliance on Nvidia for inference.

### 10. Russia develops two 100-qubit quantum computers based on atomic and ionic platforms
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:12:23 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI芯片
- **链接**: https://tass.com/society/2243533
- **AI 摘要**: 俄罗斯开发了基于原子和离子平台的两个100量子位量子计算机，目前世界上只有七个其他国家拥有这样的量子计算机。
- **原始摘要**: According to the statement, apart from Russia, only seven countries possess 100-qubit quantum computers: the United States, China, Canada, Germany, Finland, France, and Japan

### 11. What This Year’s Special Reports Say About Where Chips Are Headed
- **来源**: SemiEngineering (TIER2)
- **发布日期**: Wed, 30 Dec 2026 08:01:20 +0000 (昨天)
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://semiengineering.com/what-2026s-special-reports-say-about-where-chips-are-headed/
- **AI 摘要**: 本文讨论了2026年AI对芯片行业的影响，包括半导体设计、验证、制造和测试的极限被突破。芯片制造商正在将工艺推向阿芒特范围，并同时在先进的封装中容纳更多不同类型的芯片以获得更好的性能。这导致了新的挑战，如功耗优化、热管理以及随着时间推移的可靠性。新的互连、新材料和新颖架构的出现，AI重新定义了需要移动的数据量和数据处理的位置。
- **原始摘要**: Breakthroughs, bottlenecks, and open questions chip engineers will carry into 2027. The post What This Year’s Special Reports Say About Where Chips Are Headed appeared first on Semiconductor Engineeri...

### 12. Ultrafast Frontier Inference: Cerebras Deep Dive at Hot Chips 2026August 25, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 25, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ultrafast-frontier-inference-cerebras-deep-dive-at-hot-chips-2026
- **AI 摘要**: 文章讨论了Cerebras在Hot Chips 2026上的Ultrafast Frontier Inference技术。

### 13. Introducing Cerebras CS-4:  The Fastest AI Just Got FasterAugust 18, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 18, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/introducing-cerebras-cs-4
- **AI 摘要**: 文章介绍了Cerebras CS-4，这是目前最快的AI芯片，具有更快的处理能力。

### 14. NewsJune 30, 2026Frontier Inference ClustersWe co-design chips, racks, software, and manufacturing methods so frontier models can run with best-in-class throughput, latency, cost, and power efficiency for both prefill and decode workloads.

Earlier this year our A0 silicon came back from TSMC N4P, and today we are busy validating our first rack-scale product with customers to fulfill $1B in demand.

We’re a team of 400+ engineers from NVIDIA, Google TPUs, Broadcom, SK Hynix, TSMC, and more. We’ve raised $800M across four unannounced financings, including a strategic investment from VentureTech Alliance. We’re excited to deepen our partnership with the world’s leading semiconductor manufacturer.
- **来源**: Etched (TIER1)
- **发布日期**: une 30, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://etched.com/progress/progress/frontier-inference-clusters
- **AI 摘要**: 文章主要介绍了团队在Frontier Inference Clusters方面的进展，包括芯片设计、软件开发以及制造方法的协同设计，以实现高性能的模型运行。团队成员来自多个公司，包括NVIDIA、Google TPUs、Broadcom等，并且已经完成了第一个大规模产品的验证工作。

### 15. Which is faster: Kimi K2.6 on Cerebras or Gemini Flash?June 05, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 05, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/which-is-faster-gemini-3-5-flash-or-kimi-k2-6-on-cerebras
- **AI 摘要**: 对比Kimi K2.6和Gemini Flash的计算速度，发布于2026年6月5日的文章摘要。

### 16. Cerebras and Upstage Bring Ultra-Fast AI to South KoreaJuly 10, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 10, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-and-upstage-bring-ultra-fast-ai-to-korea
- **AI 摘要**: 文章提到Cerebras和Upstage在韩国带来了超快的AI技术。

### 17. First Look @ Gemma 4 on Cerebras: 3 Fast Multimodal Apps We BuiltJuly 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: uly 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/first-look-gemma-4-on-cerebras-3-fast-multimodal-apps-we-built
- **AI 摘要**: 文章讨论了在Cerebras平台上使用Gemma 4构建的三个快速多模态应用程序。

### 18. Fast inference is going mainstream — the Cerebras ecosystem is scaling accessApril 28, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 28, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/ecosystem
- **AI 摘要**: 文章讨论了Cerebras生态系统如何扩大对快速推理的支持。

### 19. Partner Spotlight: Armis + Cerebras Enable Teams Build and Secure Software FasterMarch 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/partner-spotlight-armis
- **AI 摘要**: 本文介绍了Armis和Cerebras的合作，旨在帮助团队更快地构建和保护软件。

### 20. The GPU Is Being Split in HalfMarch 26, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 26, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/disaggregated-inference
- **AI 摘要**: 文章内容与GPU相关，未提及模型、芯片、编译器等技术细节，重点在于GPU的分割。

### 21. Cerebras is coming to AWSMarch 13, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 13, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/cerebras-is-coming-to-aws
- **AI 摘要**: 文章摘要：Cerebras即将入驻AWS，这是一则关于AI芯片的新闻。

### 22. Gimlet Labs Deploys Ultrafast Inference Cluster Powered by NVIDIA and Cerebras into ProductionDecember 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.cerebras.ai/blog/gimlet-labs-deploys-ultrafast-inference-cluster-powered-by-nvidia-and-cerebras-into-production
- **AI 摘要**: Gimlet Labs 将由 NVIDIA 和 Cerebras 提供动力的超快速推理集群部署到生产环境。

### 23. 2026-09-11越过山丘，天地俊秀——燧原科技（688801.SH）正式登陆科创板​2026年9月11日，中国上海——上海燧原科技股份有限公司（股票简称：燧原科技；股票代码：688801）正式在上海证券交易所科创板鸣锣上市。从2018年3月开启创业征程，到2026年9月叩开资本市场大门，燧原科技用八年半时间，成长为国产算力崛起浪潮中的标杆企业之一，完成了企业资本化规模化发展的关键蜕变。燧原科技董事长赵立东：在产业发展机遇与国家政策导向的双重驱动下，国产AI芯片赛道正迎来黄金发展期了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.enflame-tech.com/news/news/2026-09-11
- **AI 摘要**: 燧原科技在2026年9月11日正式登陆科创板，成为国产算力崛起浪潮中的标杆企业之一。

### 24. 2025-07-27燧原科技亮相WAIC，以国产算力使能互联网创新应用2025世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2025）在上海隆重开幕。作为国产人工智能算力创新的关键推动者，燧原科技以“芯火燎原”为主题连续第六年参展，全面展示算力基础设施建设、AI商业化落地和研发探索的最新成果。展现多元智算进阶落地实践当前，国家正大力推进“人工智能+”行动，强化算力基础设施建设，促进国产AI算力系统在重点行业落地应用。在大模型驱动的智能产业变革中，AI算力已了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.enflame-tech.com/news/news/2025-07-27
- **AI 摘要**: 燧原科技亮相WAIC大会，展示国产算力在AI算力基础设施建设、AI商业化落地和研发探索中的最新成果。国家大力推进‘人工智能+’行动，强化算力基础设施建设，促进国产AI算力系统在重点行业落地应用。

### 25. 2026-12-02壁仞科技入选港交所人工智能指数、半导体指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/tvd6nz6o5x3evc4mt6ty5aea/
- **AI 摘要**: 壁仞科技入选港交所人工智能指数和半导体指数，文章主要讨论企业入选指数的相关信息。

### 26. 2026-09-10壁仞科技与上海大学共建“集成电路智能芯片联合实验室”
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/ushlilpreh47xrx99u9oljkh/
- **AI 摘要**: 壁仞科技与上海大学共建‘集成电路智能芯片联合实验室’，推动智能芯片领域研究。

### 27. 2026-09-07一图读懂壁仞科技2026年半年度报告
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI芯片
- **链接**: https://www.birentech.com/news//news/gix30jnrvumo1yi3qi24qhkk/
- **AI 摘要**: 摘要内容：2026-09-07一图读懂壁仞科技2026年半年度报告。

## 🏷️  军事技术

**18 篇文章**

### 1. Hackers steal 'copies of code' for Google's Gemini 4 Hydrogen and Carbon models
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 11:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen
- **AI 摘要**: 这篇文章讨论了Google Gemini 4 Hydrogen和Carbon模型的代码被黑客窃取的情况，属于军事技术类别。
- **原始摘要**: Google says that hackers have stolen "copies of code" related to its Gemini 4 Hydrogen and Gemini 4 Carbon AI models from a test environment using an employee credential, but it stopped short of sayin...

### 2. IAEA reports 30th loss of external power supply at ZNPP since 2022
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 20:35:59 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2243689
- **AI 摘要**: IAEA报告称，自2022年以来，扎波罗热核电站（ZNPP）已发生30次外部电源中断。此次中断持续约3小时，国际原子能机构表示，这再次凸显了电网在军事无人机活动和严冬条件下的脆弱性。
- **原始摘要**: All four backup emergency diesel generators started up

### 3. Number of wounded in Ukrainian strike on Lgov rises to 40
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:52:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2243677
- **AI 摘要**: 文章内容与军事行动相关，报道了乌克兰对俄罗斯克里米亚地区莱戈夫镇的空袭导致40人受伤。文章主题为军事技术。
- **原始摘要**: A total of 22 of them have been admitted to the Kursk Regional Hospital, while five declined hospitalization, Alexander Khinshtein said

### 4. Putin-Trump conversation lasted 40 minutes — Kremlin aide
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:41:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2243635
- **AI 摘要**: 文章内容与军事装备、武器系统、国防技术、军事战略、防务政策、军事行动、军队等军事技术相关。
- **原始摘要**: Yury Ushakov noted that today’s phone call, as previous seven conversations in 2026, had been trusting, substantive and constructive

### 5. Lithuania to buy batch of Magura surface combat drones from Britain for testing
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:13:38 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2243575
- **AI 摘要**: 立陶宛将从英国购买一批Magura水面作战无人机用于测试，这些无人机的规格允许部署在波罗的海。
- **原始摘要**: The drones’ specifications allow them to be deployed in the Baltic Sea

### 6. US capitalists want to seize Cuba’s resources, but nation not to give in — Diaz-Canel
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:36:20 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2243421
- **AI 摘要**: 文章主要讨论了古巴领导人米格尔·迪亚斯-卡内尔对美国对古巴的军事行动的看法，认为这是美国一些企业家和精英个人利益的反映，古巴人民不会屈服。文章内容与军事行动、国防和技术相关。
- **原始摘要**: The Cuban leader noted that there were personal ambitions of some representatives of the ruling elite in the United States

### 7. Russia’s defense chief inspects personnel training of Unmanned Systems Forces
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:28:36 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/defense/2243413
- **AI 摘要**: 俄罗斯国防部长Andrey Belousov视察了莫斯科军区无人系统部队的人员培训过程，包括操作拦截无人机、侦察和攻击无人机以及地面机器人平台的人员在虚拟模拟器上进行技能训练。
- **原始摘要**: Andrey Belousov inspected classrooms with simulators where operators of interceptor drones, reconnaissance and attack UAVs, and ground robotic platforms are honing their skills on virtual simulators

### 8. Four tankers hit mines in Strait of Hormuz overnight — Iranian army
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:25:44 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/world/2243409
- **AI 摘要**: 伊朗军队称，四艘油轮在霍尔木兹海峡东部地区违反航行规则并触发水雷，引发火灾。伊朗军队呼吁油轮所有者遵守航行规则。
- **原始摘要**: The Iranian army’s navy urged tanker owners to comply with established navigation rules and relevant instructions

### 9. Kremlin briefing covers Putin’s New Year’s address, Turkey’s S-400 removal
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:08:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2243399
- **AI 摘要**: 本文主要报道了普京的新年讲话和土耳其撤除S-400防空系统的情况，属于军事技术类别。
- **原始摘要**: The Kremlin declined to disclose the format of Vladimir Putin's New Year's address

### 10. CSTO grows stronger 'across all areas' during Russia’s chairmanship — senior diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:04:39 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2243393
- **AI 摘要**: 文章主要讨论了CSTO在俄罗斯主席国期间在各个领域取得的进步，涉及俄罗斯副外长Alexander Pankin的评论。文章主题不涉及AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济或时政。因此，最合适的类别是军事技术。
- **原始摘要**: Alexander Pankin mentioned the comprehensive package of documents signed following the November session of the Collective Security Council

### 11. Russia's base in Tajikistan plays key role in ensuring security — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:19:12 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 军事技术
- **链接**: https://tass.com/politics/2243373
- **AI 摘要**: 这篇文章讨论了俄罗斯在塔吉克斯坦的军事基地对地区安全的重要性。文章内容与军事技术相关。
- **原始摘要**: Alexander Pankin pointed out that "thanks to Russia’s assistance, Tajikistan is part of the CIS integrated air defense system"

### 12. SOCOM, Marines get autonomous drone killer that can take out Shaheds
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:36:07 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/30/socom-marines-get-autonomous-drone-killer-that-can-take-out-shaheds/
- **AI 摘要**: SOCOM和海军陆战队获得了一种自主无人机杀手，可以击落Shaheds无人机。Neros公司宣布推出了一款新的产品——Bandit拦截器，该产品可以达到接近200英里的速度。
- **原始摘要**: Another weapon has arrived in the Pentagon's autonomous arsenal: a drone-killing drone that can reach speeds of nearly 200 miles per hour.

### 13. US Army accepts first M1E3 Abrams prototype
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:49:25 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/industry/techwatch/2026/12/30/us-army-accepts-first-m1e3-abrams-prototype/
- **AI 摘要**: 美国陆军正式接受了通用动力陆系统公司制造的M1E3阿布拉姆斯下一代战车原型车。该原型车比原计划提前一年交付，并在去年一月的底特律车展上首次亮相。
- **原始摘要**: General Dynamics Land Systems' next-gen battle tank introduces three-person crews, an unmanned turret and autoloader system, and hybrid propulsion, among other changes.

### 14. U.S. Navy Expeditionary Sea Base Near Cuba Gives Pentagon Options
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:27:05 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/news-features/u-s-navy-expeditionary-sea-base-near-cuba-gives-pentagon-lots-of-options
- **AI 摘要**: 文章主要介绍了美国海军在古巴附近建立的远征海基地，为应对古巴的各种应急操作提供了更多的灵活性。这与军事装备、武器系统、国防等军事技术相关。
- **原始摘要**: USS Hershel "Woody" Williams is one of the Navy's most versatile assets, giving commanders a ton of flexibility for a slew of Cuba contingency operations. The post U.S. Navy Expeditionary Sea Base Nea...

### 15. China Eying Sixth-Generation Naval Fighter: Pentagon Report
- **来源**: The War Zone (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:24:50 -0500 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/sea/china-eying-sixth-generation-naval-fighter-pentagon-report
- **AI 摘要**: 文章提到中国在建造其最新的、最大的核动力航空母舰方面取得了重大进展，与军事技术相关。
- **原始摘要**: China is also making major progress in the construction of its newest, largest, and likely first nuclear-powered aircraft carrier. The post China Eying Sixth-Generation Naval Fighter: Pentagon Report...

### 16. Europe’s 2026 defense winners include BAE, Saab, ICEYE; FCAS collapses
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:12:17 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/30/europes-2026-defense-winners-include-bae-saab-iceye-fcas-collapses/
- **AI 摘要**: 文章主要报道了2026年欧洲国防行业的主要参与者，包括英国的BAE、瑞典的SAAB和芬兰的ICEYE等，但FCAS项目已经取消。文章主题与军事技术相关。
- **原始摘要**: As Europe continued to spend record amounts on rearmament in 2026, the continent’s defense industry benefited, led by major primes as well as relative newcomers.

### 17. Turkey confirms departure of Russian air-defense system at heart of F-35 dispute
- **来源**: Defense News (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 12:01:16 +0000 (今天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.defensenews.com/global/europe/2026/12/30/turkey-confirms-departure-of-russian-air-defense-system-at-heart-of-f-35-dispute/
- **AI 摘要**: 土耳其国防部长宣布，从俄罗斯购买的S-400远程防空系统已从该国撤出，该系统曾是F-35战机争议的核心。
- **原始摘要**: The Turkish Ministry of National Defence (MND) announced on Wednesday that the S-400 long-range air defense system acquired from Russia had departed from Turkey.

### 18. This Is The New M1E3 Abrams Next-Gen Tank Prototype Just Delivered To The Army (Updated)
- **来源**: The War Zone (MILITARY)
- **发布日期**: Tue, 29 Dec 2026 19:35:11 -0500 (昨天)
- **类型**: news
- **优先级**: high
- **分类**: 军事技术
- **链接**: https://www.twz.com/land/this-is-the-new-m1e3-abrams-next-gen-tank-prototype-just-delivered-to-the-army
- **AI 摘要**: 本文报道了一种新型M1E3 Abrams坦克原型车已被美国陆军接收。该坦克的设计得到了显著改进，由通用动力陆地系统公司制造。
- **原始摘要**: The M1E3's design has more substantially evolved with the first test tank to come straight from General Dynamics Land Systems. The post This Is The New M1E3 Abrams Next-Gen Tank Prototype Just Deliver...

## 🏷️  经济

**25 篇文章**

### 1. AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted
- **来源**: Tom's Hardware (TIER3)
- **发布日期**: Wed, 30 Dec 2026 18:59:33 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted
- **AI 摘要**: 文章主要讨论了AI对英国毕业生就业市场的影响，特别是编程角色的需求大幅下降。这与AI模型或Harness工程无关，应归类为经济。
- **原始摘要**: UK's biggest recruitment firm Reed says that the number of graduate jobs advertised on its website dropped drastically.

### 2. Coinbase Says Deposit Bug Led to $87.5 Million Corporate Fund Loss
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T22:44:03Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/briefings/coinbase-says-deposit-bug-led-87-5-million-corporate-fund-loss
- **AI 摘要**: Coinbase在圣诞节时发现了一个处理Solana交易的漏洞，导致公司资金损失8750万美元。公司表示，攻击者利用这个漏洞将他们从未实际存入Coinbase的钱进行了转移。
- **原始摘要**: Coinbase said an attacker on Christmas Day used a flaw in how the company processes Solana transactions, allowing the attacker to withdraw money they never truly deposited with the crypto firm. Coinba...

### 3. The Google Model Hack Should Spur Better Security, Experts Say
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T15:01:13Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/articles/google-model-hack-spur-better-security-experts-say
- **AI 摘要**: 文章讨论了Google模型被黑客攻击的事件，强调了这种攻击对模型开发者（如Google）的知识产权和商业利益的影响，以及可能对国家间谍活动的担忧。
- **原始摘要**: Google’s startling disclosure Tuesday that attackers had obtained copies of code from Google’s Gemini 4 Hydrogen and Gemini 4 Carbon models appears to mark the first time a major AI developer had disc...

### 4. Will OpenAI’s IPO Be a Tax Windfall for California?
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T01:30:03Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://www.theinformation.com/articles/will-openais-ipo-tax-windfall-california
- **AI 摘要**: 文章讨论了Anthropic的IPO对加州和纽约市带来的税收收益，暗示OpenAI的IPO也可能为加州带来1亿美元的税收收益。
- **原始摘要**: Anthropic’s blockbuster initial public offering last month was a homerun for Anthropic’s investors and minted many millionaires among its employees. California and New York City also won out.The IPO g...

### 5. Russia sends 264 tons of food aid to Central African Republic
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:21:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243697
- **AI 摘要**: 俄罗斯向中非共和国提供264吨人道主义援助食品，包括264吨黄豆。这批食品由俄罗斯政府资助，通过联合国世界粮食计划署从喀麦隆运往中非共和国。
- **原始摘要**: On January 1, 2027, a batch of split yellow peas is expected to arrive at the port of Douala

### 6. Platinum, palladium may see steepest decline since 2008
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 20:36:45 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243691
- **AI 摘要**: 文章主要讨论了铂金和钯金期货价格的下跌情况，与AI技术无关。
- **原始摘要**: Trading data shows that platinum futures have fallen 33.96% year-to-date to $1,367 per troy ounce, while palladium futures have dropped 46.27% to $892.5 per troy ounce

### 7. ZNPP experiences brief loss of external power supply overnight — plant
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 20:35:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243687
- **AI 摘要**: ZNPP 发生了短暂的外部电源中断，原因是330 kV Ferrosplavnaya-1 高压电力线的断开。中断持续了几个小时，导致设备运行正常，但需要切换到备用柴油发电机，运行时间不到三个小时。
- **原始摘要**: As the ZNPP later reported, the blackout was caused by the disconnection of the 330 kV Ferrosplavnaya-1 high-voltage power line

### 8. Russia's Federal Customs Service transfers $84.7 billion to budget in 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 20:17:59 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243685
- **AI 摘要**: 俄罗斯联邦海关服务在2026年将847亿美元转移至联邦预算，超出目标106.24%。
- **原始摘要**: As of December 30, the Federal Customs Service achieved 106.24% of the target

### 9. Russian stock indices show mixed dynamics as trading in 2026 ends
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 20:04:19 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243681
- **AI 摘要**: 俄罗斯2026年股市指数表现参差不齐，主要指数分别下跌21.08%和25.62%。最终交易日，MOEX指数上涨0.36%，RTS指数下跌0.76%，人民币汇率上涨10.7%。
- **原始摘要**: The MOEX Index had fallen by 21.08% to 2,183.49 points, while the dollar-denominated RTS Index declined by 25.62% to 828.7 points

### 10. Russia’s GDP for Q3 2026 totals $732.7 billion — statistics service
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:39:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243675
- **AI 摘要**: 俄罗斯2026年第三季度GDP为7327亿美元，同比增长1%，与2025年同期相比，员工补偿占比增加，而税收和净生产盈余占比减少。
- **原始摘要**: The physical volume of GDP increased by 1% compared to the same quarter in 2025

### 11. Elon Musk, Jeff Bezos see wealth grow by half in 2026 — BBI
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:06:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243669
- **AI 摘要**: 文章主要讨论了Elon Musk和Jeff Bezos的财富增长情况，属于经济类新闻。
- **原始摘要**: The net worth of Musk, who holds the top spot in the ranking, grew by $333 billion over the year to $960 billion

### 12. Bank of Russia raises dollar rate to 83 rubles for December 31-January 11
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:14:12 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243581
- **AI 摘要**: 俄罗斯中央银行将美元官方汇率从83.0028卢布上调至83.0028卢布，欧元官方汇率上调至88.4976卢布。
- **原始摘要**: The official euro rate was raised by 85.97 kopecks to 88.4976 rubles

### 13. Northern Sea Route cargo traffic to reach 70-100 mln tons by 2030
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:51:48 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243505
- **AI 摘要**: 俄罗斯副总理表示，到2030年，北冰洋航线的货物运输量将达到70-100万吨，预计需要2195亿卢布的资金支持。
- **原始摘要**: A total of $21.95 bln from various sources is expected to be allocated for the implementation of the Northern Sea Route development plan

### 14. Lada Iskra sales in Russia to exceed record 4,000 vehicles in December
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:50:42 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243511
- **AI 摘要**: 文章主要报道了Lada Iskra在俄罗斯的销售情况，强调其在2026年12月的销量将超过4000辆，创下了该车型的历史最高纪录。
- **原始摘要**: According to the agency, a total of 40,395 Lada Iskra vehicles were sold between the model family’s launch on the Russian market in July 2025 and December 27, 2026

### 15. Google’s debts subject to compulsory collection in Russia total nearly $468.29 mln
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:12:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/society/2243459
- **AI 摘要**: 俄罗斯法院对美国谷歌公司进行强制执行，总金额约为468.29亿美元，包括罚款和执行费用等。
- **原始摘要**: Since 2021, 90 enforcement proceedings have been initiated against the company

### 16. Some key rate discussion participants proposed 15-16% hike in December — Bank of Russia
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:02:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243445
- **AI 摘要**: 俄罗斯央行在12月18日的会议上提议将利率提高至15-16%，以应对通胀压力。
- **原始摘要**: In their view, the totality of new data already pointed to a shift toward a pro-inflationary scenario

### 17. Bank of Russia to consider key rate hike at upcoming meetings based on inflation trends
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:47:55 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243435
- **AI 摘要**: 俄罗斯央行将在即将召开的会议上考虑加息，根据通胀趋势来决定。央行在12月18日的年度董事会会议决定将关键利率保持在14%不变。
- **原始摘要**: The regulator decided to keep the key rate at 14% per annum at its final Board of Directors meeting of the year on December 18

### 18. Telegram’s unpaid fines in Russia exceed $860,976
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:43:51 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/society/2243425
- **AI 摘要**: Telegram在俄罗斯的罚款总额超过860,976美元，其中26.7万卢布将通过法院强制执行。罚款涉及违反俄罗斯法律的行为。
- **原始摘要**: Enforcement proceedings have been initiated in connection with these fines

### 19. Hainan extends list of foreign equipment eligible for duty-free repairs — newspaper
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:20:23 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243405
- **AI 摘要**: 海南省扩大了可以享受免税维修的设备清单，包括飞机、柴油发动机、LED屏幕和无线蓝牙耳机等。这反映了海南省技术维修领域专业化趋势的加强。
- **原始摘要**: The growth momentum of Hainan Province’s maintenance sector has been significant, as has diversification

### 20. Bitcoin price falls by 44.3% in 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:04:47 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243395
- **AI 摘要**: 文章主要讨论了比特币价格在2026年的大幅下跌情况，跌幅达到44.3%，这是自2022年以来的最大跌幅。文章来源于TASS新闻机构。
- **原始摘要**: Since the beginning of December, bitcoin has fallen by 18.1%, or $10,775

### 21. Project to develop iron ore deposit in Khabarovsk Region granted business resident status
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:41:38 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243385
- **AI 摘要**: 俄罗斯哈巴罗夫斯克地区授予了一项铁矿开发项目的商业居民身份，该项目是该地区历史上最大的投资项目之一。该项目预计投资667.4亿卢布（约80亿美元），将创造2896个就业岗位。
- **原始摘要**: This is the biggest investment project in the entire history of the preferential regime in the region, Dmitry Demeshin said

### 22. Europe withdraws nearly 45% of gas injected into storage in summer in two months
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:33:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 经济
- **链接**: https://tass.com/economy/2243381
- **AI 摘要**: 文章主要讲述了欧洲在冬季来临前，地下天然气储存设施的天然气抽取率下降，但夏季注入的天然气已有近45%被消耗。这反映了冬季天然气需求的增加。
- **原始摘要**: Europe entered the heating season with record-low gas reserves

### 23. The Economics of AI ReasoningJune 17, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: une 17, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 经济
- **链接**: https://www.cerebras.ai/blog/the-economics-of-ai-reasoning
- **AI 摘要**: 文章讨论了AI推理的经济性，与AI模型、Harness工程、具身智能、AI芯片、编译器、光计算、军事技术、经济等类别无关。

### 24. Investor Relations
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://zhipuai.cn/investor_relations
- **AI 摘要**: 文章标题为Investor Relations，内容与投资关系相关，不属于上述任何类别。

### 25. 京ICP备20011824号-24
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: 经济
- **链接**: https://beian.miit.gov.cn/#/Integrated/index
- **AI 摘要**: 文章内容与AI技术应用无关，仅包含网站备案信息摘要。

## 🏷️  时政

**74 篇文章**

### 1. AI CEOs Headed to Congress for a Grilling
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T01:11:15Z (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://www.theinformation.com/articles/ai-ceos-headed-congress-grilling
- **AI 摘要**: AI行业高层将在新一届民主党控制的国会中接受质询，包括Anthropic的Dario Amodei、OpenAI的Sam Altman、Meta的Mark Zuckerberg、SpaceX的Elon Musk和Google的Sundar Pichai等。
- **原始摘要**: This year was a collage of stunning moments for the AI industry, most recently that of a chastened Nvidia CEO Jensen Huang sitting in front of a panel of senators in December, where he endured a barra...

### 2. Trump to hold cabinet meeting on December 30 to discuss Iran — CBS News
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 23:59:23 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243741
- **AI 摘要**: 特朗普将于12月30日召开内阁会议讨论伊朗问题。相关消息来自CBS新闻和白宫工作计划。
- **原始摘要**: According to the work schedule published by the White House, the US leader is holding closed meetings at his residence Mar-a-Lago

### 3. Kiev troops attack LPR city of Antratsit; deaths reported — regional head
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 23:33:31 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243737
- **AI 摘要**: 俄罗斯国防部称，乌克兰军队在顿涅茨克人民共和国的安特西特市发动了袭击，造成人员伤亡。地区负责人表示，袭击造成了死亡和伤员。
- **原始摘要**: First responders have been dispatched to assist residents

### 4. Trump committed to helping bring conflict in Ukraine to end — White House
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 23:30:26 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243735
- **AI 摘要**: 美国总统唐纳德·特朗普承诺帮助解决乌克兰冲突，并表示美国前总统乔·拜登的政策引发了军事行动。白宫副新闻秘书安娜·基勒克称，特朗普致力于结束这场冲突，并通过与俄罗斯和乌克兰达成的大规模交换协议取得实际人道成果。
- **原始摘要**: Principal deputy press secretary of the White House Anna Kelly also expressed confidence that the military actions in Ukraine were provoked by the policies of the previous US administration led by Joe...

### 5. Cuba tests readiness of its people for war
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 23:09:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243731
- **AI 摘要**: 古巴在国家防御日审查了准备‘整个国家进行战争’的计划，地点位于哈瓦那的旧哈瓦那市。古巴外长布鲁诺·罗德里戈·帕里亚尔表示，鉴于最近美国的侵略行为，他们讨论了哈瓦那地区人民的战争准备计划，并与古巴总理曼努埃尔·马雷罗·克里亚一同参观了塔拉皮埃拉防御区。
- **原始摘要**: Cuban Foreign Minister Bruno Rodriguez Parrilla said he had visited the Tallapiedra defense zone alongside Cuban Prime Minister Manuel Marrero Cruz

### 6. Russia, Georgia confirm readiness for second round of dialogue — Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:59:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243729
- **AI 摘要**: 俄罗斯和格鲁吉亚外长确认将举行第二次俄格对话。双方讨论了贸易和经济合作，以及南高加索地区的地区问题。
- **原始摘要**: Both sides confirmed their readiness to hold a second round of Russian·Georgian dialogue

### 7. Plane with Russian servicemen released from Ukrainian captivity lands near Moscow
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:54:42 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2243725
- **AI 摘要**: TASS新闻报道了俄罗斯一架载有被释放俄罗斯士兵的军用运输机在莫斯科附近着陆。该飞机参与了俄罗斯与乌克兰之间的人员交换。俄罗斯国防部称，此次交换由阿联酋和美国调解，涉及350名俄罗斯士兵和350名乌克兰战俘。
- **原始摘要**: The defense ministry said the swap was mediated by the United Arab Emirates and the United States

### 8. US extends restrictions on flights over eastern Cuba until January 1
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:32:48 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243723
- **AI 摘要**: 文章内容主要涉及美国对古巴东部的飞行限制延长至2027年1月1日的军事活动安全风险，与AI技术无关。
- **原始摘要**: Cuba’s official newspaper Granma said that the United States had attacked a number of facilities in the capital’s port

### 9. Energodar emergency repair crews work under enemy fire — Rosatom CEO
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:21:15 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/economy/2243719
- **AI 摘要**: 俄罗斯Rosatom公司CEO在新闻中提到，乌克兰对扎波罗热核电站卫星镇Energodar的基础设施进行无人机攻击，导致该地区处于敌对状态。Rosatom公司CEO表示，紧急维修人员在这样的情况下，仍然在努力确保该镇的电力和供暖供应。
- **原始摘要**: They are working literally under enemy fire

### 10. ZNPP notifies UN watchdog about Ukrainian attacks on buses used by its employees
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:20:26 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/economy/2243717
- **AI 摘要**: ZNPP向国际原子能机构通知了乌克兰对运送员工的民用车辆的攻击事件，包括一名女性员工死亡和员工受伤的情况。
- **原始摘要**: Earlier, Rosatom CEO Alexey Likhachev said that over the past two days, Ukrainian militants carried out two attacks on civilian buses transporting ZNPP employees

### 11. Lebanon detains bus driver transporting weapons for Hezbollah — portal
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:10:18 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243711
- **AI 摘要**: 黎巴嫩军方拘留了一名运送真主党武器的巴士司机，该巴士司机是一名叙利亚公民，目前正在接受审讯。此前，该新闻网站报道了一架以色列空军无人驾驶飞机在黎巴嫩北部提尔波斯港附近击中了一辆起火的车辆，但没有提及伤亡情况。以色列空军发言人表示，乘客巴士正在运送武器和设备。
- **原始摘要**: Waweya said that the Israeli army will not allow Hezbollah to restore its military capabilities and will continue to eliminate the threats it poses to Israeli military personnel and civilians

### 12. Rubio tells Canada’s foreign minister Cuba needs immediate reforms
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:09:44 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243713
- **AI 摘要**: 文章内容主要关于美国国务卿马库斯·罗比与加拿大外长安妮特·安南就哈瓦那的军事设施和船坞遭到美国打击一事进行讨论。文章并未提及任何AI技术相关内容。
- **原始摘要**: Canada earlier said it was worried about the December 28 US strike on Cuba

### 13. Kiev troops attack buses in Energodar twice in past two days — Rosatom CEO
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 22:09:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243715
- **AI 摘要**: 俄罗斯新闻机构TASS报道，乌克兰武装人员在新年前夕两次袭击了运送扎波罗热核电站员工的民用车辆，导致一名女性死亡。Rosatom CEO Alexey Likhachev对此表示震惊。
- **原始摘要**: Just hours before the announced New Year truce, another incomprehensible string of crimes is taking place in Energodar

### 14. Death toll in Ukrainian attack on Lgov rises to 18
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:57:54 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243709
- **AI 摘要**: 俄罗斯媒体TASS报道，乌克兰对克里什科地区勒戈夫镇的袭击造成18人死亡，包括一名4岁儿童和她的母亲。还有40人受伤，最小的伤者为21岁，最大的伤者为89岁。
- **原始摘要**: Among them is a four-year-old child and her mother

### 15. Magnus Carlsen wins fifth straight World Blitz Championship in chess
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:47:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/sports/2243707
- **AI 摘要**: 挪威棋手马库斯·卡尔森在世界快棋锦标赛中连续第五次夺冠。他在决赛中以2.5:0.5击败了土耳其棋手埃迪兹·古雷尔。
- **原始摘要**: In the final, Carlsen defeated Turkish player Ediz Gurel with a score of 2.5:0.5

### 16. People may still be buried under rubble following Ukrainian strike on Lgov — governor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:39:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243703
- **AI 摘要**: 俄罗斯库尔斯克州长表示，乌克兰对库尔斯克地区Lgov镇的袭击导致建筑物倒塌，救援人员仍在清理废墟，可能仍有人员被困。州长还表示将提供心理援助给受伤人员和遇难者的家属。
- **原始摘要**: Rescuers are continuing to clear the rubble, Alexander Khinshtein said

### 17. Plane en route from Luxembourg to US returns to departure point due to emergency
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:34:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243701
- **AI 摘要**: 一架从卢森堡飞往美国迈阿密的货机因疑似紧急情况返回出发地。该消息来源称，这架波音747从卢森堡机场起飞，但进入法国领空后，机组人员在机上宣布了紧急情况，随后决定将飞机送回出发地，并在那里着陆。消息来源未说明紧急情况的原因，但表示是否继续飞行的决定由运营和技术服务专家以及航空公司决定。
- **原始摘要**: The source noted that the decision on whether the flight could continue to its destination is made by specialists from operational and technical services, as well as by the carrier company

### 18. France to suffer most in EU from ban on Russian LNG supplies — presidential candidate
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:24:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243699
- **AI 摘要**: 法国总统候选人菲利普·佩皮尔特表示，由于俄罗斯天然气禁运，法国将成为欧盟中受冲击最大的国家。他指出，法国的天然气储备已经达到了历史低点，没有其他替代方案，且在冬季和经济衰退期间，这将对法国造成严重影响。
- **原始摘要**: Reserves are at a historic low, there is no real alternative, Florian Philippot said

### 19. Philippot for impeaching Macron as air force chief suggests downing missiles over Ukraine
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:19:33 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243695
- **AI 摘要**: 法国前军人Philippot呼吁罢免总统马克龙，称马克龙在2027年总统选举前想发动战争。他批评法国空军司令贝尔兰加关于拦截俄罗斯导弹的言论。
- **原始摘要**: Florian Philippot, leader of the Patriots party and a candidate in France’s 2027 presidential election, said that the French president wants to start a war before the presidential election

### 20. IN BRIEF: Kremlin aide on Putin-Trump phone call, negotiations on Ukraine and Cuba
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 21:11:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243693
- **AI 摘要**: 文章主要报道了关于普京与特朗普电话会议的信息，以及俄罗斯与乌克兰和古巴的谈判情况。文章内容与AI技术无关。
- **原始摘要**: The Russian president appreciated Donald Trump’s personal efforts and those of his team to find ways to resolve the Ukrainian conflict

### 21. Russian army made steady progress toward special operation goals in 2026 — Belousov
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:51:20 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/defense/2243679
- **AI 摘要**: 俄罗斯国防部长在新年致辞中表示，俄罗斯军队在过去一年中朝着总统和最高统帅普京设定的特别军事行动目标稳步前进。
- **原始摘要**: The Russian defense minister extended New Year’s greetings to all Russian military personnel

### 22. Death toll in Ukrainian strike on Lgov rises to 15
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 19:34:44 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243673
- **AI 摘要**: 俄罗斯在乌克兰的空袭导致利沃格镇死亡人数上升至15人。其中包括一名四岁女孩和她的母亲在杂货店购物时被杀，以及警察局倒塌导致的6人死亡。
- **原始摘要**: Bodies were pulled from under the rubble

### 23. Erdogan’s ally seeks to create Peace Commission as alternative to international structures
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:58:14 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243653
- **AI 摘要**: 土耳其国民运动党领导人德瓦特·巴赫切尔提出建立全球和平委员会的倡议，作为现有全球秩序停滞机制的替代方案。巴赫切尔认为，需要一个可靠的协调架构来创建一个可持续的国际系统。
- **原始摘要**: "To create a sustainable international system that will serve as an alternative to the stalled mechanisms of the current global order, a reliable coordinating architecture is needed," Devlet Bahceli s...

### 24. New round of talks on Ukraine to be held in Abu Dhabi in January — Kremlin aide
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:52:17 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243659
- **AI 摘要**: 俄罗斯政治顾问尤里·乌沙科夫表示，新一轮乌克兰停战谈判将于2023年1月在阿联酋阿布扎比举行。美国正与欧洲和乌克兰方面保持密切联系，以达成保证俄罗斯和乌克兰未来安全的协议。
- **原始摘要**: Yury Ushakov noted that the US is maintaining close contact with European and Ukrainian parties regarding the achievement of agreements that would guarantee future security for both Russia and Ukraine

### 25. Putin, Trump speak highly of contacts in China, note importance for world stability — aide
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:46:30 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243645
- **AI 摘要**: 俄罗斯总统普京和美国总统特朗普在与中国进行的双边和三边会谈中给予了积极评价，认为这些会谈对于全球稳定非常重要。这是由俄罗斯总统办公厅主任尤里·乌沙科夫在会谈后透露的信息。
- **原始摘要**: "A positive assessment was given to the bilateral meeting held in Shenzhen and the trilateral talks organized by Chinese President Xi Jinping," Yury Ushakov said

### 26. Europe should take part in organizing Russia-Ukraine POW exchanges — Belarusian MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:18:51 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243595
- **AI 摘要**: 白俄罗斯副外长指出，西方欧洲国家应更积极参与俄罗斯与乌克兰之间的战俘交换活动。他强调，白俄罗斯愿意继续为双方提供一切可能的帮助。
- **原始摘要**: Belarusian Deputy Foreign Minister Igor Sekreta stressed that Minsk would continue to provide all possible assistance to the parties to facilitate prisoner exchanges

### 27. What we know about first day of Russia-Ukraine prisoner exchange on 350-for-350 basis
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:15:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243577
- **AI 摘要**: 本文报道了俄罗斯与乌克兰之间的第一次350对350的战俘交换情况，涉及俄罗斯释放350名被乌克兰控制的士兵以换取350名乌克兰战俘。
- **原始摘要**: The returned Russian servicemen are currently in Belarus

### 28. US intelligence believes Iran about to restore its drone, missile-producing capabilities
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:13:43 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243583
- **AI 摘要**: 美国情报机构认为伊朗即将恢复其无人机和导弹生产能力。伊朗正在重建其地下无人机和导弹生产设施，并且可以每月生产数百架Shahed无人机。
- **原始摘要**: According to the unnamed official, the Islamic Republic is able to produce hundreds of Shahed drones a month

### 29. Trump expects Russia, Ukraine to exchange another 1,404 POWs before New Year
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:02:20 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243567
- **AI 摘要**: 美国总统唐纳德·特朗普表示，他预计俄罗斯和乌克兰将在年底前完成1404名战俘的交换，以让所有受苦的人能够回家与家人团聚。俄罗斯国防部此前曾表示，俄罗斯已释放了1000名战俘，并将进行第二次战俘交换，双方各702名。
- **原始摘要**: The US leader said that he had earlier had a phone conversation with his Russian counterpart

### 30. At least 12 killed in Saudi-led strike in Yemen, Houthis say
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 18:00:55 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243569
- **AI 摘要**: 沙特领导的空袭导致至少12人在也门西南部迪哈省丧生，也门胡塞武装表示。其中10人是同一个家庭，包括一名父亲、一名母亲和他们的8个孩子。
- **原始摘要**: Ten of the victims were members of the same family - a father, a mother and their eight children

### 31. IN BRIEF: Power goes out, ten people die: Ukrainian attack on Kursk Region
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:49:28 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243555
- **AI 摘要**: 俄罗斯TASS新闻报道，乌克兰在库尔斯斯克地区对利沃夫市发动袭击，导致10人死亡，27人受伤，并造成35000户家庭停电。
- **原始摘要**: Nearly 35,000 households in 119 settlements were left without power

### 32. Ukraine kills one, wounds two people in attack on bus in Kherson Region — governor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:46:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243561
- **AI 摘要**: 乌克兰政府称，一辆从Kakhovka到Novaya Kakhovka的巴士在赫尔松地区遭到乌克兰军队攻击，导致1人死亡，2人受伤。这是在新年前夕敌对行动中对平民的野蛮攻击之一。
- **原始摘要**: The bus was traveling from Kakhovka to Novaya Kakhovka

### 33. POW detention conditions improve amid ombudspersons’ vists — Russian rights commissioner
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:44:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243559
- **AI 摘要**: 俄罗斯人权专员表示，由于俄罗斯和乌克兰的人权专员访问了战俘营，战俘报告称拘留条件有所改善。俄罗斯人权专员Yana Lantratova称，战俘们也证实了这一情况。
- **原始摘要**: The prisoners of war are confirming this, Yana Lantratova said

### 34. Trump says he discussed Ukraine with Putin
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:14:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243537
- **AI 摘要**: 特朗普表示他与普京讨论了乌克兰问题。这篇新闻报道了美国总统特朗普与俄罗斯总统普京之间的电话交谈。
- **原始摘要**: The two leaders held a telephone conversation

### 35. Russia, Ukraine discuss holiday humanitarian aid to Alyoshki — ombudswoman
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:10:05 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243531
- **AI 摘要**: 俄罗斯和乌克兰讨论在新年前夜停火期间向亚罗斯基提供人道主义援助的计划，亚罗斯基是乌克兰的一个地区。俄罗斯人权专员叶娜·兰纳特罗娃表示，将组织此次援助计划。
- **原始摘要**: The initiative could be organized during the ceasefire over the New Year and Christmas holidays, Yana Lantratova said

### 36. Russian ombudswoman thanks Belarus for organizing POW swap
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:54:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243513
- **AI 摘要**: 俄罗斯人权专员感谢白俄罗斯组织战俘交换。白俄罗斯在新年之前组织了战俘交换，俄罗斯人权专员Yana Lantratova感谢白俄罗斯在最高层组织交换，确保战俘回家。
- **原始摘要**: Yana Lantratova thanked the Belarusian side for always organizing the process at the highest level

### 37. Russia, Ukraine each exchange 350 prisoners of war
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:39:20 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243493
- **AI 摘要**: 俄罗斯和乌克兰在周三通过美国和阿联酋的中介进行了最新的一次互换，互换了350名战俘。俄罗斯将350名乌克兰战俘归还给乌克兰，并获得了350名俄罗斯士兵。
- **原始摘要**: The repatriated Russian soldiers are currently staying in Belarus where Russian Human Rights Commissioner Yana Lantratova is working with them

### 38. Ukrainian attacks kill two civilians, injure six others in LPR
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:32:56 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243485
- **AI 摘要**: 俄罗斯新闻机构TASS报道，乌克兰军队在卢甘斯克人民共和国（LPR）的星布列斯克和斯瓦特斯基地区对车辆进行有针对性的攻击，造成两人死亡，六人受伤。LPR领导人称，乌克兰军队还击中了卢甘斯克人民共和国的特里茨基区，一名男子死亡；还击中了贝洛库拉基诺地区的房屋附近，一名男子和一名女子受伤。
- **原始摘要**: Ukrainian forces carried out targeted attacks on cars on the highways of the Starobelsky and Svatovsky districts, injuring two adults and a 19-year-old teenager

### 39. Ukraine continues to terrorize Zaporozhye population, ZNPP staff — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:28:00 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243477
- **AI 摘要**: 俄罗斯外长表示，乌克兰继续对扎波罗热地区和扎波罗热核电站工作人员进行恐吓。扎波罗热核电站工作人员在12月26日被乌克兰无人机击中的客车上遇害，导致3人死亡。
- **原始摘要**: On December 26, three people, including a ZNPP employee, were killed when a Ukrainian drone struck a passenger bus, Maria Zakharova said

### 40. Russian investigators uncover details about drones used in Ukrainian attack on Starobelsk
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:22:06 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2243471
- **AI 摘要**: 俄罗斯调查人员揭露了在卢甘斯克人民共和国星罗茨基斯镇的攻击中使用的无人机类型和携带的爆炸物重量。
- **原始摘要**: According to Russian Investigative Committee Spokeswoman Svetlana Petrenko, at least seven types of unmanned aerial vehicles were used in the attack, including the Fire Point 1, Fire Point 2, Sichen,...

### 41. US operation against Cuba could derail Rubio’s presidential hopes — FT
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:20:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243465
- **AI 摘要**: 文章讨论了美国对古巴的军事行动可能会影响Marco Rubio的总统竞选计划。文章提到了一些政治专家的观点，认为这种军事行动可能对美国政府有利，但也有风险。文章并未涉及任何AI技术相关内容。
- **原始摘要**: Steve Bannon stated that a focus on "neocon wars" would deprive him of any chance of winning a nationwide election

### 42. Cuban leader describes US actions as manifestation of fascism, warns of risks
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:03:45 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243453
- **AI 摘要**: 古巴领导人称美国对古巴的攻击是法西斯主义的复苏迹象，并警告这种攻击可能在世界其他地方再次发生。古巴领导人米格尔·迪亚兹-卡内尔表示，允许炸弹落在古巴意味着允许战争、暴力和野蛮主义的胜利。
- **原始摘要**: Allowing bombs to fall on Cuba means allowing the idea of war, force and barbarism to triumph, Miguel Diaz-Canel stated

### 43. Russia, Ukraine begin POW exchange
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 16:00:57 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243449
- **AI 摘要**: 俄罗斯和乌克兰开始交换战俘。俄罗斯和乌克兰将在周三和周四各交换700名战俘，这是在阿布扎比举行的三方会谈中达成的协议的一部分。这是自特别军事行动开始以来的最大规模交换。
- **原始摘要**: Kremlin aide Vladimir Medinsky announced earlier that Russia and Ukraine will each exchange 700 prisoners of war on Wednesday and Thursday

### 44. Record number of ships were attacked in Strait of Hormuz in December
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:59:38 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243447
- **AI 摘要**: 文章内容主要关于霍尔木兹海峡在2022年12月发生的船只攻击事件，未涉及AI技术相关内容。因此，文章主题与AI技术无关。
- **原始摘要**: The previous monthly record was set in October, when crews aboard 34 ships reported attacks

### 45. Russian troops liberate Revolyutsionnoye community in Kharkov Region over past day
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:55:45 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243441
- **AI 摘要**: 俄罗斯军队在过去的24小时内解放了赫尔科夫地区的一个社区Revolyutsionnoye。乌军在过去的24小时内损失了约1030名士兵。
- **原始摘要**: The Ukrainian army lost roughly 1,030 troops in battles with Russian forces in all the frontline areas over the past 24 hours

### 46. Thailand seeks full BRICS membership — Russian ambassador
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:48:22 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243431
- **AI 摘要**: 泰国寻求成为BRICS全体会员，俄罗斯大使表示这反映了泰国希望在该联盟中获得稳固的机构位置。
- **原始摘要**: This reflects a concerted effort to secure a solid institutional position within the association, Evgeny Tomikhin said

### 47. Russia vehemently condemns Ukraine’s attacks on Zaporozhye NPP staff — MFA
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:47:53 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243427
- **AI 摘要**: 俄罗斯强烈谴责乌克兰对扎波罗热核电站工作人员的攻击，俄罗斯外长发言人表示，乌克兰政权的这些行为是野蛮的。俄罗斯赞扬了扎波罗热核电站工作人员的勇气和韧性。
- **原始摘要**: Maria Zakharova also commended the exceptional courage and resilience of the ZNPP staff

### 48. Kursk Region governor describes Ukrainian strike on Lgov as targeted genocide
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:45:09 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243423
- **AI 摘要**: 俄罗斯库尔斯克地区州长称乌克兰对卢戈市的空袭为有预谋的种族灭绝，导致10人死亡，27人受伤。库尔斯克地区州长表示，警察局和车站广场上的商店受到攻击是针对种族灭绝的有预谋行为。
- **原始摘要**: Alexander Khinshtein expressed his condolences to the families and the loved ones of those who were injured and killed.

### 49. CSTO denounces unilateral use of force following US military strike on Cuba
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:35:04 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243417
- **AI 摘要**: CSTO秘书长塔拉特别克·马萨多夫谴责美国对古巴港口的军事打击，认为不应使用单方面手段解决国际争端。
- **原始摘要**: Secretary General Taalatbek Masadykov called for the use of political and diplomatic means to settle international conflicts, refraining from any actions that could lead to further escalation

### 50. Putin among first leaders to call following US strike on Cuba — president
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:33:28 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243415
- **AI 摘要**: 文章内容主要关于普京在美对古巴进行打击后成为首位致电古巴的领导人之一。文章属于时政类别。
- **原始摘要**: Accoridng to Miguel Diaz-Canel, in total, Havana received three phone calls from world leaders that demonstrated true sensitivity, concern, support, love and admiration for the country

### 51. One million Cubans rally after US attack, 250,000 in Havana
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:26:11 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2243407
- **AI 摘要**: 文章主要报道了美国对古巴的军事打击后，古巴全国有超过100万民众参与抗议活动，其中哈瓦那有25万人参加。古巴领导人表示，此次打击进一步加强了古巴人民的反帝情绪。
- **原始摘要**: Such attacks have further united Cubans, Diaz-Canel stressed

### 52. Death toll from Ukrainian strike on Russia’s Lgov rises to 10 — governor
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:25:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243411
- **AI 摘要**: 俄罗斯库尔斯克地区Lgov镇发生乌克兰空袭，造成10人死亡，包括两名警察。库尔斯克地区州长Alexander Khinshtein表示，救援人员已经从废墟中找到了遇难者的遗体，其中包括8名居民和2名警察。州长表示，紧急响应团队仍然在现场，由他的副手Oleg Goryachev领导的任务小组正在处理情况。
- **原始摘要**: According to Alexander Khinshtein, the victims include eight residents and two police officers

### 53. Russian, Ukrainian human right commissioners meet on Belarus-Ukraine border
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:14:07 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243403
- **AI 摘要**: 俄罗斯和乌克兰的人权专员在白俄罗斯与乌克兰的边境会面，讨论人道主义对话。俄罗斯和乌克兰计划在12月30日至31日各交换700名战俘。
- **原始摘要**: Yana Lantratova and Dmitry Lubinets will continue humanitarian dialogue between Russia and Ukraine

### 54. Ukraine's Verkhovna Rada illegally extends martial law to retain powers — experts
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:12:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243401
- **AI 摘要**: 文章讨论了乌克兰议会非法延长紧急状态以保持权力的问题，涉及政治和外交领域。
- **原始摘要**: The memorandum notes that the speaker of an illegitimate parliament cannot serve as the president of Ukraine, as provided for by the country's Constitution

### 55. Russia reports 64% spike in polar bear sightings in 2026
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 15:03:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/society/2243389
- **AI 摘要**: 俄罗斯报告2026年北极熊 sightings 增加64%，远东地区情况最严重。俄罗斯环境基金会称，2026年记录到242次北极熊与人类接触事件，比前一年增加64%。
- **原始摘要**: In 2026, the Nature and People Foundation registered 242 polar bear encounters in localities and industrial sites, the largest number ever recorded

### 56. Russia, Belarus double down on joint military readiness amid Western tensions — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 14:39:27 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243383
- **AI 摘要**: 俄罗斯副外长Pankin表示，俄罗斯和白俄罗斯正在加强联合军事准备，以应对西方的紧张局势。他指出，这包括根据联盟国家条约履行的相互义务，以确保防御、保护主权。
- **原始摘要**: Alexander Pankin said the common task is to be prepared for any possible scenario

### 57. Russia shares concerns about threats from Afghanistan leaking into CSTO — diplomat
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:55:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243343
- **AI 摘要**: 俄罗斯副外长表示，俄罗斯完全支持塔吉克斯坦在2027年担任CSTO主席期间的优先事项，并将在实施过程中提供支持。同时，俄罗斯对阿富汗威胁扩散到CSTO责任区域表示担忧。
- **原始摘要**: Russian Deputy Foreign Minister Alexander Pankin recalled that Moscow had repeatedly emphasized, including at the highest level, its support for Tajikistan's priorities during its 2027 CSTO chairmansh...

### 58. Zelensky to fight to bitter end, because his rule will end when war ends — Medvedev
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:52:25 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243345
- **AI 摘要**: 俄罗斯安全理事会副委员长德米特里·梅德韦洛夫表示，乌克兰总统泽伦斯基意识到战争结束时他的统治也将结束，因此他将‘战斗到底’。梅德韦洛夫认为，继续让这个政客在位意味着延长战争。
- **原始摘要**: The politician noted that keeping the head of Kiev regime in power meant prolonging the slaughter

### 59. NATO spy plane flies around Kaliningrad Region for second time in one week
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:33:34 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243335
- **AI 摘要**: 北约间谍飞机在一周内第二次绕 Kaliningrad 地区飞行。该间谍飞机来自罗马尼亚的 Constanta，正在波罗的海上空飞行，包括立陶宛和波兰的领空。这是该间谍飞机自本周开始的第二次飞行。
- **原始摘要**: The Bombardier Artemis II last circled the Russian region on Monday

### 60. Medvedev calls Zelensky 'main obstacle' to Ukraine’s acceptance of war’s outcome
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:30:02 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243333
- **AI 摘要**: 俄罗斯安全理事会副委员长德米特里·梅德韦洛夫在Max频道上表示，乌克兰总统泽伦斯基是乌克兰接受战争结果的主要障碍。梅德韦洛夫指出，乌克兰已失去其领土的五分之一，工业和农业几乎全部丧失，人口减少至少一半。
- **原始摘要**: The Ukraine Russian Security Council Deputy Chairman highlighted that Ukraine had lost one-fifth of its territory, nearly all of its industry and agriculture and its population had been reduced by at...

### 61. Europe raises military spending to over 1 trillion euros — Russian Foreign Ministry
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:26:40 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/economy/2243329
- **AI 摘要**: 俄罗斯外长表示，欧洲军费支出可能超过1万亿欧元，比2026年联合国有望超过4500亿欧元的军费支出预算还要高。俄罗斯外长认为，欧洲国家正在迅速增加军费预算，如果实施去年北约峰会的决定，军费支出将超过1万亿欧元。
- **原始摘要**: According to Alexander Pankin, the European Union, which has designated Russia its strategic adversary, "is steadily evolving from a purely economic organization into a military-political one"

### 62. Putin sends New Year greetings to North Korea’s Kim, among other socialist leaders
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 13:15:28 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243325
- **AI 摘要**: 俄罗斯总统普京向全球社会主义领导人发送了新年问候，包括朝鲜领导人金正恩。此外，他还向越南共产党总书记和老挝人民革命党总书记等其他亚洲国家领导人发送了问候。
- **原始摘要**: In addition, the Russian leader sent his greetings to acting Mongolian President Sandagiin Byambatsogt, President of Myanmar Min Aung Hlaing, Malaysian King Sultan Ibrahim, and other East and South-Ea...

### 63. Ukrainian army carries out 12 attacks on DPR territory in past day
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 31 Dec 2026 02:40:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243763
- **AI 摘要**: 乌克兰军队在过去一天内对顿涅茨克人民共和国（DPR）进行了12次攻击，主要集中在戈洛夫卡地区。顿涅茨克人民共和国政府记录了乌克兰军队的战争罪行。
- **原始摘要**: Most of the attacks were reported in the Gorlovka area

### 64. UN Secretary General Guterres leaves headquarters after ten years in office
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 31 Dec 2026 01:47:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243761
- **AI 摘要**: 联合国秘书长古特雷斯在任十年后离开纽约总部，联合国员工、外交使团成员和记者聚集在纽约总部为葡萄牙外交官古特雷斯送别。
- **原始摘要**: Hundreds of UN employees, members of the diplomatic corps and journalists gathered to say goodbye to the Portuguese diplomat

### 65. Ceasefire announced by Putin begins
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 31 Dec 2026 00:05:03 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/politics/2243753
- **AI 摘要**: 俄罗斯宣布了在乌克兰的特别军事行动区的停火，将于2027年1月2日莫斯科时间凌晨12:01开始，持续到2027年1月2日莫斯科时间凌晨12:01。
- **原始摘要**: It will last until 12:01 a.m. Moscow time on Jan. 2, 2027

### 66. West spends over 110 billion euro on Ukraine in 2026 — premier
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Thu, 31 Dec 2026 00:01:46 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: 时政
- **链接**: https://tass.com/world/2243743
- **AI 摘要**: 文章主要讨论了乌克兰政府官员关于西方国家在2026年对乌克兰的财政和军事援助情况的声明。文章并未涉及AI模型、芯片、编译器、光计算、军事技术、经济、时政等具体类别内容。
- **原始摘要**: Sergey Koretsky believes that from the very first days of 2027, work must be accelerated to pass European integration bills

### 67. The Debate of MCP vs. CLI Centers on SpeedApril 06, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 06, 2026
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.cerebras.ai/blog/MCPvsCLI
- **AI 摘要**: 文章讨论了MCP和CLI中心之间的速度辩论。

### 68. 北京公安备 11010802041394 号
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: 时政
- **链接**: https://beian.mps.gov.cn/#/query/webSearch
- **AI 摘要**: 文章内容与AI技术无关，且标题为北京公安备号，与AI应用、模型、芯片等类别不符。

### 69. 2023-12-30As Walker S Strikes the Gong, UBTECH Robotics Becomes the First Humanoid Robot  Company Listed on the Main Board of the HKEX
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/498758766067781
- **AI 摘要**: UBTECH Robotics成为首家在香港联合交易所主板上市的人形机器人公司。

### 70. 2023-09-01UBTECH Robotics to Play a Key Role in Hosting the IEEE RO-MAN 2024
- **来源**: UBTECH (优必选) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.ubtrobot.com/en/about/news/473378826465349
- **AI 摘要**: UBTECH Robotics将在IEEE RO-MAN 2024上扮演重要角色。

### 71. 2024-12-20燧原科技万卡集群建成，助推庆阳建设中国算力高地2024年12月20日，甘肃省庆阳市——“2024中国算谷数字产业发展大会”今日召开，甘肃省委常委、常务副省长程晓波、国家数据局副局长夏冰、国家发改委高技术司二级巡视员阮高峰、国家信息中心主任徐强、庆阳市委书记黄泽元、庆阳市委副书记、市长周继军等领导出席了大会。本次大会以“‘中国算谷 智慧庆阳’AI赋能产业变革城市转型”为主题，旨在加快推进全国一体化算力网络国家枢纽节点（甘肃）庆阳数据中心集群建设了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-12-20
- **AI 摘要**: 甘肃省庆阳市召开2024中国算谷数字产业发展大会，推进全国一体化算力网络国家枢纽节点建设。

### 72. 2024-08-20燧原科技万卡集群点亮，助力庆阳打造“东数西算”标杆示范案例2024年8月20日，甘肃省庆阳市——昨日在2024“数盾”生态大会上举办了“燧原科技国产万卡集群点亮仪式”，甘肃省委常委、常务副省长程晓波、庆阳市委副书记、市长周继军等领导出席了大会。周继军在发言中表示，两年多来，庆阳紧抓“东数西算”国家战略机遇，持续在平台搭建、产业协同、服务保障等方面加力突破，推动数字企业生态实现从无到有、从有到优的转变，被国家发改委和数据局评价为在八大枢纽节点中起点最高、增了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-08-20
- **AI 摘要**: 甘肃省庆阳市举办燧原科技国产万卡集群点亮仪式，庆祝‘东数西算’战略实施，推动数字企业生态发展。

### 73. 2024-07-04专注为通用人工智能算力底座筑基 燧原科技连续五年参加世界人工智能大会2024年7月4日，中国上海——由外交部、国家发展和改革委员会、教育部、科学技术部、工业和信息化部、国家互联网信息办公室、中国科学院、中国科学技术协会和上海市人民政府共同主办的2024世界人工智能大会（WAIC 2024）正式开幕。致力于为通用人工智能打造算力底座的燧原科技以 “芯火燎原”为主题，连续第五年参会。大会期间，燧原科技不仅在展台现场（H2馆C109）展示了智算中心落地案例和里程碑系列产了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.enflame-tech.com/news/news/2024-07-04
- **AI 摘要**: 燧原科技连续第五年参加世界人工智能大会，展示智算中心落地案例和里程碑系列产品。

### 74. 2026-12-02壁仞科技（06082.HK）纳入恒生科技指数
- **来源**: Biren (壁仞科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: 时政
- **链接**: https://www.birentech.com/news//news/hlty33fkiudtc0dyuewh7obu/
- **AI 摘要**: 文章标题为《2026-12-02壁仞科技（06082.HK）纳入恒生科技指数》，内容与AI技术无关，属于时政类别。

## 🏷️  AI应用

**59 篇文章**

### 1. B站「AI无限竞技场」年度测评趋势：00后创作者占比超五成、生活兴趣测评更受青睐
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 30 Dec 2026 06:13:28 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/520088.html
- **AI 摘要**: B站发布2026 AI测评趋势观察，00后创作者占比超五成，生活兴趣测评更受青睐。B站「AI无限竞技场」升级模型测评榜单，新增场景分榜和模型热度值，UP主成为AI测评的重要推动者。
- **原始摘要**: 12月30日，B站「AI无限竞技场」发布2026 AI测评趋势观察，同步升级模型测评榜单

### 2. 阿里发布新一代语音模型Qwen-Audio-4，语音合成登顶全球第一
- **来源**: 量子位 (TIER3)
- **发布日期**: Wed, 30 Dec 2026 06:06:28 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/520085.html
- **AI 摘要**: 阿里发布新一代语音模型Qwen-Audio-4，语音合成登顶全球第一。该模型在实时交互、语音合成和语音识别方面均有提升，支持多种语言和方言，可应用于智能座舱、办公Agent等领域。
- **原始摘要**: 12月30日，阿里发布全新一代语音模型Qwen-Audio-4系列

### 3. A社无底线！白嫖完开源工具转头就封作者，AlphaFold2作者还质疑Claude会泄密
- **来源**: 量子位 (TIER3)
- **发布日期**: Tue, 29 Dec 2026 09:20:50 +0000 (昨天)
- **类型**: news
- **优先级**: low
- **分类**: AI应用
- **链接**: https://www.qbitai.com/2026/12/520049.html
- **AI 摘要**: A社利用AlphaFold2作者老马的开源工具，发现新型DNA切割酶并申请专利，而Claude AI对老马提出的基础科研问题进行封禁。老马因此宣布弃用Claude，并引发DeClaude运动。
- **原始摘要**: 连夜换上DeepSeek

### 4. Is Kalshi stacked against the little guy?
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 30 Dec 2026 18:49:46 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/30/is-kalshi-stacked-against-the-little-guy/
- **AI 摘要**: 文章讨论了金融预测市场Kalshi的商业模式，指出大型投资机构通过识别并拒绝与高胜率交易者进行交易来获得优势。文章提到，Kalshi向这些大型交易者免费提供快速的体育赛事数据。文章还指出，普通用户无法查看交易对手的信息或数据优势。
- **原始摘要**: Kalshi says everyone gets a fair shake, but a Wall Street Journal investigation suggests some players have a big edge.

### 5. How to get the AI pop-ups in your Google Docs to go away
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 30 Dec 2026 15:27:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/
- **AI 摘要**: 本文介绍了如何关闭Google Docs中出现的AI弹窗。作者首先展示了如何关闭“Gemini”弹窗，然后建议关闭其他可能打扰用户的AI功能。
- **原始摘要**: Here's what you need to do to get those pesky "write with Gemini" pop-ups to go away.

### 6. The 21 top fintech, proptech, smart cities startups from Disrupt Startup Battlefield
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 30 Dec 2026 15:00:00 +0000 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/30/the-21-top-fintech-proptech-smart-cities-startups-from-disrupt-startup-battlefield/
- **AI 摘要**: 本文介绍了2026年TechCrunch Startup Battlefield的21家优秀金融科技、房地产科技和智慧城市初创公司。文章没有提及任何AI技术相关内容。
- **原始摘要**: Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the 21 fintech, proptech, smart cities Startup Battlefield 200 selectees, along with...

### 7. Meta has been selling a sunny story about AI, but in private, its chief AI officer painted a different picture
- **来源**: TechCrunch (TIER3)
- **发布日期**: Wed, 30 Dec 2026 00:02:26 +0000 (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/
- **AI 摘要**: Meta的首席AI官在私下表示，AI将比人类更擅长建立企业，并可能使政府重新分配由AI创造的巨大财富。这与Meta公开支持AI赋能而非取代的观点形成鲜明对比。
- **原始摘要**: If you think anything is private anymore, ask Alexandr Wang how his day is going.

### 8. We dug, we pestered, we published: our favorite scoops of 2026
- **来源**: TechCrunch (TIER3)
- **发布日期**: Tue, 29 Dec 2026 23:23:56 +0000 (昨天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/
- **AI 摘要**: 本文是TechCrunch的一篇新闻文章，主要报道了2026年TechCrunch发现的一些重要科技新闻和故事。文章并未涉及具体的技术细节或产品解决方案。
- **原始摘要**: Below is a list of some of our favorites that covered cybersecurity and defense, AI, EVs and autonomous vehicles, venture capital, and climate tech.

### 9. Predictions 2027: Google Will Buy Instinct
- **来源**: The Information (TIER3)
- **发布日期**: 2026-12-30T16:14:58Z (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://www.theinformation.com/articles/predictions-2027-google-will-buy-instinct
- **AI 摘要**: 文章提到Google正在寻找解决AI代理应用的问题，可能会收购Instinct这个个人助理应用。Instinct是一个非常热门的应用程序，但Google的Spark个人助理应用已经失败了。Instinct可能会帮助Google填补其AI代理应用的空白。
- **原始摘要**: Google may have gotten its AI groove back a little with the latest Gemini 4 models, but there’s still an obvious hole in the company’s AI portfolio: a standalone AI agent app that can compete with the...

### 10. Google says the Gemini hack was material. It hasn’t said why
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 30 Dec 2026 18:24:15 GMT (今天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html
- **AI 摘要**: 谷歌披露了从两个Gemini AI模型中窃取代码的事件，这是对重大网络安全事件的报告。谷歌表示没有对运营造成影响，并且没有详细说明财务或竞争性影响。网络安全披露专家表示，谷歌知识产权的价值和声誉受损的风险可能是报告因素之一。
- **原始摘要**: In disclosing a hack related to its Gemini models, Alphabet chose to go the SEC route.

### 11. Asian bank cyberattacks led to $20 million in unauthorized transfers. Customers could face longer waits
- **来源**: CNBC Technology (TIER3)
- **发布日期**: Wed, 30 Dec 2026 07:50:23 GMT (昨天)
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cnbc.com/2026/12/30/asia-bank-cyberattacks-transfer-delays.html
- **AI 摘要**: 亚洲多家银行遭遇黑客攻击，导致约2000万美元的未经授权转账。受影响银行已开始进行赔偿，并可能对客户转账设置更严格的限制。
- **原始摘要**: Four attacks on Asian banks led to about $20 million in unauthorized transfers. Customers could face tighter limits and longer waits in 2027.

### 12. MC-21 aircraft completes over 70% of certification flights — UAC
- **来源**: TASS Defense (MILITARY)
- **发布日期**: Wed, 30 Dec 2026 17:38:01 +0300 (今天)
- **类型**: news
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://tass.com/economy/2243551
- **AI 摘要**: 俄罗斯MC-21客机已完成70%的适航飞行测试，俄罗斯联合飞机公司CEO表示，Il-114-300已获得适航证书，SJ-100已完成主要飞行测试，MC-21也接近完成适航测试。目前的重点是完成适航认证和尽快开始交付整个客机系列。
- **原始摘要**: The SJ-100 has completed its primary flight test program

### 13. v1.3.0 Mistral-Nemo
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-18T15:45:30Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.3.0
- **AI 摘要**: 这篇文章发布了一个新的Mistral-Nemo版本，属于GitHub上的代码托管和自动化工具。因此，最合适的类别是GitHub应用。
- **原始摘要**: Welcome Mistral-Nemo from Mistral 🤝 NVIDIA Read more about Mistral-Nemo here. Install pip install mistral-inference>=1.3.0 Download export NEMO_MODEL=$HOME/12B_NEMO_MODEL wget https://models.mistralcd...

### 14. v1.2.0 Add Mamba
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-07-16T18:41:37Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.2.0
- **AI 摘要**: 该文章标题为v1.2.0 Add Mamba，内容为GitHub上的一个仓库更新信息。内容与AI技术无关。
- **原始摘要**: Welcome 🐍 Codestral-Mamba and 🔢 Mathstral pip install mistral-inference>=1.2.0 Codestral-Mamba pip install packaging mamba-ssm causal-conv1d transformers Download export MAMBA_CODE=$HOME/7B_MAMBA_CODE...

### 15. v1.0.4 - Mistral-inference
- **来源**: Mistral AI Releases (TIER2)
- **发布日期**: 2024-05-24T18:32:35Z
- **类型**: releases
- **优先级**: medium
- **分类**: AI应用
- **链接**: https://github.com/mistralai/mistral-inference/releases/tag/v1.0.4
- **AI 摘要**: 该文章为Mistral-inference项目的版本更新，内容涉及模型的发布和推理服务的部署。
- **原始摘要**: Mistral-inference is the official inference library for all Mistral models: 7B, 8x7B, 8x22B. Install with: pip install mistral-inference Run with: from mistral_inference.model import Transformer from...

### 16. How Cerebras serves GPT-5.6 Sol at up to 750 tokens per secondAugust 27, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ust 27, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/how-cerebras-serves-gpt-5-6-sol-at-up-to-750-tokens-per-second
- **AI 摘要**: 文章讨论了Cerebras如何为GPT-5.6提供服务，使其每秒处理750个token的速度提升。

### 17. NewsAugust 18, 2026From Zero to OneWe shipped our first rack to Jane Street.



This is the first step on our mission to run the world’s inference.
- **来源**: Etched (TIER1)
- **发布日期**: ust 18, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://etched.com/progress/progress/from-zero-to-one
- **AI 摘要**: 文章提到运行世界首个推理任务，属于AI应用类别。

### 18. NewsJuly 23, 2026Accelerating InferenceWe’ve raised $300M at a $10.3B valuation, led by Sequoia Capital alongside Andreessen Horowitz, Jane Street, Diffusion, Argo, and SK Hynix. We’re grateful for their support on our journey to Gigawatt-scale.

Our mission is to run the world’s inference. We believe the world’s most powerful models require an entirely new form of computing. Frontier models deserve frontier inference clusters: co-designed chips, packages, PCBs, cold plates, interconnects, and more that push the entire pareto curve on the most demanding workloads.

Today, under 1% of the global population has access to the most advanced AI models. Distributing access will require better technology to deliver more tokens / watt and many Gigawatts worth of compute. Our mission has never been more urgent.
- **来源**: Etched (TIER1)
- **发布日期**: uly 23, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://etched.com/progress/progress/accelerating-inference
- **AI 摘要**: 本文介绍了近期获得3亿美元融资的公司，旨在提供全球最先进的AI模型访问技术。公司计划开发新的计算技术以满足最强大的模型需求。

### 19. Figma - MultiAgentsApril 16, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ril 16, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/figma-multiagents
- **AI 摘要**: 文章摘要未提供，无法生成总结。

### 20. Why the AI Race Shifted to SpeedMarch 20, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 20, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/why-the-ai-race-shifted-to-speed
- **AI 摘要**: 文章讨论了AI竞赛重心从速度转移的原因。

### 21. How to stop your autoresearch loop from cheatingMarch 19, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: rch 19, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/how-to-stop-your-autoresearch-loop-from-cheating
- **AI 摘要**: 文章讨论如何防止自研循环作弊，与AI模型、AI芯片、编译器、光计算、军事技术、经济、时政等类别无关。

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
- **AI 摘要**: 本文讨论了个人助手领域的发展趋势，特别是那些响应速度较慢的个人助手。

### 24. We Taught an AI Agent to QA Our Cloud Console — in Plain EnglishSeptember 08, 2026
- **来源**: Cerebras (TIER1)
- **发布日期**: ber 08, 2026
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.cerebras.ai/blog/we-taught-an-ai-agent-to-qa-our-cloud-console-in-plain-english
- **AI 摘要**: 文章讲述了如何让AI代理在普通英语下回答云控制台的问题，属于AI应用类别。

### 25. Put the Gold Labels on the Shortcut-Breaking Data: Label Allocation for Robust Distillation from LLM Teachers
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.42458
- **AI 摘要**: 该文章讨论了如何通过添加训练对齐的标签对大型语言模型进行微调，以提高模型的鲁棒性。文章提出了Gold-on-Added（GoA）规则来分配标签，以提高在分布外任务中的准确性。
- **原始摘要**: arXiv:2612.42458v1 Announce Type: new Abstract: Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface c...

### 26. AraGuard: Culturally-Aware Arabic Safety Alignment Dataset and Guard Model
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.43401
- **AI 摘要**: 本文介绍了一种名为AraGuard的阿拉伯语安全对齐数据集和模型，旨在解决阿拉伯语在内容审核和文本安全分类中的不足。
- **原始摘要**: arXiv:2612.43401v1 Announce Type: new Abstract: LLM based Guard Models are increasingly becoming a standard component for content moderation and text safety classification. As the adoption and deploym...

### 27. IncluESD: Towards Inclusive Emotional Support Dialogue Systems
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.44147
- **AI 摘要**: 文章讨论了情感支持对话系统在理解个体情感体验和文化因素对关注和需求的影响时面临的挑战，提出了一种结构化的文化校准情感支持框架。
- **原始摘要**: arXiv:2612.44147v1 Announce Type: new Abstract: Emotional support dialogue systems need to understand not only individuals' emotional experiences but also whether cultural factors shape their concerns...

### 28. QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.44536
- **AI 摘要**: 该文章讨论了一种名为QCover的方法，用于通过合成查询来改进部署的KB，以解决KB中存在的缺陷问题。
- **原始摘要**: arXiv:2612.44536v1 Announce Type: new Abstract: Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented genera...

### 29. FileMem: Remembering Personal Files at the Right Level of Detail
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.42665
- **AI 摘要**: 这篇文章讨论了一个名为FileMem的记忆系统，它能够在不同细节水平上存储观察结果，以回答特定问题。FileMem在文件检索和准确性任务上超过了所有评估的研究基线。
- **原始摘要**: arXiv:2612.42665v1 Announce Type: cross Abstract: Personal file assistants must find and interpret evidence across documents, images, audio, and video. Reusable representations can reduce repeated pro...

### 30. PsyLib: A Formalized Library of Verifiable Psychological Findings for Large Language Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.44179
- **AI 摘要**: 该文章介绍了一种方法，将发表的心理学文章转化为可验证的心理学发现，并构建了一个名为PsyLib的库。文章摘要指出，这种方法从30,000篇文章中产生了59,019张卡片，这些卡片通过了数字检查。
- **原始摘要**: arXiv:2612.44179v1 Announce Type: cross Abstract: Large language models (LLMs) talk fluently about psychology but seldom show which study supports a claim, whom it tested, or how large the effect was....

### 31. SimProgrammer: Simulating Human Behaviors with LLM-generated Programs
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.45002
- **AI 摘要**: 本文介绍了一种使用大型语言模型生成程序来模拟人类决策的通用框架SimProgrammer，该框架能够自动化从环境设置到评估的整个流程。
- **原始摘要**: arXiv:2612.45002v1 Announce Type: cross Abstract: This paper introduces SimProgrammer, a general-purpose framework for simulating human decision-making using programs generated by large language model...

### 32. Measure the Cheap Classifier First: When Does a Mesh of Small Language Models Pay Off?
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.45058
- **AI 摘要**: 文章讨论了在SLMesh模型中，使用廉价分类器和大型语言模型的组合在三种任务上的表现，发现廉价分类器在所有任务中表现更好。
- **原始摘要**: arXiv:2612.45058v1 Announce Type: cross Abstract: When is it worth passing a request from a cheap classifier to a larger language model? We study this in SLMesh, where a TF-IDF classifier answers when...

### 33. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.45073
- **AI 摘要**: 文章讨论了中国和美国开放权重语言模型的安全性，通过实验测试了模型在生产环境中的表现。
- **原始摘要**: arXiv:2612.45073v1 Announce Type: cross Abstract: US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, wea...

### 34. Heterogeneous LLM Adoption for Research Writing: Initial Dynamics and Implications
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2025年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2504.13629
- **AI 摘要**: 文章讨论了异构大模型在科研写作中的应用和影响，涉及不同学科、性别差异以及综合修订对论文发表和引用的影响。
- **原始摘要**: arXiv:2504.13629v2 Announce Type: replace Abstract: Generative AI may reduce communication frictions in knowledge production. Using 627,384 arXiv papers, we identify revision styles and document heter...

### 35. Error-Supervised Synthetic Learner Writing for Automated Essay Scoring
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年09月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2609.23573
- **AI 摘要**: 该文章讨论了在自动作文评分中使用带有错误监督的合成作文的方法，通过实验比较了使用真实作文和带有错误监督的合成作文进行训练的效果。
- **原始摘要**: arXiv:2609.23573v2 Announce Type: replace Abstract: Synthetic essays can help reduce dependence on human-written data in Automated Essay Scoring (AES). However, they often lack realistic errors, limit...

### 36. Real-World End-to-End Product Entity Resolution
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2611.19418
- **AI 摘要**: 该文章讨论了在电子商务中进行产品实体解析的零样本PER架构的评估，涉及多个数据集和模型。
- **原始摘要**: arXiv:2611.19418v2 Announce Type: replace Abstract: Product Entity Resolution (PER) in e-commerce is challenging due to unstructured text, formatting inconsistencies, promotional noise, and fine-grain...

### 37. Language Models Meet Vibration Testing for LEO Constellation Satellites with Calibrated Response Prediction from Few-shot Sweeps
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2611.20579
- **AI 摘要**: 文章讨论了大型语言模型在低地球轨道巨型星座卫星振动测试中的应用，提出了用于验证大型语言模型驱动工程分析的确定性验证门。
- **原始摘要**: arXiv:2611.20579v2 Announce Type: replace Abstract: Large language models (LLMs) increasingly drive engineering analysis end to end, turning textual records into the inputs of numerical programs, but...

### 38. Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.09840
- **AI 摘要**: 该文章讨论了将指令数据翻译到冰岛语术语银行中的方法，涉及大规模语言模型和翻译技术。
- **原始摘要**: arXiv:2612.09840v2 Announce Type: replace Abstract: Of the English conversations in Dolci-Instruct-SFT, the supervised fine-tuning data of OLMo 3, we translate the 1.5 million whose first prompt is no...

### 39. Can GPT-4V(ision) Serve Medical Applications? Case Studies on GPT-4V for Multimodal Medical Diagnosis
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2023年10月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2310.09909
- **AI 摘要**: 文章讨论了GPT-4V在多模态医学诊断中的性能评估，涉及17个人体系统，使用了多种临床图像数据。
- **原始摘要**: arXiv:2310.09909v4 Announce Type: replace-cross Abstract: Driven by the large foundation models, the development of artificial intelligence has witnessed tremendous progress lately, leading to a surge...

### 40. Creating a digital poet
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年02月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2602.16578
- **AI 摘要**: 文章讨论了使用大型语言模型开发数字诗人的过程，包括模型在七个月内的迭代学习和专家反馈。最终生成了50首诗和40首出版诗。
- **原始摘要**: arXiv:2602.16578v2 Announce Type: replace-cross Abstract: Large language models can generate fluent and creative texts, yet whether sustained human guidance can shape a coherent artistic voice without...

### 41. MMORF: A Multi-agent Framework for Designing Multi-objective Retrosynthesis Planning Systems
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年04月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2604.05075
- **AI 摘要**: 文章讨论了MMORF框架，用于设计多目标 retrosynthesis 规划系统，该系统利用多智能体系统来平衡质量、安全和成本目标。文章提出了MMORF框架，包括模块化智能体组件，可以灵活组合和配置成不同的系统，以评估和比较不同的系统设计。
- **原始摘要**: arXiv:2604.05075v3 Announce Type: replace-cross Abstract: Multi-objective retrosynthesis planning is a critical chemistry task requiring dynamic balancing of quality, safety, and cost objectives. Lang...

### 42. OpenJarvis: Personal AI, On Personal Devices
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年05月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2605.17172
- **AI 摘要**: 文章讨论了个人AI系统中将前沿模型替换为本地模型的困难，并提出了一种新的架构OpenJarvis，该架构将个人AI系统表示为五种类型的类型化规格，包括Intelligence和Engin等。
- **原始摘要**: arXiv:2605.17172v2 Announce Type: replace-cross Abstract: Personal AI stacks, like OpenClaw and Hermes Agent, are becoming central to daily work, yet they route nearly every query (often over sensitiv...

### 43. Don't Train It, Write It: An AI Agent Writes New Capabilities into Language Model Weights
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年11月
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2611.28483
- **AI 摘要**: 文章介绍了一种AI代理直接将能力写入预训练语言模型的权重中，而无需反向传播。这种能力表现为一个程序，能够精确执行复杂的数学运算。
- **原始摘要**: arXiv:2611.28483v3 Announce Type: replace-cross Abstract: Language models get new abilities by training, and edits to their weights have so far mostly revealed or redirected what a model already had....

### 44. TurkicLex: A Lexical Knowledge Graph for the Turkic Languages
- **来源**: arXiv cs.CL (计算与语言) (TIER1)
- **提交时间**: 2026年12月 (约 16 天前)
- **类型**: arxiv
- **优先级**: high
- **分类**: AI应用
- **链接**: https://arxiv.org/abs/2612.41561
- **AI 摘要**: 本文介绍了一种名为TurkicLex的开放词典知识图谱，用于突厥语族语言。它结合了97个公开资源，如维基词典、词网、双语词典和同源词列表。文章还进行了三个实验测试了该图谱的效果。
- **原始摘要**: arXiv:2612.41561v1 Announce Type: new Abstract: We present TurkicLex, an open lexical knowledge graph for the Turkic languages. It combines 97 publicly available resources, such as Wiktionary, wordnet...

### 45. Qwen3Guard: Real-time Safety for Your Token Stream
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen3guard/
- **AI 摘要**: Qwen3Guard是Qwen家族的第一个安全护栏模型，基于强大的Qwen3基础模型进行特定的安全分类微调，确保负责任的人工智能交互。
- **原始摘要**: Tech Report GitHub Hugging Face ModelScope DISCORD Introduction We are excited to introduce Qwen3Guard, the first safety guardrail model in the Qwen family. Built upon the powerful Qwen3 foundation mo...

### 46. Qwen-Image-Edit: Image Editing with Higher Quality and Efficiency
- **来源**: Qwen Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://qwenlm.github.io/blog/qwen-image-edit/
- **AI 摘要**: Qwen-Image-Edit是Qwen-Image的图像编辑版本，基于20B参数的Qwen-Image模型，实现了文本渲染的独特能力扩展到图像编辑任务，支持精确文本编辑。同时，Qwen-Image-...
- **原始摘要**: QWEN CHAT GITHUB HUGGING FACE MODELSCOPE DISCORD We are excited to introduce Qwen-Image-Edit, the image editing version of Qwen-Image. Built upon our 20B Qwen-Image model, Qwen-Image-Edit successfully...

### 47. Security Response Center
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.zhipuai.cn/en/zsrc
- **AI 摘要**: 文章标题为Security Response Center，摘要为空，无法根据摘要判断具体类别。

### 48. Business License
- **来源**: Zhipu AI Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.zhipuai.cn/en/certificates/1
- **AI 摘要**: 文章标题为《Business License》，摘要为空，无法从摘要中提取相关信息进行分类。

### 49. Kimi Open Platform: New Feature Release Log
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/changelog
- **AI 摘要**: 文章摘要提到Kimi Open Platform的新功能发布，这通常与AI应用相关。

### 50. K2-Vendor-Verifier Now Includes "Kimi K2 Thinking"
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/K2_Vendor_Verifier_Newsletter
- **AI 摘要**: 文章提到K2-Vendor-Verifier新增了Kimi K2 Thinking功能，属于AI应用类别。

### 51. Kimi K2: Open Agentic Intelligence
- **来源**: Kimi Blog (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://platform.kimi.ai/blog/posts/k2-report
- **AI 摘要**: 文章标题为Kimi K2，摘要涉及开放的生成式人工智能，这与具身智能、AI模型、Harness工程、AI芯片、编译器、光计算、军事技术、经济和时政等类别不符。因此，最合适的类别是AI应用。

### 52. Wellbeing and AI use: A study of 2,000 Claude users
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.anthropic.com/research/wellbeing-ai-use
- **AI 摘要**: 该文章讨论了2000名Claude用户在AI使用中的幸福感，属于AI应用类别。

### 53. Claude solves two open problems in the physics of black holes
- **来源**: Anthropic Research (TIER1)
- **发布日期**: 2026-12-31
- **类型**: research
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.anthropic.com/research/claude-black-hole-physics
- **AI 摘要**: 文章讨论了Claude解决黑洞物理学中的两个开放问题，这与AI模型和Harness工程无关，但与AI应用中的具体行业（如物理学）相关。

### 54. Intelligence Age
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-31
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/news/intelligence-age/
- **AI 摘要**: 文章标题为《Intelligence Age》，摘要为空，无法从摘要中获取具体信息来判断文章主题。

### 55. d-Matrix Named a Top 5 Vendor to Watch in 2026 HPCwire Editors’ Choice Awards
- **来源**: D-Matrix (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.d-matrix.ai/announcements/d-matrix-named-a-top-5-vendor-to-watch-in-2026-hpcwire-editors-choice-awards/
- **AI 摘要**: 文章内容与AI应用相关，但更偏向于HPCwire编辑选择奖的行业评选，不属于AI应用的范畴。

### 56. 2026-07-17七年WAIC同行，燧原科技持续展示国产AI算力规模化落地成果，共筑Token经济时代算力底座2026年7月17日，中国上海——2026世界人工智能大会暨人工智能全球治理高级别会议（WAIC 2026）在沪开幕。燧原科技以“芯火燎原”为主题参展WAIC 2026（世博展览馆H2馆C117、张江科学会堂海科厅Z1A-601），集中展示其在人工智能算力基础设施建设和产业应用等方面的最新成果，呈现国产AI算力从技术突破迈向规模化应用的发展图景。燧原科技展台伴随“十五五”规划纲要明确部署全面实施“了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2026-07-17
- **AI 摘要**: 燧原科技在WAIC 2026上展示了国产AI算力的规模化落地成果，包括算力基础设施建设和产业应用。

### 57. 2025-02-25燧原S60上线近万卡为美图AI推理业务保驾护航2025蛇年元宵后，美图公司旗下美颜相机凭借“AI换装”功能爆火，获得了国内外用户的极大青睐，App下载量和使用量迅速激增的同时，也面临了海量推理算力即时支持的挑战。作为美图的战略合作伙伴，燧原科技立即做出响应，仅用4天就在2024年底建成并正式投入使用的庆阳智算中心完成了近万张推理卡上线部署，并且确保推理算力性能优异，为美图公司提供强劲的“隐形引擎”。美颜相机的AI换装效果庆阳智算中心搭载了新一了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-25
- **AI 摘要**: 燧原科技在庆阳智算中心上线近万张推理卡，为美图公司提供AI推理支持，解决美颜相机的算力问题。

### 58. 2025-02-06燧原科技实现全国各地智算中心DeepSeek的全量推理服务部署以DeepSeek-R1和V3为代表的开源模型系列在多语言理解和复杂推理任务中表现出色，极大优化了算力成本，并进一步改变了训练和部署的算法结构，这一技术创新将快速提升对于推理算力的需求，从而加速推动AI应用场景的落地。作为国产算力领军企业，燧原科技完成了对DeepSeek全量模型的高效适配，包括DeepSeek-R1/V3 671B原生模型、DeepSeek-R1-Distill-Qwen-1.5了解更多
- **来源**: Enflame (燧原科技) (TIER1)
- **发布日期**: 2026-12-31
- **类型**: blog
- **优先级**: high
- **分类**: AI应用
- **链接**: https://www.enflame-tech.com/news/news/2025-02-06
- **AI 摘要**: 燧原科技完成对DeepSeek全量模型的高效适配，包括R1/V3 671B原生模型和Distill-Qwen-1.5等开源模型系列，提升了推理算力和算法结构，加速AI应用场景落地。

### 59. Animating worldsResearchDec 23, 2026
- **来源**: OpenAI News (TIER1)
- **发布日期**: 2026-12-23T00:00:00Z
- **类型**: news
- **优先级**: high
- **分类**: AI应用
- **链接**: https://openai.com/index/animating-worlds/
- **AI 摘要**: 文章摘要未提供具体内容，仅标题和日期。根据标题无法判断文章内容。

---

## 📋 下一步行动

1. **人工审查**: 阅读上述文章，标记高价值候选
2. **深度分析**: 将候选 URL 喂给 Claude，运行 `prompts/deep-research-tracker.md` 的 Prompt B
3. **启动流水线**: 对确认收录的内容，使用 `/curate-research` skill

**提示**: 可以将本报告内容复制到 Claude，让 AI 帮助初步筛选。
