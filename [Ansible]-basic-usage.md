# Ansible简介
ansible是自动化运维工具，基于python开发，实现批量系统配置、程序部署、运行等功能。 ansible基于模块工作，本身没有部署能力。ansible只是提供了框架，批量部署的是ansible运行的模块。
```
    (1)、连接插件connection plugins：负责和被监控端实现通信；

    (2)、host inventory：指定操作的主机，是一个配置文件,里面定义监控的主机；

    (3)、各种模块核心模块、command模块、自定义模块；

    (4)、借助于插件完成记录日志邮件等功能；

    (5)、playbook：剧本执行多个任务时，非必需可以让节点一次性运行多个任务。
```
## Ansible 框架
[[src/pictures/ansible/ansible-structure.png ]]
### ansible
核心程序
### Host Inventory
记录由ansible管理的所有的主机信息，包括ssh端口、root账号密码、ip地址。 可以通过file来加载。
### Playooks 
yaml 格式文件，其中可以定义多个任务，使用时可以统一条用。 利用“role” 来定义特定的模块，来完成的功能。
### Core Modules
ansible执行任何管理任务，都不是由ansible自己完成的，由核心模块完成； ansible管理主机之前，调用core modules中的模块，指明管理Host Inventory中的主机，就可以实现对指定主机的操作。
### Custom Modules
自定义模块，完成Ansible 核心模块无法完成的功能，此模块支持任何语言编写。
### Connection Plugins
连接插件，ansible和host通用。
## ansible 特点
```
no agents: 不需要在被管控主机上，安装任何客户端
no server: 无服务器端，使用时直接运行命令即可。 运行ansible的机器上，装有ansible包
modules in any languages: 在Custome Modules可以实现，基于任何语言的开发。
yaml: not code,使用yaml语言定制剧本playbook
ssh by default: 基于SSH工作
Strong multi-tier solution: 实现多级指挥
```
## 重要概念
### role
在各个角色内定义具体的小任务，方便管理，另一方面，类似于php的类的自动加载，roles基于一个已知的文件结构，可以自动去加载某些vars_files、tasks、handlers等。
roles内各目录含义解释
```
files：用来存放由copy模块或script模块调用的文件。
templates：用来存放jinjia2模板，template模块会自动在此目录中寻找jinjia2模板文件。
tasks：此目录应当包含一个main.yml文件，用于定义此角色的任务列表，此文件可以使用include包含其它的位于此目录的task文件。
handlers：此目录应当包含一个main.yml文件，用于定义此角色中触发条件时执行的动作。
vars：此目录应当包含一个main.yml文件，用于定义此角色用到的变量。
defaults：此目录应当包含一个main.yml文件，用于为当前角色设定默认变量。
meta：此目录应当包含一个main.yml文件，用于定义此角色的特殊设定及其依赖关系。

```

# ansible实战
## ansible 运行命令
using ansible in jenkins file
```
  sh "echo \"[cluster_master]\" > devops-ansible/inventory/temp_inventory.yaml"
  sh "echo \"${master_node}\" >> devops-ansible/inventory/temp_inventory.yaml"
  ansiblePlaybook  extras: "-e ansible_ssh_user=root -e ansible_ssh_pass=iso*help  -e profile=${profile} -e automation_ui_image_tag=${automation_UI_tag} -e lookup_tag=${itsmax_lookup_tag}", colorized: true,inventory: 'devops-ansible/inventory/temp_inventory.yaml', playbook: 'devops-ansible/run_auto_profile.yaml' , sudoUser: null, tags: 'customize_auto'
```
## playbook yaml 
[[src/pictures/ansible/playhook-yaml.png ]]
指定，在哪个机器上执行了，哪些 role的task
```
---
- hosts: cluster_master
  become: yes
  become_user: root
  gather_facts: no
  roles:
  - role: run_auto
```

### ansible role 的使用
[[src/pictures/ansible/ansible-role.png ]]
功能： 定制化automation yaml，并在环境中创建资源，以实现跑指定的automation suite.
templatest/xx-automation.yaml
定义了模板文件，其中有变量等待被替换
```
apiVersion: v1
kind: Pod
metadata:
  name:  {{ automation_image_2Gprefix }}-{{ profile }}
  namespace: {{ namespace_output.stdout }}
  labels:
    name: {{ automation_image_2Gprefix }}-{{ profile }}
    itsmaService: itom-automation-x
    itsmaRelease: "{{ suite_version_output.stdout }}"
  annotations:
    pod.boostport.com/vault-approle: {{ namespace_output.stdout }}-{{ infra_service_name }} 
```
变量格式: {{ }}
变量来源： defaults/main.yaml中默认变量;、task中获取指定变量、ansible调用传参
优先级顺序： ansible 调用传参 > 默认变量值 > task 中命令获取
e.g 
tasks/main.yaml中变量获取
```
- name: get current namespace
  shell: kubectl get namespace  |grep itsma |awk '{print $1}'
  register: namespace_output
```
default/main.yaml中传入默认变量, task中定义的变量，不能定义在这里，因为会被默认变量覆盖
```
automation_image_2Gprefix: itom-smax-automation
#namespace:
```
命令行传入：
```
-e profile=${profile} -e automation_ui_image_tag=${automation_UI_tag}
```

