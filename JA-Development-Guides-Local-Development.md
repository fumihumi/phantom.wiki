# ローカル開発

このガイドでは、セットアップ、ワークフロー、一般的なタスクを含む、Phantomをローカルで開発するために必要なすべてを説明します。

## 前提条件

ローカル開発を始める前に、以下がインストールされていることを確認してください：

1. **Node.js v22+** がインストールされている
2. **Git v2.15+** がインストールされている
3. **pnpm v9+** がインストールされている
4. **VS Code** または好みのエディタ

詳細なインストール手順については[Development Setup](https://github.com/aku11i/phantom/wiki/Development-Setup)を参照してください。

## はじめに

### 1. フォークとクローン

```bash
# まずGitHubでリポジトリをフォークしてから：
git clone https://github.com/YOUR_USERNAME/phantom.git
cd phantom
```

### 2. 依存関係のインストール

```bash
pnpm install
```

### 3. プロジェクトのビルド

```bash
pnpm build
```

### 4. テスト用のリンク

ローカルの変更をグローバルでテストするには：

```bash
pnpm link --global
```

これで`phantom`コマンドが開発バージョンを使用するようになります。

## 開発ワークフロー

### 標準的な開発サイクル

1. **機能ブランチを作成**
   ```bash
   git checkout -b feature/your-feature
   ```

2. **変更を加える**
   - `src/`内のソースファイルを編集
   - 新しい機能のテストを追加
   - 必要に応じてドキュメントを更新

3. **チェックを実行**
   ```bash
   pnpm ready  # リント、型チェック、テストを実行
   ```

4. **手動でテスト**
   ```bash
   # グローバルにリンクされている場合
   phantom create test-feature
   
   # または直接実行
   node dist/bin/phantom.js create test-feature
   ```

5. **変更をコミット**
   ```bash
   git add .
   git commit -m "feat: 新機能を追加"
   ```

### Phantom開発にPhantomを使用

Phantom自体を開発に使用できます：

```bash
# まずphantomをグローバルにインストール
npm install -g @aku11i/phantom

# 機能用のphantomを作成
phantom create feature/new-command

# phantomで作業
phantom shell feature/new-command

# phantomでテストを実行
phantom exec feature/new-command pnpm test
```

## 開発コマンド

### 必須スクリプト

```bash
# 型チェック
pnpm typecheck

# リンティング
pnpm lint

# すべてのテストを実行
pnpm test

# 特定のテストを実行
pnpm test src/core/worktree/create.test.ts

# プロジェクトをビルド
pnpm build

# すべてのチェックを実行（コミット前）
pnpm ready
```

### ウォッチモード開発

継続的な開発のために、ウォッチモードでテストを実行：

```bash
# ターミナル1: テストをウォッチ
pnpm test -- --watch

# ターミナル2: TypeScriptをウォッチ
pnpm typecheck -- --watch

# ターミナル3: 変更してテスト
pnpm build && node dist/bin/phantom.js [command]
```

## プロジェクト構造

コードベース構造の理解：

```
phantom/
├── src/
│   ├── bin/          # エントリーポイント
│   │   └── phantom.ts
│   ├── cli/          # CLI層
│   │   ├── handlers/ # コマンド実装
│   │   ├── output.ts # コンソールフォーマット
│   │   └── errors.ts # エラーハンドリング
│   └── core/         # ビジネスロジック
│       ├── worktree/ # Worktree操作
│       ├── process/  # プロセス管理
│       ├── git/      # Git統合
│       └── types/    # 型定義
├── dist/             # ビルド出力（git無視）
├── package.json      # パッケージ設定
├── tsconfig.json     # TypeScript設定
└── biome.json       # リンター/フォーマッター設定
```

## 新機能の追加

### 1. 新しいコマンドの追加

`phantom status`のような新しいコマンドを追加するには：

1. **ハンドラーファイルを作成**
   ```typescript
   // src/cli/handlers/status.ts
   import { output } from "../output.js";
   import { handleError } from "../errors.js";
   import { getWorktreeStatus } from "../../core/worktree/status.js";
   
   export async function execute(args: { name: string }) {
     const result = await getWorktreeStatus(args.name);
     
     if (!result.ok) {
       handleError(result.error);
     }
     
     output.info(`ステータス: ${result.value}`);
   }
   ```

2. **コアロジックを作成**
   ```typescript
   // src/core/worktree/status.ts
   import { Result } from "../types/result.js";
   import { gitExecutor } from "../git/executor.js";
   import { whereWorktree } from "./where.js";
   
   export async function getWorktreeStatus(
     name: string
   ): Promise<Result<string>> {
     const pathResult = await whereWorktree(name);
     if (!pathResult.ok) return pathResult;
     
     // 実装
     return Result.ok("clean");
   }
   ```

3. **CLIルーターに追加**
   ```typescript
   // src/bin/phantom.ts
   program
     .command("status <name>")
     .description("worktreeのステータスを取得")
     .action(async (name) => {
       const { execute } = await import("../cli/handlers/status.js");
       await execute({ name });
     });
   ```

4. **テストを追加**
   ```typescript
   // src/cli/handlers/status.test.ts
   test("statusがクリーンなworktreeを表示する", async () => {
     // テスト実装
   });
   ```

### 2. 既存コマンドの変更

1. **ハンドラーを見つける**: `src/cli/handlers/`で検索
2. **コアロジックをトレース**: インポートを`src/core/`まで追跡
3. **テストを更新**: 対応する`.test.ts`ファイルを変更
4. **チェックを実行**: `pnpm ready`が成功することを確認

## 変更のテスト

### 手動テスト

複雑なシナリオ用のテストスクリプトを作成：

```bash
#!/bin/bash
# test-phantom.sh

# セットアップ
phantom create test-1
phantom create test-2

# 機能をテスト
phantom your-new-command test-1

# クリーンアップ
phantom delete test-1 --force
phantom delete test-2 --force
```

### 自動テスト

包括的なテストを書く：

```typescript
// ユニットテスト
test("新機能が正しく動作する", async () => {
  const result = await newFeature("input");
  assert.ok(result.ok);
  assert.equal(result.value, "expected");
});

// 統合テスト
test("新しいコマンドが適切に統合される", async (t) => {
  // 外部依存関係をモック
  mock.module("../../core/git/executor", {
    gitExecutor: mockGitExecutor
  });
  
  // コマンド実行をテスト
  await execute({ name: "test" });
  
  // 動作を検証
  assert.ok(mockOutput.success.called);
});
```

## デバッグ

### VS Codeデバッグ

1. **起動設定を作成**:
   ```json
   // .vscode/launch.json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "launch",
         "name": "Phantomをデバッグ",
         "program": "${workspaceFolder}/dist/bin/phantom.js",
         "args": ["create", "test-debug"],
         "outFiles": ["${workspaceFolder}/dist/**/*.js"],
         "sourceMaps": true,
         "preLaunchTask": "npm: build"
       }
     ]
   }
   ```

2. TypeScriptソースファイルに**ブレークポイントを設定**
3. **F5を押して**デバッグを開始

### コンソールデバッグ

デバッグ出力を追加：

```typescript
// 一時的なデバッグ
console.log("デバッグ:", { name, options });

// または条件付きデバッグを使用
if (process.env.DEBUG) {
  console.log("Git引数:", args);
}
```

デバッグフラグ付きで実行：
```bash
DEBUG=1 phantom create test-feature
```

### よくある問題

1. **モジュールが見つからないエラー**
   - `pnpm build`を実行したことを確認
   - インポートパスを確認（`.js`拡張子を使用）

2. **型エラー**
   - 詳細なエラーは`pnpm typecheck`を実行
   - `tsconfig.json`設定を確認

3. **テストの失敗**
   - 単一テストを実行して分離
   - モック実装を確認
   - async/awaitの使用を検証

## コードスタイル

### フォーマット

Phantomは一貫したフォーマットのためにBiomeを使用：

```bash
# すべてのファイルをフォーマット
pnpm lint

# 修正なしでフォーマットをチェック
pnpm lint --check
```

### スタイルガイドライン

1. インデントに**タブを使用**
2. 文字列に**シングルクォートを使用**
3. 複数行の配列/オブジェクトに**末尾のカンマを追加**
4. **行を120文字以下に保つ**
5. パブリック関数に**明示的な戻り値の型を使用**

例：
```typescript
export async function createWorktree(
	name: string,
	options?: CreateOptions,
): Promise<Result<string>> {
	// 実装
}
```

### Gitコミットメッセージ

Conventional Commitsに従う：

```
feat: statusコマンドを追加
fix: worktree名のスペースを処理
docs: インストールガイドを更新
test: エラーケースのテストを追加
refactor: 検証ロジックを抽出
chore: 依存関係を更新
```

## パフォーマンスの考慮事項

### パフォーマンスの測定

```typescript
// シンプルなタイミング
console.time("operation");
const result = await expensiveOperation();
console.timeEnd("operation");

// またはPerformance APIを使用
const start = performance.now();
const result = await operation();
const duration = performance.now() - start;
console.log(`操作は${duration}ミリ秒かかりました`);
```

### 最適化のヒント

1. **Git呼び出しを最小化**: 可能な場合は操作をバッチ処理
2. **同期操作を避ける**: 全体を通してasync/awaitを使用
3. **大きな出力をストリーム**: 全体の出力をバッファリングしない
4. **適切な場合はキャッシュ**: ただし新鮮なデータを優先

## ドキュメント

機能を追加する際に更新するもの：

1. **README.md**: ユーザー向け機能を追加する場合
2. **Wikiページ**: 詳細なドキュメント用
3. **JSDocコメント**: パブリックAPI用
4. **テストの説明**: 明確なテスト名

JSDocの例：
```typescript
/**
 * 一致するブランチを持つ新しいphantom worktreeを作成します。
 * 
 * @param name - worktreeとブランチの名前
 * @param options - オプションの作成オプション
 * @returns worktreeパスまたはエラーを含むResult
 * 
 * @example
 * const result = await createWorktree("feature/new");
 * if (result.ok) {
 *   console.log("作成場所:", result.value);
 * }
 */
export async function createWorktree(
  name: string,
  options?: CreateOptions
): Promise<Result<string>> {
  // 実装
}
```

## 変更の送信

### 送信前

1. **すべてのチェックを実行**:
   ```bash
   pnpm ready
   ```

2. **エッジケースを手動でテスト**:
   - 空の入力
   - 無効な文字
   - 並行操作
   - エラーシナリオ

3. **ドキュメントを更新**:
   - 関連するWikiページを追加/更新
   - 必要に応じてREADMEを更新
   - 複雑なロジックにインラインコメントを追加

### プルリクエストの作成

1. **ブランチをプッシュ**:
   ```bash
   git push origin feature/your-feature
   ```

2. 以下を含む**GitHubでPRを作成**:
   - Conventional Commitsに従った明確なタイトル
   - 変更の説明
   - 関連するissueへのリンク
   - テスト手順

3. **PRテンプレートの例**:
   ```markdown
   ## 説明
   worktreeのステータスを表示する新しい`status`コマンドを追加します。
   
   ## 変更内容
   - statusコマンドハンドラーを追加
   - コアステータスロジックを実装
   - 包括的なテストを追加
   
   ## テスト方法
   1. `phantom create test-status`を実行
   2. worktreeで変更を加える
   3. `phantom status test-status`を実行
   4. 出力が正しいステータスを表示することを確認
   
   Fixes #123
   ```

## トラブルシューティング

### よくある開発の問題

1. **ビルドエラー**
   ```bash
   # クリーンして再ビルド
   rm -rf dist
   pnpm build
   ```

2. **リンクが機能しない**
   ```bash
   # アンリンクして再リンク
   pnpm unlink --global
   pnpm link --global
   ```

3. **テストのタイムアウト**
   ```typescript
   // 遅い操作のタイムアウトを増やす
   test("遅い操作", async (t) => {
     t.timeout(5000); // 5秒
     await slowOperation();
   });
   ```

## リソース

- [Architecture Overview](https://github.com/aku11i/phantom/wiki/Architecture-Overview)
- [Module Structure](https://github.com/aku11i/phantom/wiki/Module-Structure)
- [Testing Strategy](https://github.com/aku11i/phantom/wiki/Testing-Strategy)
- [Code Styles](https://github.com/aku11i/phantom/wiki/Code-Styles)

## まとめ

成功するローカル開発には以下が必要です：
- アーキテクチャの理解
- 確立されたパターンに従う
- 包括的なテストを書く
- コード品質の維持
- 変更の文書化

開発ワークフローは、ツールと戦うのではなく機能の構築に集中できるよう、シンプルで効率的に設計されています。