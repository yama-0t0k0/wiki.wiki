## AWS startups
### AWS startups
AWSがスタートアップを包括的に支援するためのプログラムの総称。
AWS Startupsは、包括的なスタートアップ支援を提供する「傘プログラム」であり、AWS Activateはその中でも具体的なクラウド利用支援（クレジットや技術サポート）を担当している。
https://aws.amazon.com/startups?lang=ja

### AWS Activate
アーリーステージのスタートアップ向けの AWS クレジットパッケージ
AWS は、スタートアップが AWS Activate を通じてアイデアを実現できるようサポートしています。ビジネスを構築して拡大するにつれて、変化するニーズに対応するために、より多くの Activate クレジットを獲得できるようになります。AWS Activate メンバーは、AWS の請求額と相殺できる最大 100,000 USD のクレジットを受け取る資格がある場合があります。
https://aws.amazon.com/startups/credits?trk=8359faca-0f15-4d3f-970c-a04469d0bd32&sc_channel=el#hero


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



## AppRunner関連
  * [How to deploy your next FastAPI app on AWS with AppRunner in less than 5 minutes?](https://blog.abdelfare.me/post/fastapi-app-with-apprunner)
  * [What is AWS App Runner?](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html)
  * [[Webinarレポート] #ContainersFromTheCouch Hello AWS App Runner!](https://dev.classmethod.jp/articles/webinar-containersfromthecouch-hello-aws-app-runner/)
  * [Amazon ECR にある FastAPI のコンテナイメージを App Runner で動かす](https://zenn.dev/hujuu/articles/fastapi-apprunner)
  * [AWS App Runner × FastAPI で作る REST API パターン 3 選](https://blog.serverworks.co.jp/2023/05/04/163511)(https://blog.serverworks.co.jp/2023/05/04/163511)
  * [App Runner で REST API を実装してみるメモ](https://zenn.dev/goubou/scraps/6c2b61b56ce72f)
  

## Lambda を使用したマイクロサービス_構成図の例
このアーキテクチャでは、各アプリケーションコンポーネントが疎結合化され、別々にデプロイおよび運用されます。マイクロサービスを構築するために必要なものは、Amazon API Gateway を使用して作成した API と、続いて AWS Lambda によって起動される関数のみです。 
https://docs.aws.amazon.com/ja_jp/whitepapers/latest/serverless-multi-tier-architectures-api-gateway-lambda/microservices-with-lambda.html

利点と課題についての公式ドキュメント
https://aws.amazon.com/jp/blogs/news/comparing-design-approaches-for-building-serverless-microservices/


## AWS で 500 USD 分のクレジットを使用して、次の生成 AI アプリケーションを構築する 
お客様は、プロフィール資格に基づき、生成 AI サービスのテストに使用できる 500 USD 分の Amazon Web Services (AWS) クレジットを申請することができます。AWS は、お客様が生成 AI の力を使用してビジネスを変革できるように、献身的に支援いたします。 |   | AWS で 500 USD 分のクレジットを使用して、次の生成 AI アプリケーションを構築する |   | お客様は、プロフィール資格に基づき、生成 AI サービスのテストに使用できる 500 USD 分の Amazon Web Services (AWS) クレジットを申請することができます。AWS は、お客様が生成 AI の力を使用してビジネスを変革できるように、献身的に支援いたします。 |  
-- | -- | -- | -- | -- | --
 
AWS で 500 USD 分のクレジットを使用して、次の生成 AI アプリケーションを構築する
 
お客様は、プロフィール資格に基づき、生成 AI サービスのテストに使用できる 500 USD 分の Amazon Web Services (AWS) クレジットを申請することができます。AWS は、お客様が生成 AI の力を使用してビジネスを変革できるように、献身的に支援いたします。
 

<br class="Apple-interchange-newline">AWS で 500 USD 分のクレジットを使用して、次の生成 AI アプリケーションを構築する

 
お客様は、プロフィール資格に基づき、生成 AI サービスのテストに使用できる 500 USD 分の Amazon Web Services (AWS) クレジットを申請することができます。AWS は、お客様が[生成 AI](https://vmxwvcrs.r.us-east-1.awstrack.me/L0/https:%2F%2Femail.awscloud.com%2FMTEyLVRaTS03NjYAAAGUpN1KGO_QS7_8za01HGk8bfXnk7kDiBKy-BGYydtZNIGNMcggjuuhHe40w_xRpXRoxssgbxc=/1/0100019105e49fb1-f10ebbdf-9699-4718-a5f2-93cddcf5d3de-000000/ngupOWBLMbd5oOjCB4al1JnJTjU=384) の力を使用してビジネスを変革できるように、献身的に支援いたします。

 
 
[今すぐ申請する](https://vmxwvcrs.r.us-east-1.awstrack.me/L0/https:%2F%2Femail.awscloud.com%2FMTEyLVRaTS03NjYAAAGUpN1KGWZCU0E9ghL07yb2RQR3ziZCPz-1w9lmabVlWAfIE1ggMej8yD5lBVQQuj5Npc-SEXk=/1/0100019105e49fb1-f10ebbdf-9699-4718-a5f2-93cddcf5d3de-000000/9FB9Q3sUiiSYop1GCGD3Jfl3URI=384)
 
 
フォームに入力して、生成 AI で使用できる 500 USD 分の AWS クレジットを申請します。
 
1. フォームに入力して、生成 AI で使用できる 500 USD 分の AWS クレジットを申請します。

 
 	
お客様の申請は、数日以内に処理されます。
 
2. お客様の申請は、数日以内に処理されます。

 
 	
クレジット承認の通知が届きます。
 
3. クレジット承認の通知が届きます。

 
 
 
承認された場合、クレジットがお客様のアカウントに適用されます。
 
4. 承認された場合、クレジットがお客様のアカウントに適用されます。

 
 	
AWS で概念実証のテストを開始できます。
 
5. AWS で概念実証のテストを開始できます。

## 技術関連のAWS公式資料
### Driveに保存しているAWS公式資料
https://drive.google.com/drive/folders/1Ysfg0D-JXATDlU47tKwDng2H-Wr5Jlu2