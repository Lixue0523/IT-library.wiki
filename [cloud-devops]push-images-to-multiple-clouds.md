# task requirements
Usecases:

1. As a user, I can transfering images of given CDF build and suite metadata from artifactory to AWS ECR with a given org name.

2. As a user, I can transfering images of given CDF build and suite metadata from artifactory to Azure ACR with a given org name.

3. As a user, I can transfering images of given CDF build and suite metadata from artifactory to GCP GCR with given org name.

4. As a user, I can transfering images of given CDF build and suite metadata from artifactory to Dockerhub with given org name.

5. As a user, I can transfer iamges of given CDF build and suite metadata from artifactory to different registries simultaneously.
# Figure out the flow.
How:

1. figure out image-set.json including all image-name:{image-tag} info for the project.

2. log in different clouds with credentials.(authentication method is different at different cloud )

3. retag images which get from source, then pushed to cloud repo.

# key implements
## step1 获得project当天的image信息,处理获得image-set.json
```
   def now = new Date()
   dailyTag = now.format("yyMMdd")
 suiteMetadata = "ftp://{ftp-server}/dailyMetaData/itsma-xx-metadata-${dailyTag}.tgz"
```
## step2 获取各个cloud的credentials
### for AWS ECR
AWS不使用用户名、密码的形式，直接登录到ECR。而是在slave环境中进行配置。然后，使用aws (client) 去获取密码。

**环境中配置aws credentials ：~/.aws/credentials**

```
[root@{host} .aws]# pwd
/root/.aws
[root@host .aws]# cat credentials
[default]
aws_access_key_id = AKIAIJ7W3H**TTRHSMDNQ
aws_secret_access_key = GV4BZPGmlixBJ3n4o**CnqIEoZ+7Bq+N3Iu33ierj

```
**环境中安装aws-ctl**
```
   curl https://s3.amazonaws.com/aws-cli/awscli-bundle.zip -o awscli-bundle.zip
   unzip awscli-bundle.zip
   sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/bin/aws

```
获取用户名、密码:
```
   targetUser = sh returnStdout: true, script: "aws ecr get-login --no-include-email --region ${region} | awk '{print \$4}'"
  targetPassword = sh returnStdout: true, script: "aws ecr get-login --no-include-email --region ${region} | awk '{print \$6}'"
  targetRegistry = sh returnStdout: true, script: " aws ecr get-login --no-include-email --region ${region} | awk '{print \$7}'| awk -F/ '{print \$3}'"
```
note: AWS login ECR的official doc: https://docs.aws.amazon.com/zh_cn/AmazonECR/latest/userguide/ECR_AWSCLI.html

### for Azure 
Azure的登录，可直接采用用户名、密码的形式. 该credentials可以通过存储在Jenkins credential中，提高安全性。
### for GCP
GCP的登录方式有多种。
这里考虑其中两种：

**长期密码登录：json key file**

For example:
```
cat keyfile.json | docker login -u _json_key --password-stdin https://[HOSTNAME]
where [HOSTNAME] is gcr.io, us.gcr.io, eu.gcr.io, or asia.gcr.io.

Or, for older Docker clients which don't support --password-stdin:

docker login -u _json_key -p "$(cat keyfile.json)" https://[HOSTNAME]
```
**短期密码登录：**

install cloud SDK, reference: 
https://cloud.google.com/sdk/docs/downloads-yum?hl=zh-cn

当你 运行 gcloud init 以开始：

gcloud init

之后，需要在机器中，配置你的账号信息。并且要通过交互性的方式，获得一次性token验证身份，以实现本次配置。 配置了Google account, 配置了default的project。 这样执行GCP的命令时，可以指定到默认的GCP，并且有权限。
```
# Set up docker login using short-term access token (see https://cloud.google.com/container-registry/docs/advanced-authentication#access_token for details)
docker login -u oauth2accesstoken -p "$(gcloud auth print-access-token)" https://gcr.io
```

## 基本步骤
```
docker pull
docker retag
docker push
```
## 实现并行
利用jenkins  parallel

```
      def tasks = [:]
                       for(def int i=0; i < cloudItems.size();i++){
                            String item = cloudItems[i]
                            if (params[item]) {
                                tasks[item] = {
                                    build job: 'push-images-single-cloud',
                                            parameters: [
                                                    string(name: 'cdf_byok_zip', value: ""),
                                                    string(name: 'suite_Metadata', value: ""),
                                                    string(name: 'sourceOrgname', value: "hpeswitomsandbox"),
                                                    string(name: 'targetOrgname', value: "hpeswitomsandbox"),
                                                    string(name: 'cloudName', value: "${item}")
                                            ]
                                }

                            }
                        }
                        parallel tasks


parallel 也可以实现对代码段的并行实现。
```
note： 
https://jenkins.io/blog/2017/09/25/declarative-1/

# improvements
## security
**problem**: credential shouldn't show as plain text.

**solution**: store credential using "Jenkins credentials"

https://jenkins.io/zh/doc/book/using/using-credentials/

```
为了最大限度地提高安全性，在Jenins中配置的 credentials 以加密形式存储在Jenkins 主节点上（用Jenkins ID加密），并且只能通过 credentials ID在Pipeline项目中获取

这最大限度地减少了向Jenkins用户公开credentials真实内容的可能性，并且阻止了将credentials复制到另一台Jenkins实例
```
jenkins中的配置：
```
在 System 中， 点击 Global credentials (无限制) 链接以访问默认域。

点击左侧的 添加 Credentials 。
注意: 如果此默认域中没有 credentials，你也可以点击 添加某些 credentials 链接 (与点击 添加 Credentials 相同).

在 Kind 字段中，选择要添加的 credentials类型 。

在 Scope 字段中，选择：

Global - 如果要添加的credential用于管道项目/项目，选择此项将crendential应用于管道项目/项目“对象”及其所有子对象

System - 如果要添加的credential用于Jenkins实例本身与系统管理功能（例如电子邮件认证，代理连接等）交互。 选择此选项会将crendential的应用于单个对象。

将credentials 本身添加到所选择的credentials类型的相应字段中：

Secret text - 复制加密文本到 Secret 字段中. e.g API token 可添加此处

Username and password - 在对应字段指定credential 的 Username 和 Password

在 ID 字段中，指定一个有意义的credential ID - 例如 jenkins-user-for-xyz-artifact-repository 。 您可以使用大写或小写字母作为凭证ID，也可以使用任何有效的分隔符。但是，为了Jenkins实例上所有用户利益，最好使用统一的约定来指定credential ID
注意: 该字段是可选的。 如果您没有指定值, Jenkins 则Jenkins会分配一个全局唯一ID（GUID）值。请记住，一旦设置了credential ID，就不能再进行更改。
```
**code in jenkins:**
```
define : at pipeline level.
    environment {
        AZURE_CREDENTIAL_CREDS = credentials('azure_credential')
        GITHUB_API_ACCESS_KEY = credentials('github_api_token')
        SHC_ART_CREDENTIAL_CREDS = credentials('shcartifactory_user_pwd')
    }

used as this:
  sourceUser = env.SHC_ART_CREDENTIAL_CREDS_USR
  sourcePassword = env.SHC_ART_CREDENTIAL_CREDS_PSW

github_token = env.GITHUB_API_ACCESS_KEY

```
note: for 带密码的用户名
```
当在 environment 指令中设置凭据环境变量时：你只定义了BITBUCKET_COMMON_CREDS 

environment {
    BITBUCKET_COMMON_CREDS = credentials('jenkins-bitbucket-common-creds')
}
这实际设置了下面的三个环境变量：你可以使用下面三个环境变量，获取想要的值。

BITBUCKET_COMMON_CREDS - 包含一个以冒号分隔的用户名和密码，格式为 username:password。

BITBUCKET_COMMON_CREDS_USR - 附加的一个仅包含用户名部分的变量。

BITBUCKET_COMMON_CREDS_PSW - 附加的一个仅包含密码部分的变量。
```
## send Email out.

```
 catch (e) {
            def body = """
                 <p><font color='red' size='5'>Failed Pipeline: ${currentBuild.fullDisplayName}</font></p> <br>
                 <p>    Something is wrong with ${env.BUILD_URL} </p>
                 <p> ${e} </p>
                """
            emailext to: "${params.adminReceivers}",
                    subject: "Your managed pipeline Failed",
                    body: body,
                    mimeType: "text/html"
        }
```




