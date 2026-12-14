# 第7回 解答

## 演習

`simplechat/frontend` で `npm ci` と `npm run build` を実行し、`build/index.html` と JavaScript・CSS の生成を確認した。

- STEP 3 の plan の最後の行：
- STEP 3 の `aws_lambda_function.chat` のブロック：
- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の1行目）：
- STEP 5 の Lambda のログ：

## 宿題

### 基礎の記録

**動作**

ブラウザでログイン画面を確認した。テスト用のログイン状態とモデル応答でチャットを2往復させ、両方の返信が画面に出た。2回目の送信では、前の質問と返信が `conversationHistory` に入っていた。Lambda の単体テストでは、空白だけの入力と4,001文字の入力で `400` が返った。

**公開範囲**

CloudFront のログイン画面は URL を知っていれば開ける。S3 のファイルは CloudFront 経由で配信される。Cognito は管理者からの招待制で、Terraform の `allowed_emails` に登録した利用者がログインできる。`POST /chat` には Cognito の ID トークンが必要で、未ログイン時は `401` を返す設計。 [演習手順](./problem.md#step-5公開-url-で動作を確かめる約5分)

**構成**

| 役割 | 配布コードの設定 |
|---|---|
| 画面配信 | S3 に HTML・JavaScript・CSS を置き、CloudFront から HTTPS で配信 |
| ログイン | Cognito のユーザープールと招待ユーザー |
| API | API Gateway がトークンを確認して `POST /chat` を Lambda に渡す |
| 応答生成 | Lambda（Python 3.14、タイムアウト30秒）から Bedrock の Nova Lite を呼び出す |
| ログ | CloudWatch Logs に Lambda のログを7日間保持 |

配布コードを数えると、招待先1件・今回のビルド成果物の場合は36リソース。内訳は API 関連18、Cognito 3、画面配信10、Lambda・IAM・ログ5。

**月額試算**

100人が1日10回、月20日使うとして月2万回。1回の入力を2,000、出力を500トークンと仮定した。Nova Lite の参考単価を100万トークンあたり入力 $0.06、出力 $0.24 とすると、`40 × 0.06 + 10 × 0.24 = $4.80/月`。無料利用枠を引く前の推論料金。 [単価の参照先](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/)

**気づき**

2回目の質問が短くても、前の質問と回答を一緒に送っていた。利用料を見積もるときは、会話が続いたときの入力トークンも見たい。

ChatGPTは配布コードの確認、ローカルテスト、月額試算、結果の整理に使用した。

## 片付け

- 片付けの状況：
- `terraform destroy` の最後の行：
- state 用のバケットの削除：
