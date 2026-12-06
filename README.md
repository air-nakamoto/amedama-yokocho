# あめだま横丁

同じあめ玉を3つ以上そろえて消す、ブラウザで遊ぶマッチ3パズルです。レベルをクリアするたびに強化カードを選び、ラン内で強化を積み上げます。

現行ゲーム版：v2_13（Ver.2.13）。文書整備のみの変更はゲーム版を上げません。

## 遊び方

ブラウザで **https://air-nakamoto.github.io/amedama-yokocho/** を開くと遊べます。`index.html` をダウンロードしてブラウザで開いても遊べます。インストールは不要です。

- となりのあめ玉をスワイプ（またはタップ2回）で入れ替え、縦横に3つ以上並べると消えます。
- 4つ一直線で包み紙あめ、L字・T字でリボンあめ、5つ以上一直線でチョコ玉ができます。
- クエストは全24ステージ・6エリア。全クリアするとエンドレスが解放されます。

## ファイル案内

| ファイル | 役割 |
| --- | --- |
| [index.html](index.html) | ゲーム本体。単一HTML、音はブラウザ内で合成 |
| [docs/spec.md](docs/spec.md) | 現行仕様 |
| [docs/devlog.md](docs/devlog.md) | 開発経緯と判断理由 |
| [ROADMAP.md](ROADMAP.md) | 今後の更新案・優先順位 |
| [CHANGELOG.md](CHANGELOG.md) | バージョン別変更履歴 |
| [AGENTS.md](AGENTS.md) | 人間・AIの共同開発ルール |
| [docs/proposals/logo-layout.html](docs/proposals/logo-layout.html) | タイトルロゴの版組案（提案のみ・採用検討中。ゲーム本編は未実装） |
| [docs/proposals/top-design.html](docs/proposals/top-design.html) | トップ画面と「あめだま」の字のデザイン案。案A’と「光つや×縁丸め・ココア」は本編に採用（2026-12-06）、案B・Cはクリア後の切りかえ候補として保留 |
| [docs/proposals/game-look.html](docs/proposals/game-look.html) | ゲーム画面の配色案と、ゲーム中の看板娘のセリフ案（2026-12-06。きなこの地とセリフ・動きは本編に採用） |
| [docs/test-plan.md](docs/test-plan.md) | 検証計画と過去の確認状況 |

## 共同開発

参加するAI・人間はまず [AGENTS.md](AGENTS.md) を確認してください。仕様と実装の差異は報告し、関連文書を変更と一緒に更新します。未実装の案はロードマップで管理します。

## 公開・検証状況

GitHubリポジトリは公開。ゲームは GitHub Pages で公開しています：**https://air-nakamoto.github.io/amedama-yokocho/** （2026-12-05公開。mainの内容が自動で反映されます）。mainにはv2_13以降の未リリースの変更（トップ画面、エリアの区切り演出、ステージの星など）が入っています。タイトルロゴとトップ画面の見た目は2026-12-06に採用したもの（[デザイン案](docs/proposals/top-design.html)）が入っています（PR #5、2026-12-06統合）。ゲーム画面の配色（きなこ）とゲーム中の看板娘のセリフ・動き、強化カード「星のおまけ」も入っています（PR #6、2026-12-06統合。経緯は[案のページ](docs/proposals/game-look.html)）。詳細は [CHANGELOG.md](CHANGELOG.md)。v2_13の全24面通し、エンドレス切替、音と実機表示の網羅的検証は未完了です。
