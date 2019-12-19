# TLS基本了解
TLS的基本工作方式是，客户端使用非对称加密与服务器进行通信，实现身份验证并协商对称加密使用的密钥，然后对称加密算法采用协商密钥对信息以及信息摘要进行加密通信，不同的节点之间采用的对称密钥不同，从而可以保证信息只能通信双方获取。

# peformance方案
## 功能分析 
Cluster和PG之间使用TLS进行加密通信，创建连接时步骤增多。连接过程中对信息需要加密、解密，考虑transaction场景response time的变化。
Cluster基于k8s集群进行搭建，对于Nodes的性能影响，或关键资源(e.g Pod)的影响进行分析
### 关注点
1. LoadRunner 执行业务测试场景，关注transaction Response Time变化
2. heapster进行Node、Pod资源的监控
3. PG整体的压力，使用nmon对PG进行监控，关注CPU及Mem的变化。
### 环境准备要求
测试点的独立性：保证单独变量，Cluster和PG之间，Enable SSL/nonSSL<br />
其余条件： CLuster的版本、PG的版本、安装的机器、测试的机器及版本一致。

# peformance实现
## 被测环境准备
SET#1: Install Cluster + PG nonSSL

SET#2: reconfigure Cluster with PG - using SSL.

for PG:
数据库服务器进行适当的调整，来开启SSL和生成证书。然后，在客户端(Cluster)机器上创建和添加证书
- generate SSL cert
- configure in PG postgresql.conf & pg_hba.conf
```
 修改ssl mode 为on，设置ssl_ca_file为root.crt 
 修改pg_hba.conf文件，新增ssl认证连接的规则 
```
重启postgresql,使配置生效
refrence link: https://blog.csdn.net/zhu4674548/article/details/71248365

for Cluster:
 change configuration and make it works. depends on products design.
## LoadRunner脚本准备
### Virtual User Generator
进行脚本录制、参数化、调试，直到可以在当前环境Passed所有场景
多个脚本，可以保存为一个solution
#### 调试技巧
- 开启合适的logLevel： Runtime Settings-> Extended log->(check Parameter substitution) 可以查看参数化的变量的替换
- failed在指定的步骤，打断点+check Snapshot+真实环境replay（进行请求对比）+F1查看函数使用说明
#### 个人总结
- 脚本测试不同的cluster的version，因为产品的变化，脚本一般会有较大改动，所以loadrunner脚本要进行很好的版本管理与控制。（e.g ？？用什么进行管理呢？？）
- 测试数据的重要性： 基于测试系统，测试前参照业务场景，数据的准备要考虑到。不同的测试数据及测试数据的结构，测试结果可能有较大的差距。
- 测试脚本要有好的灵活性，尽可能参数化- 减少机器差异+数据差异，需要进行脚本调试的effort。
- 添加适当的transaction，以更好的将脚本对应到业务场景，方便调试。lr_start_transaction("Post");	
### Virtual User Generator
设计测试场景scenario，打开测试的脚本（*.lrs）
Design module：设计Scenario Schedule,来控制start多少User，执行时间，User以怎样的频率起停。
start> 开始按照schedule进行并发用户的测试；
Results->Results Settings进行生成报告路径的配置及报告名称，也可根据当前配置之后自动生成报告。
### LoadRunner Analysis
打开*.lrr进行测试报告的分析。
Graph->控制查看，关注的performance点。
Reports-> HTML Report可以生成更好编辑和复制的报告结果。
Properties-> Filter可以控制筛选条件，控制时间段、时间间隙的结果。

## heapster监控
Heapster是容器集群监控和性能分析工具，支持Kubernetes和CoreOS。
### heapter的配置
参考官方文档
https://github.com/kubernetes-retired/heapster/blob/master/docs/influxdb.md
- 准备monitor node，获取官方yamls进行适当修改
- 把该monitor node加到cluster中，kubectl create -f *.yaml进行资源创建
### heapter的使用
配置grafana as k8s service,export NodePort. Then you can access by http://{monitorNode}:{NodePort}/
you can get Cluster/Pod resources details.
refrence link:

MF link: https://rndwiki.houston.softwaregrp.net/confluence/pages/viewpage.action?title=System+Resource+Monitoring+with+Influxdb-heapster-grafana+Stack&spaceKey=SM
https://jimmysong.io/posts/kubernetes-heapster-installation/

## PG监控nmon
使用nmon进行监控，很方便的小工具。
official link: http://nmon.sourceforge.net/pmwiki.php
nmon是开源工具，可以直接调用脚本，获取监控数据。然后，使用
### 数据采集
```
 ./nmon_x86_rhel4 –F test.nmon  -s 30 –c 100
-s是采样频率，隔多长时间收集一次，这里我指定的是30秒一次；
-c是采样次数，一共要收集多少次，这里我指定的是100次
```

nohup ./nmon_x86_64_centos7 -s 60 -c 120 -F medium1000bm.nmon &
### 数据分析
生成的文件用分析器打开后会自动分析出结果，把结果保存到一个excel中就可以了,获取了常用的几乎所有数据，并图形化显示
