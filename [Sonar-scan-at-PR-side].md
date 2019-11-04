# 背景

对于github中repo的code，我们希望有一定的衡量标准，所以利用sonar定期的获取了整个project的coverage，bugs等信息。

但在目前，code数量比较大，尤其是当前coverage比较低的情况，整体的metrics(coverage, bugs)的信息， 不能帮助我们决定当前的code是否是合格的代码。

合格的代码（Quality gate: 较高的UT coverage，没有较为严重的bug  --各team应该根据自己的情况进行定义）

# 具体实现步骤

## step1:Jenkins与Github集成 
webhook配置
 When one of those events is triggered, we'll send a HTTP POST payload to the webhook's configured URL.
PR提出及comments，会发events到jenkins
https://{jenkins-server-FQDN}:5443/jenkins/ghprbhook/


## step2: 获取所有的 Files Changed List by calling GitHub API.
```def command = "curl -X GET https://github.houston.softwaregrp.net/api/v3/repos/${repo}/pulls/${prNum}/files -H 'Authorization: Bearer ${token}' "
   def response = sh(script: command, returnStdout: true)
```
## step3: trigger sonar to scan repo code.(pr/{$prNum/merge} and analytics. 
Jenkins中调用本地server的job
```
stage("step2: trigger sonar scan at the repo") {
            steps {
                // disable send report for the job
                build job: 'lixue-SMA-deployer-base-SONAR',
                        parameters: [
                                string(name: 'BRANCH', value: "pr/${prNum}/merge"),
                                string(name: 'projectVersion', value: "PR-${prNum}"),
                                booleanParam(name: 'sendReport', value: false),
                                string(name: 'reportReceivers', value: ""),
                                string(name: 'adminReceiver', value: "")
                        ]
            }
        }
```
## step4 : get component matrics for file one by one 
(e.g xx.pom,  xxTest.java, xx.configmap) and get xx.java files sonar metrics value one by one.
对于sonar scan有一定的侧重点，关注在java类型的功能性代码文件。
```
component = "${projectName}:${file}"
                            def temp = sh(script:"curl -X GET \'${sonarHost}/api/measures/component?component=${component}&metricKeys=${keys}\'",returnStdout: true)
```
## step5: send Email and mark job status.
```
whether to succeed or fail, the job will send a report to the author(def author =bPullAuthorEmail+prbTriggerAuthorEmail) with a detailed report sent out.
```
PPT presentation:
https://github.com/Lixue0523/IT-library/blob/master/src/document/FexEx-LiXue-QualityKeeper-at-PR-side.pptx'

# 难点
# 学习启发
## 尽量参考官方的文档
尤其关于API的操作，在官方文档下部一般有API的针对性说明，以确定方向。

github关于API的一系列操作： https://developer.github.com/v3/pulls/

sonarQube的API文档： http://{sonarServer-FQDN}:9000/web_api



