# 背景
对于github中repo的code，我们希望有一定的衡量标准，所以利用sonar定期的获取了整个project的coverage，bugs等信息。
但在目前，code数量比较大，尤其是当前coverage比较低的情况，整体的metrics(coverage, bugs)的信息， 不能帮助我们决定当前的code是否是合格的代码。
合格的代码（Quality gate: 较高的UT coverage，没有较为严重的bug  --各team应该根据自己的情况进行定义）
# 实现方案
repo owner, definite QualityGate for the repo.
when any xx.java breaks the rule, the job will fail and with detailed report send out.

step1：(触发条件- 可以自定义） 当用户提交PR、修改PR的时候（or comments with phase "sonar"），触发QualityKeeper job
configure as webhook at repo side and job side.
step2: 获取所有的 Files Changed List by calling GitHub API.
```
```
step3: trigger sonar to scan repo code.(pr/{$prNum/merge} and analytics. 
step4: skipped some files (e.g xx.pom,  xxTest.java, xx.configmap) and get xx.java files sonar metrics value one by one.
step5: send Email and mark job status.
whether to succeed or fail, the job will send a report to the author(def author =bPullAuthorEmail+prbTriggerAuthorEmail) with a detailed report sent out.
# 难点
# project应用