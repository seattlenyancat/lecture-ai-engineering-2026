# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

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
- STEP 4 の `cloudfront_distribution_id`：E18U5SRALT6455
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：
  Terraformを利用することで、複数のAWSサービスから構成されるアプリケーションを一括で構築できることを理解した。また、未認証のAPIリクエストに対して401が返されることから、アプリケーションの公開とアクセス制御が両立できることを確認した。Bedrockへの直接接続時にはThrottlingExceptionが発生したが、デプロイ後のアプリケーションでは正常に回答を取得でき、代替の接続先を用意する設計の重要性を感じた。

## 宿題

- どこまで進んだか：実装
- やったこと：
  Terraformを用いてAWS上にチャットアプリケーションをデプロイし、認証機能、LLMの応答、Lambdaの実行ログを確認した。また、実測したトークン数から月額推論費用を試算した。

- 基礎の記録：

  【動作】
  使用モデルはAmazon Nova Lite（us.amazon.nova-lite-v1:0）であり、
  入力14トークン、出力70トークン、合計84トークンであった。
  Lambdaの実行時間は5045.30ms、課金対象時間は5391ms、
  最大メモリ使用量は128MB中92MBであった。

  【公開範囲】
  CloudFrontを通じてログイン画面には外部からアクセスできるが、
  チャット機能の利用にはCognitoによる認証が必要である。
  allowed_emailsに登録された利用者のみがログイン可能であり、
  一般利用者による新規登録は無効化されている。
  未認証状態でAPIを呼び出したところ、HTTP/2 401が返された。

  【構成】
  - Amazon CloudFront：フロントエンドの配信
  - Amazon S3：静的ファイルおよびTerraform stateの保存
  - Amazon Cognito：利用者の認証・管理
  - Amazon API Gateway：APIの受付および認証の検証
  - AWS Lambda：チャット処理とBedrockの呼び出し
  - Amazon Bedrock：LLMによる回答生成
  - Amazon CloudWatch Logs：実行ログの記録・確認

  【月額試算】
  利用者100人が1日10回、月20日利用すると仮定した。
  月間質問数：100 × 10 × 20 = 20,000回
  1回あたりの入力トークン数：14
  1回あたりの出力トークン数：70
  入力単価：0.06 USD / 100万トークン
  出力単価：0.24 USD / 100万トークン

  月額推論費用
  = 20,000 × (14 × 0.06 + 70 × 0.24) / 1,000,000
  = 0.3528 USD

  無料利用枠適用前の推論費用のみを対象とし、
  LambdaやAPI Gatewayなどの利用料金は含めていない。

  参考：https://aws.amazon.com/bedrock/pricing/

- AIツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用してエラーが起きた際の解釈、
  AWSの構成整理、および文章の整理を行った。
  自分でTerraformの実行、デプロイ、ログイン、
  チャットの動作確認、未認証APIの呼び出し、
  Lambdaのログ取得、月額費用の計算を行った。

- 気づき・疑問：
  今回の試算では推論費用が非常に低くなったが、
  単一の短い質問から得られたトークン数を用いているため、
  実際の利用状況を十分に反映しているとは限らない。
  特に会話履歴が蓄積されると入力トークン数が増加するため、
  実運用では複数の利用パターンからトークン数の分布を把握し、
  より現実的な費用予測を行う必要があると考えた。

### 実装 の記録

- 変更したところと理由：
  simplechat/lambda/index.py の request_payload に
  システムプロンプトを追加した。
  変更前は100文字以内という指示に対して127文字の回答が
  生成されたため、システムプロンプトによって文字数制約の
  遵守が改善されるか検証した。
  比較条件を揃えるため、モデルやtemperature、maxTokensは
  変更しなかった。

- plan の差分（最後の行と、変わるリソース）：
  Plan: 0 to add, 1 to change, 0 to destroy.
  aws_lambda_function.chat が update in-place となり、
  source_code_hash が変更された。
  リソースの新規作成や削除は発生しなかった。

- 変更の前後の結果（同じ質問での違い）：

  質問：Terraformとは何ですか？100文字以内で説明してください。

  変更前：
  回答文字数：127文字
  入力トークン：14
  出力トークン：70
  合計トークン：84
  実行時間：5045.30ms

  変更後：
  回答文字数：122文字
  入力トークン：70
  出力トークン：65
  合計トークン：135
  実行時間：4490.42ms

  システムプロンプトの追加後、回答は5文字短くなったが、
  100文字以内という制約は満たされなかった。
  また、入力トークン数が増加したことで、
  同一の利用頻度を仮定した場合の月額推論費用は
  約12.2%増加する計算となった。

  今回は各条件で1回ずつの試行であるため、
  変更による効果を断定することはできない。
  より正確な評価には複数回の試行を行い、
  文字数制約の達成率や平均推論費用を比較する必要がある。
  また、厳密な文字数制約が求められる場合には、
  アプリケーション側で文字数を検証し、
  必要に応じて再生成する仕組みも有効だと考えた。

- 戻し方と、戻した結果：
  git diffで変更箇所を確認した後、git restoreを使用して
  index.pyを変更前の状態に戻した。
  その後、terraform planで変更計画を確認し、
  terraform applyによって再デプロイを実施した。
  追加したシステムプロンプトを削除し、
  当初のLambdaの構成に戻した。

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
- state 用のバケットの削除：バケット `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除しました。
