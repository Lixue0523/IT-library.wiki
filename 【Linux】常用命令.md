# linux系统软硬件配置查询
## CPU、Mem、disk
**cpu**:  
`cat /proc/cpuinfo`
**Mem**:
`free`
**Disk**:
`fdisk -l`
## 解压缩
### tar
```
tar -cvf log.tar log2012.log    仅打包，不压缩！ 
tar -zcvf log.tar.gz log2012.log   打包后，以 gzip 压缩 
tar -jcvf log.tar.bz2 log2012.log  打包后，以 bzip2 压缩 
```

```
范例三：将 /tmp/etc.tar.gz 文件解压缩在 /usr/local/src 底下
[root@linux ~]# cd /usr/local/src
[root@linux src]# tar -zxvf /tmp/etc.tar.gz
```

## sed /awk/
### awk 
-- trim the workspace <br />

`kubectl get configmap xxx  -o custom-columns=:.data.key_name  -n {{ namespace_output.stdout }} | awk '{if(!="") print}'`

-- get the last part by the delimiter <br />
` kubectl get deployment  xxx -n {{ namespace_output.stdout }} -o yaml  | grep  "kubernetes-vault-init" | awk -F ":" '{print $NF}'`
### grep 
-- get the next line of the location.

 grep -A 1

` kubectl get deployment  xxx -n {{ namespace_output.stdout }} -o yaml  | grep -A 1 "VAULT_ROLE_ID" | grep "value" | awk -F ":" '{print }'`

```

--递归查找目录下含有该字符串的所有文件
grep -rn "data_chushou_pay_info"  /home/hadoop/nisj/automationDemand/
 
--查找当前目录下后缀名过滤的文件
grep -Rn "data_chushou_pay_info" *.py
 
--当前目录及设定子目录下的符合条件的文件
grep -Rn "data_chushou_pay_info" /home/hadoop/nisj/automationDemand/ *.py
 
--结合find命令过滤目录及文件名后缀
find /home/hadoop/nisj/automationDemand/ -type f -name '*.py'|xargs grep -n 'data_chushou_pay_info'
```




