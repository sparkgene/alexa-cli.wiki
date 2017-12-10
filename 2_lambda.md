# Alexa Skills Kitで利用するLambdaを作成します

作業ディレクトリは、 `alexa-cli/` です。

## デフォルトリージョンの指定

```
AWS_DEFAULT_REGION='ap-northeast-1'
```

## 変数の定義

### Lambdaファンクション名

```
LAMBDA_FUNC_NAME='ask-handson-butler-skill'
```

### zipファイル名

```
FILE_LAMBDA_ZIP='butler.zip'
```

## lambdaのzipファイル作成

```
zip -j ${FILE_LAMBDA_ZIP} lambda_function/main.py
```

## lambdaファンクションの作成

```
aws lambda create-function \
  --function-name ${LAMBDA_FUNC_NAME} \
  --description "ASKハンズオン執事スキル" \
  --zip-file fileb://butler.zip \
  --runtime python3.6 \
  --role ${LAMBDA_ROLE_ARN} \
  --handler main.lambda_handler
```

### 結果

```
{
    "TracingConfig": {
        "Mode": "PassThrough"
    },
    "CodeSha256": "J9mMhts=",
    "FunctionName": "ask-handson-butler-skill",
    "CodeSize": 1151,
    "MemorySize": 128,
    "FunctionArn": "arn:aws:lambda:ap-northeast-1:<ACCOUNT ID>:function:ask-handson-butler-skill",
    "Version": "$LATEST",
    "Role": "arn:aws:iam::<ACCOUNT ID>:role/ask_cli_lambda_role",
    "Timeout": 3,
    "LastModified": "2017-12-10T06:00:59.725+0000",
    "Handler": "main.lambda_handler",
    "Runtime": "python3.6",
    "Description": "ASKハンズオン執事スキル"
}
```

## lambdaのARNを取得

```
LAMBDA_ARN=$( \
 aws lambda get-function \
  --function-name ${LAMBDA_FUNC_NAME} \
  --query 'Configuration.FunctionArn' \
  --output text
) \
  && echo ${LAMBDA_ARN}
```

### 結果

```
arn:aws:lambda:ap-northeast-1:<ACCOUNT ID>:function:ask-handson-butler-skill
```

## LambdaにASKサービスからの実行を許可する

```
aws lambda add-permission \
  --function-name ${LAMBDA_FUNC_NAME} \
  --statement-id "Statement-ask-cli-butler" \
  --action 'lambda:InvokeFunction' \
  --principal 'alexa-appkit.amazon.com'
```

### 結果

```
{"Statement": "{\"Sid\":\"Statement-ask-cli-butler\",\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"alexa-appkit.amazon.com\"},\"Action\":\"lambda:InvokeFunction\",\"Resource\":\"arn:aws:lambda:ap-northeast-1:304322479775:function:ask-handson-butler-skill\"}"}
```

以上でLambdaの準備が完了です

---

[Lambdaの作成](2_lambda)　　[Skillの作成](3_ASK_CLI)
