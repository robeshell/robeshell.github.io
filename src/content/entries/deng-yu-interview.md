---
title: "最后一位纯人类菲尔兹奖得主？邓煜谈 AI 做数学"
description: "今年的菲尔兹奖得主邓煜觉得，自己恐怕会是最后一位纯靠人完成工作的得主。这期 3 小时访谈里，他讲了 AI 怎么帮他做研究、对 AI 公司的四条要求、学界为什么要有自己的开源模型，也聊了数学之外的百合爱好。"
date: 2026-12-04
section: writing
---

今年拿到菲尔兹奖的邓煜觉得，自己恐怕会是最后一位纯靠人完成工作的得主。他自己就在用 AI 做研究，也承认 AI 做出过非常漂亮的证明。可他同时又是联名批评 AI 公司的 25 位菲尔兹奖得主之一。他担心的到底是什么？

邓煜现任芝加哥大学数学教授，是 2026 年菲尔兹奖的四位得主之一——这个奖每四年颁发一次，是数学界最高奖之一<sup><a href="#ref-2">[2]</a></sup><sup><a href="#ref-3">[3]</a></sup>。上面这些话出自 11 月 30 日上线的播客《张小珺Jùn｜商业访谈录》第 159 期，全长 3 小时 17 分<sup><a href="#ref-1">[1]</a></sup>。下面按话题挑出最要紧的四件事，最后再说说他数学之外的爱好；他的成长经历节目里也聊了不少，这里不展开。

## 先说结论

- 他估计四年后的菲尔兹奖里就会有人机合作的成果，再过四年可能全是。
- 他已经在用 AI 做研究，但认为提问题、定方向只能由人来。
- 他反对的不是 AI，而是 AI 公司的做法：不验证就发布，只给少数人看，不解释，不公开推理过程。
- 他不敢再把研究思路交给公司的模型，希望数学界有自己的开源模型。

## 一、四年后，菲尔兹奖里可能就有 AI 的份了

邓煜说，数学家真正开始认真看待 AI，是从今年五月开始的。5 月 20 日，OpenAI 宣布自己的内部模型否定了埃尔德什（Erdős）关于平面上单位距离点对个数的一个猜想<sup><a href="#ref-4">[4]</a></sup>。同一天，九位数学家在 arXiv 上贴出了人工整理和核对过的版本<sup><a href="#ref-5">[5]</a></sup>。不过按他的说法，那时很少有人想到，仅仅五个月后，AI 就能证明人类几十年都觉得做不了的问题；两三年前，他根本不信会有这一天。

节目标题里问他，会不会是最后一位纯人类菲尔兹奖得主。他回应，年初有人这么猜，当时自己不太信，但「现在看起来的话，恐怕确实会是这样了」。照他的估计，四年后的下一届可能是「人机加纯人」，再过四年可能都是人机合作。这是他的判断，不是已经发生的事。

## 二、AI 能补细节，但问题得由人来提

今年四月前后，他有个引理，自己想了四五天，写出四五页的证明；可交给 AI，大约一小时就得到一页左右的证明。近几个月，合作者也用 AI 在一些问题上找到了很简洁的证明，他说，换成自己做，「恐怕还得花上几个星期时间」。

不过，问到 AI 能不能提出新问题，他的回答是：「还看不出这样的迹象，暂时。」在他预期的分工里，人提问题、定方向，AI 去实现。他打了个比方：

> AI相当于无人自动驾驶，它可以跑很远，但是如果我们不在车上呢，那这对我们来说没有任何意义。

<figure class="media-figure"><img src="/images/posts/deng-yu-interview/fig-01.jpg" alt="邓煜在《张小珺Jùn｜商业访谈录》上" loading="lazy" /><figcaption>邓煜在《张小珺Jùn｜商业访谈录》上</figcaption></figure>

拿他自己的获奖工作来说，他和 Zaher Hani、Xiao Ma 从硬球粒子系统出发，在长时间范围内推导出 Boltzmann 方程——也就是描述稀薄气体中分子碰撞如何随时间演化的方程<sup><a href="#ref-6">[6]</a></sup>。今年 10 月，OpenAI 公开了一批数学手稿，其中一篇把这个结果推广到了更一般的情形<sup><a href="#ref-7">[7]</a></sup>。邓煜认为，那篇文章改进了证明细节，但「OpenAI的文章还没有跳出我们大的框架」。

所以在他看来，如果一开始就把大框架交给 AI，细节完全可能由它自己做出来；只是这有得有失，省下的时间可以去想更难的问题，丢掉的是亲手摸索时才能长出来的直觉。

## 三、他反对的是「不验证就放出来」

9 月 8 日，OpenAI 宣布，它的模型证明了一个关于 Navier-Stokes 方程的结果，并附上了 Lean 形式化代码<sup><a href="#ref-8">[8]</a></sup>。Navier-Stokes 方程是描述流体运动的基本方程，Lean 则是一种能把数学证明写成代码、交给电脑逐步检查的工具。不过这个结果至今有争议，有 arXiv 文章认为，它的 Lean 代码和自然语言证明对不上<sup><a href="#ref-9">[9]</a></sup>。

三天后，包括邓煜在内的 25 位菲尔兹奖得主作为最初签署人发表声明，称 AI 公司把解题当目标，数学界则把解题当成获得理解的手段，两者严重错位<sup><a href="#ref-10">[10]</a></sup><sup><a href="#ref-11">[11]</a></sup>。声明原文没有点名任何公司或事件，但邓煜在节目里说，这份声明就是因 Navier-Stokes 那次发布而起的。到了 10 月 6 日，OpenAI 又一次性公开了 700 多篇模型生成的数学手稿<sup><a href="#ref-12">[12]</a></sup>，按仓库现在的说明，其中约 42% 附有 Lean 形式化<sup><a href="#ref-13">[13]</a></sup>。

邓煜先澄清，他们不反对用 AI 做数学，反对的是某些公司的做法。对此，他提了四条：

1. **发布前先验证。** 办法是形式化，也就是把证明写成电脑能检查的形式；他不满的是先发几百篇、再慢慢补形式化。
2. **验证过了就公开。** 他说有公司只把证明发给一个小组看，自己发邮件去问也没人回，不过他没说是哪家。
3. **发布方要解释。** 想法怎么来的、意义在哪，应该由发现的一方来讲。
4. **公开思维链**，也就是模型得出结果前的推理过程。但 OpenAI 这批手稿只给 10 个结果附了推理摘要<sup><a href="#ref-13">[13]</a></sup>。

在他看来，人类早半年还是晚半年知道一个定理，对数学发展没有任何区别，所以验证的时间必须花。不过他也不否认 AI 证明的质量，说最近有几个称得上非常漂亮。这两件事，他分得很清楚：

> 我相信这些AI的工作大部分应该都是对的，但是我觉得AI公司你不验证就放出来，那是不同性质的事情。

<figure class="media-figure"><img src="/images/posts/deng-yu-interview/fig-02.jpg" alt="" loading="lazy" /></figure>

## 四、不敢再把思路交给模型

这些事最直接的后果，是信任出了问题。邓煜说，他和认识的一些人已经不太敢把研究思路完整输进某个模型了。如果数学家付费用产品，思路却被拿去训练下一代模型，等下一代把问题解决了，功劳归了公司，「那我为什么还要用你的产品呢？」这是他的担心，至于各家公司实际怎么用用户数据，还得看各自的条款。

所以他现在主要用 AI 读文章、学文章。他认为正当使用 AI 至少要做到三点：模型要对所有数学家开放，推理过程要公开，思路还得能追溯。也就是说，甲告诉 AI 的想法，如果后来被用来回答乙，乙发表时应当能查到最早是甲提出的。

更根本的办法，在他看来是学界要有自己的模型，「掌握在我们自己的手里」——拿现成的开源模型专门为数学做训练，再把学界自己的优质数据加进去。主持人在节目里提到，这是邓煜和陶哲轩等人提出的。不过公开资料里能查到的是：9 月，陶哲轩联合创办的 SAIR 基金会发起了 Open Math Model 计划，自有模型还没有发布<sup><a href="#ref-14">[14]</a></sup>，而项目官网列出的个人里只有陶哲轩，没有邓煜<sup><a href="#ref-15">[15]</a></sup>。

## 五、数学之外，他最爱看百合

节目最后聊了不少数学以外的事。邓煜说，他是在 2009、2010 年前后开始看动画的。2012 年冬天，他补看了《天才麻将少女》。后来偶然读到这部作品的同人创作，又顺着找到一个叫「百合会」的论坛，从此就基本只看百合题材——也就是描写女性之间感情的作品。不过他动画看得不多，漫画和小说倒是看了很多。

谈起这个题材哪里吸引他，邓煜说是「人和人的关系」。他的微信名 Sayaka 取自漫画《终将成为你》里的一个角色，头像用的也是她。这个角色在原作里感情并不顺利，他说自己「看的时候有一点共情了吧」。

在菲尔兹奖的官方介绍视频里，他还在桌上摆了几个喜欢的角色周边，本意只是让懂的人「会心一笑」，没想到网友会逐个考证出处。被问到如果给自己设计一个二次元形象会是什么样，他的答案是「黑长直大姐姐」。

至于这些作品对他意味着什么，他说，自己有过一段比较孤独的时间，那时它们算是某种精神寄托；但大部分时候只是单纯欣赏，「它可能有一点温暖治愈的感觉，有一种陪伴感。」

聊完这些，到了节目结尾的快问快答，主持人问他当下最关键的赌注是什么。他的回答是：

> 努力让 AI 在这个解决人类的很多重大问题之前，不要先把我们搞死。

<figure class="media-figure"><img src="/images/posts/deng-yu-interview/fig-03.jpg" alt="" loading="lazy" /></figure>

## 参考资料

<span id="ref-1"></span>[1] 张小珺Jùn｜商业访谈录，第 159 期《对数学家邓煜的3小时访谈》（2026-11-30）：<https://www.xiaoyuzhoufm.com/episode/6b0b07524f8498e1dc57b4d1>

<span id="ref-2"></span>[2] 国际数学联盟，Fields Medals 2026：<https://mathunion.org/imu-awards/fields-medal/fields-medals-2026>

<span id="ref-3"></span>[3] 芝加哥大学，Yu Deng receives Fields Medal：<https://physicalsciences.uchicago.edu/news/article/yu-deng-receives-fields-medal/>

<span id="ref-4"></span>[4] OpenAI，模型否定单位距离猜想（2026-05-20）：<https://openai.com/index/model-disproves-discrete-geometry-conjecture/>

<span id="ref-5"></span>[5] Alon 等，*Remarks on the disproof of the unit distance conjecture*（arXiv:2605.20695）：<https://arxiv.org/abs/2605.20695>

<span id="ref-6"></span>[6] Deng, Hani, Ma，*Long time derivation of the Boltzmann equation from hard sphere dynamics*（arXiv:2408.07818）：<https://arxiv.org/abs/2408.07818>

<span id="ref-7"></span>[7] OpenAI，*The Boltzmann–Grad limit for stable radial potentials on regular kinetic intervals*（文内日期 2026-09-23）：<https://github.com/openai/math/blob/main/preprints/The-Boltzmann-Grad-limit-for-stable-radial-potentials-on-regular-kinetic-intervals-September-23-2026/paper.pdf>

<span id="ref-8"></span>[8] OpenAI，Navier-Stokes 结果公告（2026-09-08）：<https://openai.com/index/navier-stokes-solution/>

<span id="ref-9"></span>[9] Bastounis, Circelli, Hansen（arXiv:2610.08144）：<https://arxiv.org/abs/2610.08144>

<span id="ref-10"></span>[10] 声明 *A Severe Misalignment of AI in Mathematics*：<https://mathandai.org/>

<span id="ref-11"></span>[11] 陶哲轩博客转载声明全文（2026-09-11）：<https://terrytao.wordpress.com/2026/09/11/a-severe-misalignment-of-ai-in-mathematics/>

<span id="ref-12"></span>[12] OpenAI，Sharing AI progress in mathematics（2026-10-06）：<https://openai.com/index/sharing-ai-progress-in-mathematics/>

<span id="ref-13"></span>[13] OpenAI 数学手稿仓库：<https://github.com/openai/math>

<span id="ref-14"></span>[14] 陶哲轩，SAIR's Open Math Model initiative（2026-09-18）：<https://terrytao.wordpress.com/2026/09/18/sairs-open-math-model-initiative/>

<span id="ref-15"></span>[15] Open Math Model 项目介绍：<https://www.openmathmodel.org/about/>
