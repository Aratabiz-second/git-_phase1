# aws-cost-explorer skill for Claude Code

Claude Code の skill 機能を使って、AWS コスト確認を自動化するスキルです。

「AWSのコストを確認して」と一言入力するだけで、以下が全自動で行われます。

- 今月のサービス別コストを一覧表で出力
- 各サービスの詳細内訳（Usage Type レベル）まで掘り下げ
- コストが発生しているリソースが今も存在するか確認
- 削除すべきリソースがあれば候補として提示・削除実行

---

## スキルの種類

| フォルダ | 内容 |
|---|---|
| `aws-cost-explorer/` | **汎用版**：すべてのサービスをリソース確認の対象にします |
| `aws-cost-explorer-personal/` | **カスタマイズ例**：Route 53・Tax を想定内コストとして除外しています |

基本は **`aws-cost-explorer/`（汎用版）** をお使いください。
ご自身の環境で想定内のサービスがある場合は、`aws-cost-explorer-personal/` を参考に SKILL.md を編集してください。

---

## 必要な環境

| 項目 | 内容 |
|---|---|
| Claude Code | インストール済み |
| AWS CLI | インストール済み・認証設定済み |
| AWS Cost Explorer | 有効化済み（AWSコンソールから初回のみ設定） |

### AWS CLI 認証の設定

```bash
aws configure
# AWS Access Key ID, Secret Access Key, Region, Output format を入力
```

### AWS Cost Explorer の有効化

AWSコンソール → 「コスト管理」→「Cost Explorer」→「Cost Explorerを有効にする」

※ Cost Explorer のAPIリクエストは **1回 $0.01** の課金が発生します。

---

## インストール方法

使用したいスキルのフォルダを `~/.claude/skills/` にコピーするだけです。

```bash
# 汎用版を使う場合
cp -r aws-cost-explorer ~/.claude/skills/

# カスタマイズ例を使う場合
cp -r aws-cost-explorer-personal ~/.claude/skills/
```

---

## 使い方

Claude Code を起動して、以下のように話しかけるだけです。

```
AWSのコストを確認して
```

```
今月のAWS料金を見たい
```

```
どのサービスにいくらかかっているか確認して
```

