# AWS でのコンテナ
ユースケース含む
https://aws.amazon.com/jp/containers/


### AWS Fargate
コンテナ向けのサーバーレスコンピューティングエンジンです。
Fargate を使用すると、アプリケーションの構築に簡単に集中することができます。
設計によるワークロードの分離により、セキュリティを向上させます。Amazon ECS タスクと Amazon EKS ポッドは、それぞれ専用のランタイム環境で実行されます。
https://aws.amazon.com/jp/fargate/


### AWS App Runner
ウェブアプリケーションや API を大規模にデプロイ。
AWS App Runner は、ウェブアプリケーションを自動的に構築してデプロイし、暗号化でトラフィックの負荷を分散し、トラフィックのニーズに合わせてスケールし、サービスがアクセスされる方法の設定を可能にし、プライベート Amazon VPC 内の他の AWS アプリケーションと通信できるようにします。
インフラストラクチャとコンプライアンスの要件を満たしながら、アプリケーションへの集中を維持。
何千ものマイクロサービスを同時に実行する
アプリケーションの各コンポーネントを柔軟にスケールして、アプリケーションの回復力に対するリスクを軽減し、俊敏性とイノベーションを促進します。
https://aws.amazon.com/jp/apprunner/

### AWS App Runnerのデメリット
・オートスケーリングの条件が同時実行数のみ（CPU使用率などでスケーリングはできません）
・サイドカーコンテナに対応していない
・セキュリティグループによるIP制限付加（WAFを使用すれば可能です）
https://qiita.com/mczki/items/b2bcad903c923a09c04d

### AWS App RunnerとECS Fargateの違い・メリットとデメリット
https://business.ntt-east.co.jp/content/cloudsolution/column-489.html
https://go-to-k.hatenablog.com/entry/2022/02/13/035248

