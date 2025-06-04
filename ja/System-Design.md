# システム設計

このドキュメントでは、Phantomの全体的なシステムアーキテクチャと、コードベース全体で採用されている設計パターンについて詳しく説明します。

## 設計哲学

### 原則

1. **シンプルさ第一**: 複雑なソリューションよりもシンプルなソリューションを選択
2. **ユーザー体験**: 開発者の生産性を最適化
3. **信頼性**: 明確なエラーメッセージで優雅に失敗
4. **パフォーマンス**: 高速な起動と実行
5. **保守性**: クリーンで読みやすく、テスト可能なコード

### 制約

- ゼロランタイム依存関係
- Node.jsビルトインのみ使用
- クロスプラットフォーム互換性
- Git worktree機能の可用性

## システムアーキテクチャ

### 3層アーキテクチャ

```mermaid
graph TB
    subgraph "プレゼンテーション層"
        CLI[CLIインターフェース]
        Output[コンソール出力]
    end
    
    subgraph "ビジネスロジック層"
        Core[コア操作]
        Validation[入力検証]
        Transform[データ変換]
    end
    
    subgraph "データアクセス層"
        Git[Gitコマンド]
        FileSystem[ファイルシステム]
        Process[プロセス生成]
    end
    
    CLI --> Core
    Core --> Validation
    Core --> Transform
    Transform --> Git
    Transform --> FileSystem
    Transform --> Process
```

### 層の責任

#### プレゼンテーション層
- コマンドライン引数の解析
- ユーザー向けの出力フォーマット
- ユーザーインタラクションの処理
- 適切な終了コードでの終了

#### ビジネスロジック層
- phantom操作の実装
- 入力の検証
- 層間のデータ変換
- ビジネスルールの適用

#### データアクセス層
- Gitコマンドの実行
- ファイルシステム操作の管理
- 子プロセスの生成
- システムインタラクションの抽象化

## 設計パターン

### 1. Result型パターン

**問題**: JavaScriptの例外ベースのエラーハンドリングは、エラーケースを見逃しやすい。

**解決策**: エラーを明示的にするResult<T, E>型。

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

**利点**:
- 強制的なエラーハンドリング
- 型安全なエラー伝播
- 自己文書化されたAPI
- テストの容易性

**実装**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### 2. コマンドパターン

**問題**: 異なる動作を持つ複数のCLIコマンドには一貫した処理が必要。

**解決策**: 各コマンドは標準インターフェースを持つ個別のハンドラーモジュール。

```typescript
interface CommandHandler {
  execute(args: CommandArgs): Promise<void>;
}
```

**利点**:
- 新しいコマンドの追加が容易
- 一貫したエラーハンドリング
- 分離してテスト可能
- 明確な関心の分離

**実装**: [src/cli/handlers/](https://github.com/aku11i/phantom/tree/main/src/cli/handlers)

### 3. ファクトリーパターン

**問題**: 適切な初期化を伴う複雑なオブジェクト（GitExecutorなど）の作成。

**解決策**: オブジェクト作成をカプセル化するファクトリー関数。

```typescript
function createGitExecutor(options?: GitOptions): GitExecutor {
  // 複雑な初期化ロジック
  return new GitExecutor(options);
}
```

**利点**:
- 作成ロジックのカプセル化
- テストの容易性向上
- 将来の拡張をサポート
- 実装詳細の隠蔽

### 4. ストラテジーパターン

**問題**: 異なるコマンドには異なる実行戦略（shell vs exec）が必要。

**解決策**: 異なる実行モードのための個別の戦略実装。

```typescript
interface ExecutionStrategy {
  execute(command: string, args: string[]): Promise<Result<void>>;
}

class ShellStrategy implements ExecutionStrategy { }
class ExecStrategy implements ExecutionStrategy { }
```

**利点**:
- 柔軟な実行モード
- 新しい戦略の追加が容易
- コマンド間で再利用可能
- 明確なインターフェース

### 5. シングルトンパターン（変形版）

**問題**: アプリケーション全体で一貫したGit実行動作が必要。

**解決策**: Git操作のためのモジュールレベルシングルトン。

```typescript
// git/executor.ts
const executor = new GitExecutor();
export { executor as gitExecutor };
```

**利点**:
- 一貫したGit処理
- オブジェクト作成の削減
- テスト用モックが容易
- 集中化された設定

## エラーハンドリング戦略

### エラー型

```typescript
// 検証エラー
class ValidationError extends Error {
  constructor(message: string, public field?: string) {
    super(message);
  }
}

// Git操作エラー
class GitError extends Error {
  constructor(message: string, public exitCode: number) {
    super(message);
  }
}

// ファイルシステムエラー
class FileSystemError extends Error {
  constructor(message: string, public path: string) {
    super(message);
  }
}
```

### エラーフロー

```mermaid
graph LR
    Operation[コア操作] -->|Result.err| Handler[CLIハンドラー]
    Handler -->|フォーマット| Output[エラー出力]
    Output -->|終了コード| Process[プロセス終了]
```

### 終了コード

- `0`: 成功
- `1`: 一般的なエラー
- `2`: 無効な引数
- `3`: Git操作の失敗
- `4`: ファイルシステムエラー
- `5`: 検証エラー

ソース: [src/cli/errors.ts](https://github.com/aku11i/phantom/blob/main/src/cli/errors.ts)

## データフローパターン

### コマンド実行フロー

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    User->>CLI: phantom create feature
    CLI->>Handler: parseArgs()
    Handler->>Core: createWorktree()
    Core->>Git: exec(['worktree', 'add'])
    Git-->>Core: Result<output>
    Core-->>Handler: Result<path>
    Handler-->>CLI: formatOutput()
    CLI-->>User: 成功メッセージ
```

### 状態管理

Phantomはステートレス - すべての状態は以下から導出されます：
1. Gitリポジトリの状態
2. ファイルシステムの状態
3. コマンド引数

設定ファイルやデータベースは使用されません。

## 並行性モデル

### プロセス生成

競合を避けるため、すべてのGit操作は順次実行されます：

```typescript
class GitExecutor {
  private queue: Promise<any> = Promise.resolve();
  
  async exec(args: string[]): Promise<Result<string>> {
    this.queue = this.queue.then(() => this.runGit(args));
    return this.queue;
  }
}
```

### 子プロセス管理

- インタラクティブコマンドのためのstdio継承
- 非インタラクティブコマンドの出力キャプチャ
- クリーンアップのための適切なシグナル処理

## セキュリティ設計

### 入力検証

すべてのユーザー入力が検証されます：

```typescript
function validateWorktreeName(name: string): Result<string> {
  if (!name) return Result.err("名前は空にできません");
  if (name.includes('/')) return Result.err("無効な文字");
  if (name.startsWith('.')) return Result.err("ドットで始めることはできません");
  return Result.ok(name);
}
```

### パストラバーサル防止

- 検証なしでパスにユーザー入力を使用しない
- すべてのパスはリポジトリ内で解決
- シンボリックリンクは安全に処理

### コマンドインジェクション防止

- 引数のシェル解釈なし
- spawnへの直接配列渡し
- 必要に応じて引数をクォート

## パフォーマンスの考慮事項

### 起動パフォーマンス

- ゼロ依存関係 = 高速起動
- 可能な限り遅延読み込み
- 最小限の初期化

### メモリ使用量

- ステートレス操作
- キャッシュなし（Gitのキャッシュに依存）
- 大きな出力にはストリームを使用

### 最適化戦略

1. **バッチ処理**: 複数のGit操作を結合
2. **ショートサーキット**: エラー時の早期リターン
3. **最小限のI/O**: 必要なものだけを読み取る

## 拡張ポイント

### 新しいコマンドの追加

1. `src/cli/handlers/`にハンドラーを作成
2. `src/core/`にコアロジックを実装
3. CLIルーターに登録
4. テストを追加

### 新しいVCSのサポート

1. Git操作をインターフェースに抽象化
2. 代替バックエンドを実装
3. 選択にストラテジーパターンを使用

### プラグインアーキテクチャ（将来）

```typescript
interface PhantomPlugin {
  name: string;
  commands: CommandDefinition[];
  hooks?: LifecycleHooks;
}
```

## テスト戦略

### ユニットテスト設計

- すべての外部依存関係をモック
- 成功と失敗のパスをテスト
- アサーションにResult型を使用

### 統合テスト設計

- コマンドハンドラーをエンドツーエンドでテスト
- Gitとファイルシステムのみをモック
- ユーザー向けの動作を検証

### モック戦略

```typescript
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: mockGitExecutor
  }
});
```

## 将来の検討事項

### 潜在的な改善

1. **非同期操作**: 並列worktree操作
2. **キャッシング**: パフォーマンス向上のためGitステータスをキャッシュ
3. **フック**: コマンド前後のフック
4. **設定**: ユーザー設定

### シンプルさの維持

追加機能は以下の条件を満たす必要があります：
- ユーザー価値で複雑さを正当化
- ゼロ依存関係の目標を維持
- 既存のパターンに従う
- 包括的なテストを含む

## まとめ

Phantomのシステム設計は以下を優先しています：
- **シンプルさ**: クリーンなアーキテクチャ、最小限の依存関係
- **信頼性**: 明示的なエラーハンドリング、検証
- **パフォーマンス**: 高速起動、効率的な操作
- **保守性**: 明確なパターン、包括的なテスト

この設計は、軽量で信頼性の高いGit worktree管理ツールであるというコア哲学を維持しながら、将来の成長をサポートします。