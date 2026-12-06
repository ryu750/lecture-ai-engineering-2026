# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
```

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

  初回のapply中にCodespacesの画面表示に不具合が生じたため、
  最終行を取得できなかった。しかし、terraform state listによって
  36個の管理対象リソースが存在することを確認した。
  さらにapplyを再実行した結果、以下の出力が得られ、
  実際のインフラ構成とTerraformの設定が一致することを確認した。

  No changes. Your infrastructure matches the configuration.

- STEP 4 の `cloudfront_distribution_id`：
  E3IDXF477Y47BJ

- STEP 5 のログイン前の API の結果（`curl` の1行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順7のコマンドで表示された行）：

```text
2026-12-06T14:45:26.324000+00:00 2026/12/06/[$LATEST]1c9d8304788e40998e12564fcba17d4a Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:45:27.066000+00:00 2026/12/06/[$LATEST]1c9d8304788e40998e12564fcba17d4a Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 50, "totalTokens": 51, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:45:27.086000+00:00 2026/12/06/[$LATEST]1c9d8304788e40998e12564fcba17d4a REPORT RequestId: 3f4df9bb-4caa-4f32-85cf-9a1393132f0c        Duration: 2480.28 ms    Billed Duration: 2815 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 334.67 ms
```

- 気づき・疑問：

  今回の演習を通じて、Terraformを用いることで複数のAWSサービスを
  一括して構築し、管理できることを学んだ。
  特に、planによって実行前に変更内容を確認できる点が、
  意図しないリソースの変更や削除を防止する上で有用だと感じた。

  また、Codespacesの画面表示に不具合が発生したが、
  AWS上のリソースとTerraformの状態管理は維持されていた。
  開発環境とデプロイ先が独立していることや、
  状態管理を外部に置くことの重要性を実際に理解できた。


## 宿題

- どこまで進んだか：基礎

- やったこと：

  AWS上にAmazon Bedrockを利用したチャットボットを構築した。
  Terraformによって36個の管理対象リソースを構築し、
  デプロイ後にチャットボットの動作、認証機能、
  Lambdaの実行ログ及びトークン使用量を確認した。
  さらに、取得した実測値をもとに月額利用料金の試算を行った。

- 基礎の記録：

  ### 1. 動作確認

  | 項目 | 結果 |
  | --- | --- |
  | 動作確認日時（日本時間） | 2026年12月6日 23時45分 |
  | 使用モデル | us.amazon.nova-lite-v1:0 |
  | 入力内容 | Hello |
  | 入力トークン数 | 1 |
  | 出力トークン数 | 50 |
  | 合計トークン数 | 51 |
  | Lambda実行時間 | 2480.28 ms |
  | 初期化時間 | 334.67 ms |
  | 課金対象実行時間 | 2815 ms |
  | 割当メモリ | 128 MB |
  | 最大メモリ使用量 | 90 MB |

  チャットボットにHelloと入力した結果、正常に応答が返された。
  また、CloudWatch Logsからトークン使用量及びLambdaの実行時間を
  確認することができた。

  ### 2. 公開範囲

  CloudFrontを通じてWeb画面にアクセスできる構成となっている。
  ただし、Cognitoによる認証が必要であり、
  terraform.tfvarsで事前に指定したメールアドレスの
  ユーザーのみがログインできる。

  また、Cognitoの設定では管理者によるユーザー作成のみを
  許可しているため、第三者による自由なサインアップはできない。

  認証情報を付与せずにAPIへPOSTリクエストを送信した結果、
  HTTP/2 401が返された。
  したがって、未認証のユーザーによるAPIの利用が
  制限されていることを確認した。

  ### 3. システム構成

  terraform state listによって各リソースの存在を確認した。

  | AWSサービス・ツール | 役割 |
  | --- | --- |
  | Amazon S3 | フロントエンドのファイル保存 |
  | Amazon CloudFront | Webコンテンツの配信 |
  | Amazon Cognito | ユーザー認証・アクセス制限 |
  | Amazon API Gateway | APIリクエストの受付及び認証 |
  | AWS Lambda | リクエスト処理及びBedrockの呼び出し |
  | Amazon Bedrock | 生成AIによる応答の生成 |
  | AWS IAM | 各サービスの実行権限の管理 |
  | Amazon CloudWatch Logs | 実行ログの記録・確認 |
  | Terraform | インフラの構築及び状態管理 |

  Web画面はS3に保存され、CloudFrontを通じて配信される。
  ユーザー認証はCognitoが担当し、認証されたリクエストは
  API Gatewayを経由してLambdaへ送信される。
  LambdaがBedrockを呼び出すことで応答を生成し、
  実行結果はCloudWatch Logsに記録される。

  ### 4. 月額利用料金の試算

  利用条件を以下のように仮定する。

  - 利用者数：100人
  - 1人当たりの利用回数：10回/日
  - 月間稼働日数：20日
  - 1回当たりの入力トークン数：1
  - 1回当たりの出力トークン数：50
  - 入力単価：0.06 USD / 100万トークン
  - 出力単価：0.24 USD / 100万トークン

  月間リクエスト数：

      100 × 10 × 20 = 20,000 回/月

  月間入力トークン数：

      20,000 × 1 = 20,000 トークン

  月間出力トークン数：

      20,000 × 50 = 1,000,000 トークン

  月間入力料金：

      20,000 / 1,000,000 × 0.06
      = 0.0012 USD

  月間出力料金：

      1,000,000 / 1,000,000 × 0.24
      = 0.24 USD

  したがって、月間のBedrock利用料金は、

      0.0012 + 0.24 = 0.2412 USD/月

  と試算される。

  ただし、今回はHelloという短い入力に基づく試算であり、
  実際には質問の長さや会話履歴、応答の長さによって
  トークン使用量は変化する。
  また、Lambda、API Gateway、S3、CloudFront等の
  利用料金はこの試算には含まれていない。

- AI ツールを使った箇所と、自分で確かめた範囲：

  AIツールは、不明点の解消、環境不具合への対処方法の
  検討及び提出文章の整理を目的とした補助として利用した。
  AWSの環境構築、Terraformの設定、コマンドの実行、
  デプロイ、動作検証、認証機能の確認及び実行ログの取得は、
  全て自身で実施した。

- 気づき・疑問：

  今回の課題では、生成AIを利用したアプリケーションの運用には、
  AIモデルそのものだけでなく、認証、通信、実行権限、
  ログ管理といった複数の機能が必要であることを学んだ。

  また、実行ログからトークン使用量を取得することで、
  利用規模を仮定した運用費用の試算が可能になることを確認した。

  今後、利用者数や会話履歴が増加した場合、
  トークン使用量及び応答時間がどのように変化するのか、
  また、それらの変化を考慮してどのようにシステム構成を
  最適化すべきかという点に関心を持った。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。