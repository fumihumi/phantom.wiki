# CI/CD

このドキュメントでは、自動テスト、リリース、npmパブリッシングを含むPhantomの継続的統合とデプロイメントパイプラインについて説明します。

## 概要

PhantomはCI/CDにGitHub Actionsを使用し、以下を実現します：
- プッシュごとの自動テスト
- 複数バージョンのNode.jsテスト
- タグでの自動npmパブリッシング
- 高速化のための並列ジョブ実行
- ゼロダウンタイムデプロイメント

## GitHub Actionsワークフロー

### メインテストワークフロー

[.github/workflows/test.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/test.yml)に配置：

```yaml
name: Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm typecheck

  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [22, 24]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm test
```

### 主な機能

1. **並列ジョブ**: リント、型チェック、テストが同時に実行
2. **マトリックステスト**: Node.js 22と24でテスト
3. **キャッシング**: 高速インストールのためのpnpmキャッシュ
4. **ブランチ保護**: mainとPRで実行

## リリースワークフロー

### 自動npmパブリッシング

[.github/workflows/publish.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/publish.yml)に配置：

```yaml
name: npmにパブリッシュ

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write  # npm来歴用
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
          registry-url: 'https://registry.npmjs.org'
      
      - run: pnpm install
      - run: pnpm ready  # すべてのチェックを実行
      - run: pnpm build
      
      - run: npm publish --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### リリースプロセス

1. **バージョンバンプ**:
   ```bash
   npm version patch  # またはminor、major
   ```

2. **タグ付きでプッシュ**:
   ```bash
   git push origin main --tags
   ```

3. **自動パブリッシング**:
   - GitHub Actionsがタグを検出
   - 完全なテストスイートを実行
   - プロジェクトをビルド
   - npmにパブリッシュ

## ブランチ保護

### メインブランチルール

GitHubの設定 → ブランチで設定：

1. **PRレビューを要求**:
   - 最低1つの承認
   - 古いレビューを却下
   - CODEOWNERSからのレビュー

2. **ステータスチェックを要求**:
   - `lint`が合格する必要
   - `typecheck`が合格する必要
   - `test (22)`が合格する必要
   - `test (24)`が合格する必要

3. **追加ルール**:
   - 管理者を含める
   - 強制プッシュを制限
   - 最新のブランチを要求

## 開発ワークフロー

### 機能開発

```mermaid
graph LR
    A[ブランチ作成] --> B[機能開発]
    B --> C[ブランチをプッシュ]
    C --> D[PRを開く]
    D --> E{CIチェック}
    E -->|合格| F[コードレビュー]
    E -->|失敗| B
    F -->|承認| G[mainにマージ]
    F -->|変更要求| B
    G --> H[npmにデプロイ]
```

### プルリクエストフロー

1. **機能ブランチを作成**:
   ```bash
   git checkout -b feature/new-command
   ```

2. **ローカルで開発とテスト**:
   ```bash
   pnpm ready  # すべてのチェックが合格することを確認
   ```

3. **プッシュしてPRを作成**:
   ```bash
   git push origin feature/new-command
   # GitHubでPRを作成
   ```

4. **CIが検証**:
   - リンティングが合格
   - 型チェックが合格
   - すべてのNodeバージョンでテストが合格

5. **レビューとマージ**:
   - コードレビューの承認
   - すべてのチェックが緑
   - mainにマージ

## デプロイメント戦略

### npmパブリッシング

1. **バージョン管理**:
   ```json
   {
     "version": "1.2.3",
     "publishConfig": {
       "access": "public",
       "registry": "https://registry.npmjs.org/"
     }
   }
   ```

2. **パブリッシュ前チェック**:
   ```json
   {
     "scripts": {
       "prepublishOnly": "pnpm ready"
     }
   }
   ```

3. **パッケージ内容**:
   ```json
   {
     "files": [
       "dist",
       "README.md",
       "LICENSE"
     ]
   }
   ```

### セマンティックバージョニング

[SemVer](https://semver.org/)に従う：

- **パッチ** (1.0.x): バグ修正
- **マイナー** (1.x.0): 新機能（後方互換性あり）
- **メジャー** (x.0.0): 破壊的変更

例：
```bash
# バグ修正
npm version patch -m "fix: 空のworktree名を処理"

# 新機能
npm version minor -m "feat: statusコマンドを追加"

# 破壊的変更
npm version major -m "feat!: デフォルトのworktree場所を変更"
```

## 環境設定

### シークレット管理

必要なGitHubシークレット：

1. **NPM_TOKEN**:
   - npmjs.comで生成
   - 権限: パブリッシュ
   - リポジトリシークレットに追加

### 環境変数

CI環境変数：

```yaml
env:
  CI: true                    # CI環境を示す
  NODE_ENV: test             # テスト環境
  FORCE_COLOR: 1             # CIでカラー出力
```

## モニタリングと通知

### ビルドステータス

1. **READMEのバッジ**:
   ```markdown
   [![Test](https://github.com/aku11i/phantom/actions/workflows/test.yml/badge.svg)](https://github.com/aku11i/phantom/actions/workflows/test.yml)
   ```

2. **GitHubステータスチェック**:
   - PRに表示
   - コミットに表示
   - メール通知

### 失敗の処理

CIが失敗した場合：

1. **ログを確認**:
   - 失敗したチェックをクリック
   - 失敗したステップを展開
   - エラー出力を確認

2. **一般的な修正**:
   ```bash
   # リントの失敗
   pnpm lint
   
   # 型エラー
   pnpm typecheck
   
   # テストの失敗
   pnpm test -- --test-name-pattern="失敗したテスト"
   ```

3. **ジョブの再実行**:
   - 「ジョブを再実行」をクリック
   - または新しいコミットをプッシュ

## パフォーマンス最適化

### CI速度の改善

1. **依存関係のキャッシング**:
   ```yaml
   - uses: actions/setup-node@v4
     with:
       cache: 'pnpm'
   ```

2. **並列ジョブ**:
   - リント、型チェック、テストが同時に実行
   - Nodeバージョンのマトリックス戦略

3. **選択的テスト**（将来）:
   ```yaml
   # 影響を受けたテストのみを実行
   - run: pnpm test --changed
   ```

## セキュリティの考慮事項

### 依存関係スキャン

1. **npm Audit**:
   ```yaml
   - run: npm audit --production
   ```

2. **Dependabot**:
   ```yaml
   # .github/dependabot.yml
   version: 2
   updates:
     - package-ecosystem: "npm"
       directory: "/"
       schedule:
         interval: "weekly"
   ```

### トークンセキュリティ

1. **最小限の権限**:
   - NPM_TOKEN: パブリッシュのみ
   - GITHUB_TOKEN: 読み取り + PR書き込み

2. **トークンローテーション**:
   - npmトークンを四半期ごとにローテート
   - 短期間のトークンを使用

## CI問題のデバッグ

### ローカルでのCI再現

```bash
# CIステップをローカルで実行
act push  # actツールが必要

# または手動で：
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

### 一般的なCI問題

1. **Nodeバージョンの不一致**:
   ```bash
   # CIと同じバージョンを使用
   nvm use 24
   ```

2. **プラットフォームの違い**:
   ```bash
   # Ubuntu Dockerでテスト
   docker run -it ubuntu:latest
   ```

3. **タイムアウトの問題**:
   ```yaml
   - run: pnpm test
     timeout-minutes: 10
   ```

## 将来の改善

### 計画された拡張

1. **リリース自動化**:
   - 自動変更ログ生成
   - GitHubリリース作成
   - バージョンバンプ自動化

2. **高度なテスト**:
   - OSマトリックス（Windows、macOS）
   - パフォーマンスベンチマーク
   - 統合テスト

3. **デプロイメント機能**:
   - カナリアリリース
   - ベータチャンネル
   - ロールバック機能

### CI/CDベストプラクティス

1. **高速に保つ**: 合計5分以内
2. **早期に失敗**: エラーの迅速なフィードバック
3. **再現可能**: ローカルとCIで同じ
4. **安全**: 最小限の権限
5. **監視**: 成功率を追跡

## トラブルシューティング

### CIデバッグコマンド

```bash
# GitHub Actionsをローカルでデバッグ
act -l  # ワークフローをリスト
act -j test  # testジョブを実行

# ワークフロー構文をチェック
actionlint .github/workflows/*.yml

# package.jsonを検証
npm pack --dry-run
```

### ヘルプの取得

1. **Actionsタブを確認**: ログとエラーを表示
2. **GitHubステータス**: プラットフォームの問題を確認
3. **コミュニティ**: issues/discussionsで質問

## まとめ

PhantomのCI/CDパイプラインは以下を保証します：
- **品質**: すべてのコードがテストされ検証される
- **互換性**: サポートされているNodeバージョンで動作
- **自動化**: リリースが一貫して信頼できる
- **速度**: 開発者への高速フィードバック
- **セキュリティ**: 安全なトークン処理とスキャン

このパイプラインは、高い品質基準を維持しながら迅速な開発をサポートします。