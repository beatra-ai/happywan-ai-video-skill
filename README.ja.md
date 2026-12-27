# HappyWan AI Video Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [AI Video Generator Skill](https://github.com/beatra-ai/ai-video-generator-skill)

アリババの動画生成モデル HappyWan で、文章や写真、最初と最後のフレーム、参照素材から、2〜45 秒・最大 1080p の音声付き動画を作れます。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | HappyWanで、文章や写真、最初と最後のフレーム、参照素材から2〜45秒の音声付き動画を作れます。最大1080pで、ドラマや広告、SNS投稿に。 |
| **モデル** | HappyWan、HappyWan Prime |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。新規 Beatra アカウントには有効期限なしの初期クレジット 600 が付与されます（カード登録不要）。自動更新なしの買い切り制：Starter $9.90（17,000 クレジット・30 日間）または有効期限なしの追加パック $5（7,500 クレジット）から。課金は、その生成を明示的に依頼したとき、または価格カードを承認したときのみ実行されます。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="45 秒の HappyWan 動画 1 本から切り出した 4 コマ。山あいの架空の麺屋で、生地をのばし、ラー油をかけ、満席の客をもてなし、夕暮れにお茶を飲む。Beatra AI で生成。"></p>

*45 秒の HappyWan 動画 1 本から切り出した 4 コマ。山あいの架空の麺屋で、生地をのばし、ラー油をかけ、満席の客をもてなし、夕暮れにお茶を飲む。Beatra AI で生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`happywan-ai-video`](skills/happywan-ai-video) | [SKILL.md](skills/happywan-ai-video/SKILL.md) | 0.1.2 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/happywan-ai-video) から自動的に公開されています。問題の報告はそちらへお願いします。

## インストール

Beatra のリモート MCP サーバーに直接接続する場合（標準 MCP OAuth によるブラウザサインイン、または SSH／コンテナ向けの[デバイス認証](https://docs.beatra.ai/ja/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/happywan-ai-video-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/happywan-ai-video-skill
claude plugin install happywan-ai-video@happywan-ai-video-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/happywan-ai-video-skill
codex plugin add happywan-ai-video@happywan-ai-video-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/happywan-ai-video-skill
copilot plugin install happywan-ai-video@happywan-ai-video-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/happywan-ai-video-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/happywan-ai-video-skill happywan-ai-video
```

または、このリポジトリをクローンして `skills/happywan-ai-video` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/happywan-ai-video-skill から happywan-ai-video スキル（フォルダ skills/happywan-ai-video）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

## 作例

<p align="center"><img src="assets/preview-1.webp" width="800" alt="テキストから 1 回の生成で作った 45 秒の動画：架空の麺屋の一日を、夜明け前に戸を開けるところから夕暮れのお茶まで。Beatra AI で生成。"></p>

[▶ フル動画を見る（MP4）](assets/full-1.mp4)

*麺屋の一日を描いた 45 秒・480p の動画の全編。下の中国語プロンプトから、音も含めて作りました。Beatra AI で生成。*

エージェントへの依頼例：

```text
山あいの町で麺屋を営む店主の一日を、45 秒のドキュメンタリー風の動画にして：夜明け前に戸を開けて明かりをつけ、生地をこね、丼にラー油をかけ、店が客でいっぱいになり、夕暮れに店先でお茶を飲む。店主と店の見た目は最後まで同じで、環境音も付けて。
```

プロンプト：

```text
纪录片质感，暖色自然光。一位五十多岁的面馆老板和他的山间小店，人物、服装和店面前后一致。
0-8秒：天没亮的小镇石板街，薄雾，老板推开木门，点亮门口的灯，全景缓慢推进。木门吱呀声，远处鸡鸣。
8-17秒：后厨近景，老板揉面、拉面，面粉在光柱里飞起。案板拍打声。
17-26秒：大锅热气腾起，面条下锅，捞起入碗，浇上红油，特写。沸水声，热油滋啦声。
26-36秒：客人坐满小店，大家低头吃面，一位年轻客人抬头笑，老板在柜台后也笑了，中景横移。人声和碗筷声。
36-45秒：傍晚，老板坐在门口竹椅上喝茶，夕阳照着石板街，镜头缓缓升起看到整条街。轻柔吉他，画面渐暗。
```

<p align="center"><img src="assets/preview-2.webp" width="800" alt="テキストから生成した 5 秒のクローズアップ：窓辺の白いコーヒーカップから湯気が立ち、カメラがゆっくり寄る。Beatra AI で生成。"></p>

[▶ フル動画を見る（MP4）](assets/full-2.mp4)

*朝の光の中のコーヒーカップ。5 秒・480p の動画の全編で、下の中国語プロンプトから環境音も含めて作りました。Beatra AI で生成。*

エージェントへの依頼例：

```text
早朝の窓辺に置いた白い陶器のコーヒーカップの、5 秒のクローズアップを作って：湯気が立ちのぼり、カメラがゆっくり寄り、日の光がカップの縁をかすめ、遠くで鳥が鳴く。
```

プロンプト：

```text
清晨窗边，一只白色陶瓷咖啡杯的特写，热气缓缓升起，镜头慢慢推近，一道阳光掠过杯沿。环境声：远处鸟鸣，一声清脆的杯碟轻响。
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | テキスト：短い文章、台本、または変えたいところ | — | — |
| **入力** | 画像：動かす写真、最初と最後のフレーム、参照画像（任意） | JPG、PNG、WEBP | 1 リクエストあたり最大 50 枚／1 ファイル最大 30 MB |
| **入力** | 動画：編集・延長する動画、または参照動画（任意） | MP4、MOV | 1 リクエストあたり最大 10 本／最長 45 秒／1 ファイル最大 50 MB |
| **入力** | 音声：参照音声（任意） | MP3、WAV | 1 リクエストあたり最大 10 本／最長 45 秒／1 ファイル最大 15 MB |
| **出力** | 動画：音声付き動画1本 | MP4、MOV | 1 リクエストにつき 1 本／2〜45 秒／480p、720p、1080p／アスペクト比 16:9、9:16、1:1、4:3、3:4、21:9 |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **アップロード** — 1 ファイルあたり最大 100 MB。下記の各モデルの入力制限も適用されます
- **テキストから動画** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／アスペクト比 16:9、1:1、21:9、3:4、4:3、9:16／MOV、MP4
- **画像から動画** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／MOV、MP4
- **最初と最後のフレームから動画** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／MOV、MP4
- **参照素材から動画** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／アスペクト比 16:9、1:1、21:9、3:4、4:3、9:16／MOV、MP4
- **動画編集** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／MOV、MP4
- **動画の延長** — 2 モデル（HappyWan、HappyWan Prime）／480p〜1080p／2〜45 秒／MOV、MP4

## 得られるもの

- **1本で最長45秒** — 冒頭から展開、結末まで、ひと続きの動画で見せられます。
- **映像と音を一緒に** — セリフ、環境音、効果音、音楽が、場面に合わせて付きます。
- **手持ちの素材で演出** — 人物、商品、スタイル、カメラの動き、リズムを参照素材として渡せます。1本に画像50枚、動画10本、音声10本まで使えます。

## 活用シーン

- **ショートドラマや物語の場面** — あらすじを書くだけで、導入から結末までが1本の動画になります。
- **商品動画とブランド動画** — 商品写真1枚から、使っている様子や使う場面を映像で見せられます。
- **SNS動画** — TikTok、リール、ショート向けの縦型動画を、音まで付けて作ります。
- **手元の動画のアレンジ** — 天気、服、スタイルを変えたり、冒頭や最後に新しい場面を足したりできます。

## よくある質問

### HappyWanの動画は何秒まで作れますか？

最長45秒です。2秒から1秒単位で選べます。5秒はひとつの動作や1カットに、45秒は数カットの短い物語に向いています。

### HappyWanの動画は何から作れますか？

始め方は6通りです。文章、写真1枚、最初と最後のフレーム、参照素材、編集したい動画、延長したい動画から作れます。

### HappyWanの動画に音は付きますか？

はい、音は映像と一緒に作られます。セリフ、環境音、効果音、音楽の希望を伝えられ、無音の動画にもできます。

### 選べる縦横比と画質を教えてください。

画質は480p、720p、1080p、縦横比は16:9、9:16、1:1、4:3、3:4、21:9です。写真から始める動画や、編集・延長した動画は、元の素材の縦横比になります。

### 1本の動画に参照素材をいくつ使えますか？

合わせて70点まで使えます。内訳は画像50枚、動画10本、音声10本までです。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update happywan-ai-video` または
`gh skill update happywan-ai-video`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/happywan-ai-video?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）
