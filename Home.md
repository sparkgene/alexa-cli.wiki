# Alexa Skills Kitハンズオン

JAWS-UG CLI専門支部で行うAlexa Skills Kit(ASK) CLIのハンズオン手順です。

## 事前準備

### Amazon Developerのアカウント

デベロッパーのアカウントはAmazon.co.jpのアカウントで作成されたものを利用します。

https://developer.amazon.com/ja/

### ASK CLIのインストール

ASK CLIのインストールはこちらを参考に進めて下さい。

https://qiita.com/tcsh/items/1731671d6806d1a6f127


---

## このハンズオンで作るスキル

Alexaを執事に見立てて、話しかけると「ご飯にするか、お風呂にするか」を聞いてくる物を作ります。

----

## 手順

まずは、リポジトリをローカルにCloneして、そのぢレクトリに移動して下さい。

```
git clone https://github.com/sparkgene/alexa-cli.git
cd alexa-cli
```

- [IAM Roleの作成](1_IAM)
- [Lambdaの作成](2_lambda)
- [Skillの作成](3_ASK_CLI)
- [日本語化](4_Japanese)
