#common commands
## kubectl get 
https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get
command1# try to get configmap.data."key" value.
`kubectl get configmap itsma-common-configmap  -o custom-columns=:.data.itom_suite_version  -n itsma-eaekw`
e.g
```
[root@shc-sma-cd75 ~]# kubectl get configmap itsma-common-configmap  -o custom-columns=:.data.itom_suite_version  -n itsma-eaekw

2019.02
[root@shc-sma-cd75 ~]# kubectl get configmap itsma-common-configmap  -o custom-columns=key:.data.itom_suite_version  -n itsma-eaekw
key
2019.02
```

