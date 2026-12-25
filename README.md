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
<!-- <currentVersion>425</currentVersion> -->
<!-- Begin -->
# [科技爱好者周刊（第 425 期）：数学末日](https://github.com/ruanyf/weekly/blob/master/docs/issue-425.md)
### 工具


1、[Stalwart](https://github.com/stalwartlabs/mail-server)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122413.webp)

开源的一体化全功能邮件服务器，可以将服务器用来收发邮件。

2、[binvis.io](https://binvis.io)

![](https://cdn.beekka.com/blogimg/asset/202608/bg2026082901.webp)

上传任意二进制文件，显示该文件的字节可视化图。

3、[Kahuna](https://github.com/hummingme/kahuna)

![](https://cdn.beekka.com/blogimg/asset/202504/bg2025040901.webp)

浏览器插件，用来管理浏览器内置 indexedDB 数据库，如果当前网页使用了 indexedDB，也会自动提示。

4、[Dropflow](https://github.com/chearon/dropflow)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122414.webp)

一个独立实现的 CSS 引擎，不通过浏览器就能渲染 CSS 代码，适合用于后端渲染网页代码生成 PDF 或图像。

5、[BunkerWeb](https://github.com/bunkerity/bunkerweb)

![](https://cdn.beekka.com/blogimg/asset/202412/bg2024123106.webp)

开源的 Web 应用防火墙（WAF），过滤网站的恶意请求。

6、[Corvus](https://github.com/corvus-gateway/corvus)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122310.webp)

一款开源的反向代理，内置了 Web 应用防火墙（WAF）、免费 SSL 证书及自动续期、请求限速、机器人防护等。（[@moonjikwang](https://github.com/ruanyf/weekly/issues/15404) 投稿）

7、[Airtrove](https://github.com/bonaysoft/airtrove)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122302.webp)

运行在 Cloudflare Workers 的媒体服务器，支持找片、下载、播放等各种功能，不需要自己架设 NAS。（[@saltbo](https://github.com/ruanyf/weekly/issues/15287) 投稿）

8、[GeoSketch](https://github.com/Allen-Lofy/GeoSketch)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122326.webp)

一个开源的桌面软件，用来几何画板，绘制数学曲线。（[@Allen-Lofy](https://github.com/ruanyf/weekly/issues/15449) 投稿）

9、[svg2lottie](https://github.com/XueHua-s/svg2lottie)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122327.webp)

基于 Rust + WebAssembly 的网页应用，将 SVG 与 CSS 动画编译为 Lottie JSON 格式。（[@XueHua-s](https://github.com/ruanyf/weekly/issues/15490) 投稿）

10、[zerorgb](https://github.com/sao-coding/zerorgb)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122328.webp)

Windows 开源应用，控制 RGB 灯效、风扇曲线等硬件。（[@sao-coding](https://github.com/ruanyf/weekly/issues/15563) 投稿）

11、[TapMap](https://github.com/olalie/tapmap)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122329.webp)

跨平台的桌面软件，可视化显示当前电脑与什么位置进行网络通信。（[@olalie](https://github.com/ruanyf/weekly/issues/15634) 投稿）


### 资源


1、[看会儿画](https://art.halfbvg.com)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122303.webp)

在线画廊，收录了2.4万幅世界各国的名画，可以放大查看高清图片。（[@AnonBug](https://github.com/ruanyf/weekly/issues/15289) 投稿）

2、[Sidonia](https://github.com/Aleph1-9012/Sidonia)

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026122325.webp)

Linux 开机启动软件 GRUB 的一套黑、红、白配色的主题，共5种。（[@Aleph1-9012](https://github.com/ruanyf/weekly/issues/15410) 投稿）

3、[PostgreSQL 实例教程](https://github.com/boringcollege/postgres-by-example)（Postgres by Example）

一个通过 SQL 示例学习 PostgreSQL 数据库的教程，每节课都很简短，只需几分钟即可读完，并且都配有一个 .sql 文件。

4、[Docker 轻松上手](https://learn-how-docker-works.vercel.app/)

![](https://cdn.beekka.com/blogimg/asset/202601/bg2026011401.webp)

一个开源的互动式 Docker 入门网页教程（Docker made easy）。


### 言论


1、

很多人说，以前的互联网更好。其实，他们怀念的并非那时的互联网，而是青少年时期那种初次体验一切的经历：结识新朋友或恋人，接触新思想和亚文化等等。

-- [《互联网并没有变差，只是你老了》](https://www.seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/)

2、

人类是追求舒适的生物，我们总是选择阻力最小的道路，不这样做非常困难。但是，这样不利于一个人的成长，成长需要逆流而上，你需要刻意地为自己引入阻力。

-- [《阻力是成长的必要条件》](https://jameelur.com/blog/overcoming-friction-leads-to-growth)

3、

我不知道接下来会发生什么。但我觉得不会无聊。

-- [Daniel Stenberg](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/)，curl 项目创始人，展望2027年 AI 对项目的影响

4、

我遇到一个网站的验证码，点击后弹出一个窗口，提示有2个“手动验证步骤”：1. 按 Win + R 键；2. 按 Ctrl + V 键，然后按“运行”按钮。

起初我以为这是一种新型的验证码，需要操作实体键盘。但我很快意识到，这是诱骗我在自己的电脑上，运行复制到粘贴板的脚本。

-- [Hacker News 读者](https://news.ycombinator.com/item?id=49084404)

5、

追逐每个潮流并不会让你成为更优秀的工程师，也不会让你成为更好的人，但它绝对会让你更容易分心。

有些人每周都追逐新的模型，就属于这种情况。

-- [《错过的乐趣》](https://luminousmen.com/post/the-joy-of-missing-out/)


<!-- End -->


[![Powered by DartNode](https://dartnode.com/branding/DN-Open-Source-sm.png)](https://dartnode.com "Powered by DartNode - Free VPS for Open Source")
