# ビルドプロセス

このドキュメントでは、ビルドシステムアーキテクチャと設定を含む、開発と配布のためのPhantomのビルド方法について説明します。

## 概要

Phantomは以下を行うカスタムTypeScriptビルドプロセスを使用します：
- TypeScriptをJavaScriptにコンパイル
- 型宣言を生成
- デバッグ用のソースマップを作成
- 実行権限を保持
- `dist/`ディレクトリに出力

## ビルドスクリプト

ビルドプロセスは[build.ts](https://github.com/aku11i/phantom/blob/main/build.ts)のカスタムスクリプトによって管理されます：

```typescript
// build.tsの簡略化された概要
async function build() {
  // 1. 出力ディレクトリをクリーン
  await rm("dist", { recursive: true, force: true });
  
  // 2. TypeScriptコンパイラを実行
  await exec("tsc");
  
  // 3. 実行権限を設定
  await chmod("dist/bin/phantom.js", 0o755);
}
```

## ビルドコマンド

### 基本的なビルド

```bash
# 標準ビルド
pnpm build

# 実行内容：
# 1. dist/ディレクトリを削除
# 2. TypeScriptコンパイラを実行
# 3. binファイルに実行権限を設定
```

### 開発ビルド

```bash
# 開発用のウォッチモード
pnpm build -- --watch

# またはTypeScriptを直接使用
pnpm tsc --watch
```

### 本番ビルド

```bash
# チェック付きの完全な本番ビルド
pnpm ready  # リント、型チェック、テスト、その後ビルドを実行
```

## TypeScript設定

### コンパイラオプション

[tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json)より：

```json
{
  "compilerOptions": {
    // 出力設定
    "target": "ES2022",           // モダンなJavaScript出力
    "module": "NodeNext",         // Node.js ESMモジュール
    "outDir": "./dist",          // 出力ディレクトリ
    "rootDir": "./src",          // ソースディレクトリ
    
    // ソースマップと宣言
    "declaration": true,          // .d.tsファイルを生成
    "declarationMap": true,      // .d.ts.mapファイルを生成
    "sourceMap": true,           // .js.mapファイルを生成
    
    // 型チェック
    "strict": true,              // すべての厳格なチェックを有効化
    "noUnusedLocals": true,      // 未使用の変数でエラー
    "noUnusedParameters": true,  // 未使用のパラメータでエラー
    "noImplicitReturns": true,   // 戻り値の欠落でエラー
    
    // モジュール解決
    "esModuleInterop": true,     // CommonJS相互運用
    "resolveJsonModule": true,   // JSONファイルをインポート
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["src/**/*.test.ts"]
}
```

### ビルド出力構造

```
dist/
├── bin/
│   └── phantom.js          # 実行可能なエントリーポイント
├── cli/
│   ├── handlers/           # コンパイルされたコマンドハンドラー
│   ├── output.js          # コンソール出力ユーティリティ
│   └── errors.js          # エラーハンドリング
├── core/
│   ├── worktree/          # Worktree操作
│   ├── process/           # プロセス管理
│   ├── git/               # Git統合
│   └── types/             # 型定義
└── *.d.ts, *.js.map       # 型宣言とソースマップ
```

## ビルドシステムアーキテクチャ

### バンドルなし

Phantomは意図的にバンドルを避けています：
- デバッグのための**ファイル構造を保持**
- コンシューマーによる**ツリーシェイキングを有効化**
- **ソースマップを簡素化**
- **可読性を維持**

### ESM出力

ビルドはESモジュールを出力します：
```javascript
// 出力例
import { Result } from "../types/result.js";
export async function createWorktree(name) {
  // 実装
}
```

### 実行可能ファイルの設定

`bin/phantom.js`ファイルにはシェバンが含まれます：
```javascript
#!/usr/bin/env node
import { program } from "commander";
// CLIの残りの実装
```

## ビルドの最適化

### 開発ビルド

高速な開発ビルドのために：

```bash
# 型チェックをスキップ（高速）
pnpm tsc --transpileOnly

# インクリメンタルコンパイルを使用
pnpm tsc --incremental
```

### 本番最適化

1. **型の削除**: ランタイムコードのみを含む
2. **デッドコード除去**: 未使用のエクスポートはコンシューマーによって削除
3. **ミニファイ**: 適用されない（デバッグ能力を保持）

## パッケージ設定

### package.jsonビルド設定

```json
{
  "name": "@aku11i/phantom",
  "type": "module",              // ESMパッケージ
  "main": "./dist/index.js",     // メインエントリーポイント
  "types": "./dist/index.d.ts",  // TypeScript型
  "bin": {
    "phantom": "./dist/bin/phantom.js"
  },
  "files": [
    "dist",                      // すべてのビルドファイルを含む
    "README.md",
    "LICENSE"
  ],
  "scripts": {
    "build": "tsx build.ts",
    "typecheck": "tsc --noEmit",
    "prebuild": "pnpm typecheck"
  }
}
```

### パッケージに含まれるファイル

```bash
# パッケージに含まれる内容を確認
npm pack --dry-run

# 出力：
# dist/bin/phantom.js
# dist/cli/**/*.js
# dist/cli/**/*.d.ts
# dist/core/**/*.js
# dist/core/**/*.d.ts
# package.json
# README.md
# LICENSE
```

## ビルドのトラブルシューティング

### よくあるビルドの問題

#### 1. モジュール解決エラー

```bash
# エラー: Cannot find module './foo'
# 解決策: インポートに.js拡張子を確保
import { foo } from "./foo.js";  # ✓ 正しい
import { foo } from "./foo";     # ✗ 間違い
```

#### 2. 型宣言の問題

```bash
# 宣言を再生成
rm -rf dist
pnpm tsc --declaration

# .d.tsファイルを確認
find dist -name "*.d.ts"
```

#### 3. 権限エラー

```bash
# エラー: EACCES: permission denied
# 解決策: ビルドスクリプトに実行権限があることを確認
chmod +x build.ts

# または明示的なインタープリターで実行
tsx build.ts
```

### クリーンビルド

問題が発生した場合：

```bash
# 完全なクリーンビルド
rm -rf dist node_modules
pnpm install
pnpm build

# TypeScriptキャッシュをクリーン
rm -rf tsconfig.tsbuildinfo
```

## 継続的統合ビルド

### GitHub Actionsビルド

CIパイプラインは複数のNodeバージョンでビルドします：

```yaml
# .github/workflows/test.yml
strategy:
  matrix:
    node-version: [22, 24]

steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node-version }}
  - run: pnpm install
  - run: pnpm build
  - run: pnpm test
```

### ビルドの検証

```bash
# ビルド出力を検証
node dist/bin/phantom.js version

# インストールされたかのようにテスト
npm link
phantom version
npm unlink
```

## 開発ツール統合

### VS Codeビルドタスク

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "build",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": ["$tsc"],
      "label": "Phantomをビルド"
    }
  ]
}
```

### ウォッチモードの設定

開発用：

```json
// .vscode/tasks.json
{
  "label": "TypeScriptをウォッチ",
  "type": "npm",
  "script": "build -- --watch",
  "problemMatcher": ["$tsc-watch"],
  "isBackground": true
}
```

## ビルドパフォーマンス

### ビルド時間の測定

```bash
# ビルドの時間を計測
time pnpm build

# 詳細なTypeScriptタイミング
pnpm tsc --diagnostics
```

### ビルド速度の最適化

1. **プロジェクト参照を使用**（大規模プロジェクト用）：
   ```json
   // tsconfig.json
   {
     "references": [
       { "path": "./src/core" },
       { "path": "./src/cli" }
     ]
   }
   ```

2. **インクリメンタルコンパイルを有効化**：
   ```json
   {
     "compilerOptions": {
       "incremental": true,
       "tsBuildInfoFile": ".tsbuildinfo"
     }
   }
   ```

## 将来のビルド改善

### 潜在的な拡張

1. **バンドルオプション**: esbuildによる単一ファイル配布
2. **ウォッチモード**: 統合されたファイル監視
3. **ソースマップ**: インラインソースマップオプション
4. **ミニファイ**: サイズのためのオプションのミニファイ

### シンプルさの維持

ビルドシステムの変更は以下を満たす必要があります：
- ゼロランタイム依存関係を維持
- デバッグ能力を維持
- 標準的なNode.jsをサポート
- クロスプラットフォームで動作

## ビルド成果物

### ビルドされるもの

```
src/                          dist/
├── bin/                      ├── bin/
│   └── phantom.ts      →     │   └── phantom.js + .d.ts + .js.map
├── cli/                      ├── cli/
│   ├── handlers/       →     │   ├── handlers/
│   │   └── *.ts              │   │   └── *.js + .d.ts + .js.map
│   └── *.ts            →     │   └── *.js + .d.ts + .js.map
└── core/               →     └── core/
    └── **/*.ts                   └── **/*.js + .d.ts + .js.map
```

### 検証

```bash
# すべてのソースファイルに出力があることを確認
find src -name "*.ts" -not -name "*.test.ts" | while read src; do
  js="${src/src/dist}"
  js="${js/.ts/.js}"
  [ -f "$js" ] || echo "Missing: $js"
done
```

## まとめ

Phantomのビルドプロセスは意図的にシンプルです：
- 厳格なチェック付きの**TypeScriptコンパイル**
- より良いデバッグのための**バンドルなし**
- モダンなNode.jsのための**ESM出力**
- TypeScriptコンシューマーのための**型宣言**
- デバッグサポートのための**ソースマップ**

このアプローチは、シンプルさ、パフォーマンス、開発者体験のバランスを取っています。