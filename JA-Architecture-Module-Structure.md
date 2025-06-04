# モジュール構造

このドキュメントでは、Phantomのコード構成と各モジュールの責任について詳しく説明します。

## ディレクトリ構造の概要

```
phantom/
├── src/
│   ├── bin/              # 実行可能なエントリーポイント
│   ├── cli/              # CLI層（ユーザーインタラクション）
│   └── core/             # ビジネスロジック層
├── build.ts              # ビルドスクリプト
├── package.json          # パッケージ設定
├── tsconfig.json         # TypeScript設定
└── biome.json           # コードフォーマット/リンティング
```

## モジュール依存関係グラフ

```mermaid
graph TD
    bin[bin/phantom.ts] --> cli[cli/handlers]
    cli --> output[cli/output.ts]
    cli --> errors[cli/errors.ts]
    cli --> core_worktree[core/worktree]
    cli --> core_process[core/process]
    core_worktree --> core_git[core/git]
    core_worktree --> core_paths[core/paths.ts]
    core_worktree --> core_validate[core/worktree/validate.ts]
    core_process --> core_paths
    core_git --> git_libs[core/git/libs]
    all[すべてのモジュール] --> types[core/types]
```

## 詳細なモジュールドキュメント

### エントリーポイント (`src/bin/`)

#### `phantom.ts`
- **目的**: メインCLIエントリーポイント
- **責任**:
  - コマンドライン引数の解析
  - 適切なコマンドハンドラーへのルーティング
  - トップレベルエラーの処理
  - バージョン情報の表示
- **依存関係**: Commander.js、CLIハンドラー
- **ソース**: [src/bin/phantom.ts](https://github.com/aku11i/phantom/blob/main/src/bin/phantom.ts)

### CLI層 (`src/cli/`)

#### `output.ts`
- **目的**: 集中化されたコンソール出力フォーマット
- **エクスポート**:
  ```typescript
  export const output = {
    success(message: string): void
    error(message: string): void
    info(message: string): void
    list(items: Array<{ name: string; path: string; current?: boolean }>): void
  }
  ```
- **機能**:
  - 一貫したフォーマット
  - カラーサポート（利用可能な場合）
  - マーカー付きリストフォーマット
- **ソース**: [src/cli/output.ts](https://github.com/aku11i/phantom/blob/main/src/cli/output.ts)

#### `errors.ts`
- **目的**: CLIエラーハンドリングと終了コード
- **エクスポート**:
  ```typescript
  export function handleError(error: unknown): never
  export const ExitCodes = {
    SUCCESS: 0,
    GENERAL_ERROR: 1,
    INVALID_ARGUMENTS: 2,
    GIT_ERROR: 3,
    FILE_SYSTEM_ERROR: 4,
    VALIDATION_ERROR: 5
  }
  ```
- **ソース**: [src/cli/errors.ts](https://github.com/aku11i/phantom/blob/main/src/cli/errors.ts)

### コマンドハンドラー (`src/cli/handlers/`)

各ハンドラーは一貫したパターンに従います：
1. 引数の解析と検証
2. コアビジネスロジックの呼び出し
3. ユーザー向けの出力フォーマット
4. 適切なエラーハンドリング

#### `create.ts`
- **コマンド**: `phantom create <name> [options]`
- **目的**: 新しいworktreeとブランチを作成
- **オプション**:
  - `--shell`: 作成後にシェルを開く
  - `--exec <cmd>`: 作成後にコマンドを実行
- **コア依存関係**: `core/worktree/create.ts`
- **ソース**: [src/cli/handlers/create.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/create.ts)

#### `attach.ts`
- **コマンド**: `phantom attach <branch> [options]`
- **目的**: 既存のブランチにworktreeとしてアタッチ
- **オプション**: createと同じ
- **コア依存関係**: `core/worktree/attach.ts`
- **ソース**: [src/cli/handlers/attach.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/attach.ts)

#### `list.ts`
- **コマンド**: `phantom list`
- **目的**: すべてのアクティブなworktreeを一覧表示
- **出力形式**: 名前 → パス（現在のマーカー付き）
- **コア依存関係**: `core/worktree/list.ts`
- **ソース**: [src/cli/handlers/list.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/list.ts)

#### `where.ts`
- **コマンド**: `phantom where <name>`
- **目的**: worktreeへの絶対パスを取得
- **使用例**: シェル統合、スクリプティング
- **コア依存関係**: `core/worktree/where.ts`
- **ソース**: [src/cli/handlers/where.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/where.ts)

#### `delete.ts`
- **コマンド**: `phantom delete <name> [options]`
- **目的**: worktreeと（オプションで）ブランチを削除
- **オプション**:
  - `--force`: コミットされていない変更があっても強制削除
- **コア依存関係**: `core/worktree/delete.ts`
- **ソース**: [src/cli/handlers/delete.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/delete.ts)

#### `exec.ts`
- **コマンド**: `phantom exec <name> <command> [args...]`
- **目的**: worktreeコンテキストでコマンドを実行
- **機能**: stdio継承、作業ディレクトリ設定
- **コア依存関係**: `core/process/exec.ts`
- **ソース**: [src/cli/handlers/exec.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/exec.ts)

#### `shell.ts`
- **コマンド**: `phantom shell <name>`
- **目的**: worktreeでインタラクティブシェルを開く
- **機能**: 環境変数の設定
- **コア依存関係**: `core/process/shell.ts`
- **ソース**: [src/cli/handlers/shell.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/shell.ts)

#### `version.ts`
- **コマンド**: `phantom version`
- **目的**: バージョン情報を表示
- **コア依存関係**: `core/version.ts`
- **ソース**: [src/cli/handlers/version.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/version.ts)

### コアビジネスロジック (`src/core/`)

#### パス管理 (`paths.ts`)
- **目的**: 集中化されたパス解決
- **エクスポート**:
  ```typescript
  export const paths = {
    gitRoot(): Result<string>
    phantomDir(): Result<string>
    worktreeDir(name: string): Result<string>
    worktreePath(name: string): Result<string>
  }
  ```
- **機能**:
  - 安全なパス構築
  - プラットフォーム独立性
  - 検証を含む
- **ソース**: [src/core/paths.ts](https://github.com/aku11i/phantom/blob/main/src/core/paths.ts)

#### バージョン情報 (`version.ts`)
- **目的**: パッケージバージョンへのアクセス
- **実装**: package.jsonから読み取り
- **ソース**: [src/core/version.ts](https://github.com/aku11i/phantom/blob/main/src/core/version.ts)

### Worktree操作 (`src/core/worktree/`)

#### `create.ts`
- **目的**: ブランチ付きの新しいworktreeを作成
- **関数**: `createWorktree(name: string): Promise<Result<string>>`
- **プロセス**:
  1. 名前の検証
  2. ブランチの作成
  3. worktreeの追加
  4. パスを返す
- **ソース**: [src/core/worktree/create.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/create.ts)

#### `attach.ts`
- **目的**: 既存のブランチにアタッチ
- **関数**: `attachWorktree(branch: string): Promise<Result<string>>`
- **プロセス**:
  1. ブランチの存在確認
  2. 安全な名前の生成
  3. worktreeの追加
  4. パスを返す
- **ソース**: [src/core/worktree/attach.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/attach.ts)

#### `list.ts`
- **目的**: すべてのworktreeを一覧表示
- **関数**: `listWorktrees(): Promise<Result<Worktree[]>>`
- **データ構造**:
  ```typescript
  interface Worktree {
    name: string
    path: string
    branch: string
    current: boolean
  }
  ```
- **ソース**: [src/core/worktree/list.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/list.ts)

#### `where.ts`
- **目的**: worktreeパスを取得
- **関数**: `whereWorktree(name: string): Promise<Result<string>>`
- **ソース**: [src/core/worktree/where.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/where.ts)

#### `delete.ts`
- **目的**: worktreeを削除
- **関数**: `deleteWorktree(name: string, force?: boolean): Promise<Result<void>>`
- **機能**: コミットされていない変更のための強制フラグ
- **ソース**: [src/core/worktree/delete.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/delete.ts)

#### `validate.ts`
- **目的**: 共有検証ロジック
- **エクスポート**:
  ```typescript
  export function validateWorktreeName(name: string): Result<string>
  export function sanitizeBranchName(branch: string): string
  ```
- **ルール**:
  - 空の名前は禁止
  - パスセパレータなし
  - 先頭のドットなし
- **ソース**: [src/core/worktree/validate.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.ts)

### プロセス管理 (`src/core/process/`)

#### `spawn.ts`
- **目的**: 共有プロセス生成ロジック
- **関数**: `spawnProcess(command: string, args: string[], options: SpawnOptions): Promise<Result<void>>`
- **機能**:
  - エラーハンドリング
  - シグナル伝播
  - 終了コード処理
- **ソース**: [src/core/process/spawn.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/spawn.ts)

#### `exec.ts`
- **目的**: worktreeでコマンドを実行
- **関数**: `execInWorktree(name: string, command: string, args: string[]): Promise<Result<void>>`
- **機能**: 作業ディレクトリの設定
- **ソース**: [src/core/process/exec.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/exec.ts)

#### `shell.ts`
- **目的**: インタラクティブシェルの生成
- **関数**: `spawnShell(name: string): Promise<Result<void>>`
- **機能**:
  - PHANTOM環境変数の設定
  - ユーザーの優先シェルを使用
  - インタラクティブモード
- **ソース**: [src/core/process/shell.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/shell.ts)

### Git操作 (`src/core/git/`)

#### `executor.ts`
- **目的**: 集中化されたGitコマンド実行
- **クラス**: `GitExecutor`
- **メソッド**:
  ```typescript
  async exec(args: string[]): Promise<Result<string>>
  async execLines(args: string[]): Promise<Result<string[]>>
  ```
- **機能**:
  - 一貫したエラーハンドリング
  - 出力解析
  - テスト用モック可能
- **ソース**: [src/core/git/executor.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/executor.ts)

### Gitヘルパーライブラリ (`src/core/git/libs/`)

#### `add-worktree.ts`
- **目的**: Git worktree addラッパー
- **関数**: `addWorktree(path: string, branch: string): Promise<Result<void>>`
- **ソース**: [src/core/git/libs/add-worktree.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/add-worktree.ts)

#### `get-current-branch.ts`
- **目的**: 現在のブランチ名を取得
- **関数**: `getCurrentBranch(): Promise<Result<string>>`
- **ソース**: [src/core/git/libs/get-current-branch.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/get-current-branch.ts)

#### `get-git-root.ts`
- **目的**: Gitリポジトリのルートを検索
- **関数**: `getGitRoot(): Promise<Result<string>>`
- **ソース**: [src/core/git/libs/get-git-root.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/get-git-root.ts)

#### `list-worktrees.ts`
- **目的**: Git worktreeリストを解析
- **関数**: `listGitWorktrees(): Promise<Result<GitWorktree[]>>`
- **ソース**: [src/core/git/libs/list-worktrees.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/list-worktrees.ts)

#### `branch-exists.ts`
- **目的**: ブランチが存在するか確認
- **関数**: `branchExists(branch: string): Promise<Result<boolean>>`
- **ソース**: [src/core/git/libs/branch-exists.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/branch-exists.ts)

### 型定義 (`src/core/types/`)

#### `result.ts`
- **目的**: エラーハンドリング用のResult型
- **型定義**:
  ```typescript
  type Result<T, E = Error> = 
    | { ok: true; value: T }
    | { ok: false; error: E }
  ```
- **ヘルパー関数**:
  ```typescript
  namespace Result {
    function ok<T>(value: T): Result<T>
    function err<E>(error: E): Result<never, E>
    function isOk<T>(result: Result<T>): result is Ok<T>
    function isErr<T, E>(result: Result<T, E>): result is Err<E>
  }
  ```
- **ソース**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

## モジュールガイドライン

### 新しいモジュールの作成

1. **単一責任**: 各モジュールは1つの明確な目的を持つべき
2. **明示的な依存関係**: 必要なものだけをインポート
3. **Result型**: 失敗する可能性のある操作にはResult<T>を使用
4. **純粋関数**: 可能な限り純粋関数を優先
5. **テスト可能性**: テストを念頭に置いて設計

### モジュール規約

1. **命名**:
   - 説明的な名前を使用
   - ファイル名をメインエクスポートと一致させる
   - ディレクトリにはindex.tsを使用

2. **エクスポート**:
   - パブリックAPIのみエクスポート
   - 名前付きエクスポートを使用
   - JSDocでエクスポートを文書化

3. **依存関係**:
   - コアモジュールはCLIに依存しない
   - クロスモジュール依存関係を最小化
   - テスト用に依存性注入を使用

## テスト構造

各モジュールには対応するテストファイルがあります：
- `module.ts` → `module.test.ts`
- テストはソースファイルの隣に配置
- Node.jsビルトインテストランナーを使用
- 外部依存関係をモック

テスト構造の例：
```typescript
import { test, mock } from "node:test";
import assert from "node:assert";

test("モジュール機能", async () => {
  // テスト実装
});
```

## まとめ

Phantomのモジュール構造は明確な原則に従っています：
- **関心の分離**: CLI、ビジネスロジック、システムインタラクションは分離
- **依存関係の方向**: 依存関係は内側に流れる（CLI → Core → System）
- **テスト可能性**: すべてのモジュールは簡単にテストできるよう設計
- **保守性**: 明確な責任と最小限の結合

この構造は、コード品質とシンプルさを維持しながら将来の成長をサポートします。