# データフロー

このドキュメントでは、さまざまな操作中にPhantomを通じてデータがどのように流れるかを説明し、各主要コマンドのシーケンス図と詳細な説明を提供します。

## 概要

Phantomは一貫したデータフローパターンに従います：
1. **ユーザー入力** → CLIが引数を解析
2. **CLIハンドラー** → 入力を検証および変換
3. **コアロジック** → ビジネスロジックを実行
4. **Git/システム** → 外部システムと相互作用
5. **結果** → 層を通じて伝播
6. **出力** → ユーザー表示用にフォーマット

## コマンド: Worktreeの作成

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant CreateHandler
    participant CreateCore
    participant Validate
    participant Paths
    participant Git
    participant FileSystem
    
    User->>CLI: phantom create feature/new-api
    CLI->>CreateHandler: { name: "feature/new-api", options }
    
    CreateHandler->>Validate: validateWorktreeName("feature/new-api")
    Validate-->>CreateHandler: Result.ok("feature/new-api")
    
    CreateHandler->>CreateCore: createWorktree("feature/new-api")
    
    CreateCore->>Paths: gitRoot()
    Paths->>Git: exec(["rev-parse", "--show-toplevel"])
    Git-->>Paths: "/path/to/repo"
    Paths-->>CreateCore: Result.ok("/path/to/repo")
    
    CreateCore->>Paths: worktreePath("feature/new-api")
    Paths-->>CreateCore: Result.ok("/.git/phantom/worktrees/feature-new-api")
    
    CreateCore->>Git: exec(["checkout", "-b", "feature/new-api"])
    Git-->>CreateCore: Result.ok("新しいブランチに切り替えました")
    
    CreateCore->>Git: exec(["worktree", "add", path, "feature/new-api"])
    Git-->>CreateCore: Result.ok("worktreeを準備中")
    
    CreateCore-->>CreateHandler: Result.ok(worktreePath)
    CreateHandler->>CLI: output.success("phantomを作成しました")
    CLI-->>User: ✓ phantom 'feature/new-api' を作成しました
```

### データ変換

1. **入力**: `"feature/new-api"` (文字列)
2. **検証**: パスセパレータなし、空でない、有効なGitブランチ名を確認
3. **パス生成**: `"feature/new-api"` → `"feature-new-api"` (ディレクトリセーフ)
4. **フルパス**: `"/.git/phantom/worktrees/feature-new-api"`
5. **出力**: 作成されたパスを含む成功メッセージ

### エラーフロー

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    User->>CLI: phantom create existing-branch
    CLI->>Handler: { name: "existing-branch" }
    Handler->>Core: createWorktree("existing-branch")
    Core->>Git: exec(["checkout", "-b", "existing-branch"])
    Git-->>Core: Result.err("ブランチは既に存在します")
    Core-->>Handler: Result.err(GitError)
    Handler->>CLI: handleError(GitError)
    CLI-->>User: ✗ エラー: ブランチ 'existing-branch' は既に存在します
```

## コマンド: Worktreeの一覧表示

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ListHandler
    participant ListCore
    participant Git
    participant Paths
    
    User->>CLI: phantom list
    CLI->>ListHandler: execute()
    
    ListHandler->>ListCore: listWorktrees()
    
    ListCore->>Git: execLines(["worktree", "list", "--porcelain"])
    Git-->>ListCore: ["worktree /path/to/repo", "HEAD abc123", "branch refs/heads/main", ...]
    
    ListCore->>ListCore: parseWorktreeOutput(lines)
    
    loop 各worktreeに対して
        ListCore->>Paths: extractPhantomName(path)
        Paths-->>ListCore: 名前またはnull
    end
    
    ListCore-->>ListHandler: Result.ok(worktrees[])
    
    ListHandler->>CLI: output.list(worktrees)
    CLI-->>User: feature/new-api → /path/to/.git/phantom/worktrees/feature-new-api
    CLI-->>User: • main → /path/to/repo
```

### データ構造

Git worktree出力（porcelain形式）：
```
worktree /path/to/repo
HEAD abc123def456
branch refs/heads/main

worktree /path/to/.git/phantom/worktrees/feature-new-api  
HEAD 789012345678
branch refs/heads/feature/new-api
```

変換後：
```typescript
[
  {
    name: "main",
    path: "/path/to/repo",
    branch: "main",
    current: true
  },
  {
    name: "feature/new-api",
    path: "/path/to/.git/phantom/worktrees/feature-new-api",
    branch: "feature/new-api",
    current: false
  }
]
```

## コマンド: Worktreeでの実行

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ExecHandler
    participant ExecCore
    participant WhereCore
    participant Process
    participant ChildProcess
    
    User->>CLI: phantom exec feature/api npm test
    CLI->>ExecHandler: { name: "feature/api", command: "npm", args: ["test"] }
    
    ExecHandler->>WhereCore: whereWorktree("feature/api")
    WhereCore->>WhereCore: listWorktrees()
    WhereCore->>WhereCore: 名前で検索
    WhereCore-->>ExecHandler: Result.ok("/path/to/worktree")
    
    ExecHandler->>ExecCore: execInWorktree("feature/api", "npm", ["test"])
    
    ExecCore->>Process: spawnProcess("npm", ["test"], { cwd: path })
    Process->>ChildProcess: spawn("npm", ["test"])
    
    ChildProcess-->>Process: stdout/stderrストリーム
    Process-->>User: [npm testからのライブ出力]
    
    ChildProcess-->>Process: exit(0)
    Process-->>ExecCore: Result.ok()
    ExecCore-->>ExecHandler: Result.ok()
    ExecHandler->>CLI: exit(0)
```

### プロセスオプション

```typescript
{
  cwd: "/path/to/worktree",      // worktreeディレクトリで実行
  stdio: "inherit",               // すべてのI/Oをパススルー
  env: process.env               // 環境を継承
}
```

## コマンド: Worktreeでのシェル

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ShellHandler
    participant ShellCore
    participant Process
    participant Shell
    
    User->>CLI: phantom shell feature/api
    CLI->>ShellHandler: { name: "feature/api" }
    
    ShellHandler->>ShellCore: spawnShell("feature/api")
    
    ShellCore->>ShellCore: whereWorktree("feature/api")
    ShellCore->>ShellCore: getShellCommand()
    Note over ShellCore: $SHELLを使用またはデフォルト
    
    ShellCore->>Process: spawnProcess(shell, [], options)
    
    Note over Process: 環境変数を設定:<br/>PHANTOM=1<br/>PHANTOM_NAME=feature/api<br/>PHANTOM_PATH=/path/to/worktree
    
    Process->>Shell: シェルプロセスを生成
    Shell-->>User: [インタラクティブシェルセッション]
    
    User->>Shell: exit
    Shell-->>Process: exit(0)
    Process-->>ShellCore: Result.ok()
    ShellCore-->>ShellHandler: Result.ok()
```

### 環境設定

```typescript
{
  cwd: worktreePath,
  stdio: "inherit",
  env: {
    ...process.env,
    PHANTOM: "1",
    PHANTOM_NAME: "feature/api",
    PHANTOM_PATH: "/path/to/worktree"
  }
}
```

## コマンド: Worktreeの削除

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant DeleteHandler
    participant DeleteCore
    participant Git
    
    User->>CLI: phantom delete feature/old --force
    CLI->>DeleteHandler: { name: "feature/old", force: true }
    
    DeleteHandler->>DeleteCore: deleteWorktree("feature/old", true)
    
    DeleteCore->>DeleteCore: whereWorktree("feature/old")
    DeleteCore->>Git: exec(["worktree", "remove", "--force", path])
    Git-->>DeleteCore: Result.ok()
    
    Note over DeleteCore: オプションでブランチを削除<br/>(将来の機能)
    
    DeleteCore-->>DeleteHandler: Result.ok()
    DeleteHandler->>CLI: output.success("phantomを削除しました")
    CLI-->>User: ✓ phantom 'feature/old' を削除しました
```

### Forceフラグの動作

- `--force`なし: Gitがコミットされていない変更をチェック
- `--force`あり: Gitの安全チェックをバイパス
- Gitの`--force`フラグに直接マップ

## エラーハンドリングフロー

### 一貫したエラー伝播

```mermaid
graph TD
    A[Gitコマンドが失敗] -->|GitError| B[CoreがResult.errを返す]
    B -->|Result.err| C[ハンドラーがエラーを受信]
    C -->|終了コードを決定| D[CLI handleError]
    D -->|メッセージをフォーマット| E[output.error]
    E -->|表示| F[ユーザーがエラーを見る]
    D -->|終了コード| G[プロセスが終了]
```

### エラー型から終了コードへ

```typescript
function getExitCode(error: Error): number {
  if (error instanceof ValidationError) return 5;
  if (error instanceof GitError) return 3;
  if (error instanceof FileSystemError) return 4;
  if (error.message.includes("not found")) return 2;
  return 1; // 一般的なエラー
}
```

## パフォーマンスの考慮事項

### キャッシング戦略

Phantomがデータをキャッシュしない理由：
1. Git worktreeの状態は外部から変更される可能性がある
2. キャッシュなしでも操作は十分高速
3. キャッシュ無効化の複雑さを回避
4. 常に正確な情報を保証

### 最適化ポイント

1. **バッチ操作**: Gitコマンドを最小化
2. **早期検証**: 無効な入力で早期に失敗
3. **ストリーミング出力**: 大きな出力をバッファリングしない
4. **遅延ローディング**: 必要なものだけをロード

## 統合ポイント

### Git統合

すべてのGit操作は`GitExecutor`を通じて流れます：

```mermaid
graph LR
    A[コアロジック] -->|コマンド配列| B[GitExecutor]
    B -->|spawn| C[gitプロセス]
    C -->|stdout/stderr| B
    B -->|Result<string>| A
```

### ファイルシステム統合

パス操作は集中化されています：

```mermaid
graph LR
    A[コアロジック] -->|名前| B[Pathsモジュール]
    B -->|検証| C[検証]
    B -->|解決| D[パス解決]
    D -->|絶対パス| A
```

## 状態管理

### ステートレス設計

Phantomは内部状態を維持しません：
- すべての状態はGitから取得
- 設定ファイルなし
- データベースやキャッシュなし
- 各コマンドは独立

### 状態ソース

1. **Git Worktreeリスト**: 現在のworktree
2. **Gitブランチリスト**: 利用可能なブランチ
3. **ファイルシステム**: worktreeディレクトリ
4. **プロセス環境**: ユーザーのシェル、PATHなど

## まとめ

Phantomのデータフローの特徴：
- **予測可能なパターン**: 層を通じた一貫したフロー
- **型安全性**: Result型によるエラーハンドリングの保証
- **明確な変換**: データ形状が明確に定義
- **最小限の状態**: シンプルさのためのステートレス操作
- **直接統合**: Gitコマンドの薄いラッパー

この設計により、コードベースをシンプルで焦点を絞った状態に保ちながら、信頼性、テスト可能性、保守性を確保しています。