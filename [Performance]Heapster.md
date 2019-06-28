# heapster 简介
Heapster 是 Kubernetes原生集群监控方案。 
Heapster以Pod的形式运行，自动发现集群节点，从节点的kubelet获取监控数据，kubelet从节点的cAdvisor搜集数据。
heapster将数据，按照pod进行分组，将它们存储在预先配置的backend并进行可视化展视。 Heapster支持的backend有influx DB（通过Grafana展示）
# heapster部署
Heapster 本身是一个 Kubernetes 应用，部署方法很简单，运行如下命令：
git clone https://github.com/kubernetes/heapster.git
kubectl apply -f heapster/deploy/kube-config/influxdb/
kubectl apply -f heapster/deploy/kube-config/rbac/heapster-rbac.yaml

# heapster实践
step1: add monistor VM in cluster with owner label.
 nodeSelector:
        Monitor: label
step2: customize the yaml according your requirements.
e.g label
step3: create k8s resources by apply -f xx.yaml

```
```