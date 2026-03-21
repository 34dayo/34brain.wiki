# GitHub 認証方式ガイド

## 概要

GitHub にアクセスする際に必要な認証については以下の2つの方式が存在する。
1. SSH 鍵
2. HTTPS トークン

---

## 1. SSH 鍵について

### ssh-keygen とは

以下の`ssh-keygen` コマンドで、SSH 接続用の**秘密鍵と公開鍵のペア**を生成する。

```powershell
ssh-keygen
```

### SSH接続とは
SSH = Secure Shellで、ローカル PC からリモートサーバーへの安全な接続のこと。

**メリット：**
- 暗号化通信なので、ハッキングされにくい
- パスワード入力よりセキュリティが高い

#### SSH接続の具体例
例1：GitHub への接続
```
あなたの PC（秘密鍵）
        ↓ SSH 接続
   GitHub サーバー（公開鍵を保有）
```
```bash
git push  # ローカル PC から GitHub サーバーにコード送信
```
**流れ：**
1. ローカルPC が「私は正当なユーザーです」と秘密鍵で証明
2. GitHub が「公開鍵と照合して確認」
3. 認証OK → push が実行される

### SSH 鍵の保存場所

生成されたファイルは `＜ユーザー名＞/.ssh/` ディレクトリに保管される：

| ファイル | 説明 |
|---------|------|
| **id_rsa** | 秘密鍵（プライベートキー）。絶対に他人に見せてはいけない |
| **id_rsa.pub** | 公開鍵（パブリックキー）。GitHub に登録する |
| **authorized_keys** | ログイン許可する公開鍵を記録 |
| **config** | SSH 接続設定ファイル |
| **known_hosts** | 接続済みサーバーの情報 |

### SSH 鍵のセキュリティ
個数制限なしで複数登録できる。複数台のPCで開発する場合は、各PCで独立した鍵を生成して登録する方法がベストプラクティス。

メリット：セキュリティ：PC1 の鍵が盗まれても、PC2 の鍵は安全。

管理：どの PC がどの鍵かを識別できる。

- **秘密鍵（id_rsa）**：絶対秘密。紛失・盗難時は GitHub で登録を削除 → 新規鍵生成

- **公開鍵（id_rsa.pub）**：GitHub に登録しても問題なし

---

## GitHub の認証方式

### 方式1：SSH 鍵による認証

**特徴：**
- パスワード入力が不要
- 自動化やスクリプト実行に最適
- セキュリティレベルが高い

**セットアップ手順：**

1. SSH 鍵を生成
```powershell
ssh-keygen
```

2. 公開鍵をコピー
```powershell
Get-Content $HOME\.ssh\id_rsa.pub
```

3. GitHub に登録
   - Settings → SSH and GPG keys → New SSH key
   - Title：「開発 PC」など識別名を入力
   - Key：公開鍵を貼り付け

4. 接続確認
```powershell
ssh -T git@github.com
```
成功時：`Hi ユーザー名! You've successfully authenticated...`

**使用例：**
```powershell
git clone git@github.com:ユーザー名/リポジトリ名.git
git push
git pull
```

---

### 方式2：HTTPS + PAT(Personal Access Token)（推奨）

**特徴：**
- GitHub のパスワード代わりになるトークン
- 権限を細かく制御可能
- Token を紛失してもパスワードは安全

**Personal Access Token の作成方法：**

1. GitHub にブラウザでログイン
2. Settings → Developer settings → Personal access tokens → Tokens (classic)
3. "Generate new token (classic)"
4. 以下を入力：
   - Token name：「Git Push用」など
   - Expiration：90日 または無期限
   - Scopes：`repo` にチェック

5. "Generate token"
6. **トークンをコピーして保存**（2度と表示されないため、自分でどこかに保管しておく必要がある。）

**使用例：**
```powershell
git clone https://github.com/ユーザー名/リポジトリ名.git
# Username: ユーザー名
# Password: ghp_xxxxxxxxxxxxx (トークン)
```

**トークン管理：**

- パスワードマネージャーに保存
- または `credential.helper` で自動保存

```powershell
git config --global credential.helper wincred
```
初回入力後、Windows が自動保存する。

---

## 複数 PC からの開発

### シナリオ

- PC1で SSH鍵を生成済み
- PC2から同じリポジトリを開発したい

### 方法A：SSH鍵をコピー（簡単）

1. PC1：`~/.ssh/id_rsa` と `~/.ssh/id_rsa.pub` をコピー
2. PC2：`~/.ssh/` フォルダに貼り付け
3. PC2 で接続確認
```powershell
ssh -T git@github.com
```

**注意：** 秘密鍵を複数 PC で共有するため、盗難・紛失時のリスクあり

### 方法B：各 PC で新しい鍵を生成（より安全）

1. PC2：`ssh-keygen` を実行
2. 生成された公開鍵を GitHub に登録
3. これで PC2 からも SSH で接続可能

### 方法C：HTTPS + トークンを使用（最も簡単）

- トークンが各 PC に同じものを使える
- 別途 SSH 鍵の管理が不要

```powershell
# PC2 でそのまま clone
git clone https://github.com/ユーザー名/リポジトリ名.git
# Username: ユーザー名
# Password: ghp_xxxxxxxxxxxxx (トークン)
```

---

## public/private リポジトリと認証の関係

### Clone の場合

| リポジトリ | 認証必須？ |
|-----------|----------|
| Public | 不要 |
| Private | **必須** |

```powershell
# Public リポジトリは認証なしで clone 可能
git clone https://github.com/user/public-repo.git

# Private リポジトリは認証が必要
git clone https://github.com/user/private-repo.git
# → 認証情報を要求される
```

### Push/Pull の場合

| 操作 | 認証必須？ |
|-----|----------|
| push | **必須**（public/private 関係なし） |
| pull | リポジトリの権限設定に依存 |

```powershell
# Push には常に認証が必須
git push
# → SSH鍵またはトークンで認証される
```

---

## トークン紛失時の対応

1. GitHub で古いトークンを削除
   - Settings → Developer settings → Personal access tokens
   - トークンの右側メニュー → Delete

2. 新しいトークンを生成して保存

3. 新しいトークンで git 操作を実行

**削除すると：**
- 古いトークンを使った git 操作は全て失敗
- 新しいトークンだけが有効になる

---

## SSH 鍵紛失時の対応

1. GitHub で登録を削除
   - Settings → SSH and GPG keys
   - 紛失した鍵を削除

2. ローカル PC で秘密鍵を削除
   - `~/.ssh/id_rsa` を削除

3. 新しい SSH 鍵を生成
```powershell
ssh-keygen
```

4. 新しい公開鍵を GitHub に登録

---

## 認証方式の比較

| 項目 | SSH 鍵 | HTTPS + トークン |
|-----|--------|-----------------|
| セットアップ難度 | 普通 | 簡単 |
| パスワード入力 | 不要 | 1回目のみ（自動保存可） |
| 自動化向き | ✅ 最適 | ○ 可能 |
| 権限制御 | △ 不可 | ✅ 細かく制御可能 |
| 秘密管理 | 複雑 | 比較的簡単 |
| 紛失時対応 | 手動削除 → 鍵再生成 | 手動削除 → トークン再生成 |

---

## まとめ

| 状況 | 推奨方式 |
|-----|---------|
| 初めて使う | HTTPS + トークン |
| 自動デプロイなど自動化 | SSH 鍵 |
| 複数 PC で開発 | HTTPS + トークン（最も簡単） |
| セキュリティ重視 | SSH 鍵（各 PC で個別鍵） |
