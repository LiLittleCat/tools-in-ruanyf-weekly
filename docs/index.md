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
<!-- <currentVersion>423</currentVersion> -->
<!-- Begin -->
# [科技爱好者周刊（第 423 期）：密码学发生了什么事](https://github.com/ruanyf/weekly/blob/master/docs/issue-423.md)
### 工具


1、[meta](https://github.com/gitkb/meta)

一个管理多 Git 仓库的工具，它可以让关联项目不必放在一个 monorepo 里面，而是作为多个独立仓库进行统一管理。

2、[猫密码](https://www.catpassword.com/)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120906.webp)

一个生成随机密码的网站，使用 Web Crypto API，可以离线使用。UI 是一只猫踩过键盘的动画。

3、[SwiftCrossUI](https://github.com/moreSwift/swift-cross-ui)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120918.webp)

一套跨平台的 UI 组件，用来通过 Swift 语言，为各种桌面和手机系统，生成原生的图形界面应用。

4、[Weavon](https://github.com/weavon/weavon)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121010.webp)

一个命令行工具，用来转换文档格式，支持 Markdown、Word、HTML、LaTeX、PDF 等数十种格式互转，可以充当 Pandoc 的替代品。

5、[dfdu](https://github.com/jordond/dfdu)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026121011.webp)

一个终端应用，可视化展示磁盘占用情况。

6、[MoCast](https://github.com/ismoshushi/mocast)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120501.webp)

安卓的播客客户端，把订阅、播放、字幕、翻译放在一起，可以为英文播客生成中文字幕。（[@ismoshushi](https://github.com/ruanyf/weekly/issues/14196) 投稿）

7、[ezNTFS](https://github.com/ixiehao/ezNTFS)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120502.webp)

让 Mac 电脑读写 NTFS 格式的设备，免费开源。（[@ixiehao](https://github.com/ruanyf/weekly/issues/14198) 投稿）

8、[netwatch](https://github.com/matthart1983/netwatch)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120503.webp)

终端里的网络诊断工具，实时抓包并解码，显示每个连接属于哪个进程。（[@matthart1983](https://github.com/ruanyf/weekly/issues/14296) 投稿）

9、[SQLiteAnything](https://github.com/topcss/SQLiteAnything)

这个项目使用 Python 脚本，以 SQLite 为基础提供12种数据库服务（比如 Reids、Kafka、MQTT、Elasticsearch），每种服务的协议接口都做好了。（[@topcss](https://github.com/ruanyf/weekly/issues/14378) 投稿）

10、[Noda](https://github.com/woodti/noda)（诺达画板）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120801.webp)

macOS 原生应用，无限白板，用于绘制架构图，可以切换 Excalidraw 风格和 Draw.io 风格，安装包仅 3.4 MB。（[@woodti](https://github.com/ruanyf/weekly/issues/14489) 投稿）

11、[Voxril](https://github.com/Harrison-Yuan/Voxril)

一个翻唱应用，将歌曲里面歌手的声音换成你的声音。（[@Harrison-Yuan](https://github.com/ruanyf/weekly/issues/14507) 投稿）

12、[GitStride](https://github.com/zwyyy456/gitstride)（迹程）

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120802.webp)

iOS/macOS 应用，GitHub Projects 的客户端，用 GitHub Projects 来管理项目。（[@zwyyy456](https://github.com/ruanyf/weekly/issues/14436) 投稿）

13、[Frostline](https://github.com/Yvsleyen00941/Frostline)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120804.webp)

一个 Mac/Win 应用，让桌面下雪，落在每个打开的窗口顶部，慢慢积厚；每隔一段时间，一辆红色的小铲车会开过来铲雪。（[@Yvsleyen00941](https://github.com/ruanyf/weekly/issues/14483) 投稿）


### 资源


1、[唐诗 GPT](https://github.com/zhushen12580/tangshi-gpt)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120803.webp)

在浏览器里，用唐诗训练一个模型，让它学会写唐诗，训练过程可视化显示，适合想直观了解 GPT 训练过程的人。（[@zhushen12580](https://github.com/ruanyf/weekly/issues/14448) 投稿）

2、[电子游戏关卡博物馆](https://noclip.website/)

![](https://cdn.beekka.com/blogimg/asset/202512/bg2025121902.webp)

这个网站收集了很多老游戏的关卡，并且把它们都转成了 WebAssembly，你可以在浏览器预览这些关卡（下图）。

![](https://cdn.beekka.com/blogimg/asset/202512/bg2025121904.webp)


### 言论


1、

人类的研究成果，就像从树上摘果子，你把种子再种下去，就能长出更多的树。AI 的成果就像开矿，你一次性摘到了所有的果子，什么也长不出来，之后大地就变得荒芜了。

-- [陶哲轩](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/)，著名数学家（[@funyeah](https://github.com/ruanyf/weekly/issues/14574) 投稿）

2、

我精疲力竭了。一方面，我对 AI 带来的种种可能性，感到无比兴奋；另一方面，我感觉自己跟不上节奏。

要做的事情太多，需要改变的事情太多，想要探索和实现的想法也太多，注意力非常分散。

我现在能更轻松地将想法变成现实，但想要引起用户的注意，进行传播，感觉比以往任何时候都更加困难，根本没人关注你做的东西。

-- [Hacker News 读者](https://news.ycombinator.com/item?id=50808749)

3、

AI 使论文写作变得轻而易举，论文不再是衡量学术能力和学术成果的重要指标。学者们应该专注于解决实际问题，而不是仅仅产出文字。

-- [《写论文不再是一种信号》](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/)

4、

在一部电影里，情报官都遵守一条规则：如果九名情报官员达成一致，第十位必须假设他们全错并寻求替代方案。这不是故意唱反调，而是因为共识是危险的，群体思维会致命。

-- [《第十个人》](https://blainsmith.com/articles/10th-person/)


<!-- End -->


[![Powered by DartNode](https://dartnode.com/branding/DN-Open-Source-sm.png)](https://dartnode.com "Powered by DartNode - Free VPS for Open Source")
