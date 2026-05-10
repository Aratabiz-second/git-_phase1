# aws-cost-explorer skill for Claude Code

Claude Code の skill 機能を使って、AWS コスト確認を自動化するスキルです。

「AWSのコストを確認して」と一言入力するだけで、以下が全自動で行われます。

- 今月のサービス別コストを一覧表で出力
- 各サービスの詳細内訳（Usage Type レベル）まで掘り下げ
- コストが発生しているリソースが今も存在するか確認
- 削除すべきリソースがあれば候補として提示・削除実行

---

## 公開しているスキル

| フォルダ | 内容 |
|---|---|
| `aws-cost-explorer/` | AWSコスト確認用の汎用版スキルです。すべてのサービスをリソース確認の対象にします |

このリポジトリでは、配布用の汎用版のみを公開しています。
ご自身の環境で想定内のサービスがある場合は、`aws-cost-explorer/SKILL.md` をコピーして個別にカスタマイズしてください。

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

スキルのフォルダを `~/.claude/skills/` にコピーするだけです。

```bash
cp -r aws-cost-explorer ~/.claude/skills/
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
