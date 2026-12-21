# ds930-prompts — AI駆動開発のプロンプト例を Claude Code のスキルに

デジタル庁「AI駆動開発実践ガイドブック」（DS-930・2026年12月17日公表・全 96 ページ）の
「2.2. 工程別 AI 活用とプロンプト例」を、ひとつの `SKILL.md` にまとめました。

- 短縮 URL: https://j.aicu.ai/DS930
- 解説動画（AiCuty のミナとナオ）: https://www.youtube.com/watch?v=1nufVxiPxBs

## 入れ方

```bash
mkdir -p ~/.claude/skills/ds930-prompts
curl -L https://raw.githubusercontent.com/aicuai/GenAI-Steam/main/ds930-prompts/SKILL.md \
  -o ~/.claude/skills/ds930-prompts/SKILL.md
```

プロジェクトだけで使うなら `.claude/skills/ds930-prompts/SKILL.md` に置きます。
Claude Code で「要件を聞き取って」「この不具合を直したい」などと頼むと、対応する例を選んで
「調査 → 計画 → 合意 → 実装 → 検証」の順に進め、合意のところで止まって確認を求めるように書いてあります。
`SKILL.md` はただの Markdown なので、ほかのエージェントや手でコピーして使うこともできます。

## 出典と利用条件

出典：デジタル庁「AI駆動開発実践ガイドブック」（2026年12月17日）
https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79
（本文 PDF・関連ガイドライン: https://www.digital.go.jp/resources/standard_guidelines ）

本フォルダの内容は、同書をもとに AICU が編集・作成したものです（公共データ利用規約 第1.0版）。
デジタル庁が作成したものではありません。プロンプトは参考例です。案件の内容に応じて調整し、
AI に入力してよい情報の区分（同書 1.3.2）を守って使ってください。
