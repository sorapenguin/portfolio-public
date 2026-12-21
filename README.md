# portfolio-public

バックエンド・インフラ・AI 駆動開発を軸に、Web サービスと Android ゲームを、企画から本番公開・改善まで一人で作っています。
このリポジトリは、その紹介と、一部のコードの抜粋です。

---

## まず見ていただきたいもの（すべて公開して動いています）

| 名前 | 内容 | URL |
|---|---|---|
| ポートフォリオ | 制作物の一覧 | https://sorapenguin.github.io/portfoliowp/ |
| RouteLab | CCNA / CCNP 向けの Cisco CLI シミュレーター（主力） | https://routelab.sorapenguin.dev |
| CLIDrillLab | LPIC・Docker・Kubernetes・Ansible などのコマンド演習 | https://cli-drill-lab.sorapenguin.dev |
| tech-lab | IT 資格の演習サービス。共通ログイン基盤の発行元 | https://tech-lab.sorapenguin.dev |
| GoLab | AWS・Azure・GCP の設計判断を再現する演習 | https://path-trace-lab.sorapenguin.dev |
| InfraLab | インフラ障害対応の演習 | https://runbook-lab.sorapenguin.dev |
| Zenn | 技術記事 | https://zenn.dev/sorapenguin |

**本番サービスのコード・認証情報・インフラ設定は、このリポジトリには含めていません。** 設計の考え方と実際に動いている姿は、上のサービスとポートフォリオで見られます。

---

## 取り組み方

**AI 駆動開発**
Claude Code・Codex に、実装・検証・レビューを任せる開発体制を自分で設計しています。完成の定義を先に決め、仕様・設計・受け入れの判断は自分で持ちます。

**状態を持つロジックは、エンジンとして切り出す**
CLI の再現（コマンドパーサー／状態機械／採点）や、クラウドの経路・権限の判定を、画面から独立したエンジンとして設計しています。

**機械検証で品質を担保する**
教材データはスキーマ・可解性・答え漏れ・重複を自動で検査してから公開し、AI に実際に解かせる検証も組み合わせています。

**複数サービスを 1 台の VPS で運用する**
Docker Compose と Traefik で複数のサービスを集約し、共通ログイン（JWT）、体験版／チケット制のアクセス制御、CI/CD を設計・構築しています。

---

## このリポジトリの中身（コードの抜粋）

各プロジェクトの特定時点のコードを抽出したものです。継続的に同期されるリポジトリではなく、最新の姿は上のサービスで見られます。

### Android アプリ（Kotlin）

| プロジェクト | 技術 | 概要 |
|---|---|---|
| [IdleGame](./IdleGame) | Kotlin / Room / Retrofit / Jetpack Compose | 放置系 RPG。ストア版とポートフォリオ版のマルチフレーバー構成 |
| [HoshiPost](./HoshiPost) | Kotlin / Jetpack Compose / Canvas | 線つなぎ配達ルートパズル。Canvas による独自描画 |
| [Nonogram](./Nonogram) | Kotlin / Jetpack Compose | ノノグラムパズルアプリ |
| [PixelArtApp](./PixelArtApp) | Kotlin / Compose / Hilt / Retrofit / Room | ピクセルアートパズル |

### KorGE ゲーム（Kotlin Multiplatform）

| プロジェクト | 技術 | 概要 |
|---|---|---|
| [SkyIsland](./SkyIsland) | Kotlin / KorGE | ターン制ローグライク |
| [IslandDevKot](./IslandDevKot) | Kotlin / KorGE | 島開拓ゲーム。A\* 経路探索・クラフト |
| [StarSaga](./StarSaga) | Kotlin / KorGE | 2D アドベンチャーの初期版 |
| [StarTerra](./StarTerra) | Kotlin / KorGE | 箱庭ゲームの初期版 |

### Unity ゲーム（C#）

| プロジェクト | 技術 | 概要 |
|---|---|---|
| [IdleMine](./IdleMine) | Unity / C# | 放置系採掘ゲームの試作 |

### Web

| プロジェクト | 技術 | 概要 |
|---|---|---|
| [puzzle-web](./puzzle-web) | Vanilla JS | ノノグラム・ぬりかべ・カックロ・ピクセルアートのパズルサイト |
| [StellarRiseWeb](./StellarRiseWeb) | TypeScript / Vite | 放置 RPG の Web 版。Web Workers でオフライン計算 |
| [JET](./JET) | React / TypeScript / Vite | コードの実行過程を追う学習アプリ |
| [InfraLab](./InfraLab) | C# / ASP.NET Core / Blazor WASM / PostgreSQL | インフラ障害対応を状態機械で表現した学習アプリ。サーバー側で正答を保持し、楽観排他・冪等性制御を実装 |
| [GoLab](./GoLab) | Go（標準ライブラリのみ） | DNS から DB までのリクエスト経路を、決定論的なシミュレーションで再現 |
| [Calendo](./Calendo) | C# / ASP.NET Core / SignalR / EF Core | 複数ユーザー向けのリアルタイム共有カレンダー |

---

## 補足

- コードの抜粋は 2026 年 7 月時点のものです。InfraLab と GoLab は、その後も開発を続け、現在は本番で公開しています。
- `local.properties`・`.env`・ビルド成果物は含めていません。
- `puzzle-web/js/config.js` の API URL はダミー値です。
