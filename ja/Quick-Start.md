# クイックスタート

5分でPhantomを実行しましょう！このガイドでは、インストールと基本的な使用方法について説明します。

## インストール

### オプション1: npmからインストール（推奨）

```bash
npm install -g @aku11i/phantom
```

またはpnpmを使用：

```bash
pnpm add -g @aku11i/phantom
```

### オプション2: ソースからインストール

```bash
git clone https://github.com/aku11i/phantom.git
cd phantom
pnpm install
pnpm build
pnpm link --global
```

### インストールの確認

```bash
phantom version
```

バージョン情報が表示されるはずです。

## 基本的な使用方法

### 1. 新しい機能ブランチを作成

従来のGitワークフロー：
```bash
# 従来のアプローチ（面倒）
git worktree add -b feature/new-feature ../project-feature/new-feature
cd ../project-feature/new-feature
```

Phantomを使用：
```bash
phantom create feature/new-feature
```

一つのコマンドで新しいワークツリーとブランチを作成します！

### 2. ワークツリーでシェルを開く

```bash
phantom shell feature/new-feature
```

または作成してすぐにシェルを開く：
```bash
phantom create feature/new-feature --shell
```

### 3. すべてのワークツリーをリスト表示

```bash
phantom list
```

出力例：
```
feature/new-feature → /path/to/repo/.git/phantom/worktrees/feature-new-feature
  • fix/bug-123     → /path/to/repo/.git/phantom/worktrees/fix-bug-123
  main              → /path/to/repo
```

### 4. ワークツリーでコマンドを実行

ディレクトリを変更せずにコマンドを実行：
```bash
phantom exec feature/new-feature npm test
phantom exec feature/new-feature git status
```

### 5. ワークツリーのパスを取得

スクリプティングやツール統合に便利：
```bash
cd $(phantom where feature/new-feature)
```

### 6. ワークツリーを削除

```bash
phantom delete feature/new-feature
```

コミットされていない変更がある場合の強制削除：
```bash
phantom delete feature/new-feature --force
```

## 一般的なワークフロー

### 並行開発

複数の機能を同時に作業：

```bash
# 機能ブランチを作成
phantom create feature/auth --shell
# 認証機能の作業...

# 別の機能に切り替え
phantom create feature/api --shell
# API機能の作業...

# クイックステータスチェック
phantom exec feature/auth git status
phantom exec feature/api npm test
```

### 緊急ホットフィックス

現在の作業を中断せずに緊急修正を処理：

```bash
# 機能開発中...
# 緊急バグが報告された！

phantom create hotfix/critical-bug --shell
# バグを修正...
git commit -m "重要なバグを修正"
git push

# 機能作業に戻る
phantom shell feature/current-work
```

### コードレビュー

作業ディレクトリに影響を与えずにPRをレビュー：

```bash
# 既存のPRブランチにアタッチ
phantom attach origin/pr/123 
phantom shell pr-123

# または直接コマンドを実行
phantom exec pr-123 npm test
phantom exec pr-123 npm run lint
```

## シェル統合

### 環境変数

任意のphantomシェルで：
- `PHANTOM=1` - phantomシェルにいることを示す
- `PHANTOM_NAME` - 現在のワークツリー名
- `PHANTOM_PATH` - ワークツリーへの絶対パス

スクリプトでの使用例：
```bash
if [ -n "$PHANTOM" ]; then
  echo "phantomで作業中: $PHANTOM_NAME"
fi
```

### tmux統合

ワークツリーごとにtmuxセッションを作成：
```bash
phantom create feature/new --exec "tmux new-session -d -s feature-new"
tmux attach -t feature-new
```

### VS Code統合

ワークツリーでVS Codeを開く：
```bash
phantom exec feature/new code .
```

またはパスを使用：
```bash
code $(phantom where feature/new)
```

## ヒントとコツ

1. **命名規則**: Phantomはブランチ名を安全なディレクトリ名に変換
   - `feature/new-api` → `feature-new-api`
   - `fix/bug-123` → `fix-bug-123`

2. **タブ補完**: シェルのパス補完を使用
   ```bash
   phantom shell <TAB>  # 利用可能なワークツリーを表示
   ```

3. **クイック切り替え**: シェルエイリアスと組み合わせる
   ```bash
   alias pw='phantom where'
   alias ps='phantom shell'
   
   # 使用方法
   cd $(pw feature)
   ps feature
   ```

4. **クリーンアップ**: 古いワークツリーをリストして削除
   ```bash
   phantom list
   phantom delete old-feature --force
   ```

## 次のステップ

- [コアコンセプト](https://github.com/aku11i/phantom/wiki/ja/Core-Concepts)について詳しく学ぶ
- [アーキテクチャ概要](https://github.com/aku11i/phantom/wiki/ja/Architecture-Overview)を探索
- [ローカル開発](https://github.com/aku11i/phantom/wiki/ja/Local-Development)について読む

## ヘルプの取得

- コマンドヘルプは`phantom --help`を実行
- 既知の問題は[GitHub Issues](https://github.com/aku11i/phantom/issues)を確認
- [完全なドキュメント](https://github.com/aku11i/phantom/wiki/ja)を読む