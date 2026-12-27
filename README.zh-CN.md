# HappyWan AI Video Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Video Generator Skill](https://github.com/beatra-ai/ai-video-generator-skill)

用阿里的视频模型 HappyWan，把一句话、一张图片、首尾帧或参考素材做成 2 到 45 秒、带声音的视频，最高 1080p，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 用 HappyWan 把一句话、一张图片、首尾帧或参考素材做成 2 到 45 秒、带声音的视频，最高 1080p，适合短剧、广告和短视频。 |
| **底层模型** | HappyWan、HappyWan Prime |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="同一条 45 秒 HappyWan 视频里的四帧，讲一家虚构的山间面馆：扯面、浇红油、客人满座、傍晚喝茶。由 Beatra AI 生成。"></p>

*同一条 45 秒 HappyWan 视频里的四帧，讲一家虚构的山间面馆：扯面、浇红油、客人满座、傍晚喝茶。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`happywan-ai-video`](skills/happywan-ai-video) | [SKILL.md](skills/happywan-ai-video/SKILL.md) | 0.1.2 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/happywan-ai-video) 自动发布，问题请到那里反馈。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/happywan-ai-video-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/happywan-ai-video-skill
claude plugin install happywan-ai-video@happywan-ai-video-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/happywan-ai-video-skill
codex plugin add happywan-ai-video@happywan-ai-video-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/happywan-ai-video-skill
copilot plugin install happywan-ai-video@happywan-ai-video-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/happywan-ai-video-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/happywan-ai-video-skill happywan-ai-video
```

也可以克隆本仓库，把 `skills/happywan-ai-video` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/happywan-ai-video-skill 安装 happywan-ai-video skill（目录 skills/happywan-ai-video），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

## 效果示例

<p align="center"><img src="assets/preview-1.webp" width="800" alt="一次生成的 45 秒文生视频：虚构面馆的一天，从天没亮开门到傍晚喝茶。由 Beatra AI 生成。"></p>

[▶ 观看完整视频（MP4）](assets/full-1.mp4)

*完整的 45 秒 480p 文生视频：山间面馆的一天，声音也由模型生成。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
做一条 45 秒、纪录片质感的视频，拍山间小镇一位面馆老板的一天：天没亮开门点灯，后厨揉面，面条入碗浇上红油，客人坐满小店，傍晚在门口喝茶。人物和店面前后一致，带环境声。
```

提示词：

```text
纪录片质感，暖色自然光。一位五十多岁的面馆老板和他的山间小店，人物、服装和店面前后一致。
0-8秒：天没亮的小镇石板街，薄雾，老板推开木门，点亮门口的灯，全景缓慢推进。木门吱呀声，远处鸡鸣。
8-17秒：后厨近景，老板揉面、拉面，面粉在光柱里飞起。案板拍打声。
17-26秒：大锅热气腾起，面条下锅，捞起入碗，浇上红油，特写。沸水声，热油滋啦声。
26-36秒：客人坐满小店，大家低头吃面，一位年轻客人抬头笑，老板在柜台后也笑了，中景横移。人声和碗筷声。
36-45秒：傍晚，老板坐在门口竹椅上喝茶，夕阳照着石板街，镜头缓缓升起看到整条街。轻柔吉他，画面渐暗。
```

<p align="center"><img src="assets/preview-2.webp" width="800" alt="5 秒文生视频特写：窗边一只白色咖啡杯热气升起，镜头慢慢推近。由 Beatra AI 生成。"></p>

[▶ 观看完整视频（MP4）](assets/full-2.mp4)

*完整的 5 秒 480p 文生视频：晨光里的咖啡杯，带模型生成的环境声。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
做一段 5 秒的特写：清晨窗边一只白色陶瓷咖啡杯，热气缓缓升起，镜头慢慢推近，一道阳光掠过杯沿，远处有鸟鸣。
```

提示词：

```text
清晨窗边，一只白色陶瓷咖啡杯的特写，热气缓缓升起，镜头慢慢推近，一道阳光掠过杯沿。环境声：远处鸟鸣，一声清脆的杯碟轻响。
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 文本：一句话、一段剧本，或要改的地方 | — | — |
| **输入** | 图片：要动起来的图片、首尾帧或参考图（可选） | JPG、PNG、WEBP | 单次最多 50 张；单个文件最大 30 MB |
| **输入** | 视频：要修改或延长的视频，或参考视频（可选） | MP4、MOV | 单次最多 10 段；最长 45 秒；单个文件最大 50 MB |
| **输入** | 音频：参考音频（可选） | MP3、WAV | 单次最多 10 段；最长 45 秒；单个文件最大 15 MB |
| **输出** | 视频：一条带声音的视频 | MP4、MOV | 单次 1 段；2–45 秒；480p、720p、1080p；画幅 16:9、9:16、1:1、4:3、3:4、21:9 |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **文生视频** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；画幅 16:9、1:1、21:9、3:4、4:3、9:16；MOV、MP4
- **图生视频** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；MOV、MP4
- **首尾帧生视频** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；MOV、MP4
- **参考生视频** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；画幅 16:9、1:1、21:9、3:4、4:3、9:16；MOV、MP4
- **视频编辑** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；MOV、MP4
- **视频延长** — 2 个模型（HappyWan、HappyWan Prime）；480p 至 1080p；2–45 秒；MOV、MP4

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 文生视频 2；图生视频 2；首尾帧生视频 2；参考生视频 2；视频编辑 2；视频延长 2（HappyWan、HappyWan Prime）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **一条最长 45 秒** — 开头、转折和结尾，一条视频就能讲完整。
- **画面和声音一起生成** — 对白、环境声、音效和配乐都跟着画面走。
- **拿自己的素材当参考** — 人物、产品、风格、运镜、节奏，都能照着你给的素材来，一条视频最多用 50 张图片、10 段视频和 10 段音频。

## 适用场景

- **短剧和故事片段** — 写下情节怎么走，生成一条有铺垫、有转折、有结尾的片段。
- **产品视频和广告** — 一张产品图，就能拍出它怎么用、摆在什么场景里。
- **短视频** — 做抖音、视频号、快手用的竖屏视频，声音也一并配好。
- **改手头的视频** — 给视频换天气、换衣服、换风格，或者在开头、结尾接上一段新画面。

## 常见问题

### HappyWan 一条视频最长多少秒？

最长 45 秒，最短 2 秒，中间的整数秒都能选。5 秒适合一个动作或一个镜头，45 秒能讲一个有几个镜头的小故事。

### 可以用什么来生成 HappyWan 视频？

六种都可以：一句话、一张图片、首尾帧、一组参考素材、一段要修改的视频，或者一段要延长的视频。

### HappyWan 生成的视频有声音吗？

有，声音和画面一起生成。可以写明想要的对白、环境声、音效或配乐，也可以做成静音视频。

### 可以选哪些画幅和清晰度？

清晰度有 480p、720p 和 1080p，画幅有 16:9、9:16、1:1、4:3、3:4 和 21:9。用图片当开头，或者修改、延长已有视频时，画幅和原素材一致。

### 一条视频可以用多少参考素材？

一条视频最多用 70 个参考素材，其中图片最多 50 张、视频最多 10 段、音频最多 10 段。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update happywan-ai-video` 或 `gh skill update happywan-ai-video`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/happywan-ai-video?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
