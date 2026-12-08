# ai-development-common

複数のプロジェクトで再利用できるよう、AI開発の共通ルール、開発手順、依頼テンプレート、コーディング規約、レビュー基準をこのリポジトリで一元管理します。

## 文書一覧

| ファイル | 役割 |
| --- | --- |
| [foundation.md](./foundation.md) | AI開発の基本原則と、人間・ChatGPT・Codexの役割を定義します。 |
| [workflow.md](./workflow.md) | Issueの作成から設計、実装、レビュー、マージ、引き継ぎまでの標準手順を定義します。 |
| [prompts.md](./prompts.md) | Codexへの実装、調査、コードレビュー、バグ修正などの依頼テンプレートをまとめます。 |
| [coding-standards/common.md](./coding-standards/common.md) | 言語共通の実装基準と、言語固有・プロジェクト固有の規約との適用関係を定義します。 |
| [review-checklist.md](./review-checklist.md) | AIが生成・変更したコードをレビューする際に、変更内容とリスクに応じて選ぶ確認観点をまとめます。 |
| [knowledge/](./knowledge/) | 共通ナレッジを技術領域ごとにまとめます。[Gitの事例](./knowledge/git.md) |
| [Pull Requestテンプレート](./.github/pull_request_template.md) | Pull Request本文の記載項目とセルフレビューの観点をそろえます。 |

## 管理と参照

共通ルールはGitHub上の `ai-development-common` を正本とし、当面は `main` ブランチを基準とします。各プロジェクトへ共通ルールの文書を複製して管理しません。固有のルールを記した `project-rules.md` や、AI向けの作業指示を記した `AGENTS.md` などは各プロジェクトで管理します。

共通のPull Requestテンプレートは、利用するリポジトリの `.github/pull_request_template.md` に配置します。プロジェクト固有の調整は利用側で管理します。

- ChatGPTは、利用可能なGitHub連携から共通ルールを取得します。連携を利用できない場合は、人間から共有された文書などを利用できます。
- Codexは、各プロジェクトの `AGENTS.md` が指定するローカルのクローンから共通ルールを取得します。

共通ルールの変更は人間が最終判断します。作業開始時の確認手順や参照できない場合の扱いは、[workflow.md](./workflow.md#271-リポジトリ側のai開発基盤) を参照してください。
