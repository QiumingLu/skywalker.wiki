
# Skywalker -- 用于构建分布式系统的Paxos库
## 简介
Skywalker是一个使用C++编写，基于[Leslie Lamport](https://en.wikipedia.org/wiki/Leslie_Lamport)t的[Paxos Made Simple](http://lamport.azurewebsites.net/pubs/paxos-simple.pdf)实现的Paxos有限状态机，它的目标是使得单机服务可以很容易地扩展到多机服务，从而实现一个具有强一致性和高度容错能力的分布式系统。

## 局限
## 性能
## 兼容性
Skywalker支持Linux，macOS 等类Unix平台，不支持Windows平台，以下是一些曾测试的平台/编译器组合：
* Linux 4.4.0，GCC 5.4.0 
* macOS 10.12，Clang 3.6.0

## 编译安装
(1) LevelDB编译安装(https://github.com/google/leveldb/blob/master/README.md) 
* 进入third_party/leveldb目录 
* 执行 make 
* 执行 sudo cp -rf out-shared/libleveldb.* /usr/local/lib/ 
* 执行 sudo cp -rf include/leveldb /usr/local/include

(2) Protobuf编译安装(https://github.com/google/protobuf/blob/master/src/README.md) 
* 进入third_party/protobuf目录 
* 执行 ./autogen.sh
* 执行 ./configure 
* 执行 make && sudo make install

(3) Voyager编译安装(https://github.com/QiumingLu/voyager/blob/master/README.md) 
* 进入third_party/voyager目录
* 执行./build.sh。 
* 进入./build/release目录，
* 执行sudo make install

(4) Skywalker编译安装
* 通过CMake编译安装，和Voyager相同。 
* 通过Makefile编译安装，和LevelDB相同。

## 使用示例

<br />1、简单地使用Skywalker的基本功能，可以参考https://github.com/QiumingLu/skywalker/blob/master/paxos/test/paxos_test.cc。

<br />2、在Skywalker的基础上搭建分布式服务，可以参考https://github.com/QiumingLu/skywalker/tree/master/examples/journey。
<br />**Journey是一个在LevelDB，Protobuf，Voyager和Skywalker的基础上构建的分布式KV数据库。**
<br /><br />**注意上面的例子并没有完整地处理各种异常情况**
