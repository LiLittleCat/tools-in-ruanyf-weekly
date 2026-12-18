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
<!-- <currentVersion>424</currentVersion> -->
<!-- Begin -->
# [科技爱好者周刊（第 424 期）：Awesome 仓库不再 awesome](https://github.com/ruanyf/weekly/blob/master/docs/issue-424.md)
### 工具


1、[Zellij](https://zellij.dev/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121501.webp)

一个较新的终端复用器，可以当做终端模拟器使用，也可以在一个终端里面管理多个远程连接，中断后还能连上，可以替代 Tmux。

2、[Portable Markdown](https://portablemarkdown.com/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121502.webp)

一种扩展的 Markdown 语法，可以包含样式、字体和图像，因此跨平台打开时，文档样式是一致的，它用来替代 PDF 格式。

3、[RSCode](https://github.com/rokartur/rscode)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121603.webp)

使用 Rust 语言重写的 VS Code，据说一致性超过95%。

4、[Termina](https://github.com/Lyra-Language/termina)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121713.webp)

一个终端模拟器，特点就是它的命令行是真正的文本编辑器，输入都在窗口底部的输入框，编辑完成后，命令才传给提示符，参见[这篇介绍文章](https://lyra-website.avrame.workers.dev/blog/termina/)。

5、[GiliGili](https://github.com/mengdehong/GiliGili)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121703.webp)

Rust 和 GPUI 构建的第三方哔哩哔哩的跨平台桌面客户端，资源占用低。（[@mengdehong](https://github.com/ruanyf/weekly/issues/15199) 投稿）

6、[GalaSphere 2027](https://github.com/Dreamt-Deer-Waking-Fish/galasphere-2027)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121704.webp)

3D 球体年会抽奖大屏，可离线使用。（[@Dreamt-Deer-Waking-Fish](https://github.com/ruanyf/weekly/issues/15085) 投稿）

7、[MiBand Pulse](https://github.com/chiehmin/miband-pulse)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121705.webp)

小米手环已经采集了夜间 HRV、静息心率、血氧、睡眠分期这些底层数据，但在官方 App 没有很好展示，这个开源安卓/iOS App 把这些数据展示出来。（[@chiehmin](https://github.com/ruanyf/weekly/issues/15021) 投稿）

8、[DiffTape](https://github.com/Hugohong258/difftape)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121707.webp)

将代码 Diff 变成一段 SVG 动画。（[@Hugohong258](https://github.com/ruanyf/weekly/issues/14965) 投稿）

9、[Lightweight-SRT](https://github.com/gfddmw/Lightweight-SRT)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121708.webp)

纯离线使用的手语翻译安卓 App。（[@gfddmw](https://github.com/ruanyf/weekly/issues/14853) 投稿）

10、[信语 OpenBoard](https://github.com/openboard-chat/openboard)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121709.webp)

自托管的即时通信软件，可以跑在 Cloudflare Workers，提供 Android / 鸿蒙 / Windows / Linux / Web 客户端。（[@openboard-chat](https://github.com/ruanyf/weekly/issues/14842) 投稿）

11、[破框](https://github.com/holynova/photo-breakout)（Photo ）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121710.webp)

为照片添加背景网格，做出人物"跃出"网格的效果。（[@holynova](https://github.com/ruanyf/weekly/issues/14748) 投稿）

12、[coneshare](https://github.com/coneshare/coneshare)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121711.webp)

一个自托管的文档分享工具，可以了解对方有没有打开、每一页停留了多久，还有动态水印防转发/防截图。（[@xiez](https://github.com/ruanyf/weekly/issues/14689) 投稿）


### 资源


1、[猫咪抚摸模拟器](https://pet-the-cat.pages.dev/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121604.webp)

在网站上模拟抚摸猫咪。

2、[qc-meteo](https://github.com/xiaoguo123456/qc-meteo)（晴川观象）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121706.webp)

免费不限额的气象与数值天气预报开放 API 平台。（[@xiaoguo123456](https://github.com/ruanyf/weekly/issues/14967) 投稿）

3、[公益影像档案馆](https://psa-archive.pages.dev/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121406.webp)

该网站收集了1986年到2026年的公益影像，目前共有176部，中国56部、世界120部。（[@wqe1212](https://github.com/ruanyf/weekly/issues/14820) 投稿）

4、[Cloudflare 的2026年互联网使用报告](https://radar.cloudflare.com/zh-cn/year-in-review/2026)（中文）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121712.webp)

Cloudflare 从互联网使用量的角度，回顾了2026年，比如世界杯期间和 GTA6 发售期间的流量波动，以及机器人流量第一次超过人类流量。


### 言论


1、

世界上只有两种人：一种是已经遭受过数据丢失灾难的人，另一种是将要遭受数据丢失灾难的人。

-- [《备份并不简单》](https://filipovski.net/2026/09/16/backups-arent-simple.html)

2、

十几岁的时候，我尝试安装 Linux 系统，遇到了各种各样的问题，于是去 IRC 聊天室寻求帮助。在这个过程中，我结交了一些朋友。现在，我直接问 Claude 就行了。

AI 让所有人都不必寻求他人帮助，我们不再需要彼此。我仍然有朋友，但我的朋友都是在 AI 出现之前，通过各种社群认识的。现在的年轻人没有这样的机会了。

-- [《我们不要“只是消磨时间”》](https://borretti.me/article/we-wont-just-hang-out)

3、

当生活中大多数事物都存在于那块小小的、明亮的矩形屏幕之中，当你主要通过屏幕来体验生活，你很容易误以为，所有东西都是新的，所有事情都很紧急，一切都瞬息万变。

在你睡觉的间隙，一夜之间发生了五千件新事，你最好赶紧跟上！

我们离奇点总是只有两三年之遥，不是吗？

-- [namtao.com](https://www.namtao.com/it-s-not-wasted-data/)

4、

我早知道人生道路的结局只有一个——鲁迅说是“坟”，而其实有时候是连“坟”也未必有的——而通往这个结局的道路却可以有无数条。要让宿命的人生变得有趣，就尽可能地多走几条路。

-- 方舟子[《我的经典》](http://xysblogs.org/fangzhouzi/archives/790)


<!-- End -->


[![Powered by DartNode](https://dartnode.com/branding/DN-Open-Source-sm.png)](https://dartnode.com "Powered by DartNode - Free VPS for Open Source")
