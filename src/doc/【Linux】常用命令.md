# linux系统软硬件配置查询
## CPU、Mem、disk
**cpu**:  
`cat /proc/cpuinfo`
**Mem**:
`free`
**Disk**:
`fdisk -l`
# 解压缩
### tar
```
tar -cvf log.tar log2012.log    仅打包，不压缩！ 
tar -zcvf log.tar.gz log2012.log   打包后，以 gzip 压缩 
tar -jcvf log.tar.bz2 log2012.log  打包后，以 bzip2 压缩 
```
# 数据查询与解析
## awk
`cat /etc/passwd |awk  -F ':'  '{print }' `

awk工作流程是这样的：读入有'\n'换行符分割的一条记录，然后将记录按指定的域分隔符划分域，填充域，$0则表示所有域,$1表示第一个域,$n表示第n个域。默认域分隔符是"空白键" 或 "[tab]键",所以$1表示登录用户，$3表示登录用户ip,以此类推。
-F指定域分隔符为':'


# system log
## Journalctl
journalctl 用来查询 systemd-journald 服务收集到的日志。systemd-journald 服务是 systemd init 系统提供的收集系统日志的服务
Help
可以通过 man page 和 -h 选项来获得最直接的帮助文档：
```
$ man journalctl
$ journalctl -h
```

### 查看指定时间段的日志
利用 --since 与 --until 选项设定时间段，二者分别负责指定给定时间之前与之后的日志记录。时间值可以使用多种格式，比如下面的格式：

YYYY-MM-DD HH:MM:SS
如果我们要查询 2018 年 3 月 26 日下午 8:20 之后的日志：
```
$ journalctl --since "2018-03-26 20:20:00"
如果以上格式中的某些组成部分未进行填写，系统会直接进行默认填充。例如，如果日期部分未填写，则会直接显示当前日期。如果时间部分未填写，则缺省使用 "00:00:00"(午夜)。秒字段亦可留空，默认值为 "00"，比如下面的命令：

$ journalctl --since "2018-03-26" --until "2018-03-26 03:00"
另外，journalctl 还能够理解部分相对值及命名简写。例如，大家可以使用 "yesterday"、"today"、"tomorrow" 或者 "now" 等。
比如获取昨天的日志数据可以使用下面的命令：

$ journalctl --since yesterday
要获得早上 9:00 到一小时前这段时间内的日志，可以使用下面的命令：

$ journalctl --since 09:00 --until "1 hour ago"

```
### 过滤某个task的日志
systemd 把几乎所有的任务都抽象成了 unit，因此我们可以方便的使用 -u 选项通过 unit 的名称来过滤器日志记录。查看某个 unit 的日志：
```
$ sudo journalctl -u nginx.service
$ sudo journalctl -u nginx.service --since today
```
还可以使用多个 -u 选项同时获得多个 unit 的日志：
```
$ journalctl -u nginx.service -u php-fpm.service --since today
```

### 通过日志级别进行过滤
除了通过 PRIORITY= 的方式，还可以通过 -p 选项来过滤日志的级别。 可以指定的优先级如下：
 0: emerg
1: alert
2: crit
3: err
4: warning
5: notice
6: info
7: debug

$ sudo journalctl -p err
注意，这里指定的是优先级的名称。
### 实时更新日志
与 tail -f 类似，journalctl 支持 -f 选项来显示实时的日志：
```
$ sudo journalctl -f
如果要查看某个 unit 的实时日志，再加上 -u 选项就可以了：

$ sudo journalctl -f -u prometheus.service
只显示最新的 n 行
命令行选项 -n 用来控制只显示最新的 n 行日志，默认是显示尾部的最新 10 行日志：

$ sudo journalctl -n
也可以显示尾部指定行数的日志：

$ sudo journalctl -n 20
下面则是显示 cron.service 服务最新的三行日志：

$ journalctl -u cron.service -n 3
```
