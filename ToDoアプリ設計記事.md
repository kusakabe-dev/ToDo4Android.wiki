# 必要な要件

- タスク一覧が表示されること
- タスクを文字列で入力できること
- タスクの登録ができること
- 最低2画面用意し、画面遷移ができること

# 開発方針

- Todoアプリとして最低限の要件を満たすことを優先するが、  
  可能な限りUXも考慮して実装する
- MVP + Databindingアーキテクチャで実装する
  - 現職で使っていて慣れている為

## 画面構成

以下の画面で構成。

```
- タスク機能画面(TaskActivity)
  - タスク一覧画面（TaskFragment）
    - タスクの一覧表示・ステータスの更新・削除を担う
  - タスク登録画面（AddTaskFragment）
    - タスクの登録を担う
  - タスク編集画面（EditTaskFragment）
    - タスク名の変更・タスクデータを単体取得を担う
- ネットワークエラー画面（NetworkErrorActivity）
  - ネットワークエラー画面（NetworkErrorFragment）
    - 端末の通信が切断させたときに表示される。
```

- 大機能ごとにActivityを用意して、その上でFragmentを遷移させることで画面遷移を実現。

## WebAPI

- Lambda + DynamoDB + APIGateway を使用
- インタフェース仕様は下記を参照
  - https://documenter.getpostman.com/view/5334715/RWaPtRRi