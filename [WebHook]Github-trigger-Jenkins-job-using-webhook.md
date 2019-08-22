# 需求说明
1-提交到 patch branch的PR要做校验 </br>
2-PR 中不能修改和版本信息有关的文件
# 方案选择
github 提供两种hook的方式
## git hooks
客户端hooks:
查看项目的.git/hooks文件，里面有很多的hooks脚本。默认是disable的状态，enable的情况下，可在git的操作流中，进行调用，以允许or阻止。根据策略需求，选择合适的脚本。
例如： pre-push
```
pre-push 钩子会在 git push 运行期间， 更新了远程引用但尚未传送对象时被调用。 它接受远程分支的名字和位置作为参数，同时从标准输入中读取一系列待更新的引用。 你可以在推送开始之前，用它验证对引用的更新操作（一个非零的退出码将终止推送过程）。
```
优点： 在客户端进行控制，用户提交代码的源头进行验证与提醒，更早更快速。
缺点： 由于控制在本地.git/hooks 脚本中，client用户对脚本进行修改，或disable,可绕过校验。不适合要求强制的策略。
服务端hooks:
除了客户端钩子，作为系统管理员，你还可以使用若干服务器端的钩子对项目强制执行各种类型的策略。 这些钩子脚本在推送到服务器之前和之后运行。 推送到服务器前运行的钩子可以在任何时候以非零值退出，拒绝推送并给客户端返回错误消息，还可以依你所想设置足够复杂的推送策略。
脚本存放：需要提交脚本到Github Server服务器上。 
适用范围： 
公司强策略的执行，
Code Freeze的时候不准提交代码等。适用不和project,不和业务逻辑绑定的策略。
【picture】
例如：post-receive
```
处理来自客户端的推送操作时，最先被调用的脚本是 pre-receive。 它从标准输入获取一系列被推送的引用。如果它以非零值退出，所有的推送内容都不会被接受。 你可以用这个钩子阻止对引用进行非快进（non-fast-forward）的更新，或者对该推送所修改的所有引用和文件进行访问控制。
```
FYI: `https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks`
## webhook
### 原理
### github配置
### jenkins 配置
Build Triggers: 来控制job运行的时机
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


github相关知识：

### workflow 理解
