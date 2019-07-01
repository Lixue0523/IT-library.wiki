# tool: fio
```
 fio -filename=/root/test -direct=1 -iodepth 1 -thread -rw=randrw -ioengine=psync -bs=16k -size 2G -numjobs=10 -runtime=30 -group_reporting -name=mytest

```
 iops
体现磁盘速度
