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
(1) LevelDB编译(https://github.com/google/leveldb/blob/master/README.md) 
* 进入third_party/leveldb目录 
* 执行 make 
* 执行 sudo cp -rf out-shared/libleveldb.* /usr/local/lib/ 
* 执行 sudo cp -rf include/leveldb /usr/local/include

(2) Protobuf编译(https://github.com/google/protobuf/blob/master/src/README.md) 
* 进入third_party/protobuf目录 
* 执行 ./autogen.sh
* 执行 ./configure 
* 执行 make && sudo make install

(3) Voyager编译(https://github.com/QiumingLu/voyager/blob/master/README.md) 
* 进入third_party/voyager目录
* 执行./build.sh。 
* 进入./build/release目录，
* 执行sudo make install

(4) Skywalker编译 
* 通过CMake编译安装，和Voyager相同。 
* 通过Makefile编译安装，和LevelDB相同。

## 使用示例
简单的测试Skywalker的Propose功能

`#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <inttypes.h>
#include <iostream>
#include <string>
#include <vector>
#include <voyager/util/string_util.h>
#include "skywalker/node.h"

int main(int argc, char** argv) {
  if (argc != 3) {
    printf("Usage: %s myip:myport node0_ip:node0_port,...\n", argv[0]);
    return -1;
  }

  char path[1024];
  if (getcwd(path, sizeof(path)) == nullptr) {
    printf("getcwd error\n");
    return -1;
  }

  skywalker::Options options;
  options.log_storage_path = std::string(path);
  options.log_sync = true;
  options.sync_interval = 0;
  options.group_size = 1;

  std::vector<std::string> my;
  voyager::SplitStringUsing(std::string(argv[1]), ":", &my);
  options.ipport.ip = my[0];
  options.ipport.port = atoi(&*(my[1].begin()));

  std::vector<std::string> others;
  voyager::SplitStringUsing(std::string(argv[2]), ",", &others);
  for (std::vector<std::string>::iterator it = others.begin();
       it != others.end(); ++it) {
    std::vector<std::string> other;
    voyager::SplitStringUsing(*it, ":", &other);
    options.membership.push_back(
        skywalker::IpPort(other[0], atoi(&*(other[1].begin()))));
  }

  skywalker::Node* node = nullptr;
  bool res = skywalker::Node::Start(options, &node);

  while (res) {
    printf("please enter value:\n");
    std::string value;
    std::getline(std::cin, value);
    node->Propose(0, value, nullptr,
                  [](skywalker::MachineContext*, const skywalker::Status& s) {
      printf("%s\n", s.ToString().c_str());
    });
  }

  delete node;
  printf("paxos test end\n");

  return 0;
}`
