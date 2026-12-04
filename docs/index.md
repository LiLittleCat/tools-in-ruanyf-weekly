# 阮一峰老师科技爱好者周刊汇总

## 前言

很喜欢阮一峰老师的 [科技爱好者周刊](https://github.com/ruanyf/weekly)，尤其是「工具」和「资源」部分内容，非常有趣且实用。

但是到目前为止周刊已经太多期，苦于查找困难，特将其汇总于此，方便查阅。

## 新版站点（推荐）

**在线访问：[https://ruanyf-weekly.yl.do](https://ruanyf-weekly.yl.do)**

基于 [Fumadocs](https://fumadocs.dev)（Astro）重新搭建的栏目汇总站，代码在 [`fumadocs`](https://github.com/LiLittleCat/tools-in-ruanyf-weekly/tree/fumadocs) 分支：

- **栏目汇总**：话题、科技动态、文章、教程、工具、资源、AI 相关、图片、文摘、言论 —— 每个栏目把所有期数的内容集中在一起，按年份分册浏览
- **期刊归档**：每一期的完整原文，按年份归类
- **全文搜索**：支持中文，覆盖所有期数的正文
- 每周五自动同步最新一期，由 Cloudflare Pages 构建发布

## 旧版汇总（mkdocs）

由于汇总内容太多图片，使用 GitHub 打开 Markdown 文件时会造成加载缓慢，建议使用静态页面查看，或者下载到本地查看。

静态页面：
[https://lilittlecat.github.io/tools-in-ruanyf-weekly/](https://lilittlecat.github.io/tools-in-ruanyf-weekly/)

源文件地址：
- [工具](https://cdn.jsdelivr.net/gh/LiLittleCat/tools-in-ruanyf-weekly/docs/tools.md)
- [资源](https://cdn.jsdelivr.net/gh/LiLittleCat/tools-in-ruanyf-weekly/docs/resources.md)

## 最新一期
<!-- <currentVersion>422</currentVersion> -->
<!-- Begin -->
# [科技爱好者周刊（第 422 期）：Anthropic 员工如何看待 AI](https://github.com/ruanyf/weekly/blob/master/docs/issue-422.md)
### 工具


1、[Entropy](https://github.com/EwenQuim/entropy)

![](https://cdn.beekka.com/blogimg/asset/202406/bg2024060501.webp)

一个命令行工具，可以扫描代码库，找出其中熵值高的行，通常代表该行写入了密码。

2、[一点守护](https://github.com/xautlx/doti-kids-router)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112801.webp)

Openwrt 路由器系统的插件，用来管理孩子的上网时间，到点只限速不断网，家长用微信小程序进行管理。（[@xautlx](https://github.com/ruanyf/weekly/issues/13804) 投稿）

3、[ew-color-picker](https://github.com/eveningwater/ew-color-picker)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112802.webp)

一个插件式的颜色选择器，用于 Web 应用。（[@eveningwater](https://github.com/ruanyf/weekly/issues/13836) 投稿）

4、[AppScreenMark](https://appscreenmark.mioking.com/zh)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112803.webp)

免费的网页工具，为 App 制作应用商店的截图，提供多套模板。（[@Sarry16108](https://github.com/ruanyf/weekly/issues/13883) 投稿）

5、[蒙太奇字幕翻译器](https://github.com/MontageSubs/subtitle-translator)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112901.webp)

开源的线字幕翻译工具，采用神经机器翻译（NMT），前端部署在 GitHub Pages，后端运行在 Cloudflare Workers。（[@mtsubs](https://github.com/ruanyf/weekly/issues/13971) 投稿）

6、[101Movies](https://github.com/dexterchock/101movies)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112902.webp)

开源免费、无广告的在线影视站和 Web 播放器，支持电影、剧集和动漫。（[@dexterchock](https://github.com/ruanyf/weekly/issues/13972) 投稿）

7、[CablePeek](https://github.com/diegobruegger-prog/cablepeek)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112903.webp)

开源的 Mac 应用，电脑插入 USB-C 设备后，在端口旁边的屏幕上显示该设备的速度或充电功率。（[@diegobruegger-prog](https://github.com/ruanyf/weekly/issues/13968) 投稿）

8、[Argus](https://github.com/Ray-lea/Argus)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112904.webp)

Rust 语言编写的 Windows 任务管理器，目标是轻量和快响应，所有能力整合进一个窗口。（[@Ray-lea](https://github.com/ruanyf/weekly/issues/13988) 投稿）

9、[会译 HuiYi](https://github.com/LingyiChen-AI/huiyi)

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112905.webp)

Windows 和 Android 的本地 AI 会议助手，支持语音识别、声纹分人、实施翻译，可以按声音区分不同发言人。（[@LingyiChen-AI](https://github.com/ruanyf/weekly/issues/13991) 投稿）

10、[裘钟](https://github.com/oodzchen/rime-desktop)（Rime Desktop）

![](https://cdn.beekka.com/blogimg/asset/202611/bg2026112909.webp)

跨平台的 Rime 输入法桌面配置工具，可视化管理 Rime 输入法。（[@oodzchen](https://github.com/ruanyf/weekly/issues/14025) 投稿）

11、[RustNet](https://github.com/domcyrus/rustnet)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120204.webp)

跨平台的终端工具，实时网络监控，查看哪些进程正在联网。（[@domcyrus](https://github.com/ruanyf/weekly/issues/14138) 投稿）


### 资源


1、[从零训练你的 GPT](https://github.com/l0K1ngg/how-to-train-your-gpt-zh)

英文仓库“[How to Train Your GPT](https://github.com/l0K1ngg/how-to-train-your-gpt-zh)”的中文版，教你从零开始搭建、训练并运行一个现代语言模型。（[@l0K1ngg](https://github.com/ruanyf/weekly/issues/14102) 投稿）

2、[3D 特诺奇蒂特兰](https://tenochtitlan.thomaskole.nl/index.html)

![](https://cdn.beekka.com/blogimg/asset/202502/bg2025021816.webp)

印加帝国的首都——特诺奇蒂特兰——曾经是世界最大的城市之一，有500万居民。它的位置就是今天的墨西哥城。

这个项目对特诺奇蒂特兰进行 3D 重建。

3、[2D 游戏开发入门](https://github.com/2DGD-F0TH/2DGD_F0TH)（2D Game Development: From Zero To Hero）

![](https://cdn.beekka.com/blogimg/asset/202501/bg2025010804.webp)

一本开源的英文电子书，介绍如何开发一个 2D 游戏，有各种编程语言的版本（伪代码、Python、C++、JavaScript、Lua）。


### 言论


1、

我们的世界在日益边缘化没有智能手机的人群。我的父母因为没有智能手机，很多事情都举步维艰，从坐飞机、使用超市优惠券到验证身份，无一例外。

再过10到20年，世界会不会边缘化不使用 AI 的人？

-- [《你试过使用 Agent 吗？》](https://blog.jim-nielsen.com/2026/have-you-tried-your-agent/)

2、

AI 的发展速度远远超出了我的预期，留给人类应对挑战的时间远远不够。尽管这些系统确实会带来——事实上，它们已经带来了——许多奇迹，但它们也带来了巨大的灾难风险。

-- [Michael Nielsen](https://neuralnetworksanddeeplearning.com/)，量子科学家，解释为什么把自己的免费教程《神经网络和深度学习》从网上取下

3、

如今，程序员的价值体现在，理解哪些东西可以构建，哪些东西值得构建，以及决定构建这些东西时需要权衡哪些利弊？哪些特性至关重要？如何确保它们的性能和安全性等等。

唯一一项价值正在逐渐消失的程序员技能，就是坐下来编写代码的能力。不幸的是，编写代码正是很多程序员真正喜欢的事情，那是他们工作中最喜欢的部分。

-- [西蒙·威利森](https://simonwillison.net/2026/Nov/29/lennys-podcast/)，著名程序员

4、

去年很好玩。那时候，模型还没那么厉害，所以每个细节我都得自己在意。每一样东西，我都一直推，推到里面有我的想法、我的设计为止。工具在旁边帮忙，方向盘在我手上。

现在角色反过来了。我们把想要的说出来，然后看着东西做完、送回来。越来越多时候，我们只是看着，模型在推着我赛跑。 

-- [《Ryo 的日志》](https://ryo.lu/journal/the-race-is-not-inevitable?locale=zh)

5、

任何与电脑打交道的人，都可能患上电脑病。这是一种非常严重的疾病，会干扰工作。

症状就是你放下手里的工作，开始玩弄电脑。它太神奇了，你可以设置各种开关。如果你足够聪明，很快就能在一台机器上完成越来越复杂的操作。

你满足于玩弄电脑，简直上瘾了，有一种看到自己能做多少事情的快感。

-- [理查德·费曼](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/)，著名物理学家


<!-- End -->


[![Powered by DartNode](https://dartnode.com/branding/DN-Open-Source-sm.png)](https://dartnode.com "Powered by DartNode - Free VPS for Open Source")
