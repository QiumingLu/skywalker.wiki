# ****Skywalker ****-- 用于构建分布式系统的Paxos库
## 简介
Skywalker是一个使用C++编写，基于Leslie Lamport的[Paxos Made Simple](http://lamport.azurewebsites.net/pubs/paxos-simple.pdf)实现的Paxos状态机，它的目标是使得单机服务可以很容易地扩展为多机服务，从而实现一个具有强一致性和高度容错能力的分布式系统。