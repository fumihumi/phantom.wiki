# コアコンセプト

これらのコアコンセプトを理解することで、Phantomを効果的に使用し、その開発に貢献することができます。

## Gitワークツリー

### Gitワークツリーとは？

Gitワークツリーは、単一のGitリポジトリに複数の作業ディレクトリを持つことを可能にします。各ワークツリーは異なるブランチをチェックアウトでき、並行開発ワークフローを可能にします。

従来のGitワークフロー：
```bash
# ブランチを切り替える（現在の作業状態を失う）
git stash
git checkout feature-b
# ... 作業 ...
git checkout feature-a
git stash pop
```

ワークツリーを使用：
```bash
# 複数のブランチを同時にチェックアウトした状態を保つ
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
# ディレクトリを変更して切り替え
```

### なぜPhantomか？

Phantomはワークツリー管理を簡素化します：
1. ワークツリーとブランチの作成を組み合わせる
2. ワークツリーの場所を自動的に管理
3. 一般的な操作のための直感的なコマンドを提供
4. ワークツリーパスの複雑さを処理

## Phantomの用語

### Phantom
「phantom」は、Phantomツールによって管理されるGitワークツリーです。各phantomは開発のための並列ワークスペースを表します。

### Phantom名
ワークツリーを参照するために使用される識別子。これは通常ブランチ名ですが、パスに安全でない文字は置き換えられます：
- `feature/new-api` → `feature-new-api`
- `fix/bug-123` → `fix-bug-123`

### Phantomディレクトリ
すべてのphantomが格納されるベースディレクトリ：
- 場所：`.git/phantom/worktrees/`
- Phantomによって自動的に管理
- 手動で変更すべきではない

## コマンドコンセプト

### CreateとAttach

**Create** (`phantom create <name>`)：
- 新しいブランチを作成
- そのブランチのワークツリーを作成
- 同等：`git checkout -b` + `git worktree add`

**Attach** (`phantom attach <branch>`)：
- 既存のブランチにアタッチ
- そのブランチのワークツリーを作成
- リモートブランチや既存のローカルブランチのチェックアウトに便利

### ShellとExec

**Shell** (`phantom shell <name>`)：
- ワークツリーでインタラクティブシェルを開く
- 環境変数を設定
- シェルの状態と履歴を維持
- インタラクティブな開発に使用

**Exec** (`phantom exec <name> <command>`)：
- ワークツリーで単一のコマンドを実行
- 実行後すぐに戻る
- 自動化とスクリプティングに使用

例：
```bash
# インタラクティブ開発
phantom shell feature/api

# 自動化
phantom exec feature/api npm test
phantom exec feature/api git status
```

## 環境変数

Phantomはphantomシェルでこれらの変数を設定します：

### PHANTOM
- 値：`"1"`
- phantomシェルにいることを示す
- スクリプトでphantom環境を検出するために使用

### PHANTOM_NAME
- 値：ワークツリー名（例：`"feature-api"`）
- どのphantomで作業しているかを識別

### PHANTOM_PATH
- 値：ワークツリーへの絶対パス
- ツール統合とスクリプティングに使用

使用例：
```bash
# .bashrcまたは.zshrcで
if [ -n "$PHANTOM" ]; then
  PS1="[phantom:$PHANTOM_NAME] $PS1"
fi
```

## パス管理

### パス変換
Phantomはブランチ名をファイルシステムセーフなパスに変換：
- `/` → `-`（スラッシュをダッシュに）
- 先頭のドットを削除
- 有効なディレクトリ名を保証

### パス構造
```
repository/
├── .git/
│   ├── phantom/
│   │   └── worktrees/
│   │       ├── feature-api/     # Phantomワークツリー
│   │       ├── fix-bug-123/     # 別のphantom
│   │       └── experiment-ml/   # さらに別のphantom
│   └── worktrees/               # Gitの内部追跡
├── src/                         # メインワークツリー
└── ...
```

## Result型パターン

PhantomはエラーハンドリングにResult型を使用：

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

### なぜResult型？

1. **明示的なエラーハンドリング**: 失敗ケースの考慮を強制
2. **型安全性**: エラーハンドリングに関するコンパイル時の保証
3. **テスト可能性**: 成功と失敗の両方のパスをテストしやすい
4. **ドキュメント化**: 自己文書化された関数シグネチャ

### 使用例

```typescript
function createWorktree(name: string): Result<string> {
  if (!isValidName(name)) {
    return { ok: false, error: new Error("無効な名前") };
  }
  
  const path = computePath(name);
  return { ok: true, value: path };
}

// 使用方法
const result = createWorktree("feature/new");
if (result.ok) {
  console.log("作成場所:", result.value);
} else {
  console.error("失敗:", result.error.message);
}
```

ソース: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

## バリデーションルール

### ワークツリー名の検証

名前は以下を満たす必要があります：
- 空でない
- パスセパレーター（Unixでは`/`、Windowsでは`\`）を含まない
- ドット（`.`）で始まらない
- 有効なGitブランチ名である（作成時）

ソース: [src/core/worktree/validate.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.ts)

### ブランチの検証

ブランチ作成時：
- Gitブランチ命名規則に従う必要がある
- 既存のブランチと競合してはならない
- リモートブランチは`origin/`プレフィックスの規約を使用

## Phantomのライフサイクル

1. **作成**
   ```bash
   phantom create feature/new
   ```
   - 名前を検証
   - 現在のHEADから新しいブランチを作成
   - ワークツリーディレクトリを作成
   - ワークツリーをブランチにリンク

2. **使用**
   ```bash
   phantom shell feature/new
   phantom exec feature/new npm test
   ```
   - 環境をセットアップ
   - ワークツリーコンテキストで実行

3. **削除**
   ```bash
   phantom delete feature/new
   ```
   - ワークツリーを削除
   - オプションでブランチを削除
   - Gitメタデータをクリーンアップ

## 統合パターン

### ツール統合

Phantomは開発ツールとの統合を考慮して設計されています：

1. **VS Code**
   ```bash
   code $(phantom where feature/new)
   ```

2. **tmux**
   ```bash
   phantom create feature/new --exec "tmux new -s feat-new"
   ```

3. **CI/CDスクリプト**
   ```bash
   for branch in $(phantom list | awk '{print $1}'); do
     phantom exec "$branch" npm test
   done
   ```

### スクリプティング

Phantomコマンドはスクリプティング用に設計されています：
- 一貫した終了コード
- `--format`でマシン読み取り可能な出力（計画中）
- コンテキストのための環境変数

## ベストプラクティス

1. **命名規則**
   - 説明的な名前を使用：`feature/user-auth`、`fix/memory-leak`
   - チームのブランチ命名標準に従う

2. **クリーンアップ**
   - 完了したらphantomを削除：`phantom delete <name>`
   - アクティブなphantomをレビューするには`phantom list`を使用

3. **統合**
   - 一般的な操作のためのシェルエイリアスを設定
   - プロンプトで環境変数を使用
   - 開発ツールと統合

## 次のステップ

- [アーキテクチャ概要](https://github.com/aku11i/phantom/wiki/ja/Architecture-Overview)を探索
- [モジュール構造](https://github.com/aku11i/phantom/wiki/ja/Module-Structure)について学ぶ
- [開発セットアップ](https://github.com/aku11i/phantom/wiki/ja/Development-Setup)ガイドを読む