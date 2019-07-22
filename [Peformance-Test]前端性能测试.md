# 前端性能测试工具
## WebPageTest 
WebPageTest免费的网站性能测试工具。
该网站在全球各大洲的国家和地区，有自己的测试代理机。这些代理机可能是虚拟机，也可能是真机，有很多是建立在Amazon EC2上的云端机器。
支持： 各种浏览器，以及主流的Android设备和Apple设备。
```
	Load Time	First Byte	Start Render	Speed Index	Last Painted Hero	Time	Requests	Bytes In	Time	Requests	Bytes In	Cost
First View (Run 1)	5.310s	0.418s	0.600s	1.150s	2.300s	5.310s	19	236 KB	5.847s	22	242 KB	$----
```
### 需要解决的问题
Q1: 被测网站部署在公司内部网络中，那么外部的WebPageTest无法访问网站，无法完成测试。
需要在公司内网中，搭建自己的私有WebPageTest以及相关的测试发起机。
Q2: WebPageTest执行前端测试，所有操作基于界面操作，不利用CI、CD的流水线集成。
需要引入WebPagetest API wrapper.
基于NodeJs,调用WebPageTest提供的API的命令行工具。发起基于WebPagetest的前端性能测试，方便的与CI/CD的流水线集成。
