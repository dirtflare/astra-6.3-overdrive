![ASTRA 6.3 OVERDRIVE — Stop babysitting your AI.](assets/overdrive.png)

# ASTRA 6.3 — OVERDRIVE

**Give it the goal. Let it execute. Make it prove it.**

A lightweight AGENTS.md kit for GPT-6.3 Astra in Codex. Copy one file. No installer, plugins, or model changes.

[English](README.md) · [日本語ガイド](#日本語ガイド) · [9 examples](task-prompts.md) · [MIT](LICENSE)

## 日本語ガイド

**AIの子守りは終わりだ。ゴールを与えろ。実行させろ。結果で証明させろ。**

「修正しました」と言われた後、何を試せば直ったと分かるでしょうか。このテンプレートは、Codex が修正前の問題を再現し、修正後に同じ操作を試して、確認できたことを報告するための短い作業ルールです。

| ファイル | 使い方 |
| --- | --- |
| [AGENTS.ja.md](AGENTS.ja.md) | 日本語版。ファイル名を `AGENTS.md` にして使います。 |
| [AGENTS.md](AGENTS.md) | 英語版。そのまま使えます。 |
| [task-prompts.md](task-prompts.md) | Web・3D・動画・性能改善など、日英9組の依頼例。必要なときだけ参照します。 |

## まず1つのプロジェクトで試す

1. 使いたい言語のファイルを読み、プロジェクトのルートに `AGENTS.md` として置きます。既存の指示がある場合は元を保管し、必要な部分だけ統合してください。
2. そのプロジェクトで新しい Codex セッションを開き、次の依頼を試します。

   > ファイルは変更せず、このプロジェクトで不具合を直すとき、修正の前後で何を確認するか教えてください。

3. 同じ条件での再現、差分の確認、未検証点の報告が回答に含まれるかを見ます。実際の修正では、テスト結果や変更差分も確認してください。

全案件で使う場合は、通常 `~/.codex/AGENTS.md` に共通部分を統合します。同じ階層の `AGENTS.override.md` や案件固有の指示については [Codex の読み込み規則](https://learn.chatgpt.com/docs/agent-configuration/agents-md) を参照してください。元に戻すには追加した部分だけを外し、以前の指示を復元します。

## どんな違いを確認するか

数量がゼロの注文を1個として扱う不具合なら、次の3件を同じテストで確認します。表は架空の単価500円での期待値です。

| 入力 | 期待する合計 | 確かめること |
| --- | ---: | --- |
| 数量 0 | 0円 | 元の不具合が解消したか |
| 数量なし | 500円 | 省略時の既定値を保ったか |
| 数量 3 | 1,500円 | 通常の計算を壊していないか |

## 適用範囲

GPT-6.3 Astra を想定した作業指示です。モデル設定・安全制限・利用上限は変更しません。パスワードや顧客データを指示書に書かないでください。操作の制限には、実行環境の権限設定や承認機能も併用してください。

## 参考資料 / References

- [OpenAI · Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [OpenAI · Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model#gpt-6.3-astra-prompting-best-practices)
- [51bodila · 101 percent of Astra 6.3](https://github.com/51bodila/101-percent-of-astra-6.3) — 検証と評価の考え方を参考にしました。 / Inspiration for verification and evaluation.

独立したコミュニティ資料です。 / Independent community resource.
