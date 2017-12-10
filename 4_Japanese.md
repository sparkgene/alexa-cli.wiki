# 日本語対応

2017/12/18現在、ASK CLIは日本語のモデルやシミュレーションには対応していません。

ここからはGUIで日本語版を登録していきます。

デベロッパーコンソールでskillを選択して作業します。

## localeに日本語を追加

`Skill information`のメニューで、 `Add a new language` のタブをクリックします。

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ja-1.png)

languageで `Japanese` を選択し、`Name` 、 `Invocation Name` に「執事」と入力して、Saveボタンをクリック。

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ja-2.png)

`Interaction Model` のメニューを選び、 `Intent Schema` の所に、 `ask/ja/インテントスキーマ.json` の中身を貼り付けます。

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ja-3.png)

下にスクロールして、 `Sammple Utterance` の所に、 `ask/ja/サンプル発話.txt` の中身を貼り付け、 Saveボタンをクリック。
モデル作成に少し時間がかかるので暫く待つ。

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ja-4.png)

モデルの作成が終わったら、 `Test` のメニューを開きます。

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ja-5.png)

テストコンソールに移動して、 `執事を開いて` と入力して、「Ask 執事」ボタンをクリックする。
Skillから返事が来たら、右下の再生ボタンをクリックすると、返事を読み上げてくれます。
