# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：

```
Plan: 36 to add, 0 to change, 0 to destroy.
```

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
```Apply complete! Resources: 36 added, 0 changed, 0 destroyed.```

- STEP 4 の `cloudfront_distribution_id`：```"E2QOZXWNLKBW8E"```
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：```HTTP/2 401```
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "はい、接続は確立されています。何かお手伝いが必要ですか？質問や問題があれば、お知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 29, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: fefad4db-9009-4005-b902-20fda5e35b17    Duration: 2735.27 ms    Billed Duration: 3107 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 371.16 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：全て自分で実装、実行
- 気づき・疑問： IaC管理しているだけで安心して作業できるので、ある程度初期のコストはかかるものの非常に大事だなと感じました

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：modelの変更。ひとまずデプロイを確認するには一番楽だったので。
- plan の差分（最後の行と、変わるリソース）：
```
Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）： インプットは「鉄道博物館での家族５人(父母、6歳男の子、3歳男の子、0歳男の子)での１日の過ごし方を提案して」

liteの方はそもそも鉄道博物館までどう至るのか？から考慮できているが、micro側は現地での活動からのスタート。しかも、5人で朝食を摂るという、ちょっと難しそうな内容。
どちらも開館時間の10時を考慮できていない。
計画を練るでは重要と思われる、アトラクションの抽選なども見落としていた。

micro側は指定した複雑な家族構成を元にした回答をできていないように感じる。

nova-lite
```
鉄道博物館での家族５人（父母、6歳男の子、3歳男の子、0歳男の子）での１日の過ごし方を提案します。このプランでは、子供たちも楽しめるアクティビティと、大人も楽しめる展示を組み合わせて、バランスの取れた一日を過ごせるよう提案します。

### 朝

**8:00 - 9:00 出発と到着**

- 家族で出発し、鉄道博物館に到着。朝イチで訪れると混雑を避けられます。

**9:00 - 9:30 入館とチケット購入**

- 入館し、チケットを購入。早めのチケット購入で待ち時間を短縮できます。

### 午前中

**9:30 - 10:30 展示エリア探索**

- **メイン展示エリア**を巡ります。SLや新幹線などの展示物を見学。

- **体験型展示**に子供たちも参加できるものを選びます（例：運転席体験など）。

**10:30 - 11:00 カフェ休憩**

- 博物館内のカフェで軽食や飲み物を摂ります。赤ちゃん用の食事も用意しておくと便利です。

**11:00 - 12:00 特別展示エリア**

- 特別展示エリアを巡ります。期間限定の特別展示などがある場合が多いので、チェックしておくと良いです。

### 昼食

**12:00 - 13:00 昼食**

- カフェで軽食を摂るか、弁当を持参してピクニックエリアで食べます。

### 午後

**13:00 - 14:00 鉄道グッズショップ**

- 子供たちが喜ぶような鉄道グッズを購入できます。6歳の子供なら自分の名前入りのグッズなども人気です。

**14:00 - 15:00 屋外エリア**

- 屋外展示エリアを散策します。子供たちが走り回れるスペースがあると良いです。

**15:00 - 15:30
```

nova-micro
```
鉄道博物館での家族５人（父母と3人の子供たち）での１日の過ごし方を提案します。鉄道博物館は子供たちにとって非常に興味深い場所であり、さまざまな体験を通じて楽しく学ぶことができます。以下は１日のスケジュール提案です：

### 午前中

**8:00 - 9:00 朝食**

- 博物館の近くで軽い朝食をとります。パン、ジュース、軽食がよいでしょう。

**9:00 - 11:00 展示物を見学**

- **模型鉄道と実物車両の展示：** 子供たちが鉄道模型や実物の車両に興味を持つでしょう。父母は説明を聞きながら、子供たちが興味を持ったものについて質問に答えましょう。

- **鉄道の歴史展示：** 鉄道の発展の歴史や重要なイベントについて学びます。パネルやビデオを通じて理解を深めます。

- **鉄道運転シミュレーター：** 子供たちが運転体験ができる機会もあります。年齢制限に注意し、年少者には保護者のサポートが必要です。

**11:00 - 11:30 休憩**

- 休憩スペースで軽食をとり、水分補給をします。おやつやスナックは持ち込みOKの場所が多いです。

### 午後

**11:30 - 13:00 ワークショップや特別イベント**

- 多くの鉄道博物館では、子供向けのワークショップや特別イベントを開催しています。蒸気機関車の仕組みを学んだり、車両を塗装したりする活動に参加するのがよいでしょう。事前予約が必要な場合もあるので、事前に確認しておきましょう。

**13:00 - 14:00 昼食**

- 博物館内のレストランや、近くのカフェで昼食を取ります。子供向けメニューがある場合は、それを利用すると良いでしょう。

**14:00 - 15:30 屋外での活動**

- **遊び場：** 多くの博物館には子供向けの遊び場があります。小さなお子さんでも楽しめるような遊具や芝生での遊び
```

- 戻し方と、戻した結果： terraform.tfvarsを編集し、再度plan -> applyの実行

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
