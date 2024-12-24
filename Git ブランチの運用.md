# Git ブランチの運用

[Git-Flow](https://nvie.com/posts/a-successful-git-branching-model/)を参考に、今回のプロジェクトに運用しやすい形にしています。

## 基本ブランチ

これらのブランチはリポジトリにおいて削除されることのない、永続ブランチです。基本直接の変更 (push) は禁止されており、プルリクエストによるマージのみを受け付けます。

### main

-   開発の主軸となるブランチ。
-   常に最新の状態としておく。
-   `feature/*`、`fix/*`ブランチの変更を統合

### released

-   リリース後の安定版のソースを管理するブランチ
-   `release/*`もしくは`hotfix/*`ブランチからのマージ時にタグを発行
-   タグ発行後、`main`ブランチへマージ

## 作業用ブランチ

機能開発やバグ修正のために一時的に発行するブランチです。

### 基本ルール

-   ブランチ名の形式
    -   ISSUE がある場合: `<branch type>/#<issue番号>/<名前>`
        -   例 1: `feature/#123/timer-module`
        -   例 2: `fix/#321/timer-accuracy`
    -   Issue がない場合（ごく小規模な作業）: `<branch type>/YYYYMMDD/<機能名>`
        -   例 1: `docs/20240101/fix-readme-typo`
        -   例 2: `hotfix/20240302/security-check`
-   基本的に`main`ブランチから分岐し、`main`ブランチにマージ。

**NOTE: `release/*`ブランチはこのルールに従わないため注意**

### feature

-   機能追加ブランチ。

### fix

-   開発中の不具合などの修正用のブランチ

### refactor

-   公開される機能に影響しない、内部的な修正

### docs

-   ドキュメントの追加・更新を行うブランチ

### release

-   リリース準備用のブランチ
-   **ブランチ名の形式:`release/<バージョン>`**
    -   例: `release/1.2` (ただし、パッチバージョンは含まない)
-   `main`から分岐し、`released`にマージ
-   リリース関連の軽微な修正のみ実施
-   バージョン番号の更新
    -   新機能追加: マイナーバージョン更新（1.1 → 1.2）
    -   破壊的変更: メジャーバージョン更新（1.1 → 2.0）

### hotfix

-   緊急バグ修正用のブランチ
-   **`released`から分岐し、`released`にマージ**
-   修正後、パッチバージョンを更新（1.1.0 → 1.1.1）

### ブランチの流れ

```mermaid
gitGraph
    commit
    branch released order: 2
    checkout main
    commit
    branch "feature/#123/time-module" order: 4
    commit
    commit
    checkout main
    merge "feature/#123/time-module"
    commit
    branch "fix/20230121/set-limit" order: 3
    commit
    checkout main
    merge "fix/20230121/set-limit"
    commit
    branch "release/1.0" order: 2
    checkout "release/1.0"
    commit
    checkout released
    merge "release/1.0" tag: "1.0.0"
    checkout main
    merge released
    checkout released
    branch "hotfix/20230302/value-error" order: 1
    commit
    checkout released
    merge "hotfix/20230302/value-error" tag: "1.0.1"
    checkout main
    merge released
```
