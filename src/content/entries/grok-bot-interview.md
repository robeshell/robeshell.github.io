---
title: "Grok Bot 团队说，bot 有了自己的电脑就开始像同事了"
description: "Grok Bot 团队的 Lauren Tan 和 Matt Palmer 在 Latent Space 上聊了 bot 怎么当同事用、怎么给 Agent 写技能，以及一个月 11,000 个 PR、新功能不到两成的开发方式。"
date: 2026-12-11
section: writing
---

录节目那天，Lauren Tan 人在大会现场，开会的事交给了 bot。她还让 bot 去找同事的 bot 商量，带回一个 PR。这种合作她评价保守，说「还行，可以更好」，但觉得这就是接下来的方向。

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-01.jpg" alt="Lauren Tan（左）和 Matt Palmer 在 Latent Space 上" loading="lazy" /><figcaption>Lauren Tan（左）和 Matt Palmer 在 Latent Space 上</figcaption></figure>

PR（pull request）指代码合并请求，工程师改了代码，就发一个 PR 请别人合进去。

Lauren 是 Grok Bot 团队的工程师。

12 月 3 日（美国时间），播客 Latent Space 上线了这期访谈，YouTube 标题是《Why Bots are Hot》，全长约 63 分钟<sup><a href="#ref-1">[1]</a></sup>。

主持人 swyx 请来了她和负责开发者关系与产品的 Matt Palmer<sup><a href="#ref-2">[2]</a></sup><sup><a href="#ref-3">[3]</a></sup>。

节目是 11 月在旧金山 AI Engineer CODE 大会期间录的<sup><a href="#ref-4">[4]</a></sup>，正赶上 Grok Bot 发布 1.0 版<sup><a href="#ref-5">[5]</a></sup>，节目里说的今天、昨天都在 11 月中旬。

下面挑四件事按话题整理，不按节目里的顺序；非工程师的用法、两人对这一年的感受，这里不展开。文中的判断都是他们自己的看法，引号里的话是我翻译的。

## 一、bot 有了自己的电脑，就开始像同事了

Grok Bot 今年 8 月 11 日发布，官方管它叫一直在线的 AI 队友，每个 bot 都有一台自己的云端电脑<sup><a href="#ref-6">[6]</a></sup>。它出自原来做编程工具 Cursor 的团队。

据媒体报道，SpaceX 对 Cursor 的收购在今年 8 月完成，交易额 600 亿美元<sup><a href="#ref-7">[7]</a></sup>。

产品官网页脚的公司名是 SpaceX Super Intelligence LLC，简称 SpaceXSI<sup><a href="#ref-6">[6]</a></sup>。

11 月 11 日的 1.0 版有三项更新<sup><a href="#ref-5">[5]</a></sup>。bot 能接入 Slack 和 Microsoft Teams，团队里几个人可以在同一个对话里一起用它。

它能加入视频会议，在聊天栏里互动，也会主动替人留意信息。浏览器操作之类的能力也加强了。

Agent 指能自己调用工具、连续完成多步任务的 AI 程序。swyx 在开场时说，行业里的叫法正从 agent 转向 bot。在他看来，bot 更像数字同事，一直在学习，会参加会议，也会主动做事。

Matt 说，Grok Bot 和同类产品的区别在于它有一台自己的电脑，也就是一台自带终端和浏览器的 Linux 虚拟机，能装兼容 Linux 的软件，还能参加会议、直接接入 Slack。

Lauren 认为，Grok Bot 能做成这样，既赶上了好时机，也得益于团队之前的积累。

Cursor 在云端 Agent 的基础设施上投入了很久，做 Grok Bot 时正好接着用，所以每个 bot 都能有自己的虚拟机，不必只待在用户的电脑里。

她说：「bot 一旦有了自己的电脑，其实就开始让人觉得更像同事了。」

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-02.jpg" alt="Lauren Tan" loading="lazy" /><figcaption>Lauren Tan</figcaption></figure>

1.0 里两人最喜欢的功能不一样。Matt 喜欢会议功能。他承认，现在开会时等候室里常常有一堆会议机器人，确实很烦。

但 Grok Bot 进会以后还会待在聊天栏里，可以当场使唤，比如让它查一下某人上周在 X 上说了什么。他把它比作有些播客里随时帮主持人查资料的制作人。

Lauren 看重主动性，她举的例子也和开会有关。假如 bot 知道她在做性能优化，替她开会时就会留意有没有人提到改善性能的想法，等她回来，就能把会上的信息和手头的工作接上。

## 二、用得深的人，会问一件事能不能雇个 bot 来做

主持人问，你们用得最久，大家怎么才能把 bot 用得更深。Lauren 的答案是多配连接器，也就是让 bot 能访问你的各种账号和数据。

她把日历、表格、银行账户和 X 账号都接了上去，bot 就能自己抓取上下文，省得她再手动复制粘贴。

Matt 把使用深度分成几级。第一级是先接上三样东西，比如邮箱、X 和工作用的 Slack 或 Notion，然后直接提问。

录节目那天早上，他让 bot 找去年买的一双鞋，尺码、型号、在哪买的他全忘了，自己在邮箱里也没搜到，bot 却找了出来。

他刚入职时给自己定过一个目标，尽量不发消息问上级，能问 bot 的都问 bot，结果发现大部分答案其实就在 Slack 里。

第二级是回头看自己每天做的工作。他会问自己：「如果我要雇一个人来做这件事，能不能雇一个 bot 来做？」

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-03.jpg" alt="Matt Palmer（右）" loading="lazy" /><figcaption>Matt Palmer（右）</figcaption></figure>

再往上，是让几个 bot 分工接力，比如一个 bot 去 X 上收集用户反馈，再交给另一个 bot 启动云端 Agent 处理。

主持人追问，如果还有第四级，会是什么样。Lauren 说，那大概就是人们说的「工厂」，她不太喜欢这个词，但拿来指代还算方便。按她的理解，就是把过去许多要亲手做的事，完全交给 Agent 从头做到尾。

她设想，走到最后，编程 Agent 能从构思、写代码、部署、监控一路自动做到修 bug。个人助理那边，未来你会真把它当同事，给它发消息、打电话，它也记得你的事。

工厂也会搭过头。Lauren 管这叫「生产力表演」，把时间全花在搭这套工厂上，一环触发一环，看着很酷，工厂却什么也造不出来。

几个人聊下来的判断标准很朴素，就是看你本来想做什么，最后做成了没有。

不过 Matt 也给试错留了余地。早在有 AI 之前，他就做过不少删掉重来的东西。在他看来，只要能学到经验、据此调整做法，就不算浪费。

## 三、给 Agent 写技能，先让它复述你的要求

「技能」（skill）是给 Agent 用的说明文件，通常是一份 Markdown 文档，开头写名称和描述，正文写某类事怎么做。Lauren 维护着一套公开的技能集，叫 pstack<sup><a href="#ref-8">[8]</a></sup>。

她现在最喜欢的技能之一叫 In Your Own Words，只有一句话，让 Agent 用自己的话把用户刚才的要求复述一遍。她说，Agent 现在默认就能写出不错的代码，「瓶颈其实已经变成了意图」。

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-04.jpg" alt="Lauren Tan" loading="lazy" /><figcaption>Lauren Tan</figcaption></figure>

她说的意图，指的是 Agent 到底有没有听懂你的意思，做的是不是你要的东西。在不熟悉的领域，这一步尤其管用。

她最近做游戏时想自己配乐，但没有音乐背景，说不出专业词，就常让 Agent 先复述一遍，确认它没理解偏。

Matt 接着说，这也回答了还要不要学编程的问题。不管在哪个领域，你都得懂这一行的行话。

不知道缓动曲线这个词，就很难跟 Agent 说清想要什么样的动画，而这些词可以在和 Agent 的来回沟通中学到。

技能多了会互相挤。主持人提到一个少有人注意的限制，每条技能的名称和描述都会占模型的上下文，数量一多就会互相挤占，描述甚至可能被截断，他估计一百条就到头了。

为此，pstack 在每条技能开头都加了一个 `disable-model-invocation` 字段<sup><a href="#ref-8">[8]</a></sup><sup><a href="#ref-9">[9]</a></sup>，告诉外层程序不要把描述自动塞进默认上下文，等用户明确调用时再加载。

主持人提到，如果让 Agent 把遇到的 bug 一条条记进技能里，最后会攒成一长串清单，效果很差。Lauren 的做法是从具体问题里提炼出更高层的原则。

比如质疑前提这一条，意思是解决一个问题反复碰壁时，别默认原先的假设都成立，回头看看问题本身是怎么设定的。

常用的技能她会认真评测，因为人读着顺的技能，不一定能让 Agent 表现更好。pstack 里有一份评测手册，会先和用户一起定好评分标准，再让大模型当评委。

她发现模型往往偏爱同系列的回答，所以还会找一个不同系列的模型做交叉评审。

她预计这些技能最后会消失。早期的技能得一步步教 Agent 怎么做，模型变强以后，技能里要写的越来越少。

在她看来，pstack 会慢慢缩到只剩原则类技能，一两年后可能连这些也能删掉，因为模型默认就会照着做。

harness 也一样。harness 是包在模型外面、组织它怎么执行任务的那层程序，管着系统提示词、工具调用和上下文。

主持人认为，做这层工作的人是在补模型还没学会的东西，Lauren 同意，觉得未来半年到一年，这一层可能会越缩越小。

眼下这一层在多人场合还省不掉，她说：「模型目前对身份的理解不太好。」

多人对话里，模型容易分不清谁在说话，也看不懂人与人之间的主次，比如产品负责人的意见该比别人更受重视。这些暂时还得靠 harness 来教。

## 四、一个月 11,000 个 PR，大部分花在打磨上

Lauren 在大会上的演讲题为《All Code Is Slop (Except Mine)》，大意是所有代码都是垃圾，我的除外。

演讲里提到团队一个月有 11,000 个 PR<sup><a href="#ref-10">[10]</a></sup>。她在节目里解释了这个数字。

> 我们上个月上线了 11,000 个 PR。这不等于我们有 11,000 个新功能。

按她的说法，用在新功能上的大概不到两成，其余都花在打磨和修 bug 上，让应用更稳、更快。PR 多了，团队依然看重品位和判断力。

她说团队的工作几乎都通过 Grok Bot 完成。她常常是更新了内部版本才发现多了新功能，试用以后去对应的 Slack 频道提意见，或者直接问 bot 这是什么功能。

她自己也经常不打招呼就动手做个东西，用功能开关控制，先只给同事打开试用，让他们说说喜不喜欢。内部没人爱用的就不发，她的原话是「在内部没有达到产品市场契合的功能，我们不会发布」。

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-05.jpg" alt="Lauren Tan" loading="lazy" /><figcaption>Lauren Tan</figcaption></figure>

团队还一直在下线已经做出来的东西。早期大家常争论一个功能该做专门的界面，还是交给模型自己去做。到现在，应用的界面和刚发布时比也没怎么变，没有堆很多按钮和弹窗。

主持人本想就此收尾，又追问了一句，如果重写 Grok Bot 会有什么不同。Lauren 说他们一直在重写。

她先拿别的团队作比。常有团队把系统换一种语言重写，再写文章说快了这么多全靠新语言，她认为第二版用上了第一版攒下的经验，功劳不该全算在新语言头上。至于 Grok Bot，她说得一直重写，不然的话：

> 你做出来的就是适合六个月前的工具，而不是六个月后的。

<figure class="media-figure"><img src="/images/posts/grok-bot-interview/fig-06.jpg" alt="Lauren Tan" loading="lazy" /><figcaption>Lauren Tan</figcaption></figure>

## 参考资料

<span id="ref-1"></span>[1] Latent Space，*Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI*（2026-12-03）：<https://www.latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/> ；YouTube《Why Bots are Hot》：<https://youtu.be/wyM8cSv85hk>

<span id="ref-2"></span>[2] swyx 在 X 上发布的节目视频和分段时间表（2026-12-04 北京时间）：<https://x.com/swyx/status/2128724609763877013>

<span id="ref-3"></span>[3] Matt Palmer 个人网站：<https://mattpalmer.io/about>

<span id="ref-4"></span>[4] AI Engineer CODE 2026（11 月 10–12 日，旧金山）日程：<https://www.ai.engineer/code/2026/schedule>

<span id="ref-5"></span>[5] Grok Bot 1.0 发布公告（2026-11-11）：<https://grok.com/news/grok-bot-1-0>

<span id="ref-6"></span>[6] Introducing Grok Bot（2026-08-11）：<https://grok.com/news/introducing-grok-bot>

<span id="ref-7"></span>[7] The Next Web 关于 SpaceX 完成收购 Cursor 的报道：<https://thenextweb.com/news/spacex-cursor-acquisition-completed-gpu-fleet>

<span id="ref-8"></span>[8] pstack 仓库：<https://github.com/cursor/plugins/tree/main/pstack>

<span id="ref-9"></span>[9] 技能文档里对 disable-model-invocation 字段的说明：<https://docs.grok.com/build/agents-window/skills>

<span id="ref-10"></span>[10] Lauren Tan，*All Code Is Slop (Except Mine)*（AI Engineer CODE，2026-11-11）：<https://youtu.be/O_zcc6Xl12g>
