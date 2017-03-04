# Skywalker -- 用于构建分布式系统的C++ Paxos库
## 简介
Skywalker是一个基于Leslie Lamport的Paxos Make Simple实现的Paxos状态机，它的目标是使用Paxos算法，使得单机服务可以很容易地扩展为多机服务，从而实现一个具有强一致和高度容错能力的分布式系统。