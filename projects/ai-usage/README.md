# ai-usage — Claude（AI）のトークン使用量の記録

何の領域か：Claude Code・Claude.ai の定期タスク・Cowork など、AIが使ったトークン量と推定費用を「何に・どれだけ」で集計した物を置く。見る場所はダッシュボード https://claude.ai/artifact/CvLvUZqWLt14WkQAjRFqmV 。

中にあるもの：
- `YYYY-MM-DD_DD.md` … その週の集計の読み物（取り方の手順も最後にある）
- `usage-YYYY-MM-DD.json` … ダッシュボードに入れたデータの写し（週の始まりの日。11/25 からは、使用量ページの枠に合わせて水曜はじまり）
- `usage-weekly-until-2026-11-29.json` … 水曜はじまりに直す前の、月〜日の週まとめの元データ
- `plan.json` … 本人が使用量ページで読んだプランの％（％への換算に使う）
- `ideas.json` … まだ減らせそうな所（案）
- `dashboard-index.html` … ダッシュボードのページの写し（正本はダッシュボードの中）
- 毎朝の集め直しの仕組みと手順は `automations/使用量の集め直し/`（README.md と 手順.md）
- `father-line-watcher-prompt.md` … 父LINEの見張り（Haiku）の本文と作り方

進み具合・決めたことは Addness のタスク（親：【定常】自動で回る仕事）に書く。
