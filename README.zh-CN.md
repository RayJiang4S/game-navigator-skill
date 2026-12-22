# 游戏领航师 · Game Navigator

### 让你的 AI 伙伴，陪你走这段旅途。

找路、规划装备与技能、理解难选的分支，也记住那些值得以后回来的地方。
游戏领航师把你已有的 AI 助理连接到 Windows 电脑或掌机上正在玩的已支持游戏。

[English](README.md) · [3 分钟开始指引](https://gamenavigator.raycraftlab.com/zh-cn/start?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=start-zh) · [30 款支持 Steam 游戏（含 29 款深度只读存档 + 当前画面，持续深化中）](https://gamenavigator.raycraftlab.com/zh-cn/games?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=games-zh) · [实时能力清单（llms.txt）](https://gamenavigator.raycraftlab.com/llms.txt) · [产品主页](https://gamenavigator.raycraftlab.com/?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=readme-zh) · [Discord 社区](https://discord.gg/dQ8a4suhxj)

**开始前需要：**电脑上能使用 Skill 的 AI 工具，以及 Windows 上的已支持游戏。
安装 Skill 和本地领航端，登录后连接游戏设备。想试哪款再确认领取：最多 3 款，每款 30 天。
你使用的 AI 工具费用另行计算。

![从提问到结合游戏情境的领航](assets/journey.svg)

**实机演示视频（真机录屏）：**[深度存档·队伍装备与营地箱核对实录（B站）](https://www.bilibili.com/video/BV14s12zrELk/) · [主线进度·已访地图宝箱与不剧透核对实录（B站）](https://www.bilibili.com/video/BV18U1MzrERf/) · [查看全部 30 款支持游戏（29 款深度存档 + 画面）与官网案例](https://gamenavigator.raycraftlab.com/zh-cn/games?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=demos-zh)

## 开始使用

把下面这段话复制给正在使用的 **WorkBuddy、Claude Code、Codex、Antigravity、Cursor、Gemini CLI、OpenClaw、Muse、OpenCode、Windsurf、OpenAI Dots** 或其他兼容 `SKILL.md` 的 AI 助手：

```text
请帮我安装官方游戏领航师 Skill 和领航端。
Windows 使用 https://gamenavigator.raycraftlab.com/install.ps1，
macOS 或 Linux 使用 https://gamenavigator.raycraftlab.com/install.sh。
请先检查安装脚本再执行，然后引导我登录并连接玩游戏的电脑。
启用任何游戏的试用前，请先问我。
```

AI 工具需要支持 `SKILL.md` / `.agents/skills`，并能执行安装命令（同时兼容 **GitHub Copilot、Cline、Trae、Grok Bot** 等本地或云端助手——云端/跨网助手可通过内置零知识加密中继连接）。如果它不能安装软件，先打开
[产品页](https://gamenavigator.raycraftlab.com/?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=install-zh)，按页面引导开始。
你不需要自己把命令搬到另一台掌机的终端里执行。

如果你熟悉从 GitHub 直接安装 Skill，目录是 [`skills/game-navigator`](skills/game-navigator)。
仅装 Skill 不等于装好程序，首次使用时它会继续引导安装官方领航端。

<details>
<summary>已经在使用 skills CLI？</summary>

可以请你的 AI 工具检查并执行：

```sh
npx skills add RayJiang4S/game-navigator-skill --skill game-navigator
```

按提示选择你的 AI 工具。默认装到当前项目；如需跨项目使用，可加 `--global`。
然后在 AI 工具中说“帮我开始使用游戏领航师”，它会继续引导安装官方程序和登录。
安装不会启用试用。这条可选路径需要 Node.js；上面的普通安装方式不要求用户另装它。

</details>

登录后，告诉领航师游戏在这台电脑，还是在另一台 Windows。
这台电脑会下载并安装游戏端；装好后通常会自动连上，你不需要抄配对码。
如果没有自动连上，或者游戏在另一台 Windows，把安装窗口或托盘里的 6 位数字发回对话。
你同意这款游戏领航包的 30 天试用之后，才会下载这一款领航包。然后打开游戏，直接开口。
AI 工具所在的领航端支持 Windows、macOS 和受支持的 Linux；游戏端目前运行于 Windows。

## 直接这样问

- “接下来该往哪里走？还有什么没探索到？”
- “刚拿到这件装备，适合谁？技能和队伍需要调整吗？”
- “这几个选择有什么区别？先给我一点提示，别剧透。”
- “记住这个打不开的箱子，拿到需要的东西后帮我想起回来。”

这是提问示例，不代表每款游戏都具备相同能力。可获取的信息取决于游戏和版本：
有的来自当前画面，有的来自存档，有的需要单独同意安装经过审查的观察组件。
[每款游戏当前能帮什么，以产品页为准](https://gamenavigator.raycraftlab.com/?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=capabilities-zh)。

### 先问眼前这一屏

围绕玩家能打开的技能、装备和配方页面来商量。经过验证的存档可以提供保存时的等级、可用技能点和经验。不存档也能针对眼前画面提问。未展示的装备、任务变量和未保存的内部变化，目前不能完整读取。不会安装存档编辑器或研究工具。
[产品页](https://gamenavigator.raycraftlab.com/?utm_source=github&utm_medium=repository&utm_campaign=skill-launch&utm_content=capabilities-zh)
持续更新各游戏的实际能力与版本范围。

有用的装备问题，是比较眼前能看到的属性，把存档读数标成保存时的信息，当前技能页面缺失时再请玩家打开。被动效果和当前技能不清楚时，只看较大的伤害数字还不够。查看时先保留原配装。游戏操作仍由玩家完成。

## 免费 Skill，不等于免费开放全部功能

**这里的 Skill 开源；核心程序和商业服务仍然闭源。**
符合条件的账号最多可以选择 3 款不同游戏，每款从领取时开始独立试用 30 天。
每次启用试用都需要你确认，删除重装不会重新计算。
之后可通过订阅使用已支持目录，或在开放购买时单独购买某款游戏的永久权限。
已有权益的用户直接使用，不因更换安装入口重新试用或购买。
具体资格、购买开放状态和权益由服务端判断。你使用的 AI 工具及其费用另行计算。

## 隐私与安全

游戏存档、画面和本地旅途记忆不会上传到游戏领航师服务端。
你选择的 AI 工具可能处理交给它的信息，具体以该工具的政策为准。
自动共创信息收集默认关闭，只有你同意才开启。领航师不代玩、不修改内存、不绕过反作弊；
可选观察组件会单独解释用途与影响，再由你决定。

<details>
<summary>会安装什么？安全方面需要知道什么？</summary>

GitHub 和目录里的包是可阅读的使用手册，不是读取游戏的程序。官方安装会下载闭源的本地领航端
和基础目录；Windows 游戏设备上的游戏端另行安装。游戏包按需安装，不会一次装全。
可选游戏观察组件需要单独决定，可能向游戏目录添加文件；普通安装不代表同意安装它们。

安装器会用同一 HTTPS 服务提供的 SHA-256 校验下载包。这能发现损坏或不一致，但不是独立的
发行者签名，也不能证明软件绝对无害。当前是 beta，不宣称已达到完整签名、公证的正式版标准。
执行前应检查安装脚本；校验失败或系统拦截时应停止，不要关闭安全保护。

服务端处理登录、设备配对、权限和更新；游戏资料留在领航端和游戏端，但你选择的 AI 工具可能
按其政策处理这些资料。被目录收录不等于通过安全背书。详情和私下报障方式见[安全说明](SECURITY.md)。

</details>

[隐私说明](https://gamenavigator.raycraftlab.com/privacy?lang=zh-CN) · [服务条款](https://gamenavigator.raycraftlab.com/terms?lang=zh-CN)

## 反馈与更新

无论是在安装、登录、连接 Windows 游戏电脑阶段，还是**实际进游戏游玩时**觉得哪句回答别扭、读取边界不顺手、剧透尺度不舒服或有更好的优化想法，都欢迎直接告诉作者：

- **直接在 AI 对话里反馈**：装好后在对话里直接跟你的 AI 伙伴说一声“帮我把这个体验问题反馈给作者”即可直达（不会上传存档、截图或凭据）；
- **Discord 社区**：加入 [Game Navigator 官方 Discord](https://discord.gg/dQ8a4suhxj) 交流体验、许愿新游戏或讨论合作；
- **邮件或联系页**：发送邮件至 `support@raycraftlab.com`，或使用[官方联系页](https://gamenavigator.raycraftlab.com/contact?lang=zh-CN)。

**公开 Beta 反馈答谢（只谢真反馈，不搞抽奖）：**凡是提交的问题或优化建议被采纳，作者会通过人工授权为你的账号开通**对应单款游戏的长期使用权**；若帮忙定位重大问题或提供关键改进贡献，则开通**全目录长期使用权**（均不占用原有 3 款 30 天自助试用名额）。

GitHub Issues 是公开的，请不要提交存档、含个人信息的截图、密码或付款信息。
想增加游戏，也可以直接在产品页表达想玩的游戏。

本仓库同步维护中的用户 Skill，不包含三端程序源码、完整游戏数据或项目维护工具。
官方程序的下载和更新仍由产品服务提供。

## 许可范围

**本仓库**中的 Skill 和原创说明采用 [MIT 许可](LICENSE)。
它不覆盖闭源程序、服务、受保护的游戏包内容和第三方游戏素材，也不授予订阅、试用或商标使用权。
游戏领航师是独立产品，与 GitHub、Steam、所列 AI 工具和游戏没有官方隶属关系。
