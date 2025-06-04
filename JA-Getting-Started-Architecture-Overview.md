# アーキテクチャ概要

Phantomは、保守性、テスト可能性、拡張性を考慮して設計されたクリーンなレイヤードアーキテクチャに従っています。このドキュメントでは、システム設計の高レベルな概要を提供します。

## 設計原則

### 1. 単一責任の原則
各モジュールには、明確で明確に定義された責任が1つあります。これにより、コードベースの理解、テスト、変更が容易になります。

### 2. 関心事の分離
以下の明確な境界：
- **CLIレイヤー**: ユーザーインタラクションとコマンドハンドリング
- **コアレイヤー**: ビジネスロジックとGit操作
- **タイプレイヤー**: 共有型定義とユーティリティ

### 3. ゼロ依存関係
Phantomにはランタイム依存関係がなく、Node.jsの組み込みモジュールのみを使用します。これにより：
- 高速インストール
- セキュリティ脆弱性の削減
- 予測可能な動作
- 簡単な配布

### 4. 型安全性
TypeScriptを厳密モードで使用し、Rustに触発されたResult<T, E>パターンでエラーハンドリングを行います。

## 高レベルアーキテクチャ

```mermaid
graph TB
    subgraph "ユーザーインターフェース"
        CLI[CLIコマンド]
    end
    
    subgraph "CLIレイヤー"
        Handlers[コマンドハンドラー]
        Output[出力フォーマッター]
        Errors[エラーハンドラー]
    end
    
    subgraph "コアレイヤー"
        Worktree[ワークツリー操作]
        Process[プロセス実行]
        Git[Git操作]
        Paths[パス管理]
        Types[型システム]
    end
    
    subgraph "システム"
        FS[ファイルシステム]
        GitBin[Gitバイナリ]
        Shell[ユーザーシェル]
    end
    
    CLI --> Handlers
    Handlers --> Output
    Handlers --> Errors
    Handlers --> Worktree
    Handlers --> Process
    Worktree --> Git
    Worktree --> Paths
    Process --> Paths
    Git --> GitBin
    Process --> Shell
    Paths --> FS
```

## レイヤーの責任

### CLIレイヤー (`src/cli/`)
すべてのユーザー向けインタラクションを処理：
- **コマンドハンドラー** (`handlers/`): ビジネスロジックのオーケストレーション
- **出力フォーマット** (`output.ts`): 一貫したコンソール出力
- **エラーハンドリング** (`errors.ts`): ユーザーフレンドリーなエラーメッセージ

### コアレイヤー (`src/core/`)
すべてのビジネスロジックを含む：
- **ワークツリー操作** (`worktree/`): コアワークツリー管理
- **プロセス実行** (`process/`): コマンドとシェルの生成
- **Git操作** (`git/`): Gitコマンドの抽象化
- **パス管理** (`paths.ts`): 集中化されたパス処理
- **型システム** (`types/`): 共有型とResultパターン

## 主要なアーキテクチャ決定

### 1. Result型パターン
例外をスローする代わりに、PhantomはResult<T, E>型を使用：

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

利点：
- 明示的なエラーハンドリング
- 型安全なエラー伝播
- テストが容易
- より良いドキュメント

ソース: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### 2. 集中化されたGitエグゼキューター
すべてのGitコマンドは単一のエグゼキューターを通過：

```typescript
class GitExecutor {
  async exec(args: string[]): Promise<Result<string>>
}
```

利点：
- 一貫したエラーハンドリング
- テスト用のモックが容易
- Git設定の単一ポイント

ソース: [src/core/git/executor.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/executor.ts)

### 3. パス抽象化
すべてのパス操作は集中管理を使用：

```typescript
const paths = {
  gitRoot: () => Result<string>,
  phantomDir: () => Result<string>,
  worktreeDir: (name: string) => Result<string>
}
```

利点：
- 一貫したパス解決
- プラットフォーム独立性
- モックでのテストが容易

ソース: [src/core/paths.ts](https://github.com/aku11i/phantom/blob/main/src/core/paths.ts)

## モジュール構造

```
src/
├── bin/
│   └── phantom.ts          # エントリーポイント
├── cli/
│   ├── handlers/           # コマンド実装
│   │   ├── create.ts      # 作成コマンド
│   │   ├── delete.ts      # 削除コマンド
│   │   ├── exec.ts        # 実行コマンド
│   │   ├── list.ts        # リストコマンド
│   │   ├── shell.ts       # シェルコマンド
│   │   └── where.ts       # whereコマンド
│   ├── output.ts          # コンソールフォーマット
│   └── errors.ts          # エラーハンドリング
└── core/
    ├── worktree/          # ワークツリーロジック
    │   ├── create.ts      # 作成ロジック
    │   ├── delete.ts      # 削除ロジック
    │   ├── list.ts        # リストロジック
    │   └── validate.ts    # バリデーション
    ├── process/           # プロセス処理
    │   ├── exec.ts        # コマンド実行
    │   ├── shell.ts       # シェル生成
    │   └── spawn.ts       # 共有生成
    ├── git/               # Git操作
    │   ├── executor.ts    # Gitエグゼキューター
    │   └── libs/          # Gitヘルパー
    ├── paths.ts           # パス管理
    └── types/             # 型定義
        └── result.ts      # Result型
```

## エラーハンドリング戦略

エラーは適切なレベルで処理されます：

1. **コアレイヤー**: 詳細なエラーを含むResult型を返す
2. **CLIレイヤー**: エラーをユーザーフレンドリーなメッセージに変換
3. **終了コード**: スクリプティング用の一貫した終了コード

フローの例：
```typescript
// コアレイヤー
function createWorktree(name: string): Result<string> {
  if (!isValidName(name)) {
    return Result.err(new ValidationError("無効な名前"));
  }
  // ...
}

// CLIレイヤー
const result = createWorktree(name);
if (!result.ok) {
  output.error(formatError(result.error));
  process.exit(1);
}
```

## テストアーキテクチャ

アーキテクチャは包括的なテストをサポート：

1. **単体テスト**: モックされた依存関係で個々の関数をテスト
2. **統合テスト**: モジュール間の相互作用をテスト
3. **モック戦略**: Node.js組み込みの`mock.module()`を使用

例：
```typescript
mock.module("../git/executor", {
  namedExports: {
    GitExecutor: class {
      async exec() {
        return Result.ok("モックされた出力");
      }
    }
  }
});
```

## セキュリティの考慮事項

1. **入力検証**: 使用前にすべてのユーザー入力を検証
2. **パストラバーサル保護**: 名前にパスセパレーターを含めることはできません
3. **コマンドインジェクション防止**: Gitコマンドでシェル補間なし
4. **権限分離**: ユーザー権限のみで実行

## パフォーマンス特性

1. **起動時間**: ゼロ依存関係により最小限
2. **メモリ使用量**: 低フットプリント、永続的なプロセスなし
3. **ディスク使用量**: ワークツリーは`.git/phantom/worktrees/`に保存
4. **スケーラビリティ**: 数百のワークツリーを効率的に処理

## 将来の拡張性

アーキテクチャは将来の拡張をサポート：

1. **プラグインシステム**: コマンドハンドラーを拡張可能
2. **代替VCS**: Git操作は抽象化されている
3. **UI追加**: コアロジックはUIに依存しない
4. **設定**: パス管理は設定ファイルをサポート

## 次のステップ

- 詳細なコンポーネントドキュメントについては[モジュール構造](https://github.com/aku11i/phantom/wiki/ja/Module-Structure)を探索
- デザインパターンについては[システム設計](https://github.com/aku11i/phantom/wiki/ja/System-Design)を読む
- 操作シーケンスについては[データフロー](https://github.com/aku11i/phantom/wiki/ja/Data-Flow)を確認