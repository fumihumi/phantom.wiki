# Phantom Wiki

**言語:** [English](https://github.com/aku11i/phantom/wiki/Home) | [日本語](#)

**Phantom**は、並行開発ワークフローのためのGitワークツリー管理を簡素化する強力なCLIツールです。複数の機能、バグ修正、コードレビューを同時に作業することを容易にする、Gitワークツリーの作成、管理、切り替えのための直感的なインターフェースを提供します。

## クイックナビゲーション

### はじめに
- [開発環境のセットアップ](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Development-Setup) - 開発環境の設定
- [クイックスタート](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Quick-Start) - 5分でphantomを始める
- [アーキテクチャ概要](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Architecture-Overview) - 高レベルシステム設計
- [コアコンセプト](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Core-Concepts) - 重要な技術概念と用語

### アーキテクチャ
- [技術スタック](https://github.com/aku11i/phantom/wiki/JA-Architecture-Technology-Stack) - 使用言語、フレームワーク、ツール
- [システム設計](https://github.com/aku11i/phantom/wiki/JA-Architecture-System-Design) - 全体的なアーキテクチャとデザインパターン
- [モジュール構造](https://github.com/aku11i/phantom/wiki/JA-Architecture-Module-Structure) - コードの構成と依存関係
- [データフロー](https://github.com/aku11i/phantom/wiki/JA-Architecture-Data-Flow) - システム内でのデータの流れ

### テスト
- [テスト戦略](https://github.com/aku11i/phantom/wiki/JA-Testing-Testing-Strategy) - 全体的なテストアプローチ
- [単体テスト](https://github.com/aku11i/phantom/wiki/JA-Testing-Unit-Testing) - 単体テストの作成と実行

### 開発ガイド
- [ローカル開発](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Local-Development) - phantomのローカル実行
- [コードスタイル](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Code-Styles) - コーディング規約とスタイルガイド
- [デバッグ](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Debugging) - デバッグ技術とツール

### デプロイメント
- [ビルドプロセス](https://github.com/aku11i/phantom/wiki/JA-Deployment-Build-Process) - プロジェクトのビルド方法
- [CI/CD](https://github.com/aku11i/phantom/wiki/JA-Deployment-CI-CD) - 継続的インテグレーションとデプロイメント

## 主要な開発者リソース

- **リポジトリ**: [github.com/aku11i/phantom](https://github.com/aku11i/phantom)
- **NPMパッケージ**: [npmjs.com/package/@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)
- **イシュートラッカー**: [GitHub Issues](https://github.com/aku11i/phantom/issues)
- **プルリクエスト**: [GitHub PRs](https://github.com/aku11i/phantom/pulls)
- **CI/CDパイプライン**: [GitHub Actions](https://github.com/aku11i/phantom/actions)

## 技術概要

PhantomはTypeScriptとNode.jsで構築されており、以下の特徴があります：

- **ゼロランタイム依存関係**: 外部依存関係なしで軽量かつ高速
- **型安全アーキテクチャ**: 堅牢なエラーハンドリングのためのResult<T, E>パターンを使用
- **クリーンなコード構造**: 関心事の明確な分離による単一責任原則に従う
- **包括的なテスト**: Node.js組み込みテストランナーによる完全なテストカバレッジ
- **開発者フレンドリー**: 複雑なGit操作を簡素化する直感的なCLIコマンド

### コア機能

1. **ワークツリー管理**
   - 一つのコマンドでマッチングブランチとワークツリーを作成
   - 既存のブランチをワークツリーとしてアタッチ
   - すべてのワークツリーとそのステータスをリスト表示
   - ワークツリーとオプションでブランチを削除

2. **コンテキスト切り替え**
   - 任意のワークツリーコンテキストでコマンドを実行
   - ワークツリーでインタラクティブシェルを開く
   - ツール統合のためのワークツリーへの絶対パスを取得

3. **統合サポート**
   - スクリプティング用の環境変数
   - tmux、VS Code、その他のツールとシームレスに動作
   - シェル補完サポート（近日公開）

## コントリビューション

コントリビューションを歓迎します！詳細は[コントリビューションガイド](https://github.com/aku11i/phantom/blob/main/README.md#contributing)をご覧ください：

- コードスタイルと規約
- テスト要件
- プルリクエストプロセス
- 開発ワークフロー

## ライセンス

Phantomは[MITライセンス](https://github.com/aku11i/phantom/blob/main/LICENSE)の下でライセンスされています。