# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E29QHW8AULFJZM
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:22:43.006000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:22:47.094000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、何でも聞いてくださいね。楽しい一日を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:22:47.097000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf REPORT RequestId: 68f853e2-b441-4df1-9c0c-333fcfcd4f47   Duration: 6216.09 ms    Billed Duration: 6591 ms        Memory Size: 128 MB     Max Memory Used: 92 MB Init Duration: 373.96 ms
2026-12-07T06:23:01.055000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:23:03.719000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf Bedrock response: （2回目の回答ログ全文）
2026-12-07T06:23:03.721000+00:00 2026/12/07/[$LATEST]6039f97b793047cf92084a5120f84faf REPORT RequestId: 7766a3f5-9650-4093-8fd8-56bd2e539bea   Duration: 2665.52 ms    Billed Duration: 2666 ms        Memory Size: 128 MB     Max Memory Used: 92 MBs

```

- 気づき・疑問：
Terraformを利用することで、複数のAWSサービスから構成されるアプリケーションのインフラをコードで一元的に管理できることを学んだ。また、planによって変更内容を事前に確認し、安全性を確認してからapplyを実行することの重要性を理解した。
CognitoとAPI Gatewayを組み合わせることで、未認証ユーザーのアクセスを制限できることを、curlによる401応答から確認できた。
また、CloudWatch Logsを利用することで、AIモデルのトークン使用量やLambdaの実行時間、メモリ使用量を確認できることが分かった。
疑問として、AIチャットアプリケーションの利用者が増加した場合に、Lambdaのメモリ容量や同時実行数をどのような基準で設定するべきか、さらに調べたいと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
演習で構築したAIチャットアプリケーションについて、ログインと回答生成、公開範囲、AWSリソースの構成を確認した。また、未認証でAPIを呼び出したときの応答、CloudWatch Logsのトークン数とLambdaの実行情報を確認し、Amazon Bedrockの月額推論料金を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### ① 動作
2026年12月7日に、構築したアプリケーションへログインし、Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）を使って質問に対する回答が返ることを確認した。

| 項目 | 1回目 | 2回目 |
|---|---:|---:|
| 実行時刻（日本時間） | 15:22:43 | 15:23:01 |
| 入力トークン数 | 2 | 48 |
| 出力トークン数 | 34 | 512 |
| 合計トークン数 | 36 | 560 |
| Lambda実行時間（ms） | 6216.09 | 2665.52 |
| 課金対象時間（ms） | 6591 | 2666 |
| 割り当てメモリ（MB） | 128 | 128 |
| 最大使用メモリ（MB） | 92 | 92 |

1回目ではLambdaの実行環境の初期化に373.96 msかかっていた。2回目では出力が最大トークン数に達したため、`stopReason`が`max_tokens`となり、回答の生成が終了した。

### ② 公開範囲
- 画面はCloudFrontを経由して公開されており、画面のURLを知っているユーザーはログイン画面へアクセスできる。
- チャットAPIはCognitoの有効な認証トークンを持つユーザーのみ利用できる。
- 一般ユーザーによる自由なサインアップは禁止されており、Terraform設定の`allowed_emails`に指定されたユーザーのみが登録される。
- 認証トークンを付与せずにcurlでAPIへアクセスしたところ、`HTTP/2 401`が返された。

この結果から、ログインしていないユーザーは質問と回答を取得できないことを確認した。未認証アクセスではLambdaやBedrockが呼び出されないため、第三者による無断利用を防ぐ構成になっていると考えられる。

### ③ 構成
演習のSTEP 3で確認したTerraformのplanを基に、アプリケーションの各機能とAWSリソースの対応関係を整理した。

| 役割 | AWSサービス | Terraformリソース |
|---|---|---|
| フロントエンドの保存 | S3 | `aws_s3_bucket.website` |
| HTMLの配置 | S3 | `aws_s3_object.index_html` |
| CSS・JavaScriptの配置 | S3 | `aws_s3_object.frontend` |
| Web画面の配信 | CloudFront | `aws_cloudfront_distribution.website` |
| ユーザー認証 | Cognito | `aws_cognito_user_pool.chatbot` |
| ユーザー登録 | Cognito | `aws_cognito_user.allowed[0]` |
| アプリクライアント | Cognito | `aws_cognito_user_pool_client.chatbot` |
| APIの提供 | API Gateway | `aws_api_gateway_rest_api.chatbot` |
| APIの認証 | API Gateway | `aws_api_gateway_authorizer.cognito` |
| バックエンド処理 | Lambda | `aws_lambda_function.chat` |
| Lambdaの実行権限 | IAM | `aws_iam_role.chat_lambda` |
| Bedrockへのアクセス権限 | IAM | `aws_iam_role_policy.chat_lambda_bedrock` |
| AIモデルの推論 | Bedrock | Lambdaから既存のモデルを呼び出す |
| 実行ログの保存 | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

Terraformのplanでは、合計36個のリソースが新規作成されることを確認した。AWSリソースは片付けの前に削除されることを確認したため、`terraform state list`ではなく、削除前に取得したplanを参照して構成を整理した。

### ④ 月額試算
以下の条件を仮定して、Amazon Bedrockの月額推論料金を試算した。

利用条件：
- 利用者数：100人
- 1人あたりの質問数：10回／日
- 月間利用日数：20日
- 使用モデル：Amazon Nova Lite
- リージョン：`us-east-1`

月間質問数は次の式で求めた。

$$100 \times 10 \times 20 = 20,000回$$

STEP 5で取得した2回分の実行ログから、1回あたりの平均トークン数を算出した。
- 平均入力トークン数：$(2 + 48) / 2 = 25$
- 平均出力トークン数：$(34 + 512) / 2 = 273$

推論単価は、Amazon Nova Liteの標準オンデマンド推論料金として次の値を使用した。
- 入力：0.06 USD / 100万トークン
- 出力：0.24 USD / 100万トークン

月間のトークン数は次のとおりである。
- 月間入力トークン数：$20,000 \times 25 = 500,000$
- 月間出力トークン数：$20,000 \times 273 = 5,460,000$

月間料金は次のとおりである。
- 月間入力料金：$500,000 \times 0.06 / 1,000,000 = 0.03$ USD
- 月間出力料金：$5,460,000 \times 0.24 / 1,000,000 = 1.3104$ USD
- 月額推論料金：$0.03 + 1.3104 = 1.3404$ USD／月

1 USDを150円と仮定すると、月額推論料金は約201円である。なお、これはわずか2回分のログに基づく概算であり、質問の長さ、会話履歴、回答の長さによって実際の料金は変動する。

この試算には、無料利用枠を適用する前のBedrock推論料金のみを含めた。Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金や、AWSアカウントの無料利用枠・クレジットは含めていない。

**参考資料**
- Amazon Bedrock料金ページ：https://aws.amazon.com/bedrock/pricing/
- AWS公式ブログ：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/
- AWS Free Tier：https://aws.amazon.com/free/

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを利用して、TerraformやAWSコマンドの意味、エラーの原因、実行ログの読み取り方、AWSサービスの役割、月額推論料金の計算方法について理解を深めた。また、回答文の整理にも利用した。

一方、Terraformの実行、planの確認、アプリケーションへのログイン、AIへの質問、認証なしでのcurlによる401応答の確認、CloudWatch Logsからの実行ログ取得については、自分で実行して結果を確認した。月額試算については、実際に取得したログのトークン数を使用し、AIの支援を受けて計算した。

- 気づき・疑問：
生成AIアプリケーションの運用では、AIモデルの性能だけでなく、Cognitoによる認証、ログを利用した実行状況の監視、利用料金の管理も重要であることを学んだ。

今回の月額試算では、入力料金より出力料金が大きな割合を占めた。そのため、回答の最大トークン数を適切に制限すればコスト削減に有効であると考えた。一方、今回の2回目の実行では出力が最大トークン数に達したため回答が`stopReason: max_tokens`で終了しており、回答品質と利用料金のバランスをどのように設計すればよいか疑問に感じた。

また、Terraformのstateを適切に管理することや、必要なログを取得してからリソースを削除することの重要性についても学んだ。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：simplechat-tfstate-<ACCOUNT_ID>-us-east-1
