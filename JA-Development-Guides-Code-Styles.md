# コードスタイル

このドキュメントでは、Phantomプロジェクトのコーディング規約とスタイルガイドラインを定義します。これらのガイドラインに従うことで、コードベース全体の一貫性が保たれ、コードの読みやすさと保守性が向上します。

## 概要

Phantomは以下を使用します：
- strictモードを有効にした**TypeScript**
- リンティングとフォーマットのための**Biome**
- gitメッセージのための**Conventional Commits**
- 全体を通して**ESM**（ESモジュール）

## フォーマットルール

### Biome設定

Phantomは一貫したフォーマットのためにBiomeを使用します。設定は[biome.json](https://github.com/aku11i/phantom/blob/main/biome.json)にあります：

```json
{
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "tab",
    "indentWidth": 2,
    "lineEnding": "lf",
    "lineWidth": 120,
    "attributePosition": "auto"
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "all",
      "semicolons": "always",
      "arrowParentheses": "always",
      "bracketSpacing": true,
      "quoteProperties": "asNeeded"
    }
  }
}
```

### 主なフォーマットルール

1. **インデント**: タブを使用（スペースではない）
2. **行幅**: 最大120文字
3. **クォート**: 文字列にはシングルクォート
4. **セミコロン**: 常にセミコロンを使用
5. **末尾のカンマ**: 複数行の配列/オブジェクトで使用
6. **改行**: LF（Unixスタイル）

### フォーマッターの実行

```bash
# すべてのファイルをフォーマット
pnpm lint

# 修正なしでフォーマットをチェック
pnpm lint --check
```

## TypeScriptガイドライン

### コンパイラ設定

[tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json)より：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "allowJs": false,
    "noEmit": false,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### 型注釈

1. パブリック関数には**明示的な戻り値の型**：
   ```typescript
   // 良い
   export function validateName(name: string): Result<string> {
     // ...
   }
   
   // 避ける（パブリックAPIの場合）
   export function validateName(name: string) {
     // ...
   }
   ```

2. ローカル変数には**型推論**：
   ```typescript
   // 良い
   const result = await someOperation();
   
   // 不要
   const result: Result<string> = await someOperation();
   ```

3. オブジェクトの形状には**typeよりinterface**：
   ```typescript
   // 推奨
   interface User {
     id: string;
     name: string;
   }
   
   // 共用体/交差型にはtypeを使用
   type Result<T> = Ok<T> | Err;
   ```

### インポート/エクスポートスタイル

1. **名前付きエクスポートを使用**：
   ```typescript
   // 良い
   export function createWorktree() {}
   export function deleteWorktree() {}
   
   // デフォルトエクスポートは避ける
   export default function() {}
   ```

2. **.js拡張子でインポート**：
   ```typescript
   // 正しい（ESM用）
   import { Result } from "../types/result.js";
   
   // 間違い
   import { Result } from "../types/result";
   ```

3. **インポートをグループ化**：
   ```typescript
   // Node.jsビルトインを最初に
   import { spawn } from "node:child_process";
   import { readFile } from "node:fs/promises";
   
   // 外部依存関係（ある場合）
   import { Command } from "commander";
   
   // 内部インポート
   import { Result } from "../types/result.js";
   import { gitExecutor } from "../git/executor.js";
   ```

## 命名規則

### ファイルとディレクトリ

1. ファイルには**kebab-caseを使用**：
   ```
   ✓ create-worktree.ts
   ✓ git-executor.ts
   ✗ createWorktree.ts
   ✗ GitExecutor.ts
   ```

2. **テストファイル**は`.test.ts`サフィックスを使用：
   ```
   ✓ create.test.ts
   ✗ create-test.ts
   ✗ test-create.ts
   ```

### 変数と関数

1. 変数と関数には**camelCase**：
   ```typescript
   const worktreeName = "feature";
   function createWorktree() {}
   ```

2. クラスと型には**PascalCase**：
   ```typescript
   class GitExecutor {}
   interface WorktreeOptions {}
   type Result<T> = Ok<T> | Err;
   ```

3. 定数には**UPPER_SNAKE_CASE**：
   ```typescript
   const MAX_PATH_LENGTH = 255;
   const DEFAULT_SHELL = "/bin/bash";
   ```

### 説明的な名前

```typescript
// 良い: 明確で説明的
function validateWorktreeName(name: string): Result<string> {}
function sanitizeBranchName(branch: string): string {}

// 悪い: 不明確な略語
function validate(n: string): Result<string> {}
function clean(b: string): string {}
```

## コードの構成

### モジュール構造

1. ファイルごとに**単一責任**
2. **関連する関数**をグループ化
3. 適切なレベルで**明確なエクスポート**

構造の例：
```typescript
// src/core/worktree/create.ts

// インポート
import { Result } from "../types/result.js";
import { validateWorktreeName } from "./validate.js";

// 型（モジュール固有の場合）
interface CreateOptions {
  branch?: string;
}

// メインエクスポート
export async function createWorktree(
  name: string,
  options?: CreateOptions,
): Promise<Result<string>> {
  // 実装
}

// ヘルパー関数（エクスポートしない）
function generatePath(name: string): string {
  // ...
}
```

### 関数のガイドライン

1. 単一目的の**小さな関数**：
   ```typescript
   // 良い: 単一責任
   function isValidBranchName(name: string): boolean {
     return /^[a-zA-Z0-9/_-]+$/.test(name);
   }
   
   function createBranch(name: string): Promise<Result<void>> {
     return gitExecutor.exec(["checkout", "-b", name]);
   }
   ```

2. 明確性のための**早期リターン**：
   ```typescript
   // 良い
   function process(input: string): Result<string> {
     if (!input) {
       return Result.err(new Error("空の入力"));
     }
     
     if (!isValid(input)) {
       return Result.err(new Error("無効な入力"));
     }
     
     return Result.ok(transform(input));
   }
   ```

3. プロミスより**async/await**：
   ```typescript
   // 良い
   async function fetchData(): Promise<Result<Data>> {
     try {
       const response = await fetch(url);
       const data = await response.json();
       return Result.ok(data);
     } catch (error) {
       return Result.err(error);
     }
   }
   
   // 避ける
   function fetchData(): Promise<Result<Data>> {
     return fetch(url)
       .then(response => response.json())
       .then(data => Result.ok(data))
       .catch(error => Result.err(error));
   }
   ```

## エラーハンドリング

### Result型パターン

失敗する可能性のある操作には常にResult<T, E>を使用：

```typescript
// 良い: 明示的なエラーハンドリング
export async function createWorktree(
  name: string
): Promise<Result<string>> {
  const validation = validateWorktreeName(name);
  if (!validation.ok) {
    return validation;
  }
  
  const gitResult = await gitExecutor.exec(["worktree", "add"]);
  if (!gitResult.ok) {
    return gitResult;
  }
  
  return Result.ok(worktreePath);
}

// 避ける: 例外をスロー
export async function createWorktree(name: string): Promise<string> {
  if (!isValid(name)) {
    throw new Error("無効な名前");
  }
  // ...
}
```

### エラーメッセージ

1. **ユーザーフレンドリー**なメッセージ：
   ```typescript
   // 良い
   return Result.err(new Error(
     `Worktree '${name}' は既に存在します。別の名前を使用するか、既存のworktreeを削除してください。`
   ));
   
   // 悪い
   return Result.err(new Error("EEXIST"));
   ```

2. **コンテキストを含める**：
   ```typescript
   // 良い
   return Result.err(new Error(
     `ブランチ '${branchName}' の作成に失敗しました: ${gitError.message}`
   ));
   ```

## コメントとドキュメント

### コメントを書くタイミング

1. **何ではなく、なぜ**：
   ```typescript
   // 良い: なぜを説明
   // Gitはドットで始まるブランチ名を隠し参照と見なすため
   // 許可しない
   if (name.startsWith('.')) {
     return Result.err(new Error("ブランチ名は'.'で始めることができません"));
   }
   
   // 悪い: 何を説明（コードから明らか）
   // 名前がドットで始まるかチェック
   if (name.startsWith('.')) {
   ```

2. **複雑なアルゴリズム**：
   ```typescript
   // パスセパレータをダッシュに置き換えることで
   // ブランチ名をファイルシステムセーフなディレクトリ名に変換
   function sanitizeBranchName(branch: string): string {
     return branch
       .replace(/\//g, '-')  // feature/new -> feature-new
       .replace(/^\./, '');  // .hidden -> hidden
   }
   ```

### パブリックAPIのJSDoc

```typescript
/**
 * 一致するGitブランチを持つ新しいphantom worktreeを作成します。
 * 
 * @param name - worktreeとブランチ両方の名前
 * @param options - オプションの作成オプション
 * @returns 作成されたworktreeへの絶対パスを含むResult、
 *          または作成に失敗した場合はエラー
 * 
 * @example
 * const result = await createWorktree("feature/new-api");
 * if (result.ok) {
 *   console.log("作成場所:", result.value);
 * }
 */
export async function createWorktree(
  name: string,
  options?: CreateOptions,
): Promise<Result<string>> {
  // 実装
}
```

## テストスタイル

### テストの構成

```typescript
import { test, describe } from "node:test";
import assert from "node:assert/strict";

describe("validateWorktreeName", () => {
  test("有効な名前を受け入れる", () => {
    const result = validateWorktreeName("feature-123");
    assert.ok(result.ok);
  });
  
  test("空の名前を拒否する", () => {
    const result = validateWorktreeName("");
    assert.ok(!result.ok);
    assert.match(result.error.message, /空/);
  });
  
  describe("特殊文字", () => {
    test("スラッシュを含む名前を拒否する", () => {
      const result = validateWorktreeName("feature/new");
      assert.ok(!result.ok);
    });
    
    test("ドットで始まる名前を拒否する", () => {
      const result = validateWorktreeName(".hidden");
      assert.ok(!result.ok);
    });
  });
});
```

### テストの命名

```typescript
// 良い: 説明的なテスト名
test("phantomディレクトリにworktreeを作成する", async () => {});
test("ブランチが既に存在する場合にエラーを返す", async () => {});
test("ファイルシステム互換性のためにブランチ名をサニタイズする", () => {});

// 悪い: 曖昧なテスト名
test("動作する", () => {});
test("エラーケース", () => {});
test("createをテスト", () => {});
```

## Gitコミットスタイル

### Conventional Commits

[Conventional Commits](https://www.conventionalcommits.org/)仕様に従う：

```
<type>(<scope>): <subject>

<body>

<footer>
```

### タイプ

- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメントの変更
- `style`: コードスタイルの変更（フォーマットなど）
- `refactor`: コードのリファクタリング
- `perf`: パフォーマンスの改善
- `test`: テストの追加または修正
- `build`: ビルドシステムの変更
- `ci`: CI/CDの変更
- `chore`: その他の変更（依存関係など）

### 例

```bash
# 機能
feat: worktreeの状態を表示するstatusコマンドを追加

# バグ修正
fix: worktree名のスペースを正しく処理

# ドキュメント
docs: シェル統合の例を追加

# リファクタリング
refactor: 検証ロジックを別モジュールに抽出

# スコープ付き
feat(cli): --json出力フォーマットオプションを追加

# 破壊的変更
feat!: デフォルトのworktree場所を.git/phantomに変更

BREAKING CHANGE: Worktreeは.git/worktrees/phantomの代わりに
.git/phantomに保存されるようになりました
```

## コードレビューチェックリスト

コードをレビューする際にチェックすること：

1. **機能性**
   - [ ] コードが意図通りに動作する
   - [ ] エッジケースが処理されている
   - [ ] エラーケースがResult型で処理されている

2. **スタイル**
   - [ ] フォーマットルールに従っている（`pnpm lint`を実行）
   - [ ] 一貫した命名規則
   - [ ] 明確な変数/関数名

3. **アーキテクチャ**
   - [ ] 単一責任の原則
   - [ ] 適切な層の分離（CLI vs Core）
   - [ ] 循環依存なし

4. **テスト**
   - [ ] 新機能にテストが追加されている
   - [ ] テストがエラーケースをカバーしている
   - [ ] テストが明確で焦点を絞っている

5. **ドキュメント**
   - [ ] パブリックAPIにJSDocコメントがある
   - [ ] 複雑なロジックが説明されている
   - [ ] 必要に応じてREADMEが更新されている

## ツールとIDE設定

### VS Code設定

`.vscode/settings.json`の推奨設定：

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "biomejs.biome",
  "editor.codeActionsOnSave": {
    "quickfix.biome": "explicit"
  },
  "editor.rulers": [120],
  "typescript.preferences.importModuleSpecifierEnding": "js",
  "typescript.preferences.quoteStyle": "single"
}
```

### コミット前のチェック

コミット前に実行：

```bash
# すべてのチェックを実行する単一コマンド
pnpm ready

# または個別に：
pnpm lint      # フォーマットとリント
pnpm typecheck # 型チェック
pnpm test      # テストを実行
```

## 避けるべきアンチパターン

1. **any型を避ける**：
   ```typescript
   // 悪い
   function process(data: any): any {}
   
   // 良い
   function process(data: unknown): Result<ProcessedData> {}
   ```

2. **ネストした三項演算子を避ける**：
   ```typescript
   // 悪い
   const result = a ? b ? c : d : e;
   
   // 良い
   if (a) {
     return b ? c : d;
   }
   return e;
   ```

3. **マジックナンバー/文字列を避ける**：
   ```typescript
   // 悪い
   if (path.length > 255) {}
   
   // 良い
   const MAX_PATH_LENGTH = 255;
   if (path.length > MAX_PATH_LENGTH) {}
   ```

4. **早すぎる最適化を避ける**：
   ```typescript
   // まず明確性に焦点を当てる
   const names = worktrees
     .filter(w => w.active)
     .map(w => w.name);
   
   // 必要が証明された場合のみ最適化
   ```

## まとめ

一貫したコードスタイルは以下によって達成されます：
- Biomeによる**自動フォーマット**
- TypeScript strictモードによる**型安全性**
- 命名と構成のための**明確な規約**
- エラーハンドリングのための**Result型**
- 明確なテスト名による**包括的なテスト**

これらのガイドラインに従うことで、Phantomのコードベースがクリーンで保守可能、そしてコントリビューターにとって歓迎されるものであり続けることが保証されます。