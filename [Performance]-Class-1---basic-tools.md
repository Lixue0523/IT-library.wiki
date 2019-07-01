# top 使用
```
top - 10:47:27 up  5:07,  2 users,  load average: 2.84, 3.33, 2.82
Tasks: 1306 total,   1 running, 1305 sleeping,   0 stopped,   0 zombie
%Cpu(s): 13.1 us,  5.3 sy,  0.0 ni, 81.3 id,  0.0 wa,  0.0 hi,  0.2 si,  0.0 st
KiB Mem : 32002264 total,  3613256 free,  9538300 used, 18850708 buff/cache
KiB Swap: 16383996 total, 16383996 free,        0 used. 21363688 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
11323 root      20   0 2458412 129512  33244 S  25.3  0.4  46:41.50 kubelet
18891 itsma     20   0 4798612 288892  19252 S  25.3  0.9   7:38.63 java
 4847 root      20   0 1878100 140252  25836 S  14.9  0.4  52:45.87 dockerd
12644 itsma     20   0 1691888 601360  47584 S   9.4  1.9  35:08.09 hyperkube
32345 root      20   0 4863812 280976   5512 S   6.2  0.9  24:49.93 ruby.ruby2.1
13659 itsma     20   0 1265192 125016  39772 S   5.5  0.4  16:25.56 hyperkube
```
## top 命令结果-详解
```
top命令的结果分为两个部分：
统计信息：前五行是系统整体的统计信息；
进程信息：统计信息下方类似表格区域显示的是各个进程的详细信息，默认5秒刷新一次。
```
## 统计信息
- 第一行 Top 任务队列信息(系统运行状态及平均负载)，与uptime命令结果相同
```
e.g top - 10:47:27 up  5:07,  2 users,  load average: 2.84, 3.33, 2.82 
第1段：系统当前时间，例如：10:47:27
第2段：系统运行时间，未重启的时间，时间越长系统越稳定。 
格式：up xx days, HH:MM
例如：241 days, 20:11, 表示连续运行了241天20小时11分钟
第3段：当前登录用户数，例如：2 user，表示当前只有2个用户登录
第4段：系统负载，即任务队列的平均长度，3个数值分别统计最近1，5，15分钟的系统平均负载

系统平均负载：单核CPU情况下，0.00 表示没有任何负荷，1.00表示刚好满负荷，超过1侧表示超负荷，理想值是0.7；
多核CPU负载：CPU核数 * 理想值0.7 = 理想负荷，例如：4核CPU负载不超过2.8何表示没有出现高负载
查看CPU核数
   查看物理CPU个数
[root@shc-sma-cd13 ~]# cat /proc/cpuinfo | grep "physical id" | sort | uniq | wc -l
8
  查看每个物理CPU中core的个数(即核数)
[root@shc-sma-cd13 ~]# cat /proc/cpuinfo | grep "cpu cores" | sort | uniq | wc -l
1
```
- 第二行 Tasks 进程相关信息 
```
e.g Tasks: 1306 total,   1 running, 1305 sleeping,   0 stopped,   0 zombie
第1段：进程总数，例如：Tasks: 1306 total, 表示总共运行1306个进程
第2段：正在运行的进程数，例如：1 running,
第3段：睡眠的进程数，例如：1305 sleeping,
第4段：停止的进程数，例如：0 stopped,
第5段：僵尸进程数，例如：0 zombie
```
- 第三行 Cpus CPU相关信息
```
e.g %Cpu(s): 13.1 us,  5.3 sy,  0.0 ni, 81.3 id,  0.0 wa,  0.0 hi,  0.2 si,  0.0 st
第1段：us 用户空间占用CPU百分比，例如：Cpu(s): 12.7%us,
第2段：sy 内核空间占用CPU百分比，例如：8.4%sy,
第3段：ni 用户进程空间内改变过优先级的进程占用CPU百分比，例如：0.0%ni,
第4段：id 空闲CPU百分比，例如：77.1%id,
第5段：wa 等待输入输出的CPU时间百分比，例如：0.0%wa,
第6段：hi CPU服务于硬件中断所耗费的时间总额，例如：0.0%hi,
第7段：si CPU服务软中断所耗费的时间总额，例如：1.8%si,
第8段：st Steal time 虚拟机被hypervisor偷去的CPU时间（如果当前处于一个hypervisor下的vm，实际上hypervisor也是要消耗一部分CPU处理时间的）
```
- 第四行 Mem 内存相关信息
```
e.g KiB Mem : 32002264 total,  3613256 free,  9538300 used, 18850708 buff/cache
第1段：物理内存总量，例如：Mem: 12196436k total,
第2段：使用的物理内存总量，例如：12056552k used,
第3段：空闲内存总量，例如：Mem: 139884k free,
第4段：用作内核缓存的内存量，例如：64564k buffers
```
- 第五行 Swap 交换分区相关信息
```
e.g KiB Swap: 16383996 total, 16383996 free,        0 used. 21363688 avail Mem
第1段：交换区总量，例如：Swap: 2097144k total,
第2段：使用的交换区总量，例如：151016k used,
第3段：空闲交换区总量，例如：1946128k free,
第4段：缓冲的交换区总量，3120236k cached
```
## 进程信息
```
在top命令中按f按可以查看显示的列信息，按对应字母来开启/关闭列，大写字母表示开启，小写字母表示关闭。带*号的是默认列。
e.g 
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
11323 root      20   0 2458412 129512  33244 S  25.3  0.4  46:41.50 kubelet
详细交互指令：h / ? 可显示帮助界面
```
select sort filed.
click F, then select according the hint info.看到每一列的含义，及选择怎样排序和显示
[top-h]

## top  常用命令参数
```
 top -n 1 查看一次结果
 top -b -n 1 查看所有的进程，之后可以根据需要分析处理了。
 top -n 1 | head -9 显示前9行
```
# sysstat 使用
统计系统的各种资源占用情况。
查看是否已经安装： yum list sysstat

配置sysstat的获取频率
[root@shc-sma-cd13 etc]# cat cron.d/sysstat
change to */1 * * * * root /usr/lib64/sa/sa1 1 1   
```
# Run system activity accounting tool every 10 minutes
*/10 * * * * root /usr/lib64/sa/sa1 1 1 
# 0 * * * * root /usr/lib64/sa/sa1 600 6 &
# Generate a daily summary of process accounting at 23:53
53 23 * * * root /usr/lib64/sa/sa2 -A
```
数据存储在： 
/var/log/sa
解析数据
## CPU负载
sar -q -f sa24 查看负载情况
```
11:30:02 AM   runq-sz  plist-sz   ldavg-1   ldavg-5  ldavg-15   blocked
11:40:01 AM         2      4723      3.88      3.54      3.19         0
11:50:01 AM         2      4729      1.92      2.43      2.81         0
12:00:01 PM        16      4728      2.29      2.32      2.56         0
12:10:01 PM         4      4721      2.27      2.36      2.45         0
```
runq-sz: Run queue length(number of tasks waiting for run time)。等待执行的任务队列长度，越长越严重
plist-sz: Number of tasks in the task list.队列中的任务总数
ldavg-1: System load average for the last minute. The load average is calculated as the average number of runnable or running tasks(R state), and the number of tasks in uninterruptible sleep( D state) over the specified interal. 1分钟、5分钟、15分钟内系统负载描述（通过不同的间隔，可以看出趋势）。值是执行中的任务和等待执行的任务的平均值得到的。
sar -p -f sa25 查看占用百分比
```
11:30:02 AM     CPU     %user     %nice   %system   %iowait    %steal     %idle
11:40:01 AM     all     11.58      0.06      5.83      0.08      0.00     82.45
11:50:01 AM     all     11.52      0.05      5.85      0.07      0.00     82.50
12:00:01 PM     all     11.22      0.06      5.74      0.07      0.00     82.92

```
nice: 
%iowait : 等待IO
%steal ： 等待CPU
%idle CPU处于空闲状态时间比例。一般而言，idel + user + nice 约等于100%
## 内存情况
 sar -r -f sa24  | head -8 查看内存
Linux 3.10.0-957.5.1.el7.x86_64 (shc-sma-cd13.hpeswlab.net)     06/24/2019      _x86_64_        (8 CPU)

05:40:48 AM       LINUX RESTART

05:50:01 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
06:00:01 AM  18264456  13737808     42.93      2112  11694772   7284732     15.06   8962828   3709716    833704
06:10:01 AM  14250636  17751628     55.47      2112  14220040  12811344     26.48  12655200   3797940    119736
06:20:01 AM  13124632  18877632     58.99      2112  14579720  14471608     29.91  13458744   4042760       184

%memused： 已经使用的
%commit ： 预计还需要的
kbbuffers、kbcached 为了提高文件读取性能的磁盘缓存。kbbuffers是对磁盘块的缓存，kbcached 是对磁盘文件的缓存。

 sar -B -f sa24

11:30:02 AM  pgpgin/s pgpgout/s   fault/s  majflt/s  pgfree/s pgscank/s pgscand/s pgsteal/s    %vmeff
11:40:01 AM      1.88    263.98  22693.43      0.00  14030.96      0.00      0.00      0.00      0.00

 pgpgin/s pgpgout/s 内存的换页，内存的东西和磁盘换进换出。因为磁盘速度慢于内存，如果比较大，说明磁盘读写频繁，I/O 会受到冲击。
 fault/s 缺页数。 缺页，某一部分的数据不在内存里，而在磁盘中，需要调取。 

sar -W -f sa24
11:30:02 AM  pswpin/s pswpout/s
11:40:01 AM      0.00      0.00
越多，系统负载越重。
## IO情况
sar -b -f sa24
11:30:02 AM       tps      rtps      wtps   bread/s   bwrtn/s
11:40:01 AM     38.82      0.05     38.78      3.75    527.97
11:50:01 AM     38.85      0.05     38.80      3.88    535.60
tps: 每秒钟，物理设备I、O请求次数
rtps: 每秒钟，从物理设备读入的请求次数
wtps：每秒钟，从物理设备写入的请求次数
bread/s: 每秒钟，从物理设备读入的数据量，单位 块/s
bwritn/s: 每秒钟，向物理设备写入的数据量，单位 块/s

sar -d -f sa24

02:30:01 PM       DEV       tps  rd_sec/s  wr_sec/s  avgrq-sz  avgqu-sz     await     svctm     %util
02:40:01 PM    dev8-0     40.89      0.00    636.06     15.56      0.10      2.57      0.60      2.44

rd_sec/s： 每秒读入扇区的次数
avgrq-sz: 平均每次设备I/O 操作的数据大小
avgqu-sz： 磁盘请求队列的平均长度
%util： I/O 请求占CPU的百分比，比例越大，说明越饱和。大部分CPU用于处理I/O 了。

## sysstat网络监控

 sar -n DEV -f   sa24
07:20:01 AM     IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s
07:30:01 AM vethfc097bac     11.57     11.74      2.50      4.58      0.00      0.00      0.00
07:30:01 AM      cni0    113.55    113.87     21.06     91.59      0.00      0.00      0.00
07:30:01 AM veth8c966175      2.82      3.85      1.51      0.40      0.00      0.00      0.00

rxpck/s ：每秒接收的数据包
rxcmp/s ：每秒接收的压缩数据包

DEV显示网络接口信息，EDEV显示关于网络错误的统计数据
NFS统计活动的NFS客户端的信息
NFSD统计NFS服务器的信息，SOCK显示套接字的信息，ALL显示所有5个开关。 




