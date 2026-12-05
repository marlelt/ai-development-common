# Gitの開発ナレッジ

## 新規リポジトリのクローン前に既存の認証方式を確認する

- 分類：開発環境・失敗経験
- 適用範囲：共通
- タグ：Git、GitHub、SSH、HTTPS、認証

### 発生した問題

既存プロジェクトではSSH接続を使用していたが、新規リポジトリをHTTPSでクローンしたため、push時に認証情報の入力を求められた。

### 原因

既存の開発環境や認証方式を確認せず、新規リポジトリのクローン方法を決めた。

### 解決方法

既存プロジェクトのローカルリポジトリで、リモートの接続方式を確認する。

```sh
git remote -v
```

GitHubへのSSH認証が利用可能かを確認する。

```sh
ssh -T git@github.com
```

SSH認証が設定済みで利用できる場合は、既存の認証設定を再利用できるため、SSHでのクローンを優先する。`OWNER` と `REPOSITORY` は対象リポジトリの所有者名とリポジトリ名に置き換える。

```sh
git clone git@github.com:OWNER/REPOSITORY.git
```

すでにHTTPSでクローンしている場合は、必要に応じて対象のローカルリポジトリで `origin` のURLを変更する。

```sh
git remote set-url origin git@github.com:OWNER/REPOSITORY.git
```

### 再発防止策

- 作業方法を決定する前に既存の開発環境を確認する。
- 原則として利用可能な既存の認証設定を再利用する。
- 既存の設定と異なる方法を採用する場合は理由を明確にする。
- 確認していない環境情報を推測で確定しない。

### 適用条件

既存のGit認証環境がある場合に適用する。SSHの優先は設定済みで利用可能な環境に限り、認証方式は対象プロジェクトの方針にも従う。

### 検証状況

- 確認済み：HTTPSでクローンしたリポジトリでのpush時の認証要求と、既存リポジトリのSSH接続。
- 未確認：リモートURLをSSHに変更した後のpush成功。

## GitHub連携でIssue作成時に403エラーが発生した事例

- 分類：外部サービス連携・失敗経験
- 適用範囲：ChatGPTのGitHub連携によるIssue作成
- タグ：GitHub、GitHub連携、Issue、403、権限

### 発生した問題

ChatGPTのGitHub連携でIssueを作成しようとした際に、`HTTP 403 Forbidden`（`Resource not accessible by integration`）が返った。

### 確認した内容

以下は人間から報告された発生時の設定である。

- GitHub連携にはIssuesの読み取り・書き込み権限が付与されていた。
- Repository accessは `Only select repositories` に設定されていた。
- 新規作成した対象リポジトリが連携対象に含まれていなかった。

### 原因

今回の事例では、対象リポジトリがGitHub連携のアクセス対象に含まれていなかった。

### 解決方法

GitHub連携のRepository accessを確認し、`Only select repositories` を維持したまま必要な対象リポジトリのみを追加した。その後、Issue作成を再実行した。

### 再発防止策

同様の403が発生した場合は、対象リポジトリ、GitHub連携のRepository access、対象操作に必要な権限、リポジトリや組織によるアクセス制限を必要に応じて確認する。これらは再利用時の確認候補である。

403エラーだけを理由に `All repositories` へ切り替えたり、不要な権限を追加したりしない。権限変更が必要な場合は、人間の承認を得て、対象と権限を必要な範囲に限定する。

### 適用条件

この事例はChatGPTのGitHub連携によるIssue作成に限る。403の原因は操作や設定によって異なるため、Repository accessが原因かは対象環境で確認する。

### 検証状況

- 人間からの報告：上記の対応後、`ai-development-common` と `ai-development-platform` でIssue作成に成功した。
- 未検証：今回の文書整備ではCodexによる再現・再検証を実施していない。他のGitHub連携や別の403エラーへの適用も、この事例では検証していない。
