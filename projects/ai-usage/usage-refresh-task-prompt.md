# Claude 使用量の集め直し（やり方）

ダッシュボード：https://claude.ai/artifact/CvLvUZqWLt14WkQAjRFqmV

やり方：ダッシュボードの上の「集め直しを頼む（文をコピー）」を押し、Claude アプリの「Code」（クラウドの Claude Code）で新しい会話を開いて貼る。貼る文の正本は、ダッシュボードのページ（dashboard-index.html の最後の script の text）。

なぜこの形か（2026-11-29 に試して分かったこと）：
- 会話の記録を読む道具（list_sessions・list_events・get_session）は、クラウドの Claude Code の会話にしか無い。
- クラウドの Claude Code から作った定期タスクには連携の道具が付かず、動いても集められない（試した trig_0173HS5dswNiRdqn1LxfebEP は「不要・消してよい」と名前を変えて止めた）。
- アーティファクトの画面からは Claude Code Remote の連携が見えないので、ページを開いた時に自動で集め直すことはできない。

1回の費用の見込み：定価換算 3〜8 ドル分（プランの 0.3〜0.6％）。
