# Sonar简介
Sonarqube是一个功能非常强大的代码质量检查、管理的工具。能够识别多种常用的编程语言，并能够通过设置不同的Rule

Sonar是一个代码质量管理的开源工具，它通过插件的形式能够识别常见的多种编程语言（例如Java, C#, PHP, Pythod等）代码质量问题。Sonar可以帮你分析出以下代码质量问题：
1.不遵循代码标准
2.潜在的缺陷
3.代码重复
4.注释率不足或过高
5.糟糕的复杂度分布
6.缺乏单元测试

# 2 Enable Sonar in IDEA
## 2-1 Prepare Sonar server
Download SonarQube 

`https://www.sonarqube.org/downloads/`

Execute Install script 

`sonarqube-7.7\sonarqube-7.7\bin\windows-x86-64`

`StartSonar.bat`

check the process
```
jvm 1    | 2019.06.05 11:12:28 INFO  app[][o.s.a.p.ProcessLauncherImpl] Launch process[[key='ce', ipcIndex=3, logFilenamePrefix=ce]] from [E:\software\sonarqube-7.7\sonarqube-7.7]: C:\Program Files\Java\jre1.8.0_201\bin\java -Djava.awt.headless=true -Dfile.encoding=UTF-8 -Djava.io.tmpdir=E:\software\sonarqube-7.7\sonarqube-7.7\temp -Xmx512m -Xms128m -XX:+HeapDumpOnOutOfMemoryError -cp ./lib/common/*;E:\software\sonarqube-7.7\sonarqube-7.7\lib\jdbc\h2\h2-1.3.176.jar org.sonar.ce.app.CeServer E:\software\sonarqube-7.7\sonarqube-7.7\temp\sq-process1554228997257706753properties
jvm 1    | 2019.06.05 11:12:35 INFO  app[][o.s.a.SchedulerImpl] Process[ce] is up
jvm 1    | 2019.06.05 11:12:35 INFO  app[][o.s.a.SchedulerImpl] SonarQube is up
```

Configure Database:

`sonar.properties中修改数据库连接`

Check the result:

修改完成后打开本地地址:

http://localhost:9000 可以打开网站即安装成功。 <br/>
default account: admin/admin <br/>
You can set up your User/Groups/Permissions lately <br/>
## 2-2 Configure Sonar in IDEA
Install sonarqube plugins

try to use token to do anthentication.

# Enable Sonar in CI/CD
