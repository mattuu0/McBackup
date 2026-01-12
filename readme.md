# McBackup
- Rust で開発された、Minecraft サーバー向けの高性能・多機能バックアップ管理ツールです。
## 📋 プロジェクト概要
- このプロジェクトは、Ubuntu (x64) 上で稼働する複数の Minecraft サーバーを安全かつ効率的に管理するために構築されています。SQLite によるデータ管理
WebUI による直感的な操作、暗号化、そしてタスクの自動化を提供します。

Rust の学習と実用性を兼ね備えた、システムツールを目指しています。

## ✨ 特徴 (Features)
- 柔軟なバックアップ対象指定:
  - 特定のフォルダやファイルを選択してバックアップ可能。
- バージョン管理と復元:
  - バックアップ履歴を SQLite で管理し、WebUI から任意のバージョンへ簡単に復元。
- セキュリティ:
  - バックアップデータの暗号化・復号化をサポート。
- WebUI 管理:
  - サーバーの状態確認、バックアップの実行、設定変更をブラウザから直感的に操作。
- 高度なスケジューリング:
  - 日時や特定の時刻を指定した自動バックアップ。
- 自動クリーンアップ:
  - 指定した日数を超えた古いバックアップファイルを自動的に削除し、ディスク容量を節約。
- カスタム・フック (Pre/Post Tasks):
  - バックアップ前：ワールドの保存停止コマンドの送信など。
  - バックアップ後：サーバーの再起動や外部通知など、任意のタスクを実行。
## 🛠 技術構成 (Tech Stack)
- Backend: Rust
- Database: SQLite
- Frontend: Web Standard (HTML/CSS/JS)
- Target Platform: Ubuntu (x64)

## 📂 ディレクトリ構成 (Architecture)
プロジェクトは、保守性と学習効率を高めるため Model-Service-Controller (MSC) パターンを採用しています。
```
├── src/
│   ├── main.rs          # エントリポイント
│   ├── controllers/     # APIエンドポイント、リクエスト制御
│   ├── services/        # バックアップ・暗号化などの主要ロジック
│   ├── models/          # データ構造、DBアクセス層 (SQLite)
│   └── utils/           # 共通ユーティリティ（ファイル操作、暗号化補助）
├── migrations/          # データベース初期化 SQL
├── web/                 # フロントエンド資産
└── config/              # 設定ファイル
```

## 🚀 セットアップ
```
git clone [https://github.com/mattuu0/McBackup.git](https://github.com/mattuu0/McBackup.git)
cd McBackup
```

## 🗺 開発ロードマップ
- [ ] 基本機能（バックアップ・復元・自動削除）の実装
- [ ] 各種機能のブラッシュアップ

## 🤝 貢献 (Contribution)
Rust の学習プロジェクトであるため、設計や実装に関するアドバイス、プルリクエストは大歓迎です。