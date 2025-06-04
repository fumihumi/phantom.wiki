# 開発環境のセットアップ

このガイドでは、Phantomの開発環境をセットアップする方法について説明します。

## 前提条件

### 必要なソフトウェア

1. **Node.js** (v22.0.0以上)
   - [nodejs.org](https://nodejs.org)からダウンロード
   - インストール確認: `node --version`
   - ソース: [package.json#L36](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L36)

2. **Git** (v2.15.0以上、ワークツリーサポートのため)
   - [git-scm.com](https://git-scm.com)からダウンロード
   - インストール確認: `git --version`

3. **pnpm** (v9.0.0以上)
   - インストール: `npm install -g pnpm`
   - インストール確認: `pnpm --version`
   - ソース: [package.json#L37](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L37)

### 推奨ツール

- **VS Code** TypeScript拡張機能付き
- **GitHub CLI** PR/イシュー管理用
- **tmux** 拡張ターミナル管理用

## 開発環境のセットアップ

### 1. リポジトリのクローン

```bash
git clone https://github.com/aku11i/phantom.git
cd phantom
```

### 2. 依存関係のインストール

```bash
pnpm install
```

これにより、すべての開発依存関係がインストールされます。Phantomにはランタイム依存関係がないことに注意してください。

### 3. プロジェクトのビルド

```bash
pnpm build
```

これにより、TypeScriptコンパイラが実行され、配布ファイルが作成されます。
ソース: [build.ts](https://github.com/aku11i/phantom/blob/main/build.ts)

### 4. テストの実行

```bash
pnpm test
```

Node.js組み込みテストランナーですべてが正しく動作していることを確認します。
ソース: [package.json#L11](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L11)

### 5. ローカル開発用のリンク

開発バージョンをグローバルに使用するには：

```bash
pnpm link --global
```

これで、システムのどこでも`phantom`コマンドを使用できます。

## 開発スクリプト

開発で利用可能なnpmスクリプト：

```bash
pnpm typecheck   # TypeScript型チェックを実行
pnpm lint        # Biomeリンターを実行
pnpm test        # すべてのテストを実行
pnpm ready       # すべてのチェック（lint、typecheck、test）を実行
pnpm build       # プロジェクトをビルド
```

ソース: [package.json#L7-L13](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L7-L13)

## IDE設定

### VS Code設定

`.vscode/settings.json`を作成：

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "biomejs.biome",
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

### Biome設定

プロジェクトはリンティングとフォーマットにBiomeを使用します。設定は[biome.json](https://github.com/aku11i/phantom/blob/main/biome.json)にあります。

主な設定：
- インデント: タブ
- 行幅: 120
- クォートスタイル: シングルクォート

## 環境変数

開発中に設定したい場合があります：

```bash
export NODE_ENV=development
```

phantomシェルのテスト用：
- `PHANTOM=1` - phantomシェルで自動的に設定
- `PHANTOM_NAME` - 現在のワークツリー名
- `PHANTOM_PATH` - ワークツリーへの絶対パス

## トラブルシューティング

### よくある問題

1. **Nodeバージョンの不一致**
   - Node.js v22以上を使用
   - バージョン管理には[nvm](https://github.com/nvm-sh/nvm)の使用を検討

2. **pnpmが見つからない**
   - グローバルインストール: `npm install -g pnpm`

3. **型エラー**
   - `pnpm typecheck`を実行して詳細なエラーを確認
   - すべての依存関係がインストールされていることを確認

4. **テストの失敗**
   - Node.jsバージョンの互換性を確認
   - `pnpm ready`を実行してすべてのチェックが合格することを確認

## 次のステップ

- コードベース構造を理解するために[アーキテクチャ概要](https://github.com/aku11i/phantom/wiki/ja/Architecture-Overview)を読む
- 主要な用語については[コアコンセプト](https://github.com/aku11i/phantom/wiki/ja/Core-Concepts)を確認
- Phantomの使用を開始するには[クイックスタート](https://github.com/aku11i/phantom/wiki/ja/Quick-Start)を参照