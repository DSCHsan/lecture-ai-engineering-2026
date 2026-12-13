# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`：E26ET00U55VK59
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T16:40:43.412000+00:00 2026/12/13/[$LATEST]16cd5f8240a14fad9da8f35fe880b1ef Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:40:45.705000+00:00 2026/12/13/[$LATEST]16cd5f8240a14fad9da8f35fe880b1ef Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングとは、インターネットを通じてコンピューターのリソース（計算能力、ストレージ、アプリケーションなど）を利用する技術やサービスのことです。以下が主な特徴です：\n\n1. **オンデマンドの利用**：必要な時に必要なリソースを利用できる。\n2. **柔軟性**：リソースのサイズを容易に調整可能。\n3. **コスト削減**：ハードウェアやソフトウェアの購入費用が低減。\n4. **スケーラビリティ**：企業の成長に合わせて容易にリソースを拡張・縮小。\n\nクラウドコンピューティングは、主に以下の3つのサービスモデルで提供されます：\n\n1. **IaaS（Infrastructure as a Service）**：仮想マシン、ストレージ、ネットワークなどの基盤を提供。\n2. **PaaS（Platform as a Service）**：アプリケーション開発のためのプラットフォームを提供。\n3. **SaaS（Software as a Service）**：アプリケーションソフトウェアをインターネット上で利用できるようにする。\n\nクラウドコンピューティングは、個人や企業がIT資源を効率的に活用し、柔軟に対応できるようにする重要な技術です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 20, "outputTokens": 259, "totalTokens": 279, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:40:45.708000+00:00 2026/12/13/[$LATEST]16cd5f8240a14fad9da8f35fe880b1ef REPORT RequestId: 76d95336-43ae-46dd-bd3a-e34bcb925869	Duration: 4283.36 ms	Billed Duration: 4629 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 345.15 ms
```

- 気づき・疑問：Terraformによる変更計画の事前確認を通じて、意図しないリソースの変更・削除を防止できることを理解した。また、認証後には正常に回答が生成され、未認証のAPIアクセスには401が返ることを実際に確認した。さらに、Lambdaの実行ログから入出力トークン数、実行時間及びメモリ使用量を把握できることを確認した。AIを活用した開発においても、権限制御、変更内容の事前検証、運用時の監視を組み合わせることが、ガバナンス及び安全性の確保に重要であると考えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWSの専用アカウントにSSO認証で接続し、Amazon BedrockのNova Liteを利用したチャットアプリをTerraformでデプロイした。変更計画及びIAMの権限を確認した上で36件のリソースを作成し、利用者認証、回答生成、未認証アクセスの制限及びLambdaの実行ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026年12月14日01:40頃（日本時間）、Amazon Nova Lite（us.amazon.nova-lite-v1:0）による回答生成を確認した。入力20トークン、出力259トークン、合計279トークンであった。Lambdaの実行時間は4,283.36 ms、課金対象時間は4,629 ms、割当メモリ128 MBに対して最大使用量は90 MBであった。
  - 公開範囲：CloudFrontのURLからログイン画面にアクセスできるが、チャット機能の利用にはCognitoによる認証が必要である。利用者はallowed_emailsに指定した本人のみに限定し、一般利用者によるサインアップはできない構成とした。未認証のAPIアクセスに対してHTTP/2 401が返ることを実際に確認した。
  - 構成：CloudFront（画面配信）、S3（画面ファイル保存）、Cognito（利用者認証）、API Gateway（API受付・認証確認）、Lambda（アプリケーション処理）、Bedrock（LLMによる回答生成）、IAM（権限管理）、CloudWatch Logs（実行ログ記録）から構成される。terraform state listにより、作成されたリソースを確認した。
  - 月額試算：利用者100人、1人1日10回、月20日間の利用を仮定し、月間質問数を20,000回とした。実測値である入力20トークン、出力259トークンを用い、Amazon Nova Liteの100万トークン当たりの入力単価0.06 USD、出力単価0.24 USDで計算した。20,000×（20×0.06＋259×0.24）÷1,000,000＝1.2672 USD/月（約1.27 USD/月）となった。無料利用枠適用前の推論費用であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs等の利用料金は別途発生する。また、会話履歴の増加等によるトークン数の変動は考慮していない。
  - 料金参照先：https://aws.amazon.com/bedrock/pricing/
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いて、演習手順の整理、GitHubの同期方法、Terraformの変更計画及び権限の確認、ログの読み取り、月額費用の試算、記録文章の整理を行った。コマンドの実行、AWSへの認証、設定ファイルの編集、デプロイ、チャットの動作確認、未認証アクセスの検証及びログの取得は自分で行い、各実行結果を確認した。
- 気づき・疑問：実測したトークン数に基づく月額試算から、今回の利用条件では入力よりも出力トークンに係る費用の割合が大きいことを確認した。AIアプリケーションの社会実装に際しては、性能や利便性のみならず、利用量に応じた費用管理、最小権限の原則、認証、変更管理及び継続的な監視を一体的に設計することが重要であると考えた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- AWSマネジメントコンソールで残存確認を実施した。S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの全6サービスについて、今回作成したリソースが残っていないことを確認した。