【Lambda を使用したマイクロサービス_構成図の例】

このアーキテクチャでは、各アプリケーションコンポーネントが疎結合化され、別々にデプロイおよび運用されます。マイクロサービスを構築するために必要なものは、Amazon API Gateway を使用して作成した API と、続いて AWS Lambda によって起動される関数のみです。
https://docs.aws.amazon.com/ja_jp/whitepapers/latest/serverless-multi-tier-architectures-api-gateway-lambda/microservices-with-lambda.html

利点と課題についても公式ドキュメントがありました。
https://aws.amazon.com/jp/blogs/news/comparing-design-approaches-for-building-serverless-microservices/