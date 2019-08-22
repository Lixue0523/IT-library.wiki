# 需求说明
1-提交到 patch branch的PR要做校验 <br />
2-PR 中不能修改和版本信息有关的文件
# 方案选择
github 提供两种hook的方式
## git hooks
#### 客户端hooks:
查看项目的.git/hooks文件，里面有很多的hooks脚本。默认是disable的状态，enable的情况下，可在git的操作流中，进行调用，以允许or阻止。根据策略需求，选择合适的脚本。
[[src/pictures/webhook/githooks.png]]

例如： pre-push
```
pre-push 钩子会在 git push 运行期间， 更新了远程引用但尚未传送对象时被调用。 它接受远程分支的名字和位置作为参数，同时从标准输入中读取一系列待更新的引用。 你可以在推送开始之前，用它验证对引用的更新操作（一个非零的退出码将终止推送过程）。
```
优点： 在客户端进行控制，用户提交代码的源头进行验证与提醒，更早更快速。 <br/>
缺点： 由于控制在本地.git/hooks 脚本中，client用户对脚本进行修改，或disable,可绕过校验。不适合要求强制的策略。<br />
#### 服务端hooks:
除了客户端钩子，作为系统管理员，你还可以使用若干服务器端的钩子对项目强制执行各种类型的策略。 这些钩子脚本在推送到服务器之前和之后运行。 推送到服务器前运行的钩子可以在任何时候以非零值退出，拒绝推送并给客户端返回错误消息，还可以依你所想设置足够复杂的推送策略。
脚本存放：需要提交脚本到Github Server服务器上。 <br />
适用范围： 公司强策略的执行
Code Freeze的时候不准提交代码等。适用不和project,不和业务逻辑绑定的策略。
[[src/pictures/webhook/github-Pre-receive.png]]

例如：post-receive
```
处理来自客户端的推送操作时，最先被调用的脚本是 pre-receive。 它从标准输入获取一系列被推送的引用。如果它以非零值退出，所有的推送内容都不会被接受。 你可以用这个钩子阻止对引用进行非快进（non-fast-forward）的更新，或者对该推送所修改的所有引用和文件进行访问控制。
```
FYI: `https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks`
## webhook
### 原理
前提理解：
传统的Rest Api，一般用get、post的方式提交数据给服务器，也用来获取服务器的数据。而这些Rest Api是客户端主动向服务器拿取数据的，只是‘单方面’的操作。

后来自然而然出现了轮询、websocket等技术，让服务器‘主动’通知客户端做出改变。
webhook就是web服务使用Http Post请求为其它服务提供实时信息的一种方式。
一个 webhook 会在它调用时就传递数据到其它的应用，这表明你可以立即得到数据。这让使用了 webhook 的生产者和消费者都变的更有效率

github这边，允许用户定义很多的hook, 监控repo上PR提交，push，comment等行为，有这种行为，就立即发送payload到客户端。
jenkins这边，如果订阅了github这边的hook，会收到payload。当满足触发job的条件，会执行jenkins job的工作。

webhook的类型：
github上可创建多种hook类型，有固定的格式要求。选择合适的hook， bonded with jenkins server. 不同的hook，对应的服务器端返回的payload信息不一样，满足不同的需求。
### github配置

[[src/pictures/webhook/github-Hooks.png]]
edit/create a new hook

[[src/pictures/webhook/webhook-partA.png]]
For the secret, it is "token" someone can send githubApi. You can create by Settings->Developer settings->Personal access tokens
select individual events

[[src/pictures/webhook/webhook-partB.png]]
All "Recent Deliveries"

[[src/pictures/webhook/webhook-partC.png]]
Payloads will return to the client

[[src/pictures/webhook/webhook-partD.png]]
You can get some payloads information as "Parameters" in Jenkins job

[[src/pictures/webhook/jenkins-partA.png]]
### Jenkins 配置
Combine job with certain Project (repo link)

[[src/pictures/webhook/jenkins-partB.png]]
Configure Server API (github APi)
** Build Triggers中来控制job 谁、什么时候、如何触发**
[[src/pictures/webhook/jenkins-configurationA.png]]

"Trigger phrase" 通过github 的PR的comments中输入关键字来触发job

"List of organizations Their members will be whitelist" : 确定提PR的用户所在的组，当没有配时，PR无法触发该job，因为without owner's PR in the list.

[[src/pictures/webhook/jenkins-configuration-BuildTrigger.png]]
"Whitelist Target Branches" : regex to filter trigger condition when PR base is patch. (related with requirements"
Configure Name for the job showed in CI.
[[src/pictures/webhook/github-jenkins.png]]
[[src/pictures/webhook/jenkins-configuration-TriggerSetup.png]]

### jenkins脚本
handle Exception:
```
@NonCPS
def parseJsonText(def jsonText){
    new groovy.json.JsonSlurperClassic().parseText(jsonText)
}
```
pattern validation
```
 def  hotFixPattern = ~ /release-(.*)-patch/;
                    def result =  hotFixPattern.matcher(targetBranch).matches()
```
rest API 
```
 def command = "curl -X GET https://github.houston.softwaregrp.net/api/v3/repos/${repo}/pulls/${prNum}/files -H 'Authorization: Bearer ${token}' "
                    def response = sh(script: command, returnStdout: true)
```
成功or失败退出
成功： return; (I ever tried to use sh 'exit 0', but the process is not stopped.)
失败： sh 'exit 1'   

### workflow 理解
`1- 在repo上提交了一个PR， pr base对象是“patch”` <br />
`2- 提PR的这个动作，触发了github这边的钩子，发送消息到了jenkins job` <br />
`3- jenkins job 根据Build Trigger，确定是否出发；如果满足条件，触发该job，根据payload 获取对应的信息到parameters中，` <br />
`4- job根据jenkins groovy脚本，进行更复杂的工作。` <br />