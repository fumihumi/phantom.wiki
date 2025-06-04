# ユニットテスト

このガイドでは、Phantomのユニットテストの書き方と実行方法、ベストプラクティス、パターン、例について説明します。

## 概要

Phantomのユニットテストは、個々の関数とクラスを分離してテストすることに焦点を当てています。これらはテストピラミッドの基盤を形成し、各コンポーネントが単独で正しく動作することを保証します。

## テストフレームワーク

### Node.jsテストランナー

PhantomはNode.jsのビルトインテストランナー（Node.js 22+）を使用します：

```typescript
import { test, describe, it, beforeEach, afterEach, mock } from "node:test";
import assert from "node:assert/strict";
```

外部のテストフレームワークは必要ありません！

## ユニットテストの記述

### 基本的なテスト構造

```typescript
// src/core/worktree/validate.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { validateWorktreeName } from "./validate.js";

test("validateWorktreeNameが有効な名前を受け入れる", () => {
  const result = validateWorktreeName("feature-branch");
  assert.ok(result.ok);
  assert.equal(result.value, "feature-branch");
});

test("validateWorktreeNameが空の名前を拒否する", () => {
  const result = validateWorktreeName("");
  assert.ok(!result.ok);
  assert.match(result.error.message, /空にできません/i);
});
```

### Result型でのテスト

PhantomはエラーハンドリングにResult<T, E>を使用します。両方のパスをテスト：

```typescript
// 成功パス
test("有効な入力で操作が成功する", async () => {
  const result = await someOperation("valid-input");
  assert.ok(result.ok);
  assert.equal(result.value, expectedValue);
});

// エラーパス
test("無効な入力で操作が失敗する", async () => {
  const result = await someOperation("invalid-input");
  assert.ok(!result.ok);
  assert.ok(result.error instanceof ExpectedError);
  assert.match(result.error.message, /期待されるパターン/);
});
```

### 関連するテストのグループ化

整理のために`describe`ブロックを使用：

```typescript
describe("GitExecutor", () => {
  test("execが成功時にstdoutを返す", async () => {
    // テスト実装
  });
  
  test("execが非ゼロ終了時にエラーを返す", async () => {
    // テスト実装
  });
  
  describe("エラーハンドリング", () => {
    test("ENOENTエラーを処理する", async () => {
      // テスト実装
    });
    
    test("権限拒否を処理する", async () => {
      // テスト実装
    });
  });
});
```

## モック戦略

### モジュールモック

依存関係を分離するためにモジュール全体をモック：

```typescript
// git executorモジュールをモック
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: {
      exec: async (args: string[]) => {
        // 引数に基づいてモックレスポンスを返す
        if (args[0] === "status") {
          return Result.ok("On branch main");
        }
        return Result.err(new Error("不明なコマンド"));
      },
      execLines: async (args: string[]) => {
        return Result.ok(["line1", "line2"]);
      }
    }
  }
});

// gitExecutorを使用するモジュールをインポートしてテスト
import { createWorktree } from "./create.js";

test("createWorktreeがgit executorを使用する", async () => {
  const result = await createWorktree("test-branch");
  assert.ok(result.ok);
});
```

### 関数モック

テスト内で個々の関数をモック：

```typescript
test("spawnエラーを処理する", async (t) => {
  // モック関数を作成
  const mockSpawn = t.mock.fn(() => {
    throw new Error("spawn失敗");
  });
  
  // 実際の関数を置き換え
  t.mock.method(childProcess, "spawn", mockSpawn);
  
  // 動作をテスト
  const result = await spawnProcess("cmd", []);
  assert.ok(!result.ok);
  assert.match(result.error.message, /spawn失敗/);
  
  // モックが呼び出されたことを確認
  assert.equal(mockSpawn.mock.calls.length, 1);
});
```

### モック実装

リアルなモック実装を作成：

```typescript
class MockGitExecutor {
  private branches = new Set(["main", "develop"]);
  
  async exec(args: string[]): Promise<Result<string>> {
    if (args[0] === "branch" && args[1] === "--list") {
      const branches = Array.from(this.branches).join("\n");
      return Result.ok(branches);
    }
    
    if (args[0] === "checkout" && args[1] === "-b") {
      const branchName = args[2];
      if (this.branches.has(branchName)) {
        return Result.err(new Error(`ブランチ ${branchName} は既に存在します`));
      }
      this.branches.add(branchName);
      return Result.ok(`新しいブランチ '${branchName}' に切り替えました`);
    }
    
    return Result.err(new Error("不明なgitコマンド"));
  }
}
```

## テストパターン

### 純粋関数のテスト

純粋関数は最もテストしやすい：

```typescript
// src/core/worktree/validate.test.ts
test("sanitizeBranchNameが特殊文字を削除する", () => {
  assert.equal(sanitizeBranchName("feature/new"), "feature-new");
  assert.equal(sanitizeBranchName("fix//bug"), "fix--bug");
  assert.equal(sanitizeBranchName("/leading"), "-leading");
});

test("isValidGitBranchNameが無効な名前を検出する", () => {
  assert.ok(isValidGitBranchName("feature-123"));
  assert.ok(isValidGitBranchName("fix/bug-456"));
  assert.ok(!isValidGitBranchName(""));
  assert.ok(!isValidGitBranchName(".hidden"));
  assert.ok(!isValidGitBranchName("スペース付きの名前"));
});
```

### 非同期関数のテスト

非同期テストには常にasync/awaitを使用：

```typescript
test("非同期操作が正常に完了する", async () => {
  const result = await performAsyncOperation();
  assert.ok(result.ok);
  assert.equal(result.value, "期待値");
});

test("非同期操作がエラーを処理する", async () => {
  const result = await performFailingOperation();
  assert.ok(!result.ok);
  assert.ok(result.error instanceof TimeoutError);
});
```

### エラー条件のテスト

すべてのエラーパスをテスト：

```typescript
describe("エラーハンドリング", () => {
  test("必須パラメータの欠如を処理する", () => {
    const result = validateInput(undefined);
    assert.ok(!result.ok);
    assert.equal(result.error.code, "MISSING_PARAMETER");
  });
  
  test("無効な形式を処理する", () => {
    const result = validateInput("invalid@format");
    assert.ok(!result.ok);
    assert.equal(result.error.code, "INVALID_FORMAT");
  });
  
  test("範囲外の値を処理する", () => {
    const result = validateInput(-1);
    assert.ok(!result.ok);
    assert.equal(result.error.code, "OUT_OF_RANGE");
  });
});
```

### 状態変化のテスト

状態を持つクラスの場合、状態遷移をテスト：

```typescript
describe("WorktreeManager", () => {
  let manager: WorktreeManager;
  
  beforeEach(() => {
    manager = new WorktreeManager();
  });
  
  test("空のworktreeリストで開始する", () => {
    assert.equal(manager.count(), 0);
  });
  
  test("リストにworktreeを追加する", () => {
    manager.add("feature-1");
    assert.equal(manager.count(), 1);
    assert.ok(manager.has("feature-1"));
  });
  
  test("重複するworktreeを防ぐ", () => {
    manager.add("feature-1");
    const result = manager.add("feature-1");
    assert.ok(!result.ok);
    assert.equal(manager.count(), 1);
  });
});
```

## テストの整理

### ファイルの命名

- テストファイルはソースファイルをミラーリング: `module.ts` → `module.test.ts`
- 発見しやすいようにテストをソースコードの隣に配置
- `.test.ts`サフィックスを一貫して使用

### テストの命名

動作を説明する説明的なテスト名を使用：

```typescript
// 良いテスト名
test("ブランチ名にスペースが含まれる場合にエラーを返す", () => {});
test("phantomディレクトリにworktreeを作成する", () => {});
test("生成されたシェルで環境変数を保持する", () => {});

// 悪いテスト名
test("test1", () => {});
test("エラーケース", () => {});
test("動作する", () => {});
```

### テストデータ

テストデータを定数に抽出：

```typescript
const VALID_BRANCH_NAMES = [
  "feature-123",
  "fix/bug-456",
  "release-1.0.0",
  "user/john/experiment"
];

const INVALID_BRANCH_NAMES = [
  "",                    // 空
  " ",                   // 空白
  "スペース付きの名前",    // スペース
  ".hidden",            // ドットで始まる
  "改行\n付きの\n名前"    // 改行を含む
];

describe("ブランチ名の検証", () => {
  VALID_BRANCH_NAMES.forEach(name => {
    test(`有効な名前を受け入れる: ${name}`, () => {
      assert.ok(isValidGitBranchName(name));
    });
  });
  
  INVALID_BRANCH_NAMES.forEach(name => {
    test(`無効な名前を拒否する: ${JSON.stringify(name)}`, () => {
      assert.ok(!isValidGitBranchName(name));
    });
  });
});
```

## ユニットテストの実行

### コマンドライン

```bash
# すべてのテストを実行
pnpm test

# 特定のテストファイルを実行
pnpm test src/core/worktree/validate.test.ts

# パターンに一致するテストを実行
pnpm test -- --test-name-pattern="validate"

# ウォッチモードでテストを実行
pnpm test -- --watch

# 詳細出力で実行
pnpm test -- --test-reporter=spec
```

### VS Code統合

VS Codeでテストを実行するよう設定：

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "現在のテストファイルを実行",
      "type": "npm",
      "script": "test",
      "args": ["${file}"],
      "problemMatcher": [],
      "group": {
        "kind": "test",
        "isDefault": true
      }
    }
  ]
}
```

### テストのデバッグ

VS Codeでテストをデバッグ：

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "現在のテストをデバッグ",
      "program": "${workspaceFolder}/node_modules/.bin/tsx",
      "args": [
        "--test",
        "${file}"
      ],
      "console": "integratedTerminal",
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

## ベストプラクティス

### 1. テストをシンプルに保つ

各テストは1つの動作を検証すべき：

```typescript
// 良い: 単一責任
test("ドットで始まる名前を拒否する", () => {
  const result = validateWorktreeName(".hidden");
  assert.ok(!result.ok);
});

// 悪い: 複数のことをテスト
test("名前を検証する", () => {
  assert.ok(validateWorktreeName("valid").ok);
  assert.ok(!validateWorktreeName(".hidden").ok);
  assert.ok(!validateWorktreeName("").ok);
  assert.ok(!validateWorktreeName("with/slash").ok);
});
```

### 2. 説明的なアサーションを使用

失敗を明確に：

```typescript
// 良い: 明確な失敗メッセージ
assert.equal(result.value, "expected", "結果は期待値と一致すべき");
assert.match(error.message, /見つかりません/, "エラーはファイルが見つからないことを示すべき");

// より良い: カスタムアサーションメッセージ
if (!result.ok) {
  assert.fail(`成功を期待しましたがエラーが発生しました: ${result.error.message}`);
}
```

### 3. テストの相互依存を避ける

テストは任意の順序で実行できるべき：

```typescript
// 悪い: 前のテストに依存
let sharedState: string;

test("最初のテスト", () => {
  sharedState = "value";
});

test("2番目のテスト", () => {
  assert.equal(sharedState, "value"); // 単独で実行すると失敗！
});

// 良い: 独立したテスト
test("最初のテスト", () => {
  const state = createState();
  assert.ok(state.isValid());
});

test("2番目のテスト", () => {
  const state = createState();
  state.modify();
  assert.ok(state.isModified());
});
```

### 4. 外部依存関係をモック

常に外部システムをモック：

```typescript
// ファイルシステム操作をモック
mock.module("node:fs/promises", {
  readFile: async (path: string) => {
    if (path === "/test/file.txt") {
      return "テストコンテンツ";
    }
    throw new Error("ファイルが見つかりません");
  },
  writeFile: async () => {
    // 成功した書き込みをシミュレート
  }
});

// 子プロセスの生成をモック
mock.module("node:child_process", {
  spawn: (command: string, args: string[]) => {
    return {
      stdout: { on: () => {} },
      stderr: { on: () => {} },
      on: (event: string, callback: Function) => {
        if (event === "close") {
          callback(0); // 成功をシミュレート
        }
      }
    };
  }
});
```

### 5. エッジケースをテスト

境界条件を忘れずに：

```typescript
describe("配列処理", () => {
  test("空の配列を処理する", () => {
    const result = processArray([]);
    assert.deepEqual(result, []);
  });
  
  test("単一要素を処理する", () => {
    const result = processArray([1]);
    assert.deepEqual(result, [1]);
  });
  
  test("null要素を処理する", () => {
    const result = processArray([1, null, 3]);
    assert.deepEqual(result, [1, 3]);
  });
  
  test("非常に大きな配列を処理する", () => {
    const largeArray = Array(10000).fill(1);
    const result = processArray(largeArray);
    assert.equal(result.length, 10000);
  });
});
```

## よくある落とし穴

### 1. 実装の詳細をテスト

実装ではなく動作をテスト：

```typescript
// 悪い: 実装をテスト
test("forEachを使用して反復する", () => {
  const spy = mock.method(Array.prototype, "forEach");
  processItems([1, 2, 3]);
  assert.ok(spy.mock.calls.length > 0);
});

// 良い: 動作をテスト
test("すべてのアイテムを処理する", () => {
  const result = processItems([1, 2, 3]);
  assert.deepEqual(result, [2, 4, 6]);
});
```

### 2. 不完全なモック

モックがすべての使用メソッドをカバーすることを確認：

```typescript
// 悪い: 不完全なモック
mock.module("../git/executor", {
  gitExecutor: {
    exec: async () => Result.ok("") // execLinesが欠落！
  }
});

// 良い: 完全なモック
mock.module("../git/executor", {
  gitExecutor: {
    exec: async () => Result.ok(""),
    execLines: async () => Result.ok([])
  }
});
```

### 3. asyncの忘れ

非同期操作は常にawait：

```typescript
// 悪い: awaitが欠落
test("非同期テスト", () => {
  const result = asyncOperation(); // Promiseを返す！
  assert.ok(result.ok); // 常に失敗
});

// 良い: 適切な非同期処理
test("非同期テスト", async () => {
  const result = await asyncOperation();
  assert.ok(result.ok);
});
```

## まとめ

Phantomのユニットテストは以下に焦点を当てています：
- **分離**: コンポーネントを独立してテスト
- **明確性**: 明確なテスト名とアサーション
- **カバレッジ**: すべてのコードパスをテスト
- **速度**: 開発者への高速フィードバック
- **保守性**: コードと共に進化するテスト

これらのパターンと実践に従うことで、バグを早期にキャッチし、各コンポーネントの期待される動作を文書化する堅牢なテストスイートが確保されます。