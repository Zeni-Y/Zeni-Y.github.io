# GitHub Pages デプロイ手順

## 前提条件

- Git がインストールされていること
- GitHub アカウントがあること

---

## 1. GitHub リポジトリを作成

1. [https://github.com/new](https://github.com/new) にアクセス
2. Repository name を入力（例: `Zeni-Y` または `<username>.github.io`）
   - `<username>.github.io` という名前にすると、`https://<username>.github.io/` でアクセスできます
   - それ以外の名前の場合は `https://<username>.github.io/<repo-name>/` になります
3. **Public** を選択
4. 「Create repository」をクリック

## 2. ローカルで Git を初期化してプッシュ

```bash
cd /home/zenimoto/work/sandbox/Zeni-Y

# Git リポジトリを初期化
git init

# ファイルをステージング
git add index.html style.css DEPLOY.md

# 初回コミット
git commit -m "Initial commit: portfolio site"

# メインブランチ名を設定
git branch -M main

# リモートリポジトリを追加（URLは自分のリポジトリに置き換え）
git remote add origin https://github.com/<username>/<repo-name>.git

# プッシュ
git push -u origin main
```

## 3. GitHub Pages を有効にする

1. GitHub リポジトリページで **Settings** タブをクリック
2. 左サイドバーの **Pages** をクリック
3. **Source** で以下を設定:
   - **Deploy from a branch** を選択
   - Branch: **main**
   - フォルダ: **/ (root)**
4. **Save** をクリック

## 4. 公開を確認

- 数分後、以下の URL でサイトが公開されます:
  - `<username>.github.io` リポジトリの場合: `https://<username>.github.io/`
  - その他のリポジトリの場合: `https://<username>.github.io/<repo-name>/`
- Settings > Pages でデプロイ状況と公開 URL を確認できます

---

## カスタムドメインを使う場合（オプション）

1. Settings > Pages の **Custom domain** にドメイン名を入力（例: `zenimoto.dev`）
2. DNS プロバイダで以下のレコードを設定:
   - **CNAME レコード**: `<username>.github.io` を指す
   - または **A レコード**: GitHub の IP アドレスを設定
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
3. **Enforce HTTPS** にチェックを入れる

---

## サイトを更新する場合

```bash
# 変更をコミットしてプッシュ
git add -A
git commit -m "Update site content"
git push
```

プッシュ後、自動的に GitHub Pages が更新されます（通常 1〜2 分）。

---

## ファイル構成

```
Zeni-Y/
├── index.html   # メインページ
├── style.css    # スタイルシート
└── DEPLOY.md    # この手順書
```
