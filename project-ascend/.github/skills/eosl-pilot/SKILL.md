---
name: eosl-pilot
description: EOSLの影響調査、差分分析、回帰試験のAI活用を比較し、工数・品質・費用を検証する。
---

1. docs/eosl/02-intake.md と docs/eosl/03-pilot.md を読み、対象、比較条件、判定者を確認する。
2. docs/eosl/work/ の下にテーマ別の作業場所を用意し、templates/eosl/ の pilot.md、knowledge.md、measurements.csv を必要に応じて複製する。再開時は既存記録を使う。
3. 評価用の正解を調査用入力から分離する。正解が参照できる場合は盲検評価として扱わない。機密データを複製しない。
4. 実測前は計画と空の計測表まで作る。実測後は件数、難度、欠損、重大な見逃し、追加費用を確認し、集計式と結果を書く。測定できない項目は理由を残す。
5. 拡大・追加検証・保留の推奨と判断理由を記録し、docs/eosl/00-status.md にリンクする。
