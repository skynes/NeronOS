<img src="NeronOS-Source/app/src/neronos/res/drawable-nodpi/neron_dragon.webp" align="right" width="96" alt="Neron">

# NeronOS

[English](README.md) · [Русский](README.ru.md) · **简体中文**

NeronOS 是一系列由 AI 助手操控的操作系统。你可以用语音控制设备上几乎所有的功能。我们从手机开始做起。

## NeronOS Mobile

“打开手电筒。”这条指令可以直接在手机上执行，无需把你的语音发送到云端。

不过，其他语音助手也能打开手电筒。那为什么还要专门做一套操作系统呢？

想象一下，你正在旅行，想追一集喜欢的剧，或者看一场直播。你对 AI 智能体说：

> 连上 VPN，再通过 Wi-Fi 把手机的网络共享给酒店房间里的电视。

等智能体自行在局域网里找到电视、连上电视并完成设置后，你接着说：

> 在流媒体平台上找到最新一部《蜘蛛侠》电影，在电视上播放。

你不用在网络设置、各种应用和遥控器之间来回切换，也不用研究电视怎么用、有哪些功能，只需说出指令，剩下的就交给 AI 智能体（它会设置网络，识别出你房间里的电视，连接电视并配置电视的网络，打开你喜欢的电影或电视剧，再从手机投屏到电视上。如果电视支持直接播放，它就会直接在电视上播放）。

这听起来像是谍战片里的黑客技术，甚至像魔法，但这只是 AI 能为你做的一小部分事情。

NeronOS Mobile 是一款基于 Android 和 LineageOS 的实验性移动操作系统。Neron 有自己的主屏幕和一项系统服务。

普通应用没有权限执行的操作，就由这项服务来完成。如果某项操作需要你确认，Neron 会先征得你的同意，再执行操作。

简单的指令，Neron 在手机上就能处理。遇到更复杂的任务，你可以接入 Neron Cloud，或通过 OpenAI、Anthropic 或 Google 的订阅服务使用自己的 AI 智能体。

> 你可以决定智能体能使用手机的哪些功能，也可以解除所有限制，授予它完全访问权限（**Full Access**），让它自行决策并执行你交给它的任务。

NeronOS 还支持 MCP。你可以把手机连到电脑上，继续使用你自己的 AI 智能体。

它可以直接在内核层面与手机交互，无需额外的软件或命令，比单独使用 adb 更高效，功能也强大得多。

### 如何体验

我们正在 **Google Pixel** 手机和其他几款设备 上测试 NeronOS Mobile。

你现在就可以查看 [NeronOS Mobile 源代码](https://github.com/skynes/neronos-mobile)和 [Android 客户端源代码](https://github.com/skynes/neron-android)。

本仓库不提供现成的固件镜像（对 GitHub 来说，镜像文件稍微大了那么一点）。

你可以在 [Neron.one](https://neron.one/) 上请 Neron 检查你的手机是否兼容，并帮你编译或安装 NeronOS 固件。

## 什么是 Neron Cloud（也叫 Neron.one）？

使用 AI 不需要自己租服务器、挑选各种模型、琢磨今天哪家服务商表现最好、哪家最划算，也不用输入几十个 API 密钥……

只要打开 [Neron Cloud](https://neron.one/)，交代任务，就能得到想要的结果。

我们专门搭建了这个云端平台，把所有模型和最前沿的技术汇集在一起，让你以最优惠的条件使用它们。

无需安装 NeronOS Mobile，你也可以使用 Neron Cloud。

同样，不用 Neron Cloud 也能使用 NeronOS。你可以配置自己的模型和订阅服务，把平时用的 Hermes 或 ClawBot 集成到系统里，看你习惯用哪一个……

最后，我们还想说：
我们的项目是开放的，任何人都可以查看和验证。我们会尽力让更多人用得上它，让订购配送服务、缴纳水电燃气费等日常琐事自动完成，为你省下宝贵的时间，陪伴亲友，或是独自享受一段时光。

欢迎支持这个项目，提出你的想法，试试 [Neron Cloud](https://neron.one/)。通过它，你可以安装 [NeronOS](https://os.neron.one)，提出新功能建议，甚至亲自实现这个功能，哪怕你对编程一无所知。

和我们一起，迈向美好的数字新世界！
