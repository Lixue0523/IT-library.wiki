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