# usage
## docker command
delete images:
`sh 'docker rmi $(docker images -q --no-trunc) -f || true'`

# common questions
## docker pull error
```
docker pull hello-world
Using default tag: latest
Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)
```
solution: check docker proxy
```
用于docker拉取镜像
vi /usr/lib/systemd/system/docker.service.d/http_proxy.conf
[Service]
Environment="HTTP_PROXY=http://web-proxy.houston.softwaregrp.net:8080/"
Environment="HTTPS_PROXY=http://web-proxy.houston.softwaregrp.net:8080/"
Environment="NO_PROXY=localhost,127.0.0.1/8,docker.hos.hpecorp.net,shc-nexus-repo.hpeswlab.net"


Restart docker:
systemctl daemon-reload
systemctl restart docker
```