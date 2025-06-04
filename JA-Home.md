# Phantom Wiki

<div align="right">
  日本語 | <a href="https://github.com/aku11i/phantom/wiki/Home">English</a>
</div>

## 技術概要

**Phantom**は、開発者に優しいエレガントなインターフェースを持つ、Git worktreeを管理するための強力なCLIツールです。TypeScriptとモダンなNode.jsで構築されており、並行開発のための効率的なワークフローを提供し、複数の機能、バグ修正、コードレビューを同時に作業することを容易にします。

### 主な技術的特徴
- **ランタイム依存関係ゼロ** - 軽量で高速な実行
- **TypeScript** - モダンなESモジュールによる型安全なコードベース
- **クリーンアーキテクチャ** - CLI、Core、Gitレイヤーの関心の分離
- **包括的なテスト** - ネイティブNode.jsテストランナーによるユニットテスト
- **モダンなツール** - 高速ビルドのためのesbuild、コード品質のためのBiome

## クイックナビゲーション

### はじめに
- [開発環境のセットアップ](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Development-Setup) - 開発環境を設定する
- [クイックスタート](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Quick-Start) - 5分で始める
- [アーキテクチャ概要](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Architecture-Overview) - ハイレベルなシステム設計
- [コアコンセプト](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Core-Concepts) - 必須の概念と用語

### アーキテクチャ
- [技術スタック](https://github.com/aku11i/phantom/wiki/JA-Architecture-Technology-Stack) - 言語、フレームワーク、ツール
- [システム設計](https://github.com/aku11i/phantom/wiki/JA-Architecture-System-Design) - アーキテクチャパターンと原則
- [モジュール構造](https://github.com/aku11i/phantom/wiki/JA-Architecture-Module-Structure) - コード構成
- [データフロー](https://github.com/aku11i/phantom/wiki/JA-Architecture-Data-Flow) - システム内でのデータの流れ

### テスティング
- [テスト戦略](https://github.com/aku11i/phantom/wiki/JA-Testing-Testing-Strategy) - 全体的なテストアプローチ
- [ユニットテスト](https://github.com/aku11i/phantom/wiki/JA-Testing-Unit-Testing) - テストの作成と実行

### 開発ガイド
- [ローカル開発](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Local-Development) - ローカルでの実行
- [デバッグ](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Debugging) - デバッグテクニック
- [コードスタイル](https://github.com/aku11i/phantom/wiki/JA-Development-Guides-Code-Styles) - コーディング規約

### デプロイメント
- [ビルドプロセス](https://github.com/aku11i/phantom/wiki/JA-Deployment-Build-Process) - プロジェクトのビルド方法
- [CI/CD](https://github.com/aku11i/phantom/wiki/JA-Deployment-CI-CD) - 継続的インテグレーションとデプロイメント

## 開発者リソース

- **リポジトリ**: [github.com/aku11i/phantom](https://github.com/aku11i/phantom)
- **npmパッケージ**: [@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)
- **イシュートラッカー**: [GitHub Issues](https://github.com/aku11i/phantom/issues)
- **CI/CDパイプライン**: [GitHub Actions](https://github.com/aku11i/phantom/actions)

## 技術要件

- **Node.js**: v22.0.0以上
- **パッケージマネージャー**: pnpm（推奨）またはnpm
- **Git**: worktreeサポートを持つモダンバージョン

## クイックコマンドリファレンス

```bash
# グローバルインストール
npm install -g @aku11i/phantom

# 新しいphantom（worktree）を作成
phantom create <name> [branch]

# すべてのphantomをリスト
phantom list

# phantom内でコマンドを実行
phantom exec <name> <command>

# phantomシェルに入る
phantom shell <name>

# phantomを削除
phantom delete <name>
```

詳細なドキュメントについては、上記のセクションを探索するか、[クイックスタートガイド](https://github.com/aku11i/phantom/wiki/JA-Getting-Started-Quick-Start)をご覧ください。