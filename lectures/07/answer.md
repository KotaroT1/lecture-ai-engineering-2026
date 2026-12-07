# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy. 
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：aws_lambda_function.chat will be created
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EPJ6CC9I8OXVZ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンソースの言語モデルに基づいたAIアシスタントです。具体的なモデル名は公開されていませんが、多くの一般的な自然言語処理タスクに対応できるよう訓練されています。例えば、質問に答えたり、テキストの生成を行ったり、翻訳や要約などの支援を提供したりすることができます。何か質問やお手伝いが必要であれば、どうぞお申し付けください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 95, "totalTokens": 104, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

```text

```

- 気づき・疑問：Terraform の plan で適用前に作成・変更されるリソースを確認でき、実際に 36 個のリソースが作られることを把握できた。ログイン前のリクエストは API Gateway の Cognito 認証で 401 となり、認証がアプリ本体の Lambda より前に行われる点も確認できた。plan にはアカウント ID やメールアドレスなどが含まれるため、共有時のマスキングが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：既存のデプロイを使って、AWS アカウントの設定と Terraform state、公開画面、未認証 API、CloudWatch Logs を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 06:08 UTC のログで `Using model: us.amazon.nova-lite-v1:0`、入力 9 トークン・出力 95 トークン、Lambda 実行時間 3074.13 ms（請求対象 3434 ms、最大メモリ 90 MB）を確認。CloudFront の画面は HTTP 200、ログインなしの `POST /chat` は HTTP 401。
  - 公開範囲：画面は CloudFront から HTTPS で公開される。S3 の画面バケット自体は非公開で、CloudFront からのみ読み取り可能。API は到達可能だが、`POST /chat` は Cognito 認証が必要。登録済み（`allowed_emails`）の利用者だけが招待でログインでき、自己サインアップは無効。ログイン前はチャット API を使えない。URL・アカウント ID・メールアドレスは記載しない。
  - 構成：CloudFront（画面配信）→ 非公開 S3（画面ファイル）。Cognito（利用者認証）→ API Gateway REST API（`POST /chat` の Cognito authorizer）→ Lambda `simplechat-chat` → Amazon Bedrock `us.amazon.nova-lite-v1:0`。Lambda のログは CloudWatch Logs に保存。Terraform state は別の S3 バケットに保存。Terraform state list と設定でこれらのリソースを確認した。
  - 月額試算：例として 100 人 × 1 日 10 回 × 20 日 = 20,000 質問/月とする。ログの 1 質問（入力 9・出力 95 トークン）を代表値と仮定し、Amazon Nova Lite の単価を入力 $0.06/100 万トークン、出力 $0.24/100 万トークンとして計算すると、20,000 × (9 × $0.06 + 95 × $0.24) ÷ 1,000,000 = **約 $0.47/月**。これは短い質問 1 件のログを使った推論料金だけの概算で、会話履歴による入力増加や Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含まない。単価は [Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。
- AI ツールを使った箇所と、自分で確かめた範囲：AI で構成と料金試算を整理した。AWS SSO でログイン後、設定済みアカウントとの一致、Terraform state list、画面の HTTP 200、未認証 API の HTTP 401、CloudWatch Logs のモデル・トークン数・実行時間を確認した。認証情報や URL は記録していない。
- 気づき・疑問：画面自体は誰でも開ける一方、チャット API は Cognito 認証で保護され、画面の配信と API 利用の公開範囲が分かれていることが分かった。推論料金の試算は短い質問1件のログをもとにしているため、会話履歴が長くなった場合や実際の利用量ではどの程度増えるかも確認したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.（事前確認した destroy plan を適用）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット `<STATE_BUCKET>` を削除しました（Versions 9 件、DeleteMarkers 4 件を削除）。生成された `backend.hcl` も削除済み。
