# 受注領域拡張｜EOSL後の開発を引き受けるための作業資料

**社内検討用**　2026年12月15日時点のヒアリングをもとに作成。目標は2027年11月頃のEOSL終了前に、次の開発担当範囲と発注条件を合意すること。

## 社内で再開する

1. GptCode をVS Codeのルートとして開く。既存リポジトリに統合する場合、特に `.github/copilot-instructions.md` は既存の指示と比較して統合する。
2. 社内のCopilot Chatで指定されたGPTモデル（6.1 Sol）を選択。初回は下の依頼文を使う。スキルの自動認識が使えない場合も、指定のMarkdownをチャットに添付して進められる。
3. 回答を [社内ヒアリング](docs/eosl/02-intake.md) に反映し、[進捗メモ](docs/eosl/00-status.md) を更新する。社内の実データや資料は社内でのみ扱う。

### 初回の依頼文

> 受注領域拡張の検討を再開します。.github/skills/eosl-intake/SKILL.md、docs/eosl/00-status.md、01-strategy.md、02-intake.md（すべて同じ資料フォルダ）を読んでください。開発言語・ミドルウェア・担当工程について、これから共有する情報を反映してください。確認済みの事項は聞き直さず、最初の実証テーマを決めるために不足する質問を優先順に最大3つ出してください。今回はアプリケーションを変更しないでください。

## 目的別の入口

| 作業 | 読む資料 | 使用する手順 |
|---|---|---|
| 方針を社内で説明する | [受注戦略](docs/eosl/01-strategy.md) | 顧客向けの説明と社内の受注目標を分ける |
| 技術構成・契約・工程を追加する | [ヒアリング](docs/eosl/02-intake.md) | [eosl-intake](.github/skills/eosl-intake/SKILL.md) |
| 実証候補を選び、コストと品質を比較する | [実証計画](docs/eosl/03-pilot.md) | [eosl-pilot](.github/skills/eosl-pilot/SKILL.md) |
| 次期案件の提案を作る | [受注までの計画](docs/eosl/04-roadmap.md) | [eosl-proposal](.github/skills/eosl-proposal/SKILL.md) |

作業記録は docs/eosl/work/ 以下にテーマごとに作成する。テンプレートは原本を残す。別のチャットで再開するときは進捗メモと該当テーマの記録だけを渡す。
