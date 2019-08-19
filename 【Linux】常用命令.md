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




