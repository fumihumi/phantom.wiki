# デバッグ

このガイドでは、開発中および本番環境でPhantomをトラブルシューティングするためのデバッグ技術とツールについて説明します。

## 開発デバッグ

### VS Codeデバッグ

#### デバッガーの設定

1. **起動設定を作成** (`.vscode/launch.json`)：
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "launch",
         "name": "Phantomコマンドをデバッグ",
         "program": "${workspaceFolder}/dist/bin/phantom.js",
         "args": ["create", "test-branch"],
         "outFiles": ["${workspaceFolder}/dist/**/*.js"],
         "sourceMaps": true,
         "preLaunchTask": "npm: build",
         "console": "integratedTerminal"
       },
       {
         "type": "node",
         "request": "launch",
         "name": "現在のテストをデバッグ",
         "program": "${workspaceFolder}/node_modules/.bin/tsx",
         "args": ["--test", "${file}"],
         "cwd": "${workspaceFolder}",
         "console": "integratedTerminal",
         "skipFiles": ["<node_internals>/**"]
       }
     ]
   }
   ```

2. **ビルドタスクを作成** (`.vscode/tasks.json`)：
   ```json
   {
     "version": "2.0.0",
     "tasks": [
       {
         "type": "npm",
         "script": "build",
         "group": "build",
         "problemMatcher": ["$tsc"],
         "label": "npm: build"
       }
     ]
   }
   ```

#### デバッガーの使用

1. TypeScriptソースファイルに**ブレークポイントを設定**
2. ドロップダウンから**デバッグ設定を選択**
3. **F5を押して**デバッグを開始
4. 評価のために**デバッグコンソールを使用**

#### デバッグのヒント

- CLIハンドラーとコアロジックの両方にブレークポイントを設定
- 特定のケースには条件付きブレークポイントを使用
- 変数追跡にはウォッチ式を使用
- 非同期コードは「ステップオーバー」（F10）でステップスルー

### コマンドラインデバッグ

#### Node.jsインスペクター

```bash
# phantomコマンドをデバッグ
node --inspect-brk dist/bin/phantom.js create test

# Chrome DevToolsでデバッグ
# Chromeでchrome://inspectを開く
# phantomプロセスの「inspect」をクリック
```

#### 環境変数

```bash
# デバッグ出力を有効化
DEBUG=1 phantom create test-branch

# Node.jsデバッグフラグ
NODE_OPTIONS="--trace-warnings" phantom list
NODE_OPTIONS="--trace-uncaught" phantom exec test npm run
```

### コンソールデバッグ

#### 戦略的なロギング

```typescript
// 一時的なデバッグロギング
export async function createWorktree(name: string): Promise<Result<string>> {
  console.log("[DEBUG] worktreeを作成中:", { name });
  
  const validation = validateWorktreeName(name);
  console.log("[DEBUG] 検証結果:", validation);
  
  if (!validation.ok) {
    console.log("[DEBUG] 検証失敗:", validation.error);
    return validation;
  }
  
  // 残りの実装
}
```

#### デバッグユーティリティ

条件付きロギング用のデバッグユーティリティを作成：

```typescript
// src/core/debug.ts
const DEBUG = process.env.DEBUG === "1";

export function debug(category: string, ...args: any[]) {
  if (DEBUG) {
    console.log(`[${category}]`, ...args);
  }
}

// 使用方法
import { debug } from "../debug.js";

export async function createWorktree(name: string) {
  debug("worktree", "作成中:", name);
  // ...
}
```

## テストのデバッグ

### 失敗したテストのデバッグ

#### 単一テストの実行

```bash
# 特定のテストファイルを実行
pnpm test src/core/worktree/create.test.ts

# パターンに一致するテストを実行
pnpm test -- --test-name-pattern="名前を検証"

# 詳細出力
pnpm test -- --test-reporter=spec
```

#### テストのタイムアウト問題

```typescript
test("遅い操作", async (t) => {
  // デバッグのためにタイムアウトを増やす
  t.timeout(30000); // 30秒
  
  // デバッグ出力を追加
  console.log("遅い操作を開始");
  const result = await slowOperation();
  console.log("結果:", result);
  
  assert.ok(result.ok);
});
```

#### モックのデバッグ

```typescript
test("モックの動作をデバッグ", async (t) => {
  const mockExec = t.mock.fn((args: string[]) => {
    console.log("モックが呼び出されました:", args);
    return Promise.resolve(Result.ok("mocked"));
  });
  
  t.mock.method(gitExecutor, "exec", mockExec);
  
  await someOperation();
  
  console.log("モック呼び出し回数:", mockExec.mock.calls.length);
  console.log("モック呼び出し:", mockExec.mock.calls);
});
```

## 本番環境のデバッグ

### エラー診断

#### 詳細なエラー出力

```typescript
// デバッグ用の拡張エラーハンドリング
export function handleError(error: unknown): never {
  if (process.env.DEBUG) {
    console.error("完全なエラーオブジェクト:", error);
    if (error instanceof Error) {
      console.error("スタックトレース:", error.stack);
    }
  }
  
  // 通常のエラーハンドリング
  const message = error instanceof Error ? error.message : String(error);
  output.error(message);
  process.exit(1);
}
```

#### Gitコマンドのデバッグ

```typescript
// gitコマンドロギングを追加
export class GitExecutor {
  async exec(args: string[]): Promise<Result<string>> {
    if (process.env.DEBUG_GIT) {
      console.log("Gitコマンド:", "git", args.join(" "));
    }
    
    try {
      const { stdout, stderr } = await execFile("git", args);
      
      if (process.env.DEBUG_GIT) {
        console.log("Git stdout:", stdout);
        console.log("Git stderr:", stderr);
      }
      
      return Result.ok(stdout.trim());
    } catch (error) {
      if (process.env.DEBUG_GIT) {
        console.error("Gitエラー:", error);
      }
      return Result.err(error as Error);
    }
  }
}
```

### ユーザーのデバッグ

ユーザーの問題デバッグを支援：

```bash
# phantomバージョンを確認
phantom version

# gitセットアップを確認
git --version
git worktree list

# phantom worktreeを確認
ls -la .git/phantom/worktrees/

# 詳細なgit操作
GIT_TRACE=1 phantom create test-branch

# 特定のphantomをデバッグ
phantom where test-branch
cd $(phantom where test-branch)
git status
```

## よくある問題と解決策

### 問題: "Worktreeが見つかりません"

```typescript
// where.tsにデバッグを追加
export async function whereWorktree(name: string): Promise<Result<string>> {
  debug("where", "worktreeを探しています:", name);
  
  const listResult = await listWorktrees();
  debug("where", "利用可能なworktree:", listResult);
  
  if (!listResult.ok) {
    debug("where", "worktreeのリストに失敗:", listResult.error);
    return listResult;
  }
  
  const worktree = listResult.value.find(w => w.name === name);
  debug("where", "worktreeを発見:", worktree);
  
  if (!worktree) {
    return Result.err(new Error(`Worktree '${name}' が見つかりません`));
  }
  
  return Result.ok(worktree.path);
}
```

### 問題: "Gitコマンドが失敗しました"

```bash
# git実行をデバッグ
DEBUG_GIT=1 phantom create test-branch

# git設定を確認
git config --list
git config core.worktree

# リポジトリの状態を確認
git status
git rev-parse --git-dir
```

### 問題: "権限が拒否されました"

```typescript
// 権限エラーメッセージの拡張
if (error.code === "EACCES") {
  return Result.err(new Error(
    `${path} へのアクセスが拒否されました。` +
    `ファイルの権限を確認して再試行してください。`
  ));
}
```

## パフォーマンスデバッグ

### 操作のタイミング

```typescript
// シンプルなパフォーマンス測定
export async function timedOperation<T>(
  name: string,
  operation: () => Promise<T>
): Promise<T> {
  const start = performance.now();
  try {
    const result = await operation();
    const duration = performance.now() - start;
    debug("perf", `${name} は ${duration.toFixed(2)}ms かかりました`);
    return result;
  } catch (error) {
    const duration = performance.now() - start;
    debug("perf", `${name} は ${duration.toFixed(2)}ms 後に失敗しました`);
    throw error;
  }
}

// 使用方法
const result = await timedOperation("createWorktree", () =>
  createWorktree("test-branch")
);
```

### メモリプロファイリング

```bash
# メモリプロファイリング付きで実行
node --inspect dist/bin/phantom.js list

# ヒープスナップショットを生成
# Chrome DevToolsで: Memory -> Take Heap Snapshot
```

## デバッグツール

### ビルトインNode.jsツール

```bash
# 警告をトレース
node --trace-warnings dist/bin/phantom.js

# 非推奨をトレース
node --trace-deprecation dist/bin/phantom.js

# 非同期スタックトレース
node --async-stack-traces dist/bin/phantom.js
```

### サードパーティツール

複雑なデバッグシナリオ用：

```bash
# debugユーティリティをインストール（開発のみ）
pnpm add -D debug

# コードで使用
import createDebug from "debug";
const debug = createDebug("phantom:worktree");

debug("worktree %s を作成中", name);
```

## テストデバッグ戦略

### テスト失敗の分離

```typescript
// 他のテストをスキップして焦点を絞る
test.only("特定の失敗したテスト", async () => {
  // テスト実装
});

// または問題のあるテストを一時的にスキップ
test.skip("不安定なテスト", async () => {
  // テスト実装
});
```

### モック状態の検査

```typescript
// テスト中のモック状態を検査
test("モックの動作を検証", async (t) => {
  const mockGit = {
    calls: [] as string[][],
    exec: async (args: string[]) => {
      mockGit.calls.push(args);
      console.log("Gitモックが呼び出されました:", args);
      return Result.ok("success");
    }
  };
  
  mock.module("../git/executor", {
    gitExecutor: mockGit
  });
  
  await someOperation();
  
  console.log("すべてのgit呼び出し:", mockGit.calls);
  assert.equal(mockGit.calls.length, 2);
});
```

## デバッグ出力のフォーマット

### 構造化されたデバッグ出力

```typescript
// 複雑なオブジェクトをきれいに出力
function debugObject(label: string, obj: unknown) {
  if (process.env.DEBUG) {
    console.log(`[${label}]`, JSON.stringify(obj, null, 2));
  }
}

// カラーコード付きデバッグ出力
const colors = {
  reset: "\x1b[0m",
  red: "\x1b[31m",
  green: "\x1b[32m",
  yellow: "\x1b[33m",
  blue: "\x1b[34m"
};

function debugColored(category: string, level: "info" | "warn" | "error", message: string) {
  if (!process.env.DEBUG) return;
  
  const color = level === "error" ? colors.red 
    : level === "warn" ? colors.yellow 
    : colors.blue;
    
  console.log(`${color}[${category}]${colors.reset} ${message}`);
}
```

## 本番エラー報告

### 拡張エラーコンテキスト

```typescript
// エラーのより多くのコンテキストをキャプチャ
export class PhantomError extends Error {
  constructor(
    message: string,
    public code: string,
    public context?: Record<string, unknown>
  ) {
    super(message);
    this.name = "PhantomError";
  }
  
  toDebugString(): string {
    return JSON.stringify({
      name: this.name,
      message: this.message,
      code: this.code,
      context: this.context,
      stack: this.stack
    }, null, 2);
  }
}

// 使用方法
throw new PhantomError(
  "worktreeの作成に失敗しました",
  "WORKTREE_CREATE_FAILED",
  { name, path: attemptedPath, gitError: error.message }
);
```

## まとめ

効果的なデバッグには以下が含まれます：
- **適切なツール**: VS Codeデバッガー、Node.jsインスペクター
- **戦略的なロギング**: デバッグユーティリティ、条件付き出力
- **テストの分離**: 失敗したテストに焦点を当てる
- **エラーコンテキスト**: 関連情報をキャプチャ
- **パフォーマンス追跡**: 遅い操作を測定

コミット前にデバッグコードを削除することを忘れずに：
```bash
# デバッグコードをチェック
grep -r "console.log" src/
grep -r "debugger" src/
```