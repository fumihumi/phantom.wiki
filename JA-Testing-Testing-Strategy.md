# テスト戦略

このドキュメントでは、Phantomの包括的なテストアプローチ、原則、実践について概説します。

## テスト哲学

### 原則

1. **壊れる可能性のあるものはすべてテスト**: ビジネスロジックと統合ポイントに焦点を当てる
2. **高速なフィードバック**: 頻繁な実行を促すためテストは高速に実行されるべき
3. **分離**: テストは外部状態や他のテストに依存すべきでない
4. **明確性**: テスト名は検証内容を明確に説明すべき
5. **保守性**: テストは本番コードと同様に保守可能であるべき

### テストピラミッド

```mermaid
graph TD
    subgraph "テスト分布"
        Unit[ユニットテスト - 70%]
        Integration[統合テスト - 25%]
        E2E[エンドツーエンドテスト - 5%]
    end
    
    Unit --> Integration
    Integration --> E2E
```

## テストフレームワーク

### Node.jsビルトインテストランナー

PhantomはNode.jsのネイティブテストランナー（Node.js 22+で利用可能）を使用します：

```typescript
import { test, describe, it, mock } from "node:test";
import assert from "node:assert/strict";
```

**利点**:
- テスト依存関係ゼロ
- ビルトインのモック機能
- 並列テスト実行
- ネイティブTypeScriptサポート

**ソース**: リポジトリ内のすべての`*.test.ts`ファイル

## テスト構成

### ファイル構造

テストはソースファイルと一緒に配置されます：
```
src/
├── core/
│   ├── worktree/
│   │   ├── create.ts
│   │   ├── create.test.ts    # createのユニットテスト
│   │   ├── validate.ts
│   │   └── validate.test.ts  # validateのユニットテスト
│   └── git/
│       ├── executor.ts
│       └── executor.test.ts  # executorのユニットテスト
```

### テスト命名規約

```typescript
// 関数のテスト
test("createWorktreeがブランチ付きの新しいworktreeを作成する", async () => {});
test("createWorktreeがブランチ存在時にエラーを返す", async () => {});

// クラスのテスト
describe("GitExecutor", () => {
  test("execが成功時にstdoutを返す", async () => {});
  test("execが非ゼロ終了時にエラーを返す", async () => {});
});
```

## テストパターン

### 1. Result型のテスト

成功と失敗の両方のパスをテスト：

```typescript
test("worktree名を正常に検証する", () => {
  const result = validateWorktreeName("feature-branch");
  assert.ok(result.ok);
  assert.equal(result.value, "feature-branch");
});

test("スラッシュを含むworktree名を拒否する", () => {
  const result = validateWorktreeName("feature/branch");
  assert.ok(!result.ok);
  assert.match(result.error.message, /無効な文字/i);
});
```

### 2. モックパターン

#### モジュールモック

```typescript
import { mock } from "node:test";

// モジュール全体をモック
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: {
      exec: async (args: string[]) => {
        if (args[0] === "worktree" && args[1] === "add") {
          return Result.ok("worktreeを準備中");
        }
        return Result.err(new Error("コマンドが失敗しました"));
      }
    }
  }
});
```

#### 関数モック

```typescript
test("git失敗を処理する", async (t) => {
  const mockExec = t.mock.fn(() => 
    Promise.resolve(Result.err(new Error("Gitエラー")))
  );
  
  // このテストのために関数を置き換え
  t.mock.method(gitExecutor, "exec", mockExec);
  
  const result = await createWorktree("test");
  assert.ok(!result.ok);
  assert.equal(mockExec.mock.calls.length, 1);
});
```

### 3. 統合テストパターン

最小限のモックで完全なワークフローをテスト：

```typescript
test("createハンドラーがコアロジックと統合する", async (t) => {
  // 外部依存関係のみをモック（Git、ファイルシステム）
  mock.module("../../core/git/executor", {
    namedExports: { gitExecutor: mockGitExecutor }
  });
  
  // ハンドラー層を通じてテスト
  await createHandler.execute({
    name: "feature-test",
    options: {}
  });
  
  // 完全なフローを検証
  assert.equal(mockOutput.success.mock.calls.length, 1);
});
```

### 4. エラーシナリオのテスト

```typescript
describe("エラーハンドリング", () => {
  test("gitコマンドが見つからない場合を処理する", async () => {
    const error = new Error("git: コマンドが見つかりません");
    error.code = "ENOENT";
    
    mock.module("child_process", {
      spawn: () => {
        throw error;
      }
    });
    
    const result = await gitExecutor.exec(["status"]);
    assert.ok(!result.ok);
    assert.match(result.error.message, /git.*見つかりません/);
  });
});
```

## テストカテゴリ

### ユニットテスト

**目的**: 個々の関数とクラスを分離してテスト

**特徴**:
- すべての依存関係をモック
- 単一責任をテスト
- 高速実行（テストあたり<10ms）
- 純粋なロジックテスト

**例**: [src/core/worktree/validate.test.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.test.ts)

```typescript
test("sanitizeBranchNameがスラッシュをダッシュに変換する", () => {
  assert.equal(sanitizeBranchName("feature/new-api"), "feature-new-api");
  assert.equal(sanitizeBranchName("fix/bug/123"), "fix-bug-123");
});
```

### 統合テスト

**目的**: モジュールの相互作用とワークフローをテスト

**特徴**:
- 外部システムのみをモック（Git、ファイルシステム）
- 複数のモジュールを一緒にテスト
- データフローを検証
- 中程度の実行時間（テストあたり<100ms）

**例**: [src/cli/handlers/create.test.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/create.test.ts)

```typescript
test("createコマンドの完全なワークフロー", async () => {
  // Git用のモックを設定
  mockGitExecutor.exec.mockImplementation(async (args) => {
    if (args[0] === "checkout" && args[1] === "-b") {
      return Result.ok("新しいブランチに切り替えました");
    }
    // ... その他のgitコマンド
  });
  
  // コマンドを実行
  await createHandler.execute({ name: "test-branch" });
  
  // 統合を検証
  assert.ok(mockOutput.success.called);
  assert.equal(mockGitExecutor.exec.callCount, 2);
});
```

### エンドツーエンドテスト（計画中）

**目的**: 完全なユーザーワークフローをテスト

**特徴**:
- モックなし
- 一時ディレクトリでの実際のGit操作
- 完全なコマンド実行
- 遅い実行（テストあたり>1秒）

## テストデータ管理

### フィクスチャ

専用ファイルにテストデータを保存：

```typescript
// test-fixtures/git-worktree-output.ts
export const WORKTREE_LIST_OUTPUT = `
worktree /path/to/repo
HEAD abc123
branch refs/heads/main

worktree /path/to/.git/phantom/worktrees/feature
HEAD def456
branch refs/heads/feature
`.trim();
```

### ビルダー

ビルダーパターンでテストデータを作成：

```typescript
class WorktreeBuilder {
  private worktree = {
    name: "test",
    path: "/test/path",
    branch: "test",
    current: false
  };
  
  withName(name: string) {
    this.worktree.name = name;
    return this;
  }
  
  build() {
    return this.worktree;
  }
}
```

## モック戦略

### モックすべきもの

1. **外部システム**:
   - Gitコマンド
   - ファイルシステム操作
   - プロセス生成
   - 環境変数

2. **時間依存の操作**:
   - タイムスタンプ
   - タイムアウト
   - 日付操作

### モックすべきでないもの

1. **ビジネスロジック**: 実際の実装をテスト
2. **データ変換**: 実際の関数を使用
3. **検証**: 実際の検証ロジックをテスト
4. **Result型**: 実際のResult実装を使用

## テスト実行

### テストの実行

```bash
# すべてのテストを実行
pnpm test

# ウォッチモードでテストを実行
pnpm test -- --watch

# 特定のテストファイルを実行
pnpm test src/core/worktree/create.test.ts

# カバレッジ付きで実行（設定されている場合）
pnpm test -- --experimental-test-coverage
```

### CIパイプライン

テストは以下で自動的に実行されます：
- すべてのプッシュ
- プルリクエスト
- 複数のNode.jsバージョン（22、24）

ソース: [.github/workflows/test.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/test.yml)

## テスト品質メトリクス

### カバレッジ目標

- **全体**: >80%
- **コアロジック**: >90%
- **クリティカルパス**: 100%
- **エラーハンドリング**: 100%

### テストの特性

良いテストは以下であるべき：
- **高速**: ユニットテストで<10ms
- **分離**: 共有状態なし
- **再現可能**: 毎回同じ結果
- **自己チェック**: 明確なアサーション
- **タイムリー**: コードと一緒に書かれる

## 一般的なテストパターン

### 非同期操作のテスト

```typescript
test("非同期操作が完了する", async () => {
  const result = await someAsyncOperation();
  assert.ok(result.ok);
});
```

### エラーメッセージのテスト

```typescript
test("役立つエラーメッセージを提供する", () => {
  const result = validateWorktreeName("");
  assert.ok(!result.ok);
  assert.match(result.error.message, /空にできません/i);
});
```

### 副作用のテスト

```typescript
test("環境変数を設定する", async (t) => {
  const mockSpawn = t.mock.fn();
  t.mock.method(childProcess, "spawn", mockSpawn);
  
  await spawnShell("test");
  
  const [, , options] = mockSpawn.mock.calls[0].arguments;
  assert.equal(options.env.PHANTOM, "1");
  assert.equal(options.env.PHANTOM_NAME, "test");
});
```

## テストのデバッグ

### テクニック

1. **コンソールロギング**: 一時的なデバッグ
   ```typescript
   console.log("結果:", result);
   ```

2. **デバッガー**: Node.jsデバッグ
   ```bash
   node --inspect-brk --test src/core/worktree/create.test.ts
   ```

3. **詳細出力**: すべてのテスト出力を表示
   ```bash
   pnpm test -- --test-reporter=spec
   ```

## ベストプラクティス

1. **実装ではなく振る舞いをテスト**: どのようにではなく、何をに焦点を当てる
2. **説明的な名前を使用**: テスト名はドキュメント
3. **テストごとに1つのアサーション**: テストを焦点を絞った状態に保つ
4. **DRY原則**: 共通のセットアップを抽出
5. **エッジケースをテスト**: 空の入力、エラー、境界
6. **テストを保守**: コードと一緒にテストをリファクタリング

## 将来の改善

1. **プロパティベーステスト**: テストケースの生成
2. **ミューテーションテスト**: テストの有効性を検証
3. **パフォーマンステスト**: クリティカルパスのベンチマーク
4. **ビジュアルテスト**: CLI出力フォーマット用
5. **契約テスト**: Git統合用

## まとめ

Phantomのテスト戦略は以下を保証します：
- **信頼性**: 包括的なテストカバレッジ
- **保守性**: 明確で整理されたテスト
- **開発速度**: 高速なフィードバックループ
- **自信**: テストが早期にリグレッションをキャッチ

Node.jsのビルトインテストランナー、Result型、戦略的なモックの組み合わせにより、コード品質を維持しながら迅速な開発をサポートする堅牢なテスト環境が作成されます。