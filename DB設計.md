### DynamoDBの設計の前に知っておきたかった基礎知識
DynamoDBを用いたデータの永続化
著者はこれまでもDynamoDBを利用はしていたが、RDBでは持ちづらいから、Lambdaでアクセスするから、などといった消去法的な採用が多かったのでまとめた。
https://zenn.dev/ohke/articles/dynamodb-how-to-design-2024

### DynamoDB で作るサーバーレスなゲーム用フレンド(つながり)マイクロサービス
ゲームバックエンドサーバーをマイクロサービス化させ、負荷分散や開発速度に繋げるべく、フレンドのマイクロサービスという例を取り上げて、今回も具体的にバックエンドコードの書き方までサンプルを使って解説。
DynamoDB の特徴を生かしたゲームのバックエンドのサーバーレス化というテーマに入門したばかりという方は是非 [AWS GameKit](https://aws.amazon.com/gamekit/) もチェックしてください !
フレンド機能とは本来マッチメイキングなどを通して不特定多数のプレーヤーと一緒に遊ぶ所を、各々のプレーヤーがフレンド(繋がり/友達)申請を行い、双方の了解を得てフレンド状態になったプレーヤー同士のみ特別な遊び方ができるようにする機能の事を指しています。例をあげると、フレンドとの閉鎖された空間で遊ぶフレンドマッチや、フレンド間でのみ行うフレンドチャットなどがあるでしょう。
(我々が実現しようとしているSNSの繋がり機能と親和性が高いと思います！！)
https://aws.amazon.com/jp/builders-flash/202209/dynamodb-serverless-friend-microservice/

### DynamoDBで多対多の関係を管理するためのベストプラクティス
隣接関係のリストは、Amazon DynamoDB の多対多の関係のモデリングに役立つ設計パターンです。より一般的には、DynamoDB のグラフデータ (ノードとエッジ) を表現する方法です。
https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/bp-adjacency-graphs.html
