# aikatsu-daily-log

アイカツ情報の記録と、情報まとめのショート動画づくりに使うリポジトリ。

- `data/`, `docs/`, `scripts/`：アイカツ情報のダイジェスト（日次・週次・月次）とサイト生成
- `video/`：ショート動画の台本・編集ルール・制作プロジェクト

## 動画を作るとき

動画の台本・構成・編集に関わる作業では、始める前に必ず次の2つを読み、そのルールに従うこと。

- [video/script-style-guide.md](video/script-style-guide.md)：台本の書き方（構成の型、話し手「いちず」のキャラ、口調、言い回し）
- [video/editing-guide.md](video/editing-guide.md)：編集のルール（短いカット割り、少ない文字のテロップ、アニメーションは控えめ、BGM のタイミング など）

- 過去の台本と構成表は `video/scripts/` にある。新しい台本もここに保存する。
- 動画は `video/remotion/` の Remotion プロジェクトで作る（使い方は `video/remotion/README.md`）。
- 公式画像・ナレーション音声などの素材は git に入れない。
