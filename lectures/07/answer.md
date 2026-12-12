# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  + website_bucket_name        = (known after apply)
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-67f0b1f75df377e30b2e08cc95"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E2VF0PVY0QCD0N"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T11:06:30.894000+00:00 2026/12/01/[$LATEST]05b046d5c7b44d399ba9eda5ed4afbfa Using model: us.amazon.nova-lite-v1:0
2026-12-01T11:06:32.896000+00:00 2026/12/01/[$LATEST]05b046d5c7b44d399ba9eda5ed4afbfa Bedrock response: {"output": {"message": {"content": [{"text": "もちろん、LLM（Large Language Model）に関連する質問やトピックについて、喜んでお手伝いします。具体的にどのような情報をお探しですか？\n\n例えば、以下のようなテーマについてお話しすることができます：\n\n1. **LLMの基礎知識**\n   - LLMとは何か？\n   - LLMの構造やアルゴリズムはどうなっているか？\n   - 代表的なLLMモデル（例：BERT、GPT系など）\n\n2. **応用事例**\n   - 自然言語処理におけるLLMの応用\n   - 翻訳、要約、テキスト生成など\n   - 医療、金融、教育などの分野での応用\n\n3. **技術的な詳細**\n   - トレーニングデータとデータセット\n   - ハイパーパラメータとチューニング\n   - モデルの評価とベンチマーキング\n\n4. **倫理と課題**\n   - バイアスとフェアネス\n   - プライバシーとセキュリティ\n   - LLMの社会的影響\n\n5. **実践的なガイド**\n   - LLMのAPIの使い方\n   - 開発環境のセットアップ\n   - モデルのカスタマイズと微調整\n\n具体的に知りたい点や質問があれば教えてください。それに基づいて詳細な回答を提供します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 300, "totalTokens": 304, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T11:06:32.914000+00:00 2026/12/01/[$LATEST]05b046d5c7b44d399ba9eda5ed4afbfa REPORT RequestId: 960ed6a6-be3b-4ebd-8472-ec5009b3f4c6    Duration: 4067.03 ms    Billed Duration: 4459 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 391.05 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

```text
・動作
時刻
2026-12-01T11:19:54.682Z
使ったモデル
Using model: us.amazon.nova-lite-v1:0
トークン数
    "usage": {
        "inputTokens": 311,
        "outputTokens": 512,
        "totalTokens": 823,
        "cacheReadInputTokenCount": 0,
        "cacheWriteInputTokenCount": 0
    }
実行時間
REPORT RequestId: 6c95aed0-db70-46c5-8119-0a2b17e2546f	Duration: 5459.97 ms	Billed Duration: 5870 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 409.45 ms	

・公開範囲
画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか
awsのコンソールはaws ssoによるssoで認証
アプリの画面はアプリの認証(今回はcognitoのユーザ認証)
ログインしないとawsコンソール、アプリの両方ともにアクセスできない

・構成
cloudfront CDN
s3 静的webページ
lambda 動的webアプリ
api gateway lambdaのフロントエンド
cognito アプリの認証

・月額試算

月額試算は、利用量を仮定して積み上げます。

- 1 か月の質問数の仮定
利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回

- 1 回あたりの入力・出力のトークン数を、STEP 5 のログの usage で確かめます
"maxTokens": 512 の設定より
input
512
output
512

使ったモデル（terraform output model_id）の入力・出力の単価を、Amazon Bedrock の料金ページ で調べます
https://aws.amazon.com/jp/bedrock/pricing/ によると
us.amazon.nova-lite-v1:0 は
1M tokenあたり
Amazon Nova Lite	USD 0.06	USD 0.24

推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します

input
20000 * 512 / 1024 / 1024 * 0.06 = 0.59　USD / 1ヶ月

output
20000 * 512 / 1024 / 1024 * 0.24 = 2.34　USD / 1ヶ月

合計
2.93 USD / 1ヶ月

```

- AI ツールを使った箇所と、自分で確かめた範囲：
特にAIツールは使わなかった

- 気づき・疑問：

LLM利用料が意外と安い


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

- 片付けの状況：12/12 片付け済み
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-xxxx-us-east-1 を削除しました。
