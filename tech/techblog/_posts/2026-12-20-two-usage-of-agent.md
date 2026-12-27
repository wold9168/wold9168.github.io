---
layout: post
title: "Agent 的两种使用范式"
tags: [LLM, Agent,development,]
author:
  - wold9168
math: false
mermaid: true
render_with_liquid: false
---

我过来写一写技术博客排解一下我考研的苦闷。我有一篇技术博客是我考研之前就想写的，虽然这篇技术博客并不介绍什么新颖的观点，但我觉得我还是有一写的必要——我想来谈一谈在开发场景下 Agent 的使用，尤其是如何正确地把Agent放在一个开发场景的角色里。

# 我们有两种 Agent

我们有两种 Agent，一种是类似于 Claude Code、Codex、DeepSeek Harness、Pi Agent、OpenCode 的 Agent，这类 Agent 的显著特点是，他们的理念非常类似于微软那个 Copilot 的理念，即与你工作在同一台计算机上，和你一起操作计算机；另一种是类似于 Hermes Agent、OpenClaw、Multica 那样，这些 Agent 项目最开始的特点一般是让 LLM 接入你的即时聊天工具或者 OA 系统，来充当聊天机器人[^2]。

[^2]: 说起来，我本来不是那么喜欢聊天机器人，我的意思是说，我可能并不是 Hermes、OpenClaw 这些项目的受众。我尝试过一段时间的 Hermes，尝试把他接入到 QQ 和我自建的内网 Matrix 里，然而我很快就放弃了这一举动。Hermes 做许多工作都让人感觉力不从心，并且对我的树莓派产生了很大的性能压力。另一个比较难过的点在于，Hermes 对 Agent 和模型的配置比较野蛮，前端里对 Hermes 的配置是一个巨大的表单，并且由于一些字体渲染问题，这个表单里的大部分字样显示的并不算清晰，亦或者我需要去写一份 JSON 文件，像配置 VSCode/VSCodium 那样去配置它。同时我还遇到一个无法在 Hermes 的页面中的终端里输入中文的 Bug，想来是 Linux 所独有。这些蹩脚之处迫使我很快就放弃了 Hermes 的使用。即便让我比较惊喜的是 Hermes 对 Computer Use 和 Agent 的浏览器能力的集成做得相当好，以至于接入的 LLM 能够很自然地去使用 Chrome 之类的浏览器访问我内网的软件设施，例如我自建的 forgejo 服务。我相当欣赏 Hermes 的这点。

第一种 Agent 我们更加熟悉，Claude Code、Codex、DeepSeek Harness、Pi Agent、OpenCode，我们每天都在使用这些 Agent。这类 Agent 我们一般称为 Coding Agent。与之相对，聊天机器人的一类则是 chatbot。

这两种 Agent 的主要区别就是，**是否直接和用户一起进行工作**。

显而易见的，使用 Chatbot 类 Agent 的一个好处是，测试和开发可以在同一时间段进行。用户在自己的设备上维护的是项目一个可以运行的版本，而非一个 Work In Progress（WIP）版本。

# Coding Agent 中的问题

如果你是一个默认启用 git 的 signoff 配置，即设置了`commit.gpgsign=true`，并且恰好为你的 GnuPG 密钥设置了密码的工程师，那你很可能知道我在说什么。

Coding Agent 在 Git 仓库中工作的时候，自顾自地把 Git 仓库提交了。他的提交使用你的凭据，每一次都需要由你在 `pinentry` 上操作，为它的 signoff 行为进行鉴权。Agent 也许只做了一部分工作，但是它可以阻塞在这个鉴权这里，直到 GnuPG 超时。

我们有许多很直接的解决办法：在 AGENTS.md 里限制一下 Coding Agent 的提交行为；unset `commit.gpgsign=true`，亦或者，仅仅在`--local`这一级进行 unset；使用一个不带密码的 GnuPG 密钥进行 Git 签名……反正办法多种多样。但我觉得这些办法都不合我的心意。

我认为，提交行为应该是以我的身份进行的行为。Agent 无权代表我进行代码提交。即便一次提交可能有80%甚至100%的代码都是 Agent 写的，我也需要区分人工审计过的工作和完全 Vibe Coding 的工作，后者一般意味着某种 AI slop [^1] 亦或者用不知道从什么渠道获取到的 LLM Token 生成的杂七杂八，亦即通俗意义上的 AI 屎山。

[^1]: AI 泔水。

我创作的提交，我审计过的提交，与AI创作的提交，完全由AI自己审计的提交，让这四种提交混用一种身份？那太野蛮了。

如此，我便希望让 Agent 在我的开发作业中获取一个独立的身份。

# 为 Chatbot 赋予身份

开一个容器，在里面部署 Multica Runtime，然后把这个 Multica Runtime 接入到 Multica 中。

Multica 是一个多 Agent 协作的平台，有点像那种 OA 系统，不过你的「同事」都由 Agent 扮演。

我为这个容器配置了独立的 SSH 密钥和 GnuPG 签名，现在这个容器里的 Agent 能够以一个独立的 Forgejo 账号来参与我的开发事务。

这样让我避免了我的计算机里维护一个庞大的完全由 AI 驱动的工作区。像我现在在我的「工作目录」[^2]里维护了一个名为`_llmtmp`的文件夹，我几乎让所有的 Agent 都以这个文件夹作为工作区进行工作。我保证这个工作区中任何文件的清理都不会为我带来麻烦。这使得我避免在 DeepSeek Harness 打开的工作区选择对话框中做一些 GUI 里的点选。但是模型在这个工作区里进行一项工作的时候，不可避免会在有时尝试探索其他路径下的内容，并因此为上下文引入不必要的噪音。我希望 Agent 完成一些相对精细并且需要一定程度上主动探索仓库下代码的工作的时候，能够不受这些噪音影响。所以我把相当一部分的 Agent 工作划归纯粹的 Vibe Coding，并且迁移到了 Agent 自己的 Forgejo 账号上。

# 对外暴露 Agent 的开发结果

我有自己的 Forgejo，Agent 也有自己的 Forgejo 账号。这样做的好处是我可以很轻松地区分出哪些工作是人类做的，或者人类提供担保的，而哪些工作是纯粹的 Vibe Coding，是我偶尔冒出来的一个奇思妙想所诞生的这么一组代码。

[^2]: 对我而言是`~/Documents/_WIP/`这个路径下的文件夹

Agent 对我在 Forgejo 上的 Git 仓库没有任何权限，他只能提出 Pull Request，然后等我来 Merge。

我对 GitHub 暴露的 commit 中由此剔除了 Agent 的提交历史。因为 `Signed-off-by:` 这一签名被社区公认应该仅供人类使用，LLM 以及其驱动的 Agent 应该使用 `Assisted-by:` 或者 `Co-developed-by:` 来标注 Agent 工具、模型身份、模型版本。

# 延伸：对 Coding Agent 的思考

Chatbot 的应用终究是引出一个问题，那就是 Coding Agent 的意义在哪里。

我一直觉得我喜欢 Coding Agent 甚于 Chatbot，只是有的时候 Coding Agent 无法胜任我想要的工作。我希望阐明这种喜欢的情绪从何而来。我信任我的情感与直觉，因为我知道我的喜爱不会出现得无缘无故，一定是 Coding Agent 有一些优秀的设计在吸引我使用它。

显而易见，Coding Agent 简洁，高效。大部分直接工作在终端中，以 TUI 形式呈现的 Coding Agent，他们只需要你使用 zoxide 切换一下目录，然后马上就能开始工作。你无须关心之前的会话历史。在终端里敲下`dsh-tui`或者`pi`，我们马上就能得到一个新的会话窗口。

最少的交互步骤往往暴露的是开发者最希望你第一时间体验到的功能。那么对于 Coding Agent 这种形态的产品而言，敲下指令并且启动之，我们第一时间感受到的是一个新会话的对话框。我们离开了旧有的会话的限制。旧有的会话的内容，它随着配置与工作区中文件（例如`AGENTS.md`）的存留而存留。这是我能想到的第一个点。

我其实应该能产生更多思考。Coding Agent 真的是很简单的产品，他把 LLM 的 API 调用，给你一个对话框，然后在你的电脑里做些事情。但是在过去的几年里，我们见证 LLM 从无到有，Agent 从笨拙到灵敏，AI 的触角从学术界蔓延到业界，最后在我们的电脑里「长出手脚」。如火如荼的社区里，有无数优秀的产品如流星般划过天际，再也没留下一点痕迹。现在存留下来的产品，他们一定是做对了什么事情，以至于他们能更好地去贯彻这简单且直接的产品思路。他们到底做对了什么？

我最近对 Multica 许了许多愿望，其中有许多是关于 Multica 自身的。我未来可能会维护一个 Multica 的 fork，名字我都想好了，叫 yaa，全称是 Yet Another Agent。我想做这个项目许久了。我构想将许多 Agent 的良好特性整合在一起，例如：调度层、Agent和执行层三者分离；开箱即用的「Workspace Write」沙箱；细粒度文件权限/网络控制；使得 Coding Agent 开箱即用地在当前计算机上通过容器或者多用户创建自己的身份（来扮演 Chatbot）；允许直接在命令行中调用并且将输出通过管道给出；允许多个 Agent 互相监督、彼此协作；让用户维护一份在调度层中的模型卡，作为配置下发给网络中的 Agent；允许用户为调度层启用一个模型网关……我对 Agent 的想法还是挺多的，不过我一位不清楚是否愿意透露姓名的良师益友似乎维护有一个 Multica 的分支将这些全部都搞定。他说晚一点会分享给我看一看。我不知道他那边弄得好不好。