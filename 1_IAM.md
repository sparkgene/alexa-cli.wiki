# Lambdaで利用するRoleを作成します

作業ディレクトリは、 `alexa-cli/` です。

## デフォルトプロファイルの設定

```
export AWS_DEFAULT_PROFILE='<IAMのフル権限を許可されたプロファイル>'
```

## Role名の設定

```
IAM_ROLE_NAME='ask_cli_lambda_role'
```

## Roleデータの確認

```
cat iam/lambda_role.json
```

## Roleの作成

### コマンド

```
aws iam create-role \
  --role-name ${IAM_ROLE_NAME} \
  --assume-role-policy-document file://iam/lambda_role.json
```

### 結果

```
{
    "Role": {
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Action": "sts:AssumeRole",
                    "Sid": "",
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "lambda.amazonaws.com"
                    }
                }
            ]
        },
        "RoleId": "xxxxxxxxxxxxxxxxxxxx",
        "CreateDate": "2017-12-10T05:31:32.700Z",
        "RoleName": "ask_cli_lambda_role",
        "Path": "/",
        "Arn": "arn:aws:iam::<ACCOUNT ID>:role/ask_cli_lambda_role"
    }
}
```

## ARNの取得

```
LAMBDA_ROLE_ARN=$( \
 aws iam get-role \
   --role-name ${IAM_ROLE_NAME} \
   --query 'Role.Arn' \
   --output text
) \
  && echo ${LAMBDA_ROLE_ARN}
```

### 結果

```
arn:aws:iam::<ACCOUNT ID>:role/ask_cli_lambda_role
```

## Policyのアタッチ

提供されているPolicyを利用します。

### PolicyのARNを変数に格納

```
LAMBDA_BASIC_ROLE_POLICY='arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole'
```

### Policyの確認

```
aws iam get-policy \
--policy-arn ${LAMBDA_BASIC_ROLE_POLICY}
```

#### 結果

```
{
    "Policy": {
        "PolicyName": "AWSLambdaBasicExecutionRole",
        "Description": "Provides write permissions to CloudWatch Logs.",
        "CreateDate": "2015-04-09T15:03:43Z",
        "AttachmentCount": 2,
        "IsAttachable": true,
        "PolicyId": "xxxxxxxxxxxxxxxxxxxxxxx",
        "DefaultVersionId": "v1",
        "Path": "/service-role/",
        "Arn": "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole",
        "UpdateDate": "2015-04-09T15:03:43Z"
    }
}
```

### RoleへPolicyのアタッチ

```
aws iam attach-role-policy \
  --role-name ${IAM_ROLE_NAME} \
  --policy-arn ${LAMBDA_BASIC_ROLE_POLICY}
```

### RoleにアタッチされているPolicyを確認

```
aws iam list-attached-role-policies \
--role-name ${IAM_ROLE_NAME}
```

#### 結果

```
{
    "AttachedPolicies": [
        {
            "PolicyName": "AWSLambdaBasicExecutionRole",
            "PolicyArn": "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
        }
    ]
}
```

以上でRoleの準備は終了です。

---

[Home](Home)　　[Lambdaの作成](2_lambda)
