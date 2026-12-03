# AWS Cloud Engineer Portfolio

## About

TerraformとCloudFormationを利用してAWS環境の構築・検証を行った成果物をまとめています。

## 保有資格

- CCNA
- AWS Solutions Architect Associate

## Skills

- AWS
- Terraform
- CloudFormation
- VPC
- ALB
- Auto Scaling Group
- SSM Endpoint
- S3 Gateway Endpoint

# 概要

TerraformによるAWS 2AZ Web環境構築

## 構成概要

```text
Internet
    │
    ▼
ALB
    │
    ▼
EC2 × 2 (ASG)

    ├─ SSM Endpoint
    └─ S3 Gateway Endpoint

NAT Gateway
```

<br><br><br>
# Project 01
## TerraformによるAWS上での 2az高可用性環境の構築

### 構築内容

- VPC
- Public Subnet
- Private Subnet
- NAT Gateway
- S3 Gateway Endpoint

###  詳細構成図

<img width="600" height="405" alt="project01_architecture" src="https://github.com/user-attachments/assets/cdcec088-c1be-4b0d-b383-3edbb9f1e7c0" />

<br>

### 検証目的

プライベートサブネット上のEC2が
NAT Gatewayを利用した場合と
利用しない場合で通信経路が
どのように変化するか確認する。

またS3 Gateway Endpointにより
インターネット接続なしで
S3へアクセス可能であることを確認する。

<br>

### 検証内容

プライベート上のEC2インスタンスからインターネットへの接続

<img width="600" height="390" alt="project01_verification_flow" src="https://github.com/user-attachments/assets/316725bc-7354-4754-bb8b-a551a657c6dc" />

#### Terraform上でPrivate SubnetのNAT Gateway向けデフォルトルートをコメントアウトし、通信経路の変化を検証した。

```text

# route {
#   cidr_block     = "0.0.0.0/0"
#   nat_gateway_id = aws_nat_gateway.main_a.id
# }

```

### 学んだこと

・NAT GatewayはPrivate Subnet上のEC2からインターネットへのアウトバウンド通信を実現する。

・S3 Gateway Endpointを利用すると、NAT Gatewayを経由せずにS3へアクセスできる。

・TerraformではRoute Tableの作成とSubnetへの明示的な関連付けを、それぞれ別のresourceブロックで定義する。

<br><br><br>

---

### つまずきポイント

---

#### その1：通信経路とアクセス制御の混同

**【気付き】**

NAT GatewayおよびS3 Gateway EndpointにはSecurity Groupを設定できない

<br>

**【詳細】**

実装当初は、EC2と同様にNAT GatewayやS3 Gateway EndpointにもSecurity Groupを設定しようとしていた。

しかし、これらのリソースを経由する通信経路はルートテーブルによって決定される。

実装を通じて、Route Tableによる通信経路の指定とSecurity Groupによるアクセス制御の役割の違いを改めて理解した。

<br>

---

#### その2：for_eachによる複数リソース管理への理解不足

**【気付き】**
for_eachを利用した場合、1つのresourceブロックから複数の管理対象が生成される。

<br>

**【詳細】**

実装当初は、記述の簡潔さからfor_eachを利用していたが、Terraform State上での管理単位を十分に理解できていなかった。

構成を整理する中で各Subnetを個別のresourceブロックとして記述し直したことで、
Terraformがリソースインスタンス単位で状態を管理していることを意識するようになった。

<img width="640" height="445" alt="project01_terraform_state_comparison" src="https://github.com/user-attachments/assets/a996ebf2-0df8-457f-9e41-0f689ab999f4" />

for_eachを利用した場合も、生成された各リソースインスタンスはTerraform State上で個別に管理される。

コード上の記述だけでなく、Terraform State上でどのように管理されるかを理解した上で実装することの重要性を学んだ。

<br><br><br>













---
# Project 02

## Systems Managerを追加してEC2インスタンスとの通信状況について確認する

## 詳細構成図

### SSM Endpointを追加した構成

<img width="600" height="465" alt="project02_architecture" src="https://github.com/user-attachments/assets/709a7844-97ac-4010-901c-50422aa7d39c" />

## 検証目的

Systems Managerを利用してEC2インスタンと交信し外部との通信状況を確認する

・SSM Endpointを使ったEC2へのログイン確認

・プライベート上のEC2インスタンスからインターネットへの接続可否の確認

## 検証内容

<img width="560" height="355" alt="project02_verification_flow" src="https://github.com/user-attachments/assets/1ec55375-e36b-4384-b954-e577074383c1" />

① Systems Manager Interface Endpointを追加

② Session Managerによる接続を確認

③ NAT Gatewayを削除し、
   プライベートサブネットから
   インターネットへ接続できないことを確認

④ NAT Gatewayが存在しなくても
   EC2へ管理アクセスできることを確認

<img width="550" alt="image" src="https://github.com/user-attachments/assets/5cef0b7b-f7dd-4baa-91df-97e32f7e0192" />




### 学んだこと

- Interface Endpointを利用すると
  AWSサービスへプライベート接続できる

- SSM Interface Endpointによりインターネット接続なしでEC2へ管理アクセスできる

- Private DNSによりAWSサービス名をEndpointへ解決できる

- EC2がSystems Managerへ通信を開始する仕組みや、
Interface Endpoint・Security Group・Private DNSが連携して通信経路を構成している点を深く確認・理解することができた。

<br><br><br>

---

### つまずきポイント

---

#### その1：Interface Endpointにおける通信方向の誤認

**【気付き】**

SSM AgentはEC2側から通信を開始するため、Interface Endpoint側ではIngressルールによるHTTPS通信の許可が必要となる。

<br>


**【詳細】**

実装当初は、Interface Endpointに設定するSecurity GroupのルールをEgressで設定してしまっていた。

<img width="600" height="350" alt="project02_security_group_direction" src="https://github.com/user-attachments/assets/566305dc-cf53-4c62-adbb-d2d1c6b767a0" />


SSM接続ではSystems ManagerからEC2へ直接接続するのではなく、EC2上のSSM AgentがSystems Managerへの通信を開始する仕組みであることを理解した。





<br>

---



#### その2：Interface Endpointにおける名前解決への理解不足
 

**【気付き】**

VPC側のDNS設定とInterface Endpoint側のPrivate DNS設定が必要となる。

<br>

**【詳細】**

Interface Endpointを作成しただけではSSM接続を成功させることができなかった。

<img width="600" height="425" alt="project02_private_dns" src="https://github.com/user-attachments/assets/27b8d10e-f304-4cec-bd01-9f9f837fd75d" />

Private DNSを有効化することで、通常のAWSサービス名がInterface EndpointのプライベートIPアドレスへ名前解決される仕組みを理解した。

<img width="400" alt="vpc-dns設定" src="https://github.com/user-attachments/assets/1f66d035-e346-44d2-a6bd-a0cf34176821" />


当初はSecurity GroupやIAMロールの問題と考えていたため、原因の切り分けに時間を要してしまった。


<br>

---


#### その3：一般的なSSM接続構成では接続できなかったケース

**【気付き】**

一般的な構成例だけでは解決できない通信障害が発生することがある。

<br>

**【詳細】**

当初は一般的な構成例に従い、ssm・ssmmessages・ec2messagesの3種類のInterface Endpointを作成した。

しかし、AWSコンソール上では接続失敗の具体的な原因を把握できず、
各種設定の再確認やEC2内のSSM Agentのログ取得など、原因の切り分けに多くの時間を要した。


<img width="600" height="370" alt="project02_ssm_kms_verification" src="https://github.com/user-attachments/assets/8bdd4fe8-c407-47a3-8914-fe4efa481175" />


最終的にKMS用のInterface Endpointを追加したところ、SSM接続に成功した。


<img width="400" alt="image" src="https://github.com/user-attachments/assets/8917c794-896d-46dd-93ed-3b4ca3b4a00c" />


AWSの公式仕様ではKMS Endpointは追加のKMS暗号化を利用する場合に必要とされているが、
今回の検証環境では、その追加後に接続が成立した。

一般的な構成例と実機の挙動が一致しない場合には、関連するサービスや通信要件まで調査範囲を広げる必要があることを学んだ。

<br>

---

#### その4：通信成立後に想定外の挙動が発生

```text
通信成立

↓

NAT Gateway削除

↓

想定外の挙動が発生

↓

Project03で総括

```

通信経路の理解後も想定と異なる挙動が発生した。

この内容については、再検証を含めProject03で総括している。


<br><br><br>



















---

# Project 03 

## ALBヘルスチェック失敗時の原因調査と解決

## 詳細構成図

### ALBを追加した構成

<img width="600" height="420" alt="project03_alb_target_group" src="https://github.com/user-attachments/assets/9b057f55-4c96-4741-a155-c7c52caaaedd" />

<br>


## 検証目的

ALBヘルスチェック機能の確認

## 検証内容

- Terraformにて構築後、ALBへのブラウザによるアクセス画面の確認をする
- AWSのUI操作によって片側インスタンスを停止しALBヘルスチェック内容を確認する

<img width="600" alt="image" src="https://github.com/user-attachments/assets/af41c145-1a34-4fc0-b8a3-654c0c3609a5" />

<br>

### 学んだこと



- インターネット向けALBを利用することで、Private Subnet内のEC2へ外部からアクセスできる

- ターゲットグループがヘルスチェックを実施する

- Target Groupのヘルスチェック結果に基づき、ALBは正常なEC2へトラフィックを転送する（フェイルオープン時を除く）

- EC2起動中でもWebサーバが応答しなければ異常判定となる

- NAT Gatewayが無い場合、UserDataによるWebサーバ導入に失敗する場合がある

- ALBヘルスチェックにより
  EC2の起動状態だけではなく、
  アプリケーションの応答状況まで
  監視できることを実際に検証できた

<br>

### つまずきポイント

UI上でインスタンスは正常に動いているにもかかわらずヘルスチェックがすべて異常となっていた

<br>

<img width="800" alt="ALBヘルスチェック異常の原因調査フロー" src="https://github.com/user-attachments/assets/29e0f87b-d9b1-4ad2-b3b2-5881d1ccb938" />

Webサーバーが応答しない原因を特定するのに苦労した。

ALBのヘルスチェックがアプリケーションレベルでのチェックであることへの意識が不具合に直面するまで曖昧だった。

調査の結果、NAT Gatewayが存在しなかったためUserDataによるWebサーバー導入処理が失敗していたことが判明した。

EC2自体は起動していたものの、Webサーバーが動作しておらず
ALBヘルスチェックが異常となっていた原因を特定できた。

<br>

### 再検証が必要となったケース

<br>


<img src="./project03_reverification_flow_v2.svg" width="500">


Webサーバー導入後にNAT Gatewayを削除した場合、本来であればALBヘルスチェックは正常を維持するはずだった。

しかし初期の検証では異常が再発し、原因調査の過程でAWSコンソールからEC2の停止・削除・再作成などの操作を繰り返していた。

AWSコンソールによる変更や複数の検証が重なったことで、
Terraform Stateと実環境の整合性を含め、
原因の切り分けが困難になった。

不可解な現象そのものについては真因を特定するに至らなかったが、
再検証によって理論どおりの挙動を確認できた。


<br>


```text

Webサーバ導入済
＋
NAT Gateway削除
↓
ALBヘルスチェック正常

```
#### 再検証でのまとめ

今回の演習では、NAT Gateway削除後にALBヘルスチェックが異常となる、理論と一致しない現象が発生した。

AWSコンソールからリソースの変更を繰り返したことにより、Terraform管理との整合性を含めた原因の切り分けが困難になった。

この経験から、Terraformによる構成管理では、変更履歴を把握し、実環境との整合性を維持することの重要性を学んだ。

<br><br><br>









---

# Project 04

## Launch Templateを中心としたEC2の自動展開基盤の構築

## 詳細構成図

### Auto Scaling Groupを追加した構成


<img width="750" alt="project04_architecture_v2" src="https://github.com/user-attachments/assets/12230794-8092-4445-b231-d19e0ad4b6e1" />


### 学んだこと

- Launch TemplateにはAMI・UserData・IAM設定など、EC2の構成情報をまとめて定義できる

- Auto Scaling GroupはLaunch Templateを利用してEC2を起動・終了する

- Auto Scaling Groupは起動したEC2をTarget Groupへ自動登録する

- EC2へIAMロールを付与する際は、TerraformではLaunch TemplateにInstance Profileを指定する必要がある

- Launch TemplateとAuto Scaling Groupを組み合わせることで、
同一構成のEC2を自動展開できることを実際に検証できた

<br><br>


### つまずきポイント

**【現象】**
Auto Scaling Groupを作成しただけでは
期待したEC2は作成されなかった

**【原因】**
Launch Templateに
Instance Profileを設定していなかった

**【解決】**
Launch Templateへ
Instance Profileを追加


<img width="700"  alt="project04_instance_profile_comparison" src="https://github.com/user-attachments/assets/6820f78c-3359-4dbb-82d8-16ca1f396ea3" />





<br><br>


### 【解決詳細】：**Launch TemplateとInstance Profileの関係**

調査を進める中で、以下のような役割分担を理解することができた。

<img width="600" alt="project04_iam_instance_profile" src="https://github.com/user-attachments/assets/4c1a63e5-ee6a-466e-be92-138bd2f6841e" />



Auto Scaling Groupを追加すれば自動的にEC2が起動すると考えていたが、
実際にはLaunch TemplateにAMI・UserData・IAMなど必要な設定を定義しておかなければ期待したEC2は作成されなかった。

特にIAMロールはAuto Scaling Groupへ直接指定するのではなく、
Launch Template内でInstance Profileを指定する必要がある点の理解に時間を要してしまった。


<br><br>



### 【考察】：CloudFormationからTerraformへの移行を通じた理解の変化

**【現象】** 
同様の構成をTerraformで実装する際に、想定以上に時間を要した。

**【原因】**
tfファイルを分割して実装を進める中で、各リソースの責務や依存関係を十分に整理できていなかった。

**【まとめ】**
リソースごとの役割と、他のリソースへの依存関係を意識して実装することの重要性を理解した。





<br><br>

### 【考察詳細】

#### CloudFormationでの実装時の認識


<img width="660" height="300" alt="project04_cloudformation_recognition" src="https://github.com/user-attachments/assets/b65dd0c2-b8af-4dce-9064-20d025e09311" />


当時はYAMLのインデントや構文エラーなどに注意が向けられ、テンプレートをエラーなく通し、スタックを正常に作成することに意識が集中していた。

<br>

#### Terraformでの再実装時の認識

CloudFormationで一度実装した構成であったにもかかわらず、Terraformでの再実装では、初めて扱う構成のような感覚があった。

tfファイルを分割して実装を進める中で、各リソースの役割や参照先を改めて整理する必要が生じた。

<br>

特に以下の点について理解が深まった。

<img width="660" height="398" alt="project04_terraform_recognition_listener" src="https://github.com/user-attachments/assets/56b10fa2-9f3f-4df8-957e-1a476856e9e2" />


- Launch TemplateがEC2の起動構成を定義すること
- Auto Scaling GroupがLaunch Templateを利用してEC2を管理すること
- Target GroupがALBとAuto Scaling Groupの双方から利用されること
- Instance Profileを介してEC2にIAM Roleを関連付けること




### 考察を終えて


CloudFormationでは完成したサービスとして扱っていた構成を

Terraformではリソース単位で実装したことで

各リソースの責務や依存関係に以前より注目できるようになった


<br><br><br>

# AWS学習ログ

### ALBとターゲットグループ

Terraform実装を進める中で、
ALBは単純にEC2へ負荷分散しているわけではなく、
ターゲットグループを通じて
正常なターゲットへ振り分けていることを理解した。

当初はEC2単位の振り分けのみを想定していたが、
AWS資格学習を通じてECSでは
コンテナ単位で負荷分散できることも学んだ。

- ALBが振り分ける相手はターゲット
- コンテナ実装時にターゲットグループへ登録するのは誰？　➡ ECSサービス

```text
load_balancer {
  target_group_arn = aws_lb_target_group.web.arn

  container_name = "nginx"

  container_port = 80
}

```
実装と資格学習を往復することで、サービスの仕組みへの理解を深めることができた。

<br><br><br>

#### その他１



<img width="626" height="516" alt="image" src="https://github.com/user-attachments/assets/c199c840-aff9-404f-93d9-f91426f51978" />

Security Groupルールは
  aws_vpc_security_group_ingress_ruleを利用して
  個別管理する方法が現在推奨されている

<br><br><br>

#### その他２


<img width="537" height="302" alt="image" src="https://github.com/user-attachments/assets/d282b085-0213-404a-a2e7-edcd1ef95a83" />


for_eachを利用した場合は、
同じ設定内容から複数の管理対象が作成される。

<br><br><br>

#### その他３

<img width="769" height="304" alt="image" src="https://github.com/user-attachments/assets/e84d60f9-0ec8-4031-8a9a-9067df0e1f88" />

ｓ３へのｓ３エンドポイントを使った接続検証において「aws s3 ls」ではエラーとなったしまった。

他のリージョンなどを別の作業で使ったりすると場合によっては
オプションでリージョンを指定しないと上手く行かない場合があることが確認できた。

#### その他4

- Instance Profileには1つのIAMロールを関連付けることができ、
そのIAMロールには複数のIAMポリシーをアタッチできる
