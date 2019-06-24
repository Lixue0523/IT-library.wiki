# top 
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
# sysstat
