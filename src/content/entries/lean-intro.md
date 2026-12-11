---
title: "Lean 是什么：把数学证明写成代码，让电脑一行一行检查"
description: "AI 做数学的新闻里常见一句「证明已用 Lean 验证」。这篇讲清楚 Lean 是什么、它怎么检查证明，以及这句话能保证什么、不能保证什么。不需要数学专业背景。"
date: 2026-12-04
section: writing
---

最近谈 AI 做数学的新闻里，常能看到一句「证明已经用 Lean 验证」。这句话听上去像一锤定音，但它具体说的是什么，多数报道不会展开。

这篇文章只做一件事：给没接触过形式化证明的读者讲清楚 Lean 是什么、怎么检查证明，以及「Lean 验证过」能保证什么、不能保证什么。不需要数学专业背景。

## 一、Lean 是什么

Lean 是一门编程语言，也是一个定理证明器，又称证明助手。这类软件让人把数学证明写成代码，再由程序检查每一步是否合乎逻辑规则。官网对它的定位是开源的编程语言兼证明助手<sup><a href="#ref-1">[1]</a></sup>。

几个基本事实：

- Lean 项目 2013 年启动，主要开发者是 Leonardo de Moura，当时他在微软研究院<sup><a href="#ref-2">[2]</a></sup>。
- 现在通用的是 Lean 4，首个正式稳定版 4.0.0 发布于 2023 年 9 月 8 日<sup><a href="#ref-3">[3]</a></sup>。截至 2026 年 12 月 11 日，最新稳定版是 2026 年 11 月 16 日发布的 4.36.0，4.37.0 还在候选版阶段<sup><a href="#ref-4">[4]</a></sup>。
- 代码以 Apache 2.0 许可证开源<sup><a href="#ref-5">[5]</a></sup>。
- 目前的开发由 Lean FRO 主导。这是一个非营利机构，2023 年 7 月由 Leonardo de Moura 和 Sebastian Ullrich 创立，挂靠在 Convergent Research 之下<sup><a href="#ref-6">[6]</a></sup>。

它要解决的问题很具体。传统上，一个证明对不对，靠的是同行审稿：专家读论文，看每一步能不能说服自己。证明越长、越专门，能审的人越少，审一遍的时间越长，漏掉错误的可能也越大。形式化，就是把证明从自然语言改写成语法严格、没有歧义的形式语言：每一步推理都必须明确写出来，再交给程序逐步核对，中间任何一步跳过或用错，都通不过。

## 二、它怎么工作：一个能跑的小例子

Lean 的核心想法可以用一句话概括：**命题是一种类型，证明是这个类型的一个值。** 检查证明对不对，就成了编程语言里很常规的类型检查：核对「你给的东西」和「你说它是什么」对不对得上。

下面这段代码可以原样粘贴到 Lean 官方的在线编辑器 live.lean-lang.org 里运行，不需要安装任何东西：

```lean
example : 2 + 2 = 4 := rfl

theorem add_zero_right (n : Nat) : n + 0 = n := rfl

theorem add_zero_left (n : Nat) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]

#print axioms add_zero_left
```

逐行看：

**第一行**，冒号后面的 `2 + 2 = 4` 是命题，`:=` 后面是证明。`rfl` 的意思是「两边按定义算出来是同一个东西」。Lean 把两边都算一遍，都是 4，通过。

如果把 4 改成 5，Lean 会在这一行标红，报「类型不匹配」（Type mismatch）：你交上来的证明，证的不是你写的那个命题。它不会因为你写得很自信就放行。

**第二个定理**说：对任意自然数 n，n + 0 = n。`Nat` 是自然数。同样，一个 `rfl` 就够了，因为 Lean 里加法的定义本身就规定了「加 0 等于自己」。

**第三个定理**说 0 + n = n。看上去只是换了个顺序，但这次 `rfl` 通不过。原因是 Lean 的加法按第二个数一步步递归定义，只写了 n + 0 是多少，没写 0 + n 是多少。人觉得「显然」，Lean 不认「显然」，这一条得证明。

证明用的是数学归纳法。`by` 后面进入策略模式。所谓策略（tactic），是告诉 Lean「下一步怎么走」的指令，由 Lean 展开成底层证明：

- `induction n with`：对 n 做归纳。
- `| zero => rfl`：n 是 0 的情形，0 + 0 = 0，按定义成立。
- `| succ k ih => ...`：n 是 k + 1 的情形。`ih` 是归纳假设，即「0 + k = k 已经成立」。`rw` 是改写：先用库里已有的引理 `Nat.add_succ` 把 0 + (k + 1) 改写成 (0 + k) + 1，再用 `ih` 把里面的 0 + k 换成 k，两边就一样了。

**最后一行**让 Lean 列出这个定理用到了哪些公理（不加证明、直接当作出发点的命题）。输出是：

```
'add_zero_left' does not depend on any axioms
```

意思是这个证明没有依赖任何公理。这条命令后面还会出现，是检查别人的证明时常用的一步。

这个例子很小，但真实的形式化就是把同一件事放大几万、几百万倍：每一步都落到已有的定义和已证明的引理上，没有「易见」「同理可得」。

**电脑检查的到底是什么？** 策略写起来方便，但 Lean 并不直接信任它，而是要求生成一份完整的底层证明，交给内核检查。内核（kernel）是 Lean 里负责最终核对的那一小块程序。官方文档把内核描述为一个小而稳健的类型检查器<sup><a href="#ref-7">[7]</a></sup>。这样设计的用意是：Lean 的其余部分再复杂、再容易出错，只要内核是对的，错的证明就过不了关。内核本身是否可靠，后面会专门讲。

## 三、Mathlib 和社区

光有语言不够。要证一个现代数学定理，得先有群、环、拓扑空间、测度这些概念的定义，以及关于它们的大量基础定理。没人愿意每次从自然数加法重新搭起。

Mathlib 就是这个地基。它是 Lean 的数学库，一个由社区推动的项目，目标是建一个统一的、用 Lean 形式化的数学库<sup><a href="#ref-8">[8]</a></sup>。按 Mathlib 官网统计页的数字（2026 年 12 月 11 日读取，页面未标更新日期），库里有约 14.3 万条定义、29.9 万条定理，贡献者 772 人<sup><a href="#ref-9">[9]</a></sup>。它同样以 Apache 2.0 开源<sup><a href="#ref-10">[10]</a></sup>。

「统一」是关键词。库里所有内容共用同一套定义，代数的结果可以直接用在分析里。进库的代码要经过人工审查，所以 Mathlib 里的定义通常被当作可信的基准。

社区日常讨论主要在 Lean 的 Zulip 聊天室（leanprover.zulipchat.com）<sup><a href="#ref-8">[8]</a></sup>。

在 AI 进场之前，这个社区已经做过几个有分量的形式化项目：

- **液态张量实验（Liquid Tensor Experiment）**：菲尔兹奖得主 Peter Scholze 对自己一个关键定理的证明不够放心，公开请人形式化。项目由 Johan Commelin 主持，2022 年 7 月 14 日完成<sup><a href="#ref-11">[11]</a></sup>。
- **多项式 Freiman–Ruzsa 猜想（PFR）**：2023 年 11 月，陶哲轩与 Yael Dillies、Bhavik Mehta 发起协作项目，用 Lean 4 把这个猜想的证明形式化<sup><a href="#ref-12">[12]</a></sup>。
- **费马大定理**：Kevin Buzzard 在帝国理工主持一个多人协作的开源项目，由英国工程与自然科学研究理事会（EPSRC）资助，目标是形式化费马大定理的证明<sup><a href="#ref-13">[13]</a></sup>。

这些项目的共同点是慢：一个定理，一群人，以月和年计。

## 四、为什么 AI 做数学让它变得重要

大语言模型写的证明有个老问题：读起来通顺，但可能在某一步悄悄出错，而且错得很像对的。让人去审，成本很高，尤其当模型一次产出几十页、几百篇的时候。

Lean 提供了一个不靠「读起来像不像」的判据：让模型直接输出 Lean 代码，或者把它的自然语言证明翻译成 Lean 代码（这一步叫自动形式化，autoformalization），然后编译。过了就是过了，没过会指出卡在哪一行。这个判据还能当训练信号：证明对还是错，由程序给出明确判定，正好拿来给模型做奖励。

按时间看几件事（都只列各方自己公开的说法，出处见文末）：

- **2024 年 7 月**，Google DeepMind 公布 AlphaProof。它在 Lean 里证明命题，与 AlphaGeometry 2 合起来，在当年国际数学奥林匹克（IMO）的 6 道题里解出 4 道，得 28 分（满分 42），相当于银牌。DeepMind 自己写明，题目先由人工翻译成形式语言再交给系统；有的题用了几分钟，有的最多用了三天<sup><a href="#ref-14">[14]</a></sup>。
- **2025 年 7 月**，同一届 IMO 出现两条路线。DeepMind 的 Gemini Deep Think 得 35 分，达到金牌线，全程用自然语言作答，不经过 Lean<sup><a href="#ref-15">[15]</a></sup>。Harmonic 公司的 Aristotle 也宣布达到金牌水平，证明经 Lean 4 形式化验证<sup><a href="#ref-16">[16]</a></sup>。Lean 并非 AI 做数学的唯一路线，它提供的是「可机器检查」这一项。
- **2026 年 1 月**，一篇 arXiv 文章整理了埃尔德什（Erdős）第 728 号问题的解决过程：由 OpenAI 的 GPT-5.2 Pro 和 Harmonic 的 Aristotle 配合完成，最终得到一份 Lean 证明。文章摘要称，这被认为是第一个由 AI 系统完全自主解决的埃尔德什问题<sup><a href="#ref-17">[17]</a></sup>。
- **2026 年 9 月 4 日**，Anthropic 宣布 Claude 在基本自主的情况下，用 11 天完成了费马大定理的完整 Lean 形式化，代码约 1300 万行，建立在 Mathlib、帝国理工的费马大定理项目等已有人工成果之上<sup><a href="#ref-18">[18]</a></sup>。Kevin Buzzard 当天发文说，他编译了代码并用工具核对过，结果成立；同时他认为，这项工作忠实复现的是已有文献里的证明，在数学上几乎没有带来新东西，变的是人们对自动形式化能做到什么程度的认识<sup><a href="#ref-19">[19]</a></sup>。
- **2026 年 11 月 21 日**，Lean FRO 与 Mathlib Initiative 发表联合声明，称 Levent Alpöge 前一天以 Lean 代码库形式发布了黎曼猜想的证明，约 1700 万行，并称经社区核查，他们对命题和证明的正确性有充分信心<sup><a href="#ref-20">[20]</a></sup>。这是声明方的结论。证明里的新想法是什么、数学界怎么消化，声明里也说，这些还有待后续工作。

把这几条放在一起看，变化主要在速度：原来一群人要做几年的形式化，现在模型可以在几天到几周内产出。Lean 的角色从「数学家核对自己工作的工具」，变成了「AI 产出能不能被采信的检查口」。

这不等于数学家被取代。上面几件事里，命题由谁来提、定义对不对、结果有没有意义，仍然是人在判断。对发布成果的一方，要求其实很朴素：先保证它是对的，并且让别人能看到、能核对。

## 五、「Lean 验证过」不能保证什么

形式化之后，也不能说百分之百排除了问题。Kevin Buzzard 在 2026 年 11 月 12 日的一篇博客里列出了四个该问的问题<sup><a href="#ref-21">[21]</a></sup>。下面按这个框架讲，例子尽量给能跑的。

### 1. Lean 里的命题，是不是你以为的那个命题

这是最要紧的一条。Lean 只检查「证明是否证出了写下的命题」，不检查「写下的命题是不是人们心里想的那个」。

Buzzard 举的例子是这样一段代码：

```lean
import Mathlib

def FermatsLastTheorem : Prop :=
  ∀ a b c n : ℕ, n ≥ 3 → a^n + b^n ≠ c^n
```

读起来是费马大定理：n ≥ 3 时 aⁿ + bⁿ ≠ cⁿ。它能通过编译，却是一个假命题，因为 Lean 里自然数 ℕ 包含 0，而 0³ + 0³ = 0³。原定理要求 a、b、c 都是正整数，这里漏了。

这一点可以让 Lean 自己确认。接着上面的代码再写两行，同样通过编译：

```lean
example : ¬ FermatsLastTheorem :=
  fun h => h 0 0 0 3 (by decide) rfl
```

这两行证明的是「上面那个命题不成立」。

反过来的情况更隐蔽：命题写偏了，变成一句怎么都成立、却什么也没说的话。比如：

```lean
theorem looks_impressive (n : Nat) (h : n < 0) : n = 42 :=
  absurd h (Nat.not_lt_zero n)
```

这个定理说：任何小于 0 的自然数都等于 42。Lean 判它正确，`#print axioms` 也显示不依赖任何公理。但没有自然数小于 0，前提永远不成立，整个定理什么也没说。

小例子里一眼能看穿，大定理就不一定了：命题本身可能依赖几千行定义，定义里错一处，证出来的就是另一件事。Buzzard 在同一篇文章里提到，OpenAI 10 月公布的 722 篇数学论文中，约 45% 附了 Lean 代码。在附了代码的约 290 篇里，按他的统计，有 38 篇左右的代码没有陈述论文主定理，写的只是中间结果。他同时说明，OpenAI 并没有声称那些代码证明了主定理<sup><a href="#ref-21">[21]</a></sup>。

所以看到「已用 Lean 验证」，第一个该问的是：被验证的那条命题原文是什么，有没有懂行的人读过它和它依赖的定义。

### 2. 有没有留空、有没有偷加公理

Lean 里有个关键字 `sorry`，意思是「这一步先欠着」。带 `sorry` 的文件照样能编译，只是给个警告。另外，任何人都可以用 `axiom` 声明一条新公理，包括直接把要证的结论声明成公理。

检查办法是前面出现过的 `#print axioms`。官方文档的说法是：输出里应该只出现三条标准公理 `propext`、`Classical.choice`、`Quot.sound`；出现 `sorryAx` 说明证明没写完，出现别的名字说明有人自己加了公理<sup><a href="#ref-22">[22]</a></sup>。

### 3. 代码有没有在别处动手脚

证明文件可能有几百万行，没人会全读。理论上，里面可以藏一段代码悄悄改掉某个符号的含义。针对这一点，Lean 官方提供了一个叫 comparator 的工具：先把命题单独写进只依赖可信库的文件里，再核对「被证明的那条」和「这一条」是否完全一致，并确认只用了标准公理<sup><a href="#ref-22">[22]</a></sup>。上面提到的费马大定理和黎曼猜想两次核查，按公开说明都用了它<sup><a href="#ref-18">[18]</a></sup><sup><a href="#ref-20">[20]</a></sup>。

### 4. Lean 自己会不会出错

会，而且今年出过。

2026 年 7 月 25 日，有人发布了一个 Lean 代码库，声称否证了著名的未解问题考拉兹猜想。这段代码在 AI 协助下生成，能通过 Lean 内核。7 月 28 日，Kiran Gopinathan 提交了漏洞报告，把问题精简成一段很短的代码，能在 Lean 里「证明」假命题。修复当天合入，并发布了 4.32.2 版本<sup><a href="#ref-23">[23]</a></sup><sup><a href="#ref-24">[24]</a></sup>。Leonardo de Moura 在复盘里说，这是内核实现上的漏洞，不是 Lean 逻辑体系本身的漏洞；那份「否证」还同时通过了一个独立检查器的旧版本，原因是该检查器恰好有另一个不相关的漏洞<sup><a href="#ref-25">[25]</a></sup>。考拉兹猜想至今仍未解决。

之后 Lean 团队做了一轮专门排查，其中用到 OpenAI 的内部模型来找漏洞，8 月 21 日发布的 4.33.1 一并修复了查出的若干内核和运行时问题<sup><a href="#ref-26">[26]</a></sup><sup><a href="#ref-27">[27]</a></sup>。10 月发布的 4.35.0 开始附带多个独立实现的内核，可以用一条命令让它们各查一遍；其中一个内核带有机器检查过的一致性证明（相对于集合论而言）<sup><a href="#ref-28">[28]</a></sup>。

这件事有两面。一面是：「通过 Lean 内核」不是绝对的保证，软件会有漏洞，AI 生成的证明还可能专门撞上漏洞。另一面是：漏洞被发现、被公开、被修复，之后又多了几层交叉检查。同一个假证明要同时骗过几个用不同语言写的独立内核，难度高得多。但「高得多」不等于「不可能」，官方文档也把「所有检查器共有的实现漏洞」「Lean 的逻辑本身是否可靠」列为仍然排除不了的风险<sup><a href="#ref-22">[22]</a></sup>。

### 5. 证明是对的，不等于有人懂了

最后一条不是技术问题。一份 1300 万行、名字都是机器起的 Lean 代码，可以是完全正确的，同时没有任何人读得懂。Anthropic 那个代码库的说明里写了一句：工具查不了每个中间定理的意思是否和它的名字相符<sup><a href="#ref-29">[29]</a></sup>。Buzzard 还提醒过另一种情形：Lean 证明是对的，不代表随附 PDF 论文里的证明也是对的，两者可能已经走岔了<sup><a href="#ref-21">[21]</a></sup>。

数学证明的用处不只是确认「这句话为真」，还在于让人知道为什么。Lean 管前一半。

## 六、想上手，从哪里开始

下面的资源都列在 Lean 官网的学习页上<sup><a href="#ref-30">[30]</a></sup>，按投入从小到大排列：

1. **先不装，在浏览器里试**：打开 live.lean-lang.org，把第二节的代码贴进去。光标移到各行时，右侧会显示 Lean 当前「还要证什么」；试着把 4 改成 5，看看报错。
2. **自然数游戏（Natural Number Game）**：一个网页闯关游戏，从零开始证明自然数的加法和乘法性质。不用安装，也不要求会编程，是公认最平缓的入口。第二节里的 0 + n = n，就是它开头几关的内容。
3. **按背景选一本书**（都是英文，免费在线阅读）：
   - 想学数学形式化：*Mathematics in Lean*，配合 Mathlib 讲。
   - 想弄清原理：*Theorem Proving in Lean 4*，讲底层的类型论和证明写法。
   - 想把它当编程语言用的程序员：*Functional Programming in Lean*。
   - 没写过严格证明的：*The Mechanics of Proof*，从怎么写证明讲起。
4. **装到本机**：官方推荐的做法是先安装 VS Code，再装 Lean 4 扩展（ID 为 `leanprover.lean4`），按弹出的向导完成设置<sup><a href="#ref-31">[31]</a></sup>。
5. **有问题去 Zulip 问**：leanprover.zulipchat.com，有专门的新手频道。

要有心理准备：Lean 的学习曲线并不平缓。读懂别人写的命题，比自己写出证明容易得多。对多数读者来说，前者已经够用：下次看到「已用 Lean 验证」，能找到那条命题，看它说的是不是标题里那件事。

## 参考资料

<span id="ref-1"></span>[1] Lean 官网首页：<https://lean-lang.org/>

<span id="ref-2"></span>[2] Wikipedia, Lean (proof assistant)：<https://en.wikipedia.org/wiki/Lean_(proof_assistant>)

<span id="ref-3"></span>[3] Lean 4.0.0 发布说明：<https://lean-lang.org/doc/reference/latest/releases/v4.0.0/>

<span id="ref-4"></span>[4] Lean 发布说明索引：<https://lean-lang.org/doc/reference/latest/releases/>

<span id="ref-5"></span>[5] Lean 4 代码仓库：<https://github.com/leanprover/lean4>

<span id="ref-6"></span>[6] Lean FRO 介绍：<https://lean-lang.org/fro/about>

<span id="ref-7"></span>[7] Lean 语言参考 · 内核一节：<https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/>

<span id="ref-8"></span>[8] Lean 社区网站：<https://leanprover-community.github.io/>

<span id="ref-9"></span>[9] Mathlib 统计页：<https://mathlib.org/mathlib_stats.html>

<span id="ref-10"></span>[10] Mathlib 代码仓库：<https://github.com/leanprover-community/mathlib4>

<span id="ref-11"></span>[11] 液态张量实验完成公告（2022-07-15）：<https://leanprover-community.github.io/blog/posts/lte-final/>

<span id="ref-12"></span>[12] 陶哲轩博客（2023-11-18）：<https://terrytao.wordpress.com/2023/11/18/formalizing-the-proof-of-pfr-in-lean4-using-blueprint-a-short-tour/>

<span id="ref-13"></span>[13] 帝国理工 FLT 项目：<https://imperialcollegelondon.github.io/FLT/>

<span id="ref-14"></span>[14] Google DeepMind 博客（2024-07-25）：<https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/>

<span id="ref-15"></span>[15] Google DeepMind 博客（2025-07-21）：<https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/>

<span id="ref-16"></span>[16] Harmonic 新闻稿（2025-07-28）：<https://www.harmonic.fun/news/imo-ios/>

<span id="ref-17"></span>[17] Nat Sothanaphan, *Resolution of Erdős Problem #728: a writeup of Aristotle's Lean proof*（arXiv:2601.07421，2026-01-12 首次提交）：<https://arxiv.org/abs/2601.07421>

<span id="ref-18"></span>[18] Anthropic, *Formalizing Fermat's Last Theorem*（2026-09-04）：<https://www.anthropic.com/research/formalizing-fermats-last-theorem>

<span id="ref-19"></span>[19] Kevin Buzzard, *FLT: Anthropic has beaten me to it*（2026-09-04）：<https://xenaproject.wordpress.com/2026/09/04/flt-anthropic-has-beaten-me-to-it/>

<span id="ref-20"></span>[20] Lean FRO 与 Mathlib Initiative 联合声明（2026-11-21）：<https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

<span id="ref-21"></span>[21] Kevin Buzzard, *"…and the proof is checked in Lean"*（2026-11-12）：<https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/>

<span id="ref-22"></span>[22] Lean 语言参考 · Validating a Lean Proof：<https://lean-lang.org/doc/reference/latest/ValidatingProofs/>

<span id="ref-23"></span>[23] Lean 4 issue #14576：<https://github.com/leanprover/lean4/issues/14576>

<span id="ref-24"></span>[24] Lean 4.32.2 发布说明（2026-07-28）：<https://lean-lang.org/doc/reference/latest/releases/v4.32.2/>

<span id="ref-25"></span>[25] Leonardo de Moura, *Postmortem for Kernel Soundness Bug #14576*（2026-08-01）：<https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/>

<span id="ref-26"></span>[26] Leonardo de Moura, *Postmortem for the Kernel Soundness Bug Hunt*（2026-08-24）：<https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/>

<span id="ref-27"></span>[27] Lean 4.33.1 发布说明（2026-08-21）：<https://lean-lang.org/doc/reference/latest/releases/v4.33.1/>

<span id="ref-28"></span>[28] Leonardo de Moura, *Lean Now Ships with Verified Kernels*（2026-10-15）：<https://leodemoura.github.io/blog/2026-10-15-lean-now-ships-with-verified-kernels/>

<span id="ref-29"></span>[29] Anthropic FLT 代码仓库说明：<https://github.com/anthropics/fermats-last-theorem>

<span id="ref-30"></span>[30] Lean 官方学习页：<https://lean-lang.org/learn/>

<span id="ref-31"></span>[31] Lean 官方安装页：<https://lean-lang.org/install/>
