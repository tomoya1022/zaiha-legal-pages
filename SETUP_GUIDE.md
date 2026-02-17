# GitHub Pages セットアップガイド

このガイドでは、ZAIHAの法的ページをGitHub Pagesで公開する手順を説明します。

## 📋 前提条件

- GitHubアカウントを持っている
- Gitの基本的な操作ができる

---

## 🚀 セットアップ手順

### Step 1: GitHubで新しいリポジトリを作成

1. [GitHub](https://github.com/)にログイン
2. 右上の「+」→「New repository」をクリック
3. 以下の情報を入力:
   - **Repository name:** `zaiha-legal-pages`
   - **Description:** `Legal pages for ZAIHA app (Privacy Policy, Terms of Service, Support)`
   - **Public** を選択（GitHub Pages無料版はPublicリポジトリのみ）
   - **Initialize this repository with:** 何もチェックしない
4. 「Create repository」をクリック

### Step 2: ローカルリポジトリをGitHubにプッシュ

ターミナルで以下のコマンドを実行:

```bash
cd /home/ubuntu/zaiha-legal-pages

# GitHubリポジトリをリモートとして追加（YOUR_GITHUB_USERNAMEを実際のユーザー名に置き換え）
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/zaiha-legal-pages.git

# プッシュ
git push -u origin main
```

**GitHubの認証:**
- ユーザー名: GitHubのユーザー名
- パスワード: Personal Access Token（パスワードではなくトークンが必要）

**Personal Access Tokenの作成方法:**
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. 「Generate new token」→「Generate new token (classic)」
3. Note: `ZAIHA Legal Pages`
4. Expiration: `No expiration`（または適切な期限）
5. Scopes: `repo`にチェック
6. 「Generate token」をクリック
7. 表示されたトークンをコピー（一度しか表示されません）

### Step 3: GitHub Pagesを有効化

1. GitHubのリポジトリページに移動
2. 「Settings」タブをクリック
3. 左サイドバーから「Pages」を選択
4. 「Source」セクションで以下を設定:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. 「Save」をクリック

### Step 4: 公開URLを確認

数分待つと、GitHub Pagesが有効になります。

**公開URL:**
```
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/
```

**各ページのURL:**
- トップページ: `https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/`
- プライバシーポリシー: `https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/privacy.html`
- 利用規約: `https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/terms.html`
- サポート: `https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/support.html`

---

## ✅ 動作確認

1. ブラウザで公開URLを開く
2. 各ページ（プライバシーポリシー、利用規約、サポート）が正しく表示されることを確認
3. リンクが正常に動作することを確認

---

## 📝 App Store提出用のURL更新

公開URLが確認できたら、以下のドキュメントを更新してください:

### 1. APP_STORE_METADATA.md

```markdown
### サポートURL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/support.html

### プライバシーポリシーURL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/privacy.html

### 利用規約URL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/terms.html
```

### 2. APP_STORE_SUBMISSION_COMPLETE_GUIDE.md

「サポート情報」セクションのURLを更新:

```markdown
#### サポートURL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/support.html

#### プライバシーポリシーURL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/privacy.html

#### 利用規約URL
https://YOUR_GITHUB_USERNAME.github.io/zaiha-legal-pages/terms.html
```

---

## 🔄 ページの更新方法

法的ページを更新する場合:

```bash
cd /home/ubuntu/zaiha-legal-pages

# ファイルを編集（privacy.html, terms.html, support.htmlなど）

# 変更をコミット
git add .
git commit -m "Update legal pages"

# GitHubにプッシュ
git push origin main
```

数分後、GitHub Pagesが自動的に更新されます。

---

## 🎯 カスタムドメインの設定（オプション）

独自ドメインを使用したい場合:

1. ドメインを取得（例: `zaiha.com`）
2. DNSレコードを設定:
   - Type: `CNAME`
   - Name: `legal`（または任意）
   - Value: `YOUR_GITHUB_USERNAME.github.io`
3. GitHubリポジトリの「Settings」→「Pages」→「Custom domain」に`legal.zaiha.com`を入力
4. 「Save」をクリック

**カスタムドメイン使用後のURL:**
- `https://legal.zaiha.com/privacy.html`
- `https://legal.zaiha.com/terms.html`
- `https://legal.zaiha.com/support.html`

---

## 🆘 トラブルシューティング

### 404エラーが表示される

- GitHub Pagesが有効になるまで数分かかります（最大10分）
- ブランチとフォルダの設定が正しいか確認
- リポジトリがPublicになっているか確認

### ページが更新されない

- ブラウザのキャッシュをクリア（Ctrl+Shift+R または Cmd+Shift+R）
- GitHub Actionsのビルドステータスを確認（リポジトリの「Actions」タブ）

### プッシュできない

- Personal Access Tokenが正しいか確認
- トークンに`repo`スコープが含まれているか確認
- リモートURLが正しいか確認: `git remote -v`

---

## 📞 サポート

問題が発生した場合:
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Community Forum](https://github.community/)

---

## ✨ 完了！

これで、ZAIHAの法的ページが永続的なURLで公開されました。App Store提出時にこのURLを使用してください。
