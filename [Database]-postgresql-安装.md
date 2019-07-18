# step0 configure proxy 
```
export http_proxy=http://web-proxy.corp.hpecorp.net:8080
export https_proxy=http://web-proxy.corp.hpecorp.net:8080
export ftp_proxy=http://web-proxy.corp.hpecorp.net:8080
```
#prepare: Install the following packages:
```
`cd /etc/yum.repos.d/`
`mv CentOS-Sources.bak CentOS-Sources.repo`
`mv CentOS-Base.bak CentOS-Base.repo`
`mv CentOS-CR.bak CentOS-CR.repo`

`Yum list postgre*`
`rpm -qa | grep post  查看已装的包`
```
# official doc: 
https://www.postgresql.org/download/linux/redhat/ 
## main Steps
```
**Step1:  Install the repository RPM:**
`yum install https://download.postgresql.org/pub/repos/yum/9.5/redhat/rhel-7-x86_64/pgdg-centos95-9.5-2.noarch.rpm`
`yum list post* (to check all the version for installation)`
**Step2:   Install the client packages:**
`yum install postgresql95`
**Step3:  Optionally install the server packages:**
`yum install postgresql95-server`

**Step4:   Optionally initialize the database and enable automatic start:**
`/usr/pgsql-9.5/bin/postgresql95-setup initdb`
**Step5: configure according our services requirements**
   Step5-1: install contri for propel
  `yum install postgresql96-contrib.x86_64`
** enable postgres service**
systemctl enable postgresql-9.5
systemctl start postgresql-9.5
Step5-2: configure rights
Step5-2-1 configure postgresql.conf
```
# 安装之后的配置
## 开启远程访问
Vi /var/lib/pgsql/9.6/data/postgresql.conf
listen_addresses ='*'
vi postgresql.conf
listen_addresses = '*' 
max_connections = 2000

Step5-2-2  configure pg_hba.conf
Vi /var/lib/pgsql/9.6/data/pg_hba.conf
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
host    all             all             all                     password
# IPv4 local connections:
#host    all             all             127.0.0.1/32            ident
host    all             all              127.0.0.1/32            md5
# IPv6 local connections:
#host    all             all             ::1/128                 ident
host    all             all             ::1/128                 trust
# Allow replication connections from localhost, by a user with the
# replication privilege.
#local   replication     postgres                                peer
#host    replication     postgres        127.0.0.1/32            ident
#host    replication     postgres        ::1/128                 ident
``` 

Configure  for SMSP/SAW/SM/IDM
Add at the tail of pg_hba.conf
```
host analytics serviceportalbackend 0.0.0.0/0 md5
host bpmdb serviceportalbackend 0.0.0.0/0 md5
host catalog serviceportalbackend 0.0.0.0/0 md5
host dashboarddb serviceportalbackend 0.0.0.0/0 md5
host jumpstart serviceportalbackend 0.0.0.0/0 md5
host sxdb serviceportalbackend 0.0.0.0/0 md5
host dashboarddb serviceportalbackend 0.0.0.0/0 md5
host xservices_ems maas_admin 0.0.0.0/0 md5
host xservices_mng maas_admin 0.0.0.0/0 md5
host xservices_rms maas_admin 0.0.0.0/0 md5
host maas_admin maas_admin 0.0.0.0/0 md5
host maas_template maas_admin 0.0.0.0/0 md5
host idm idm 0.0.0.0/0 md5
host servicemanagement servicemanagement 0.0.0.0/0 md5
host ucmdb  ucmdb  0.0.0.0/0 md5
host bo_ats bo_db_user 0.0.0.0/0 md5
host bo_user bo_db_user 0.0.0.0/0 md5
host bo_config bo_db_user 0.0.0.0/0 md5
host bo_license bo_db_user 0.0.0.0/0 md5
host smartadb smarta 0.0.0.0/0 md5

```
###  配置生效
 Restart services to make setting effective
systemctl stop postgresql-9.6.service
 systemctl start postgresql-9.6.service
### 修改用户密码
```
su - postgres
psql -U postgres
\password  
\q   退出                           
```
                
Step3:configure the server





Command history:
```
   9  yum list postgre*
   10  rpm -qa |grep post
   11  yum install https://download.postgresql.org/pub/repos/yum/9.5/redhat/rhel-7-x86_64/pgdg-redhat95-9.5-3.noarch.rpm
   12  yum install postgresql95
   13  yum install postgresql95-server
   14  /usr/pgsql-9.5/bin/postgresql95-setup initdb
   15  yum list postgre*
   16  yum list postgre* |grep contr
   17  yum install postgresql95-contrib.x86_64
   18  cd /var/lib/pgsql/9.5/
   19  ls -la
   20  cd data/
   21  ls -la
   22  vi postgresql.conf
   23  vi pg_hba.conf
   24  systemctl enable  postgresql-9.5.service
   25  systemctl start postgresql-9.5.service

[root@shc-sma-poc8 data]# su - postgres
-bash-4.2$ psql -U postgres
psql (9.5.13)
Type "help" for help.

postgres=# \password
Enter new password:
Enter it again:
```
# Enable SSL at PG side
生成证书
server.key – 私钥。
server.crt – 服务器证书。
root.crt – 受信任的根证书。
配置PG
- 配置postgres.conf
修改ssl mode 为on，设置ssl_ca_file为root.crt 
- 配置 pg_hba.conf文件
新增ssl 认证连接规则
`host all all 0.0.0.0/0  md5

```
 1015  openssl genrsa -des3 -out server.key 1024
 1016  openssl rsa -in server.key -out server.key
 1017  chmod 400 server.key
 1018  chown postgres:postgres server.key
 1019  openssl req -new -key server.key -days 3650 -out server.crt -x509
 1020  cp server.crt root.crt

```

[reference link](https://blog.csdn.net/zhu4674548/article/details/71248365)