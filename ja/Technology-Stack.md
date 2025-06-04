# 技術スタック

このドキュメントでは、Phantomの開発で使用されている技術、言語、フレームワーク、ツールについて詳しく説明します。

## コア技術

### TypeScript (v5.7.2)
- **目的**: 主要開発言語
- **使用機能**:
  - 最大限の型安全性を実現するstrictモード
  - モダンなES2022機能
  - 型推論とジェネリクス
  - Result型のための判別共用体
- **設定**: [tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json)

### Node.js (v22+)
- **目的**: ランタイム環境
- **使用機能**:
  - ビルトインテストランナー（外部テストフレームワーク不要）
  - ネイティブESモジュール
  - 子プロセスの生成
  - ファイルシステム操作
  - パス操作
- **最小バージョン**: v22.0.0
- **ソース**: [package.json#L36](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L36)

### ゼロランタイム依存関係
- **哲学**: 外部ランタイム依存関係なし
- **利点**:
  - 高速なインストール
  - セキュリティ攻撃面の削減
  - 予測可能な動作
  - 配布の容易性

## 開発ツール

### パッケージマネージャー

#### pnpm (v9.0.0+)
- **目的**: パッケージ管理とワークスペース処理
- **pnpmを選んだ理由**:
  - 効率的なディスク容量使用
  - 高速なインストール
  - 厳格な依存関係解決
- **ソース**: [package.json#L37](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L37)

### コード品質ツール

#### Biome (v1.9.4)
- **目的**: リンティングとフォーマット
- **設定**: [biome.json](https://github.com/aku11i/phantom/blob/main/biome.json)
- **機能**:
  - 高速なパフォーマンス
  - 意見を持ったフォーマット
  - ビルトインのリンティングルール
- **主要設定**:
  - インデント: タブ
  - 行幅: 120
  - クォートスタイル: シングルクォート

#### TypeScriptコンパイラ
- **目的**: 型チェックとコンパイル
- **設定**:
  ```json
  {
    "compilerOptions": {
      "target": "ES2022",
      "module": "NodeNext",
      "strict": true,
      "esModuleInterop": true,
      "skipLibCheck": true,
      "forceConsistentCasingInFileNames": true
    }
  }
  ```

### テストフレームワーク

#### Node.jsビルトインテストランナー
- **目的**: ユニットテストと統合テスト
- **使用機能**:
  - ネイティブテストランナー（Jest/Mocha不要）
  - `mock.module()`によるビルトインモック機能
  - アサーションユーティリティ
  - テストの分離
- **テストパターン**: `*.test.ts`ファイル
- **例**:
  ```typescript
  import { test, mock } from "node:test";
  import assert from "node:assert";
  ```

### ビルドツール

#### カスタムビルドスクリプト
- **目的**: TypeScriptのコンパイルと配布
- **場所**: [build.ts](https://github.com/aku11i/phantom/blob/main/build.ts)
- **機能**:
  - 出力ディレクトリのクリーン
  - TypeScriptのコンパイル
  - 実行権限の保持
  - バンドルなし（コードのデバッグ可能性を維持）

## CLIフレームワーク

### Commander.js (v12.1.0)
- **目的**: CLI引数の解析とコマンドルーティング
- **使用方法**: 開発依存関係のみ
- **使用機能**:
  - サブコマンドサポート
  - オプション解析
  - ヘルプ生成
  - バージョン処理

### 設計上の決定

#### ランタイムでのCLIフレームワーク不使用
Commander.jsは開発で使用されますが、ランタイムでは以下を使用:
- 可能な場合はネイティブ`process.argv`解析
- 最小限の抽象化レイヤー
- 直接的なコマンド処理

## バージョン管理統合

### Git
- **最小バージョン**: v2.15.0（worktreeサポートのため）
- **統合方法**: 子プロセスの生成
- **使用コマンド**:
  - `git worktree add/remove/list`
  - `git branch`
  - `git rev-parse`
  - `git status`

## システム要件

### サポートプラットフォーム
- **macOS**: フルサポート
- **Linux**: フルサポート
- **Windows**: フルサポート（Git for Windowsが必要）

### シェルサポート
- **Bash**: フルサポート
- **Zsh**: フルサポート
- **Fish**: フルサポート
- **PowerShell**: 基本サポート
- **デフォルト**: `$SHELL`環境変数を使用

## 開発環境

### 推奨IDE

#### Visual Studio Code
- **拡張機能**:
  - TypeScript言語サポート
  - フォーマット用Biome拡張機能
  - Git統合用GitLens
- **設定**: [Development Setup](https://github.com/aku11i/phantom/wiki/Development-Setup)参照

### 代替IDE
- **WebStorm/IntelliJ**: 完全なTypeScriptサポート
- **Neovim**: TypeScript LSP付き
- **Sublime Text**: TypeScriptパッケージ付き

## CI/CDツール

### GitHub Actions
- **目的**: 自動テストとリリース
- **ワークフロー**:
  - 複数のNode.jsバージョンでのテスト
  - リントと型チェック
  - 自動npmパブリッシング
- **設定**: [.github/workflows/](https://github.com/aku11i/phantom/tree/main/.github/workflows)

## パッケージレジストリ

### npmレジストリ
- **パッケージ名**: `@aku11i/phantom`
- **スコープ**: `@aku11i`
- **レジストリURL**: https://registry.npmjs.org/
- **パッケージURL**: [npmjs.com/package/@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)

## アーキテクチャパターン

### Result型パターン
- **インスピレーション**: RustのResult<T, E>
- **実装**: カスタムTypeScript実装
- **目的**: 型安全なエラーハンドリング
- **ソース**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### 依存性注入
- **方法**: コンストラクタ注入
- **テスト**: テストダブル用のMock.module()
- **DIフレームワークなし**: シンプルさのための手動配線

## セキュリティツール

### npm Audit
- **目的**: 依存関係の脆弱性スキャン
- **頻度**: 各インストール時
- **ポリシー**: 既知の脆弱性ゼロ

### TypeScript Strictモード
- **目的**: コンパイル時の安全性
- **機能**:
  - 暗黙的なanyなし
  - 厳格なnullチェック
  - 厳格な関数型

## ドキュメントツール

### Markdown
- **目的**: すべてのドキュメント
- **フレーバー**: GitHub Flavored Markdown
- **ツール**: 任意のマークダウンエディタ

### Mermaid
- **目的**: アーキテクチャ図
- **使用方法**: マークダウンに埋め込み
- **サポート**: GitHubでネイティブレンダリング

## 将来の検討事項

### 潜在的な追加機能
1. **バンドリング**: 単一ファイル配布のためのesbuild
2. **シェル補完**: 自動補完生成
3. **設定**: TOML/YAML設定ファイルサポート
4. **プラグイン**: 動的コマンドローディング

### ミニマルの維持
ユーザーに大きな価値を提供する機能を追加しながら、ゼロ依存性の哲学を維持することが目標です。

## まとめ

Phantomの技術スタックは意図的にミニマルで、以下に焦点を当てています：
- 型安全性のためのモダンなTypeScript
- 機能性のためのNode.jsビルトイン
- シンプルさのためのゼロランタイム依存関係
- 開発のための標準ツール

このアプローチにより、Phantomは高速で安全、かつメンテナンスが容易な状態を保っています。