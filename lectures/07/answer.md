# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "u1Mer6lMGuSn8uVmDR4Z3aDfoFcXQeK8n26nw0UkFbU="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3NQ9N8ZR8MEVM`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T06:22:58.072000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:22:59.244000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "你好！很高兴见到你。有什么我可以帮你的吗？无论是问题、建议还是想聊的话题，我都很乐意倾听。你最近怎么样？有什么特别的事情或者感兴趣的话题吗？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 43, "outputTokens": 88, "totalTokens": 131, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:22:59.253000+00:00 REPORT RequestId: ede453af-2041-4755-ac7d-a998ddd2387c    Duration: 3018.95 ms      Billed Duration: 3384 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：Terraform でチャットアプリを AWS にデプロイし、ログインして回答が返ることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026年12月2日 06:22:59（UTC）のログで確認。モデルは Nova Lite（`us.amazon.nova-lite-v1:0`）、入力は 43 トークン、出力は 88 トークン、Lambda の実行時間は 3018.95 ms。
  - 公開範囲：画面は URL を知っていれば開ける。ログインは登録済みのユーザーだけで、画面からの新規登録はできない。ログインせずに API を呼ぶと `401` が返る。
  - 構成
    - S3 に画面ファイルを置き、CloudFront で配信する。
    - Cognito でログインし、API Gateway が質問を Lambda に渡す。
    - Lambda が Bedrock の Nova Lite を呼び出し、ログを CloudWatch Logs に出す。
  - 月額試算：月 20,000 回（100 人 × 1 日 10 回 × 20 日）と仮定した。Nova Lite は 100 万トークンあたり入力 0.06 USD、出力 0.24 USD。今回の実測値を使うと `20,000 × (43 × 0.06 + 88 × 0.24) ÷ 1,000,000 = 0.474 USD/月`。Bedrock の推論分のみで、無料枠の適用前の金額。[AWS の単価資料](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/)
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認、単価の調査、記録の整理に AI を使った。デプロイ、ログイン、チャットの回答、API の `401`、Lambda のログは自分で確認した。
- 気づき・疑問：会話が続くと履歴も入力に含まれるので、1 回あたりの料金は会話の長さで変わる。

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方（実際に戻した場合はその結果）：

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の結果：管理中のリソースが state に残っていないことを確認した。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。`
