+++
date = '2026-12-05T20:15:00-06:00'
draft = false
title = '如果 RLVR 不能提升 pass@k，AI 怎么学会“人类也做不出”的新能力？'
summary = '从清华 NeurIPS 2025 论文对 RLVR 的 pass@k 拷问出发，拆解五条破局路线，并附上 2026 年 12 月最新两阶段实证跟进：如何用中早层 FP4-E2M1 无偏随机舍入 + C3PO 混合分组与末期指数退火，在全参数 RLVR 中打破后期 pass@16 坍缩与 OOD 天花板。'
tags = ['RL', 'LLM', 'Reasoning']
math = true
+++

*2026-12-05 整理 · NeurIPS 2025 上，清华黄高组的一篇论文抛出一个让整个后训练社区冷静下来的问题：RLVR（带可验证奖励的强化学习）到底是教出了底座模型原本没有的新推理能力，还是仅仅把底座已经会的解法从低概率“拧”到了高概率？如果答案偏向后者，而 SFT 又天然受限于“人类专家写得出示范”，那面对人类自己也做不出来的难题，AI 还能靠什么突破上限？下面按问题根源、代表性学术路线与工业界共识，把过去一年多的思路系统理一遍。*

---

## 1. 先把问题拆清楚：Yue et al. 到底证明了什么，没证明什么？

过去两年，大模型推理能力的爆发几乎围绕两根支柱展开：

- **SFT（监督微调 / 蒸馏）**：能给模型灌入底座原本完全不会的新范式，但代价很直接——**你必须先有专家数据**（要么是人类专家写出的高质量解法，要么是更强的教师模型产出的轨迹）。
- **RLVR（Reinforcement Learning with Verifiable Rewards）**：不再模仿人类步骤，只给题目和可自动核验的最终答案，让模型靠 GRPO / PPO 等算法自己试错拿奖励。大家一度以为，只要脱离了模仿学习，RLVR 就能凭空探索出超越底座、甚至超越人类的新能力。

2025 年，清华黄高组（LEAP Lab）在 NeurIPS 2025 发表了 ***Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?***（Yue et al., 2025），用大样本预算下的 $\text{pass@}k$ 指标对这一乐观假设泼了一盆冷水：

- 当采样次数 $k$ 很小时（比如 $\text{pass@1}$），RLVR 训练后的模型远超底座（Base Model）；
- 但当采样次数 $k$ 拉大到几十甚至上千时，**未经 RL 训练的底座模型往往能追平、甚至反超 RLVR 模型**；
- 进一步分析困惑度（perplexity）与解路径覆盖度后发现，RLVR 模型产出的正确推理路径大多原本就落在底座模型的采样分布里——它主要在做**分布锐化（sharpening）**，而不是**能力扩张（expansion）**。

随后的理论与实证分析（如 Wu et al., 2025 的 ***The Invisible Leash***）把这一机制总结得很传神：标准 RLVR 像一根拴在底座分布上的**隐形拴绳**，本质上是一种受限于初始支撑集（support-constrained）的优化过程。

![标准 RLVR 锐化与四条突破能力边界的核心路线示意](/blog/figures/beyond-rlvr-pass-at-k-boundary/01-sharpening-vs-expansion.svg)
*图 1. 左：标准 RLVR 在 $\text{pass@1}$ 上大幅拉升，却因熵坍缩在大 $k$ 处出现 Pass@k 倒挂，且面对底座 $\text{pass@}k = 0$ 的区域几乎没有正梯度；右：无人类专家数据时，学术界与工业界正在推进的四条核心破局路线。本文绘制（左图为概念示意曲线，非特定单一基准实测）。*

{{< details "展开补充：为什么标准 RLVR 会出现 Pass@k 倒挂（Pass@k Inversion）？" >}}
设底座模型对题目 $x$ 采样出一条正确轨迹的概率为 $p_0(x)$，RL 训练后的策略对应概率为 $p_\theta(x)$。在独立采样 $k$ 次下，至少命中一次的概率为：

$$
\text{pass@}k(x) = 1 - (1 - p(x))^k
$$

标准 RLVR（如基于组内相对优势的 GRPO）在训练时会叠加三个效应：

1. **零奖励区无梯度**：若某道边界难题的 $p_0(x) \approx 0$（例如采样 $G = 16$ 条 rollout 全错），组内所有样本奖励同为 $0$，归一化优势 $A_i = 0$，模型从这道题上拿不到任何学习信号。
2. **稀有正确轨迹被冲刷**：即使底座对某道难题有极小的正确概率（如 $p_0(x) = 0.005$，意味着 $\text{pass@256} \approx 72\%$），在训练时每次只采 $8$ 或 $16$ 条，大概率全错；而全局参数更新又在不断把概率质量集中到常见高奖励模板上，结果把底座原本留在长尾里的稀有解法反而压没了（即 **Pass@k 倒挂**）。
3. **策略梯度天然偏好锐化**：常规策略梯度与 KL 约束在“提升单次期望奖励”时，最省力的做法就是把已采到过正奖励的几条路径概率拉向 $1$，快速压低输出熵（Entropy Collapse），牺牲探索多样性换取 $\text{pass@1}$。
{{< /details >}}

但读完过去一年多的大量后续研究后，学术界逐渐形成了一个非常关键的**共识修正**：

> Yue et al. 证明的并不是“RL 在理论上永远不可能学出底座之外的能力”，而是“**静态题库 + 单轮纯文本输出 + 二元 0/1 奖励 + 短程 GRPO**”这一套具体配方难以突破底座边界。

把问题拆到底层，这套配方其实撞上了两堵墙：
1. **零奖励墙（Zero-Reward Wall）**：面对太难的题，底座连一次都蒙不对（$\text{pass@}k = 0$），单靠二元结果奖惩根本起步不了；
2. **封闭世界墙（No New Information）**：单轮纯文本自回归就像把模型关在黑屋子里自说自话，没有任何外部环境往里注入**不在权重内的新信息**。

因此，当 SFT 拿不到人类专家数据时，真正的问题就变成了：**怎么拆掉这两堵墙？** 过去一年多，学术界和工业界交出了五条互相咬合的路线。

---

## 2. 路线一：组合旧技能与长程反坍缩 RL——把现有“积木”拼出新高度

首先，一个容易被忽略的事实是：**“以前完全做不到”并不一定意味着缺少全新的原子知识**。大量人类解不出来的难题，在逻辑上是由许多底座已经零散具备的原子技能，经过极深或极复杂的组合构成的。

### 技能组合泛化（Skill Composition）
Yuan et al.（2025）的 ***From $f(x)$ and $g(x)$ to $f(g(x))$: LLMs Learn New Skills in RL by Composing Old Ones*** 设计了一套无数据污染风险的受控实验：把预测单个字符串变换函数 $f(x)$ 定义为“原子技能”。结果非常清晰：
- 只要底座模型在预训练或初期已经分别掌握了原子技能 $f$ 和 $g$，用 RL 在浅层嵌套（如 2 层组合 $g(f(x))$）上训练后，模型就能自发泛化到**更深层、从未见过的组合任务（例如高达 6 层嵌套）**；
- 在这些深层组合任务上，底座模型即使砸下极大采样预算（如 $\text{pass@1000}$）也几乎做不出来，RL 模型在这里真正拉开了能力边界；
- 更重要的是，**同数据上的 SFT 或拒绝采样微调（RFT）都无法稳定触发这种组合泛化**，而且这种“如何组合旧技能”的元能力还能跨任务迁移到算术类推理题（如 Countdown）。

### 长程 RL 与反熵坍缩（Escaping the Leash）
另一批工作直接正面回应了“为什么标准 RLVR 会被拴绳拉住”：
- **ProRL**（*ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models*, Liu et al., 2025）：系统研究了把 RL 训练步数大幅拉长后到底会发生什么。通过精细的 KL 散度控制、定期重置 reference policy（避免策略一直被老底座往回拽）以及多样化任务混合，ProRL 证明在足够长程的 RL 训练下，模型能在大 $k$ 的 $\text{pass@}k$ 上显著反超底座，探索出底座原本采样不到的新解题策略。
- **Pass@k Training 与细粒度熵调控**：Chen et al.（2025）提出 ***Pass@k Training***，不再只把 $\text{pass@}k$ 当评测指标，而是直接把 $\text{pass@}k$ 写进训练奖励与优势函数的解析构造里，让策略在优化正确率的同时显式保住多路径多样性；同时，2025–2026 年也涌现出一批 token 级熵调节与按题锚定底座分布（如 Per-Problem Base Anchoring）的方法，专门在容易坍缩的边界题上保护探索空间。

**这一路的边界**：它能把底座已有的“积木”拼成底座原本造不出来的复杂建筑，也能修复标准 RLVR 自己造成的边界萎缩。但如果目标难题跨度实在太大、模型在当前水平下完全踩不到任何正奖励，光靠调 KL 和熵依然会卡死在零奖励墙前。

---

## 3. 路线二：撞上零奖励墙怎么办？——无数据自博弈与自动课程

既然直接把一道人类都解不出来的难题丢给模型会得到满屏 `0` 分，经典强化学习（从 AlphaZero 到开放式演化）给出的答案一直是同一句话：**不要硬撞墙，让模型自己造梯子（Automatic Curriculum）**，把能力边界一格一格往外推，直到目标难题落进 $\text{pass@}k \gt 0$ 的可探索区域。

过去一年，这条路线在大语言模型上出现了两个极具代表性的“零人类数据”框架：

### Absolute Zero Reasoner（AZR）
非常有意思的是，***Absolute Zero: Reinforced Self-play Reasoning with Zero Data***（Zhao et al., 2025）与质疑 RLVR 的 Yue et al.（2025）**出自同一个研究团队（清华黄高组）**——几乎可以看作他们自己给“RLVR 边界困境”开出的一剂药方：
- **彻底零人类数据**：既不给人类写的解题过程，甚至**连人类整理的题库都不给**；
- **代码执行器作为客观裁判**：只提供一个 Python 执行环境，让同一个模型身兼两职——**Proposer**（出题者）与 **Solver**（解题者）；
- **三种推理模式自博弈**：围绕 `(program, input, output)` 三元组，交替做**演绎**（给程序和输入推输出）、**溯因**（给程序和输出反推输入）和**归纳**（给输入输出对合成程序）；
- **卡在能力边缘出题**：Proposer 的奖励不来自出“最难的题”，而是来自出**让 Solver 既不全对也不全错的题**（最大化学习进度）。

仅仅依靠这套自博弈闭环，AZR 在没有见过任何人工标注数学/编程题库的情况下，就在多个代码与数学推理基准上追平甚至超过了用数万道人类题目训练的基线模型，还展现出了从代码自博弈到数学推理的跨领域迁移。

### R-Zero
几乎同期，Huang et al.（2025）提出了 ***R-Zero: Self-Evolving Reasoning LLM from Zero Data***：
- 从同一个底座初始化出两个独立模型实例：**Challenger**（出题挑战者）与 **Solver**（解题者）；
- Challenger 专门生成逼近 Solver 当前能力极限的新问题，Solver 通过解决越来越难的自生成问题不断进化，形成双向协同演化（co-evolution）的自动课程。

**这一路的边界**：自博弈极度依赖一个**能自动检查题目合法性与答案正确性的规则空间**（例如代码执行器、形式化数学系统）。如果脱离客观执行环境、只靠模型自己互相投票出题，Challenger 和 Solver 很容易陷入模式坍缩或制造看似复杂实则空洞的“套壳题”。

---

## 4. 路线三：打破封闭世界——多轮环境交互与“事后诸葛亮”自我蒸馏

Yue et al. 测的是单轮纯文本 RLVR：模型一口气写完几千字，最后裁判只回一个冰冷的 `0` 或 `1`。就算错了，模型也不知道错在推理第 3 步还是最后一行代码。

一旦把模型从封闭的文本盒子里放出来，扔进**多轮可交互环境**，整个学习动力学就会发生质变：

1. **环境提供了权重之外的新信息**：在代码沙箱、编译器、单元测试、Lean 4 定理证明器、数值仿真器或真实软件仓库（如 SWE 类环境）里，模型每执行一步操作，环境都会返回**原本不存在于底座权重里的外部观测**（报错堆栈、反例输入、内存越界位置、未闭合的证明子目标）。模型不再是在封闭概率分布里原地打转，而是在不断吸收外界的负反馈与新事实。
2. **把稀疏失败变成稠密信号——自我蒸馏（Self-Distillation）**：
   2026 年初非常亮眼的一条路线是 **SDPO（Self-Distillation Policy Optimization）**（*Reinforcement Learning via Self-Distillation*, Hübotter et al., 2026）以及随后的 **SD-Zero**（2026）。它的核心思想非常巧妙，利用了人类和模型共通的一种能力不对称——**“事后诸葛亮”比“凭空一次做对”容易得多**：
   - 模型直接做一道硬核编程题可能全军覆没；
   - 但如果把编译器报错、单测失败日志，甚至同批次其他尝试里的局部线索塞进上下文，**同一个模型在看到这些文本反馈后，往往立刻就能看出自己哪一行写错了、该怎么改**；
   - 于是 SDPO 直接把“**看到环境反馈后的自己**”当作 **Self-Teacher**，通过 on-policy self-distillation 把这个带反馈的下一 token 分布，反向蒸馏回“不看反馈时的自己”。

这一招的杀伤力在于：**不需要人类专家示范，也不需要一个更强的外部教师模型**。哪怕最终结果是失败的（标准 RLVR 下奖励为 `0`），只要环境给出了有信息量的报错文本，自我蒸馏就能精准完成 token 级别的信用分配（credit assignment），在 LiveCodeBench 等高难代码基准上大幅降低发现正确解所需的尝试次数。

---

## 5. 路线四：超越人类上限的杀手锏——生成-验证不对称、进化搜索与测试时 RL

现在回到最刺激的问题：**如果一道题真的难到全人类目前都解不出来**——比如刷新几十年的数学界、发明更快的矩阵乘法算法、写出超越人类专家手调的底层 GPU Kernel、或者证出无人证过的定理——模型到底怎么做到？

学术界和工业界目前最硬核的答案是：

> **不要指望模型靠静态参数一次性 $\text{pass@1}$ 憋出人类都不会的答案。真正突破人类上限的杠杆，是“生成-验证不对称性（Generator-Verifier Gap）”：很多问题虽然极难想出解，但机器可以廉价、客观地验证解是否正确或有多好。把海量算力花在测试时的搜索、进化与在线权重更新上，就能撞出超越人类的解，再通过飞轮把这些超人经验反哺回模型。**

2025–2026 年，已经有多个里程碑工作在真实世界里跑出了超越人类已知最优的结果：

### AlphaEvolve：大模型变异 + 进化种群 + 自动评估器
DeepMind 在 2025 年发布的 ***AlphaEvolve***（Novikov et al., 2025）把 Gemini 与进化算法框架、自动化评估器结合起来：
- 人类不需要知道更优解长什么样，只需要写好**客观评分函数**（例如：矩阵乘法分解是否精确成立且乘法次数更少？调度算法延迟是否更低？数学构造的界是否更紧？）；
- 系统维护一个程序种群，让大模型不断读取历史表现最好和多样化的父代代码，提出结构级修改建议，由自动评估器打分筛选，迭代成千上万代。
- 结果它打破了人类 56 年来在 $4 \times 4$ 复数矩阵乘法上的最优算法记录，改进了大规模数据中心调度与芯片电路设计，并在几十个开放数学问题上追平或刷新了人类已知最佳界。

### TTT-Discover：针对单个难题，在测试时直接做 RL 更新权重
2026 年初，Yuksekgonul、Yejin Choi、Yu Sun 等人提出了 ***Learning to Discover at Test Time（TTT-Discover）***（2026），把“测试时计算”往前又推了一大步：
- 传统的推理扩展（如 Best-of-$N$ 或纯提示进化）在测试时模型权重是冻住的；
- **TTT-Discover** 在面对一道极难的科学/数学发现题时，**直接在测试时对模型参数做强化学习更新**；
- 它优化的目标不是“平均每次都考高分”，而是专门针对“发现史上最好单一解”设计探索与重用机制，让模型在解决这**一道**具体问题的过程中不断从自己的历史探索里长出专属直觉。结果在多个开放数学界、算法发现与底层内核优化任务上，同样跑出了超越人类已知最优的构造。

### 形式化证明 + 树搜索 + 自验证（AlphaProof / DeepSeekMath-V2）
在纯粹的数学定理证明领域，这条路线也在两条轨道上同步推进：
- **形式化验证轨道（AlphaProof 等）**：以 **Lean 4** 这类形式化证明助手作为绝对不会撒谎的裁判。遇到 IMO 级难题时，AlphaProof 不是靠静态模型硬写，而是现场自动生成数百万道相关变体题做 **Test-Time RL**，配合蒙特卡洛树搜索（MCTS）把证明一步步拼出来。
- **非形式化自验证轨道（DeepSeekMath-V2）**：许多前沿数学题很难低成本形式化到 Lean 里。DeepSeekMath-V2（2025）的思路是把**验证器本身也训练成可自我强化的能力**——不仅训练解题模型，还训练 Proof Verifier 以及检查验证器是否偷懒的 Meta-Verifier，让模型能够系统性挑出自己自然语言证明里的逻辑漏洞并持续修订，以此逼近 IMO 金牌与 Putnam 满分水平。

---

## 6. 工业界的宏观共识：《欢迎来到经验时代》

如果把上面所有零散的论文拼到一起，会发现它们恰好严丝合缝地落在 DeepMind 的 **David Silver** 与图灵奖得主 **Richard Sutton** 在 2025 年发表的纲领性宣言——***Welcome to the Era of Experience***（《欢迎来到经验时代》）——所描绘的大图里：

1. **人类数据时代（Human Data Era）正在触顶**：Pre-training、SFT、RLHF 本质上都是在压缩和模仿人类已有知识。即便人类把所有最顶级的博士都请来写示范数据，上限也永远被锁死在人类专家水平之内。
2. **经验时代（Era of Experience）的核心飞轮**：要实现真正超越人类的能力，AI 必须像当年的 AlphaZero 一样，在开放且可交互的环境中运行一个持续正反馈循环：

$$
\text{大规模搜索 / 进化 / 环境试错} \;\longrightarrow\; \text{客观环境反馈（Grounded Signals）} \;\longrightarrow\; \text{蒸馏与内化回模型权重} \;\longrightarrow\; \text{下一轮更强搜索}
$$

从这个视角回头看清华 Yue et al. 那篇论文，它的历史位置一下子就清楚了：**标准单轮 RLVR 只是“经验时代”最粗糙的初代形态**——它既没有真正的环境交互，也没有自动课程，更没有把测试时搜索/进化产出的超人轨迹持续蒸馏回底座的飞轮。也正因如此，它只能止步于把底座的 $\text{pass@}k$ 挤压成 $\text{pass@1}$。

---

## 7. 一张破局地图，以及目前依然无解的真正硬骨头

把全文的脉络收束到一张表里，可以一眼看清“卡在哪、怎么破、又受限于什么”：

| 痛点 / 瓶颈 | 核心破局机制 | 代表工作 | 依然存在的边界 |
| :--- | :--- | :--- | :--- |
| **标准 RLVR 熵坍缩、只做锐化** | 原子技能组合泛化；长程 KL 重置；直接优化 $\text{pass@}k$ 与探索多样性 | *From $f(x),g(x)$ to $f(g(x))$*、**ProRL**、**Pass@k Training** | 缺乏新信息注入；若目标题初始 $\text{pass@}k = 0$ 仍难起步 |
| **难题直接上撞上零奖励墙** | 零人类数据自博弈，在能力边缘动态出题搭课程梯子 | **Absolute Zero (AZR)**、**R-Zero** | 强依赖可自动判对错的规则空间（如代码执行器） |
| **单轮 0/1 奖励太稀疏、封闭世界** | 多轮环境交互引入外部新观测；把“看报错后的自己”自我蒸馏回无提示策略 | **SDPO**、**SD-Zero**、Multi-Turn Agentic RL | 需要环境能返回有信息量的诊断反馈（报错、单测、反例等） |
| **人类本身做不出的开放难题** | 利用生成-验证不对称，在测试时做进化搜索、树搜索与在线权重更新 | **AlphaEvolve**、**TTT-Discover**、**AlphaProof**、**DeepSeekMath-V2** | 算力开销大，且必须存在客观可验证器或连续可量化评分指标 |

最后，必须诚实地指出一条**上述所有方法目前依然跨不过去的终极边界**：

> **今天所有能“无需人类专家数据、却超越人类上限”的系统，都共享一个强前提——虽然人类找不出最优解，但问题必须具备客观可验证性（Verifiability），或至少存在可量化、难以作弊的环境反馈。**

在数学形式化证明、算法复杂度、芯片与内核性能、软件工程单测、可仿真物理/生物分子指标这些领域，这个前提天然成立——因此这些领域大概率会率先进入真正意义上的“超人发现”阶段。

而一旦进入“**人类自己既做不出来、又写不出客观验证器、也无法低成本做物理实验验证**”的深水区——比如提出全新的基础科学理论范式、复杂的长周期社会与战略决策、或高度开放的原创审美——目前学术界与工业界虽然在尝试 Universal Verifiers（通用评判模型）、辩论与元验证、以及接入自动化湿实验室（Automated Wet-Lab）来把现实物理世界变成验证器，但只要裁判本身还是神经网络，就极易遭遇 **Reward Hacking**（钻评判漏洞）。

如果说 2025 年的 `pass@k` 之争帮大家看清了“纯靠静态单轮 RLVR 走不到超人智能”，那么 2026 年之后真正最硬的骨头，或许已经不再是“没有人类示范怎么学”，而是“**在没有现成客观裁判的开放世界里，我们怎么定义不会跑偏的经验与真理**？”。

---

## 8. 2026-12 实证跟进：把低比特随机舍入误差变成结构化参数空间探索

*2026-12-14 补充 · 写完上面这篇综述后，我接着做了一轮从零样本几何探针到长程全参数 RLVR 的实证实验，试图在“不依赖外部教师数据、不堆测试时搜索算力”的前提下，正面验证一个反直觉想法：**与其把低比特量化的舍入误差当作有害噪声去消除，不如把微缩放 FP4-E2M1（$G=16$）无偏随机舍入直接变成 RLVR 的参数空间探索器**。*

点下面卡片上方的 4 个标签，可以交互看完核心几何直觉、5 组排除法结果、120 步演化折线以及与 QeRL（Huang et al., 2025）的区别：

{{< fp4-rlvr-explorer >}}

### 一句话核心发现

在 `Qwen2.5-0.5B-Instruct` 的 **5 臂 × 120 步全参数 GRPO** 长程对照（每组 15,360 条 rollout，共 76,800 条；GSM8K 训练，干净权重评测 GSM8K Dev 与未见过的 OOD MATH-500 Level 1–3）中，我们通过严格的排除法把“谁在起作用”彻底拆清：

1. **标准 GRPO 清晰复现后期 `pass@16` 坍缩**：策略熵塌缩到 $0.077$ 后，GSM8K $\text{pass@1}$ 虽涨到 $56.25\%$，但 **$\text{pass@16}$ 从 Step 40 的 $93.0\%$ 暴跌 $-13.0\text{ pp}$ 至 $80.0\%$**，`Base=0` 难题破冰从 $24/30$ 腰斩至 $13/30$，OOD $\text{pass@16}$ 卡死在 $66.0\%$。
2. **全层各向同性 PSN-GRPO（Bai et al., 2026）反而更差**：哪怕噪声标准差对齐（$\sigma=0.0025$），对前后关键层的无差别加噪把训练期全错死组推高到 $40.8\%$，后期 TIS 权重漂移至 $0.755$，终局 GSM8K（$79\%$）和 OOD（$65\%$）均落后于标准 GRPO。
3. **中早层（4–15 层）+ C3PO 干净锚定混采稳住训练，但连续高斯长尾仍卡住 OOD**：每组用 `2 条干净 + 2×3 条独立扰动` 轨迹并做精确 TIS / Seq-MIS 纠偏（借鉴 Venkatkrishna et al., 2026），立刻把零优势死组率从 $42\%$ 压低到 $27\%\text{–}33\%$、全程 $\text{TIS} \ge 0.975$；但若用等相对范数（$\text{rel\_frob} = 0.1325$）的连续相对高斯噪声，无界长尾仍会让训练截断翻倍（$7.0\%$ vs $3.3\%$），OOD $\text{pass@16}$ 仅 $64.0\%$。
4. **锁死完全相同的层段、C3PO 与噪声范数，只换成 FP4-E2M1 无偏随机舍入**：因为每个权重严格落在相邻两个 E2M1 格点之间（**严格有界、永不跨零反号、逐块幅值自适应、零均值无偏**），训练流畅度与干净基线持平（`boxed=96.4%`, `trunc=3.3%`），且在 **OOD MATH-500 $\text{pass@16}$ 冲到 $\underline{\mathbf{71.0\%}}$**（超等范数连续高斯 $+7.0\text{ pp}$、OOD `Base=0` 难题破冰 $+15.9\text{ pp}$，$P=0.958$）。
5. **加上 QeRL 风格的末期凸插值指数退火（Step 73–120）**：恒定满额 FP4 扰动在最后 5 步（Step 116–120）出现响应长度压缩（$224 \to 170$ tokens），拉低了域内 $\text{pass@1}$；在后 40% 步数引入保持无偏/有界/保号的凸插值指数退火 $W'(t) = W + \alpha(t)(Q_{\text{SR}}(W) - W)$（$\alpha: 1.0 \to 0.10$）配余弦学习率衰减后，**GSM8K $\text{pass@1}$ 显著修回 $+7.62\text{ pp}$**（$43.62\% \to 51.25\%$，$P=0.998$），**GSM8K $\text{pass@8}$（$79.76\%$）与 $\text{pass@16}$（$86.0\%$，单调上升 $83 \to 85 \to 86\%$）双双拿下全 5 组第一**，同时 OOD $\text{pass@16}$ 保持 $69.0\%$ 全面领先所有基线。

![阶段二 5-Arm 120 步全参数 RLVR 评测演化折线图](/blog/figures/beyond-rlvr-pass-at-k-boundary/02-fp4-rlvr-eval-curves.png)
*图 2. 阶段二 5 臂 120 步全参数 RLVR 干净权重评测演化（GSM8K Dev 100 题 × 16 采样 + OOD MATH-500 L1–3 100 题 × 16 采样）。上排可见标准 GRPO 的后期 $\text{pass@16}$ 塌陷与 `ExpAnneal` 的单调登顶及 $\text{pass@1}$ 修复；下排可见两套 FP4-SR 方案包揽 OOD $\text{pass@16}$ 前二。本文绘制。*

![阶段二 5-Arm 120 步训练动力学折线图](/blog/figures/beyond-rlvr-pass-at-k-boundary/03-fp4-rlvr-training-dynamics.png)
*图 3. 阶段二 120 步训练期动力学（7 步滑动平均 + 原始轨迹）。中早层 C3PO 将零优势死组率压低 $10\text{–}15\text{ pp}$ 且保持 $\text{TIS} \approx 0.98\text{–}1.00$；Step 72 启动指数退火后，`ExpAnneal` 的 TIS 平滑收敛至 $1.000$，响应长度稳守 $260\text{–}270$ tokens，彻底消除恒定臂在 Step 116–120 的长度坍缩。本文绘制。*

### Step 120 终局核心对比速览

> 前 2 行为前人基线（标注出处），后 3 行为本文等范数消融与两套 FP4-SR 方案；下划线加粗标出每列最优。

| 方法（Step 120 干净权重评测） | GSM8K `p@1` ↑ | GSM8K `p@8` ↑ | GSM8K `p@16` ↑ | GSM8K `B0` 破冰 ↑ | OOD `p@16` ↑ | OOD `B0` 破冰 ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| GRPO [Shao et al., 2024] | $\underline{\mathbf{56.25\%}}$ | 77.22% | 80.0% | 13/30 (43.3%) | 66.0% | 14/44 (31.8%) |
| PSN-GRPO [Bai et al., 2026] | 50.62% | 74.18% | 79.0% | 14/30 (46.7%) | 65.0% | 14/44 (31.8%) |
| Mid-Rel-Gauss + C3PO（等范数消融） | 50.75% | 77.50% | 83.0% | 14/30 (46.7%) | 64.0% | 11/44 (25.0%) |
| **Mid-FP4-SR + C3PO (Const)** | 43.62% | 76.41% | 84.0% | $\underline{\mathbf{18/30}}$ ($\underline{\mathbf{60.0\%}}$) | $\underline{\mathbf{71.0\%}}$ | $\underline{\mathbf{18/44}}$ ($\underline{\mathbf{40.9\%}}$) |
| **Mid-FP4-SR + C3PO + ExpAnneal** | 51.25% | $\underline{\mathbf{79.76\%}}$ | $\underline{\mathbf{86.0\%}}$ | 17/30 (56.7%) | 69.0% | 15/44 (34.1%) |

{{< details "展开补充：1.5B 零样本几何探针与 Step 120 配对 Bootstrap 显著性细节" >}}
1. **前期 1.5B 零样本几何探针（`Qwen2.5-Math-1.5B`，AIME24 30 题 + AMC23 20 题，8 臂 × 32 采样 = 12,800 rollouts）**：
   - 在等范数下，FP4-E2M1 无偏随机舍入（自然 $\sigma_{\text{eff}} = 0.00532$）相对全层各向同性 PSN（$\sigma = 0.005$）在 $\text{pass@32}$ 上高出 **$+10.0\text{ pp}$**（$44.0\%$ vs $34.0\%$，10,000 次配对 bootstrap 95% CI `[0.0, +20.0]`，$P = 0.967$），并同时压过高温动作探索（$T=1.3$ 的 $\text{pass@1}=4.81\%, \text{pass@32}=42.0\%$）。
   - 在高压（$\sigma = 0.009$）消融中，仅扰动中早层 `layers 4–15` 把循环乱码率压低 $9\times$（$0.2\%$ vs $1.8\%$）、截断率压至全实验最低（$27.2\%$）；而精确保谱旋转（奇异值漂移仅 $3.29\times 10^{-5}$）截断率反升至 $44.2\%$，说明保住末层残差流方向对齐比单纯锁奇异值更关键。
2. **阶段二 Step 120 关键配对 Bootstrap（10,000 次重采样）**：
   - `ExpAnneal` vs `Const FP4-SR`（GSM8K `p@1`）：$+7.62\text{ pp}$，95% CI `[+2.31, +13.12]`，$P = 0.9976$；
   - `ExpAnneal` vs `PSN-GRPO`（GSM8K `p@8` / `p@16`）：$+5.59\text{ pp}$（95% CI `[+0.01, +11.49]`，$P = 0.9753$，双侧 $p \lt 0.05$）/ $+7.00\text{ pp}$（95% CI `[+0.00, +15.00]`，$P = 0.9583$）；
   - `Const FP4-SR` vs `Mid-Rel-Gauss`（OOD `p@16` / `Base=0`）：$+7.00\text{ pp}$（$P = 0.9483$）/ $+15.91\text{ pp}$（95% CI `[+0.00, +31.82]`，$P = 0.9583$）；
   - **坦诚边界**：阶段二评测样本为单种子 $N = 100$ 题，二值 $\text{pass@16}$ 的 95% 置信区间宽度约 $\pm 7\text{–}8\text{ pp}$，下一步仍需在全量 MATH-500 / GSM8K test 与更大模型（1.5B / 7B）上做多种子验证。
{{< /details >}}

---

## 参考资料

- Yang Yue, Zhiqi Chen, Rui Lu, Andrew Zhao, Zhaokai Wang, Shiji Song, Gao Huang (2025), *Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?*, NeurIPS 2025 ([Proceedings PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/537d5aa768c2d534016a4d06f87bc8fb-Paper-Conference.pdf) · [arXiv:2504.13837](https://arxiv.org/abs/2504.13837))
- Fang Wu, Weihao Xuan, Ximing Lu, Mingjie Liu, Yi Dong, Zaid Harchaoui, Yejin Choi (2025), *The Invisible Leash: Why RLVR May or May Not Escape Its Origin* ([arXiv:2507.14843](https://arxiv.org/abs/2507.14843))
- Lifan Yuan, Weize Chen, Yuchen Zhang, Ganqu Cui, Hanbin Wang, Ziming You, Ning Ding, Zhiyuan Liu, Maosong Sun, Hao Peng (2025), *From $f(x)$ and $g(x)$ to $f(g(x))$: LLMs Learn New Skills in RL by Composing Old Ones* ([arXiv:2509.25123](https://arxiv.org/abs/2509.25123))
- Mingjie Liu, Shizhe Diao, Ximing Lu, Jian Hu, Xin Dong, Yejin Choi, Jan Kautz, Yi Dong (2025), *ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models* ([arXiv:2505.24864](https://arxiv.org/abs/2505.24864))
- Zhipeng Chen, Xiaobo Qin, Youbin Wu, Yue Ling, Qinghao Ye, Wayne Xin Zhao, Guang Shi (2025), *Pass@k Training for Adaptively Balancing Exploration and Exploitation of Large Reasoning Models* ([arXiv:2508.10751](https://arxiv.org/abs/2508.10751))
- Andrew Zhao et al. (2025), *Absolute Zero: Reinforced Self-play Reasoning with Zero Data* ([arXiv:2505.03335](https://arxiv.org/abs/2505.03335))
- Chengsong Huang et al. (2025), *R-Zero: Self-Evolving Reasoning LLM from Zero Data* ([arXiv:2508.05004](https://arxiv.org/abs/2508.05004))
- Jonas Hübotter et al. (2026), *Reinforcement Learning via Self-Distillation* (SDPO) ([arXiv:2601.20802](https://arxiv.org/abs/2601.20802))
- Google DeepMind (2025), *AlphaEvolve: A coding agent for scientific and algorithmic discovery* ([arXiv:2506.13131](https://arxiv.org/abs/2506.13131))
- Mert Yuksekgonul, Daniel Koceja, Xinhao Li, Federico Bianchi, Jed McCaleb, Xiaolong Wang, Jan Kautz, Yejin Choi, James Zou, Carlos Guestrin, Yu Sun (2026), *Learning to Discover at Test Time* (TTT-Discover) ([arXiv:2601.16175](https://arxiv.org/abs/2601.16175))
- DeepSeek-AI (2025), *DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning* ([arXiv:2511.22570](https://arxiv.org/abs/2511.22570))
- David Silver & Richard S. Sutton (2025), *Welcome to the Era of Experience* ([PDF](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf))
- Zhihong Shao et al. (2024), *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* (GRPO) ([arXiv:2402.03300](https://arxiv.org/abs/2402.03300))
- Matthias Plappert et al. (2018), *Parameter Space Noise for Exploration*, ICLR 2018 ([arXiv:1706.01905](https://arxiv.org/abs/1706.01905))
- Wei Huang, Yi-Rou Ge, Shuai Yang, et al. (2025), *QeRL: Beyond Efficiency -- Quantization-enhanced Reinforcement Learning for LLMs* ([arXiv:2510.11696](https://arxiv.org/abs/2510.11696))
- Bizhe Bai, Xinyue Wang, Peng Ye, Tao Chen (2026), *Learning to Explore with Parameter-Space Noise: A Deep Dive into Parameter-Space Noise for Reinforcement Learning with Verifiable Rewards* (PSN-RLVR) ([arXiv:2602.02555](https://arxiv.org/abs/2602.02555))
- Vatsal Venkatkrishna, Nico Carlsen Daheim, Iryna Gurevych (2026), *Parameter Exploration for RLVR via Variational Learning* (3PO / C3PO) ([arXiv:2608.09805](https://arxiv.org/abs/2608.09805))
