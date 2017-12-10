# ASK CLIでSkillを作成

## ask用の環境変数設定

```
export ASK_DEFAULT_DEVICE_LOCALE=en-US
export ASK_DEFAULT_PROFILE=default
```

## Skillの作成

この例では、ask-cliでlambdaを管理する方法は使いません。

### Skillのマニフェストファイル編集

`ask/skill.json` の中の `apis.custom.endpoint.uri` に、先ほど作成したLambdaのARNを指定する。

```
{
  "skillManifest": {
    "publishingInformation": {
      "locales": {
        "en-US": {
          "name": "house maid"
        }
      },
      "isAvailableWorldwide": true,
      "distributionCountries": []
    },
    "apis": {
      "custom": {
        "endpoint": {
          "uri": "<Lambda function ARN>"
        }
      }
    },
    "manifestVersion": "1.0"
  }
}
```

### skillの作成

```
ask api create-skill -f ask/skill.json
```

#### 結果

```
Skill created successfully.
Skill ID: amzn1.ask.skill.zzzzzzzzzzzzzzzzzzzz
```

### Skill IDを環境変数に追加

```
export ASK_SKILL_ID=<表示されたSkill ID>
```

この時点ではskillの基本情報が作られているだけです。

### Skillの確認

```
ask api get-skill -s ${ASK_SKILL_ID}
```

#### 結果

```
{
  "skillManifest": {
    "publishingInformation": {
      "locales": {
        "en-US": {
          "name": "house maid"
        }
      },
      "isAvailableWorldwide": true,
      "distributionCountries": []
    },
    "apis": {
      "custom": {
        "endpoint": {
          "uri": "arn:aws:lambda:ap-northeast-1:<ACCOUNT ID>:function:ask-handson-butler-skill"
        }
      }
    },
    "manifestVersion": "1.0"
  }
}
```

## modelの作成

このSkillは、 `Alexa, tell house maid I am home` と話しかけると、執事が お風呂にするか食事にするかを話しかけてきます。
modelの作成では、このような発話とskill内の機能の呼び出しを関連付ける情報を登録します。

```
ask api update-model -s ${ASK_SKILL_ID} -l ${ASK_DEFAULT_DEVICE_LOCALE} -f ask/model-1.json
```

### 結果

```
Model for en-US submitted.
Please run the following command to track the model build status:
    ask api get-model-status -s amzn1.ask.skill.zzzzzzzzzzzzzzzzzzz -l en-US
```

### modelのビルド状況を確認

```
ask api get-model-status -s ${ASK_SKILL_ID} -l ${ASK_DEFAULT_DEVICE_LOCALE}
```

#### 結果

```
Model build status: IN_PROGRESS
```

完了すると `Model build status: SUCCESS` となります

## Skillを実行する

### skillを有効にする

Skillを実行するには、有効にする必要があります。

https://developer.amazon.com/edw/home.html#/skills

Skillの一覧から、 `house maid` のskillを選択します。

![developer console skill list](https://github.com/sparkgene/alexa-cli/raw/master/docs/developer-console.png)

左側のメニューで `テスト` を選択

![skill menu](https://github.com/sparkgene/alexa-cli/raw/master/docs/ask-skill.png)

`無効` になっているのを '有効' に変更

![skill test](https://github.com/sparkgene/alexa-cli/raw/master/docs/ask-skill-test.png)

### skillをシミュレート

```
ask api simulate-skill -s ${ASK_SKILL_ID} -l ${ASK_DEFAULT_DEVICE_LOCALE} -t "ask house maid"
```

#### 結果

```
{
  "id": "40a8143e-7749-4a4a-ac3c-afd3eeba5bdc",
  "status": "IN_PROGRESS"
}
```

### 実行結果を取得

```
ask api get-simulation -s ${ASK_SKILL_ID} -i <結果のid>
```

#### 結果

```
{
  "status": "SUCCESSFUL",
  "result": {
    "skillExecutionInfo": {
      "invocationRequest": {
        "endpoint": "arn:aws:lambda:ap-northeast-1::function:ask-handson-butler-skill",
        "body": {
          "version": "1.0",
          "session": {
            "new": true,
            "sessionId": "4b4ab28c",
            "application": {
              "applicationId": "amzn1.ask.skill."
            },
            "attributes": {},
            "user": {
              "userId": "amzn1.ask.account."
            }
          },
          "context": {
            "System": {
              "application": {
                "applicationId": "amzn1.ask.skill."
              },
              "user": {
                "userId": "amzn1.ask.account."
              }
            }
          },
          "request": {
            "type": "LaunchRequest",
            "requestId": "4b4ab28c",
            "timestamp": "2017-12-10T07:03:59Z",
            "locale": "en-US"
          }
        }
      },
      "invocationResponse": {
        "body": {
          "version": "1.0",
          "response": {
            "outputSpeech": {
              "type": "PlainText",
              "text": "こんにちわ、ご主人様。私はご主人様に使える執事です。「ただいま」と話しかけてみて下さい。"
            },
            "card": {
              "type": "Simple",
              "title": "ご主人様、こんにちわ。",
              "content": "こんにちわ、ご主人様。私はご主人様に使える執事です。「ただいま」と話しかけてみて下さい。"
            },
            "shouldEndSession": false,
            "reprompt": {
              "outputSpeech": {
                "type": "PlainText",
                "text": "「ただいま」と話しかけてみて下さい。"
              }
            }
          }
        }
      },
      "metrics": {
        "skillExecutionTimeInMilliseconds": 1052
      }
    }
  }
}
```


`result.skillExecutionInfo.invocationRequest.body` の中身がAlexaからLambdaに送られたJSONデータ。

`result.skillExecutionInfo.invocationResponse.body` が、LambdaがAlexaに返したJSONデータ。

Skillを呼び出して、応答する部分まで出来上がりました。

## 実際の画面でも動作確認

### テストコンソール

`skillを有効にする` で開いた画面を再度開き、 `Service Simulator` のtextに発話內容を入力します。

`tell house maid i am home`

![skill test console](https://github.com/sparkgene/alexa-cli/raw/master/docs/ask-test-console-1.png)

以上で、Skillの作成が終わりました。