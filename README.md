# Git & GitHub Workflow Practice (`intro_git`)

バージョン管理システム（VCS）の基本概念の理解と、Gitを用いたローカル環境での履歴管理からGitHubリモートリポジトリへの公開・同期までの基本ワークフローを習得するための実践リポジトリです。

## 1. 学習の目的
これまでインフラ設計・構築・運用の業務においてはバージョン管理システム（GitやTFS等）を直接扱う機会がなく、設計書や設定情報の管理が中心でした。  
今後、クラウド（AWS）やコンテナ、IaC（Infrastructure as Code）といったモダンなインフラ技術を習得・アウトプットしていくための基礎として、コマンドライン（CLI）ベースでのGit/GitHubの基本操作をゼロから検証しました。

## 2. 習得・実践した内容

### 環境構築・初期設定
* ローカル端末（Windows Git Bash / Linux）へのGit環境構築
* `git config --global` を用いた作成者情報（`user.name` / `user.email`）の登録
* GitHubアカウントおよびリモートリポジトリの作成

### 基本ワークフローの実践
* **リポジトリ初期化・複製:** `git init` / `git clone`
* **差分・状態確認:** `git status` / `git diff` による作業ツリーとステージング領域の把握
* **ローカル履歴の保存:** `git add` → `git commit` によるスナップショットの記録
* **リモート連携・公開:**
  * `git remote add origin` によるリモートリポジトリの紐づけ
  * `git branch -M main` によるデフォルトブランチの統一
  * `git push -u origin main` による上流ブランチ設定およびリモートへの反映

## 3. 今後の拡張予定
* 今後のAWS・Docker・Terraform検証リポジトリにおける構成管理・学習記録への適用
