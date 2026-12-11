---
title: "「Lean 验证过」这句话，到底保证了什么"
description: "最近谈 AI 做数学的新闻里，常能看到「证明已经用 Lean 验证」。这篇讲清楚 Lean 是什么、它怎么检查证明，以及「Lean 验证过」能保证什么、不能保证什么，附一个能在浏览器里跑的小例子。"
date: 2026-12-04
section: writing
---

今年 7 月，有人发布了一段 Lean 代码，声称否证了著名的考拉兹猜想。这段代码通过了 Lean 的检查，可考拉兹猜想至今没有解决——出错的是 Lean 自己<sup><a href="#ref-1">[1]</a></sup><sup><a href="#ref-2">[2]</a></sup>。

最近谈 AI 做数学的新闻里，常能看到一句「证明已经用 Lean 验证」。这篇文章写给没接触过形式化证明的读者，不需要数学专业背景，想讲清楚三件事：Lean 是什么，它怎么检查证明，以及「Lean 验证过」能保证什么、不能保证什么。

## 一、Lean 让电脑逐行检查数学证明

传统上，一个证明对不对，靠的是同行审稿：专家把论文读下来，看每一步能不能说服自己。可证明越长、越专门，能审的人就越少，漏掉错误的可能也越大。

Lean 换了个办法。它是一门编程语言，也是一个证明助手<sup><a href="#ref-3">[3]</a></sup>。用它的时候，人要把证明从自然语言改写成语法严格、没有歧义的代码，每一步推理都明确写出来，再交给程序逐步核对。中间只要跳过或用错一步，都通不过。这种改写叫形式化。

Lean 这个项目由 Leonardo de Moura 在 2013 年启动，现在由他参与创立的非营利机构 Lean FRO 主导开发<sup><a href="#ref-4">[4]</a></sup>。目前通用的版本是 Lean 4，2023 年 9 月发布首个稳定版，代码开源<sup><a href="#ref-5">[5]</a></sup><sup><a href="#ref-6">[6]</a></sup>。

不过，光有语言还不够。要证明现代数学定理，得先有群、环、拓扑空间这些概念的定义，以及大量基础定理。这个地基就是社区共建的 Lean 数学库 Mathlib<sup><a href="#ref-7">[7]</a></sup>。到 2026 年 12 月 11 日，库里已经有约 14.3 万条定义和 29.9 万条定理，贡献者 772 人<sup><a href="#ref-8">[8]</a></sup>。进库的代码要经过人工审查，所以里面的定义通常被当作可信的基准。

## 二、一个小例子：人觉得「显然」的，Lean 也要你证

Lean 的核心想法一句话就能说完：**命题是一种类型，证明是这个类型的一个值。** 这么一来，检查证明就成了编程语言里很常规的类型检查：核对「你给的东西」和「你说它是什么」对不对得上。

下面这段代码不用安装任何东西，直接原样粘贴到 Lean 官方的在线编辑器 live.lean-lang.org 里就能运行：

```lean
example : 2 + 2 = 4 := rfl

theorem add_zero_right (n : Nat) : n + 0 = n := rfl

theorem add_zero_left (n : Nat) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]

#print axioms add_zero_left
```

第一行说的是 2 + 2 = 4：冒号后面是命题，`:=` 后面是证明，其中 `rfl` 的意思是「两边按定义算出来是同一个东西」。要是把 4 改成 5，Lean 就会把这一行标红，报「类型不匹配」（Type mismatch）。

第二个定理是 n + 0 = n，里面的 `Nat` 指自然数。这里一个 `rfl` 就够了，因为 Lean 的加法定义本身就规定了「加 0 等于自己」。

可到了第三个定理，把顺序换成 0 + n = n，`rfl` 却通不过。这是因为 Lean 的加法按第二个数一步步递归定义，只写了 n + 0 是多少。人觉得显然，Lean 不认「显然」，所以只能用数学归纳法来证：`induction n` 会对 n 做归纳，n 是 0 的情形按定义成立；n 是 k + 1 的情形，则用库里的引理 `Nat.add_succ` 和归纳假设 `ih` 把两边改写成一样。

最后一行让 Lean 列出这个定理用到了哪些公理，也就是不加证明、直接当作出发点的命题。输出是：

```
'add_zero_left' does not depend on any axioms
```

这条命令后面还会用到。

真实的形式化，就是把同一件事放大几百万倍。写证明时可以用各种简便指令，但最后都要展开成完整的底层证明，交给 Lean 里叫「内核」的一小块程序核对。官方文档把内核描述为一个小而稳健的类型检查器<sup><a href="#ref-9">[9]</a></sup>。这么设计的用意是：只要内核是对的，Lean 其余部分再复杂，错的证明也过不了关。

## 三、AI 写的证明越来越多，Lean 成了检查口

大语言模型写的证明有个老问题：读起来通顺，却可能在某一步悄悄出错，而且错得很像对的。靠人去审成本很高，尤其是模型一次产出几十页、几百篇的时候。Lean 提供的办法不看「像不像」：让模型直接写 Lean 代码，或者把自然语言证明翻译成 Lean 代码，再拿去编译，过了就是过了。

这两年陆续出了几件事，都是各方自己公开的说法：

- 2024 年 7 月，Google DeepMind 的 AlphaProof 在 Lean 里作答，和 AlphaGeometry 2 一起，在国际数学奥林匹克（IMO）的 6 道题里解出 4 道，相当于银牌，不过题目是先由人工翻译成形式语言的<sup><a href="#ref-10">[10]</a></sup>。
- 2025 年的 IMO 出现了两条路线：DeepMind 的 Gemini Deep Think 全程用自然语言作答，达到金牌线<sup><a href="#ref-11">[11]</a></sup>；Harmonic 公司的 Aristotle 也宣布达到金牌水平，证明经过 Lean 4 验证<sup><a href="#ref-12">[12]</a></sup>。所以 Lean 不是唯一的路，它提供的是「能让机器检查」这一项。
- 2026 年 9 月 4 日，Anthropic 宣布，Claude 在基本自主的情况下，用 11 天完成了费马大定理的完整 Lean 形式化，约 1300 万行代码，建立在 Mathlib 等已有人工成果之上<sup><a href="#ref-13">[13]</a></sup>。数学家 Kevin Buzzard 在帝国理工主持费马大定理形式化项目<sup><a href="#ref-14">[14]</a></sup>，他当天发文说，自己编译并核对过，结果成立，但也指出这项工作复现的是已有文献里的证明，数学上几乎没带来新东西<sup><a href="#ref-15">[15]</a></sup>。

原来一群人要做几年的形式化，现在模型几天到几周就能做出来。Lean 的角色也跟着变了，从「数学家核对自己工作的工具」，变成了「AI 的产出能不能被采信的检查口」。

## 四、「Lean 验证过」也有管不到的地方

即便完成了形式化，也不能说百分之百没问题。Buzzard 在 11 月的一篇博客里列了几个该问的问题<sup><a href="#ref-16">[16]</a></sup>，最要紧的是下面这几条。

**命题是不是你以为的那个。** Lean 只检查证明有没有证出写下的命题，至于写下的这条是不是人心里想的那个，它不管。Buzzard 举过这样一个例子：

```lean
import Mathlib

def FermatsLastTheorem : Prop :=
  ∀ a b c n : ℕ, n ≥ 3 → a^n + b^n ≠ c^n
```

这段定义读起来是费马大定理，也能通过编译，却是个假命题——因为 Lean 的自然数 ℕ 包含 0，而 0³ + 0³ = 0³，原定理要求的「正整数」在这里漏掉了。只要再写两行，Lean 自己就能证明它不成立：

```lean
example : ¬ FermatsLastTheorem :=
  fun h => h 0 0 0 3 (by decide) rfl
```

这种小例子一眼就能看穿，但大定理的命题可能依赖几千行定义，只要错了一处，证出来的就是另一件事。所以看到「已用 Lean 验证」，先该问两句：被验证的那条命题原文是什么，有没有懂行的人读过。

**有没有留空、偷加公理。** 在 Lean 里写一个 `sorry`，意思就是「这一步先欠着」，文件照样能通过编译；任何人还可以用 `axiom`，把要证的结论直接声明成公理。检查办法就是前面提到的 `#print axioms`：按官方文档的说法，输出里应该只有 `propext`、`Classical.choice`、`Quot.sound` 这三条标准公理<sup><a href="#ref-17">[17]</a></sup>。而如果证明文件有几百万行、没人能全部读完，官方还提供了一个叫 comparator 的工具，用来核对被证明的命题和单独写下的那条是否完全一致<sup><a href="#ref-17">[17]</a></sup>。

**Lean 自己也会出错。** 开头的考拉兹事件就是一例。7 月 28 日，Kiran Gopinathan 提交漏洞报告，把问题精简成一段很短的代码，靠它就能在 Lean 里「证明」假命题；修复在当天合入，并发布了 4.32.2 版<sup><a href="#ref-1">[1]</a></sup><sup><a href="#ref-18">[18]</a></sup>。Leonardo de Moura 在复盘里说，这是内核实现上的漏洞，不是 Lean 逻辑体系本身的问题<sup><a href="#ref-2">[2]</a></sup>。

之后 Lean 团队又专门排查了一轮<sup><a href="#ref-19">[19]</a></sup>，从 10 月起还附带了多个独立实现的内核，可以让它们各查一遍<sup><a href="#ref-20">[20]</a></sup>。这样一来，同一个假证明想同时骗过几个独立内核，难度要高得多，但官方文档也把「所有检查器共有的实现漏洞」列为仍然排除不了的风险<sup><a href="#ref-17">[17]</a></sup>。

**证明对了，不等于有人懂了。** 一份 1300 万行的代码，可以完全正确，却没有人读得懂。Anthropic 那个代码库的说明里也写了，工具查不了每个中间定理的意思是不是和它的名字相符<sup><a href="#ref-21">[21]</a></sup>。数学证明的用处不只是确认一句话为真，还在于让人知道为什么。Lean 管的是前一半。

## 五、想自己试试，先打开浏览器

最省事的入口有两个，都不用安装<sup><a href="#ref-22">[22]</a></sup>。一个是直接打开 live.lean-lang.org，贴上第二节的代码，把 4 改成 5，看看它报什么错。另一个是「自然数游戏」（Natural Number Game），这是个网页闯关游戏，从零开始证明自然数加法和乘法的性质，第二节里的 0 + n = n 就是它开头几关的内容。

要是想往深里学，Lean 官网的学习页按背景列了几本免费的英文教材，遇到问题也可以去 Zulip 聊天室 leanprover.zulipchat.com 的新手频道问<sup><a href="#ref-7">[7]</a></sup>。

不过要有心理准备，Lean 的学习曲线并不平缓。对多数人来说，能读懂别人写的命题其实就够用了。下次再看到「已用 Lean 验证」，找到那条命题，看看它说的是不是标题里那件事。

## 参考资料

<span id="ref-1"></span>[1] Lean 4 issue #14576：<https://github.com/leanprover/lean4/issues/14576>

<span id="ref-2"></span>[2] Leonardo de Moura, *Postmortem for Kernel Soundness Bug #14576*（2026-08-01）：<https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/>

<span id="ref-3"></span>[3] Lean 官网首页：<https://lean-lang.org/>

<span id="ref-4"></span>[4] Lean FRO 介绍：<https://lean-lang.org/fro/about>

<span id="ref-5"></span>[5] Lean 4.0.0 发布说明：<https://lean-lang.org/doc/reference/latest/releases/v4.0.0/>

<span id="ref-6"></span>[6] Lean 4 代码仓库：<https://github.com/leanprover/lean4>

<span id="ref-7"></span>[7] Lean 社区网站：<https://leanprover-community.github.io/>

<span id="ref-8"></span>[8] Mathlib 统计页：<https://mathlib.org/mathlib_stats.html>

<span id="ref-9"></span>[9] Lean 语言参考 · 内核一节：<https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/>

<span id="ref-10"></span>[10] Google DeepMind 博客（2024-07-25）：<https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/>

<span id="ref-11"></span>[11] Google DeepMind 博客（2025-07-21）：<https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/>

<span id="ref-12"></span>[12] Harmonic 新闻稿（2025-07-28）：<https://www.harmonic.fun/news/imo-ios/>

<span id="ref-13"></span>[13] Anthropic, *Formalizing Fermat's Last Theorem*（2026-09-04）：<https://www.anthropic.com/research/formalizing-fermats-last-theorem>

<span id="ref-14"></span>[14] 帝国理工 FLT 项目：<https://imperialcollegelondon.github.io/FLT/>

<span id="ref-15"></span>[15] Kevin Buzzard, *FLT: Anthropic has beaten me to it*（2026-09-04）：<https://xenaproject.wordpress.com/2026/09/04/flt-anthropic-has-beaten-me-to-it/>

<span id="ref-16"></span>[16] Kevin Buzzard, *"…and the proof is checked in Lean"*（2026-11-12）：<https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/>

<span id="ref-17"></span>[17] Lean 语言参考 · Validating a Lean Proof：<https://lean-lang.org/doc/reference/latest/ValidatingProofs/>

<span id="ref-18"></span>[18] Lean 4.32.2 发布说明（2026-07-28）：<https://lean-lang.org/doc/reference/latest/releases/v4.32.2/>

<span id="ref-19"></span>[19] Leonardo de Moura, *Postmortem for the Kernel Soundness Bug Hunt*（2026-08-24）：<https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/>

<span id="ref-20"></span>[20] Leonardo de Moura, *Lean Now Ships with Verified Kernels*（2026-10-15）：<https://leodemoura.github.io/blog/2026-10-15-lean-now-ships-with-verified-kernels/>

<span id="ref-21"></span>[21] Anthropic FLT 代码仓库说明：<https://github.com/anthropics/fermats-last-theorem>

<span id="ref-22"></span>[22] Lean 官方学习页：<https://lean-lang.org/learn/>
