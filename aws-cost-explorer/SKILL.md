---
name: aws-cost-explorer
description: AWSアカウントの月額コストをサービス別に取得し、さらに各サービスの詳細内訳（Usage Type別）まで掘り下げて表形式で出力するスキル。「AWSのコストを確認して」「今月のAWS料金を見たい」「どのサービスにいくらかかっているか確認して」「EC2の詳細コストを見せて」「AWSの請求内訳を調べて」といった発言があれば必ずこのスキルを使う。AWSコストの確認・分析・記録が必要な場面では積極的に使用すること。
---

# AWS Cost Explorer スキル

AWSアカウントで発生している全サービスのコストを漏れなく取得し、詳細内訳まで掘り下げて表形式で出力する。
さらにコストが発生しているリソースが今も存在するか確認し、削除候補があればユーザーに提示する。

---

## 実行フロー

### STEP 0：認証確認

```bash
aws sts get-caller-identity
```

失敗した場合は以下を案内してスキルを終了する：

```
AWS CLIの認証が設定されていません。
ターミナルで以下を実行してください：
  aws configure
（アクセスキーID・シークレットアクセスキー・リージョン・出力形式を入力）
```

---

### STEP 1：対象期間を決める

ユーザーが期間を指定していない場合は「今月（月初〜今日）」をデフォルトで使用し、確認なしで実行に進む。

```bash
START=$(date +%Y-%m-01)
END=$(date +%Y-%m-%d)
```

---

### STEP 2：サービス別コストを取得（全件）

```bash
aws ce get-cost-and-usage \
  --time-period Start=${START},End=${END} \
  --granularity MONTHLY \
  --metrics "UnblendedCost" "UsageQuantity" \
  --group-by Type=DIMENSION,Key=SERVICE \
  --output json
```

取得結果から **コストが $0.00 のサービスを除外**し、金額の降順で並べる。

---

### STEP 3：サービス別コスト一覧を表形式で出力

```
## AWSコスト一覧（YYYY-MM）

| # | サービス名 | コスト (USD) | 割合 |
|---|-----------|------------|------|
| 1 | Amazon Route 53 | $X.XX | XX% |
| 2 | EC2 - Other | $X.XX | XX% |
| ... | ... | ... | ... |
| - | **合計** | **$X.XX** | 100% |
```

---

### STEP 4：各サービスをUsage Type別に掘り下げ

コストが発生している全サービスに対して、Usage Type（使用種別）レベルで詳細を取得する。

```bash
aws ce get-cost-and-usage \
  --time-period Start=${START},End=${END} \
  --granularity MONTHLY \
  --metrics "UnblendedCost" "UsageQuantity" \
  --group-by Type=DIMENSION,Key=SERVICE \
             Type=DIMENSION,Key=USAGE_TYPE \
  --filter '{"Dimensions": {"Key": "SERVICE", "Values": ["<サービス名>"]}}' \
  --output json
```

**コストが $0.00 の行は省略**し、サービスごとにセクションを分けて表示する。

---

### STEP 5：リソース存在確認（動的実行）

STEP 4で判明した「コストが発生しているサービス」に対して、下記の対応表に従い確認コマンドを実行する。
コストが発生していないサービスはスキップし、発生しているサービスのみコマンドを実行する。

**サービスと確認コマンドの対応表：**

| 対象サービス | 実行する確認コマンド |
|---|---|
| EC2 - Other | `aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[*].{ID:SnapshotId,Size:VolumeSize,State:State}' --output table` |
| Amazon S3 | `aws s3 ls` |
| AWS Secrets Manager | `aws secretsmanager list-secrets --query 'SecretList[*].{Name:Name,ARN:ARN}' --output table` |
| Amazon VPC | `aws ec2 describe-nat-gateways --query 'NatGateways[*].{ID:NatGatewayId,State:State}' --output table` |
| その他サービス | サービス名をもとに適切な describe / list コマンドを判断して実行する |

確認結果を「存在する／存在しない」で整理して表示する。

> **カスタマイズ：** Amazon Route 53（ホストゾーン維持費）や Tax（消費税）など、ご自身の環境で想定内のコストがある場合は、このステップでそのサービスをスキップするよう SKILL.md を編集してください。

---

### STEP 6：削除候補の提示とユーザー確認

STEP 5で「存在する」と判明したリソースについて、削除コマンドを提示してユーザーに確認を取る。

出力形式：

```
## 削除候補リソース

以下のリソースが現在も存在しており、コストが発生しています。
削除してよいか確認してください。

### EBSスナップショット
| Snapshot ID | サイズ | 状態 |
|---|---|---|
| snap-xxxxxxxxx | 8 GB | completed |

削除コマンド：
  aws ec2 delete-snapshot --snapshot-id snap-xxxxxxxxx

→ 削除してよろしいですか？（「はい」と回答があれば実行します）
```

**ユーザーから「はい」「削除して」などの明示的な確認が取れた場合のみ削除コマンドを実行する。**
確認が取れるまでは絶対に削除しない。

---

### STEP 7：結果をMarkdownファイルに保存

保存先：リポジトリルート配下の `AWS/AWSにかかったコスト/` フォルダ（存在しない場合は作成する）

ファイル名：`aws-cost-YYYY-MM.md`

ファイル構成：
1. サマリー（サービス別一覧表）
2. 各サービスの詳細内訳
3. リソース存在確認の結果
4. 削除した場合はその記録

---

## 注意事項

- Cost Explorerは **有効化されていない場合は使えない**（AWSコンソールから有効化が必要）
- Cost Explorerのリクエスト自体にも課金が発生する（1リクエスト $0.01）
- 削除は **ユーザーの明示的な確認後のみ** 実行する。絶対に勝手に削除しない。
