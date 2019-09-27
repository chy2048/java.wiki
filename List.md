***
### [**技术栈总览**](https://github.com/chy2048/java/wiki/%E6%8A%80%E6%9C%AF%E6%A0%88%E6%80%BB%E8%A7%88)
***
- **java基础**
1. JVM/GC
>- [x] java核心36讲刷完
>- [ ] 深入拆解java虚拟机看完
1. 并发
>- [ ] java并发编程看完
1. IO
>- [ ] 通过网上资料补充知识盲点
- **数据结构**
>- [x] 数据结构与算法之美看完
- **Spring**
- **大数据组件**
1. hbase
1. flink/storm
1. flume
1. elasticsearch
>- [ ] elasticsearch核心技术于实战看完
- **项目**
1. 同花顺app内容推荐  
负责该项目推荐引擎和实时计算部分的开发，主要工作内容：  
基于springcloud搭建推荐引擎，给同花顺的各个业务线（ios，android，网站，机器人等）提供推荐服务，解决高并发场景下后端的读写压力，并为引擎提供容灾方案。另一方面，通过flume等组件，采集用户在各个平台的埋点反馈，写入hadoop集群（kafka/hdfs）。通过flink实时加工，再把数据回写到线上库，既形成推荐系统的数据闭环，又为其他业务线提供数据产出（kyc标签，用户画像等）
1. 日志综合管理系统  
统一公司的日志接入规范，牵头对日志采集进行综合整治，打通各业务线日志到hadoop集群的链路。负责开发日志管理后台，实现日志自动化采集和监控。
所用的组件及技术：filebeat/kafka/flume/zookeeper/hdfs/elasticsearch/springboot等。
1. 云存储项目  
负责云存储项目初版的开发，主要工作内容：  
基于springboot和hbase实现用户数据存储服务，为同花顺手机端和pc端提供文件上传和下载功能和历史数据还原功能。负责解决系统瓶颈，优化了hbase集群以及系统架构，把系统的qps上限从8k提高到了3w，抗住了股市万亿交易量时期的请求洪峰。 
1. 大数据组件维护及调研工作 
协助运维排查各个组件使用过程中遇到的问题，例如hbase优化、elasticsearch读写优化等。调研其他公司在用的组件，并应用到自己的线上场景，例如kylin/flink
1. 智慧校园项目  
负责智慧校园web项目的前后端开发，实现对安防设备的管理及用户权限管理。对接设备sdk，能在页面上操控摄像头，门禁等设备。所用技术及框架spring/mybatis
1. 智慧交通项目  
参与交通安防项目的开发，主要负责报警模块。 实现各种报警场景的配置功能，并根据摄像头、卡口、手持设备等上报的实时信息，进行分类报警（短信、大屏报警等）。所用技术spring/mybatis/webservice/rabbitmq
- **公共组件**
1. redis
>[redis问题以及答疑](https://github.com/chy2048/java/wiki/redis%E9%97%AE%E9%A2%98%E4%BB%A5%E5%8F%8A%E7%AD%94%E7%96%91)
1. kafka/MQ  
kafka为什么性能好
如何保证消息不会丢失
1. mongo

eg:  “---------”左右两边的“：”决定文字的对齐方式

| 星期        | 车次           | 时间  |
| ------------- |:-------------:| -----:|
| 星期一      |G1008 | 4:30 |
|  星期二  | G1006      |  14:55 |
|  星期三   | G1007    |   18:30 |
https://github.com/yongxinz/back-end-interview
https://github.com/rhwayfun/interview
