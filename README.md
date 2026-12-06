# 日本語資料の説明型見出しスキル

`slide-headings-ja/SKILL.md` が本体です。追加のライブラリやAPIキーは不要です。

## プロジェクトへの配置

解凍して、`slide-headings-ja` フォルダごと、プロジェクト内の次の場所に置きます。すでに同名スキルがあるときは上書きせず内容を比較してください。

- Codex: `.agents/skills/slide-headings-ja/SKILL.md`
- Claude Code: `.claude/skills/slide-headings-ja/SKILL.md`

既存のセッションで認識されなければ、新しいセッションを開いてください。
[Codex公式のスキルガイド](https://learn.chatgpt.com/docs/build-skills) / [Claude Code公式のスキルガイド](https://code.claude.com/docs/en/skills)

## 頼み方

**Codex**

> $slide-headings-ja を使って、この資料の見出しを確認して。差し替え案だけをページ順に出して。

**Claude Code**

> /slide-headings-ja この資料の見出しだけを直して。本文と図表はそのまま。

**PPT MasterやFrontend Slidesと併用**

> 新入社員向けの受付マニュアルを作って。ページ構成が決まったら日本語の見出しに slide-headings-ja を適用し、書き出し前に見出しだけを順に読んで最終確認して。

見出しの句読点を取るだけでなく、「何を扱うページか」を示すことが目的です。例：「見る順番、これだけ。」→「出発前の確認手順」。
