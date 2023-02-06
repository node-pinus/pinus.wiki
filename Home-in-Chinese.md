
#### pomelo的wiki

https://github.com/NetEase/pomelo/wiki

---

起步
--------
*  [欢迎使用pinus](欢迎使用pinus "欢迎使用pinus")
*  [安装pinus](安装pinus "安装pinus")
*  [pinus的HelloWorld](pinus的HelloWorld "hello world")

概述
----------

* [设计动机](https://github.com/node-pinus/pinus/wiki/Pinus%E7%9A%84%E8%AE%BE%E8%AE%A1%E5%8A%A8%E6%9C%BA)
* [pinus架构概览](https://github.com/node-pinus/pinus/wiki/pinus%E6%9E%B6%E6%9E%84%E6%A6%82%E8%A7%88)
* [工具和库介绍](https://github.com/node-pinus/pinus/wiki/Pinus%E5%B7%A5%E5%85%B7%E5%92%8C%E5%BA%93%E4%BB%8B%E7%BB%8D)
* [客户端支持介绍](https://github.com/node-pinus/pinus/wiki/%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%94%AF%E6%8C%81%E4%BB%8B%E7%BB%8D)


教程
------------------
* [前言](前言 "前言")
* [术语解释](术语解释 "术语解释")
* [chat源码下载及安装](chat源码下载与安装 "chat源码下载与安装")
* [router与服务器扩充](扩充服务器 "扩充服务器")
* [增加一个filter](增加filter "增加filter")
* [试试route压缩](试试route压缩 "试试route压缩")
* [再试试protobuf](protobuf压缩 "再试试protobuf")
* [增加rpc调用](增加rpc调用 "增加rpc调用")
* [给pinus加个组件](给pinus加个组件 "给pinus加个组件")
* [增加一个admin-module](增加admin-module  "增加一个admin-module")
* [总结](总结 "chat总结")

--- 
* [pinus-使用pomelo插件](pinus-使用pomelo插件)

* [pinus配置使用pm2启动并配置log4js不写日志文件](pinus配置使用pm2启动并配置log4js不写日志文件)

* [pinus手动热更新方法](pinus手动热更新方法)


用户指南
-----------------
* [pinus风格及惯例约定](风格与约定 "风格与约定")
* 框架分析
  -  [框架的类关系图](框架类关系图 "框架类关系图")
  -  [框架组件概述](组件概述 "组件概述")
  -  [框架驱动](框架驱动 "框架驱动")
  -  [master组件、monitor组件与服务器管理框架](服务器管理框架 "服务器管理")
  -  [server、connector等组件与客户端通信](与客户端通信 "客户端连接管理")
  -  [channel组件、backendSession组件与后端服务器](后端服务器 "后端服务器")
  -  [proxy组件、remote组件与rpc调用原理](rpc调用原理 "rpc调用")
  -  [dictionary组件、protobuf组件与消息压缩](消息压缩  "dict与route压缩")
* [pinus日志管理](pinus日志管理 "pinus日志")
* [深入connector](connector实现 "connector支持")
* [通信协议格式](协议格式 "底层通信格式")
* [应用程序配置](应用程序配置 "应用程序配置")
* [pinus插件](https://github.com/node-pinus/pinus/wiki/plugin%E6%96%87%E6%A1%A3)
* [pinus客户端开发](pinus客户端开发 "pinus客户端应用")
* [Pinus的分布式部署方法(以LordOfPinus为例)](Pinus的分布式部署方法)
* [Pinus的master服务器高可用(以LordOfPinus为例)](Pinus的master服务器高可用)
* 工具和库的使用
  -  [pinus命令行工具](pinus命令行工具使用 "pinus命令行使用")
  -  [pinus-cli](pinus-cli使用 "pinus-cli使用")
  -  [pinus-admin-web](pinus-admin-web工具的使用 "pinus-admin-web工具的使用")
  -  [pinus-daemon](pinus-daemon的使用 "pinus-daemon的使用")
  -  [pinus-robot](PinusRobot-使用文档 "pinus-robot使用")
  -  [pinus-sync](PinusSync-使用文档 "pinus-sync使用")

pinus使用参考手册
----------------
* [pinus使用参考手册](https://github.com/node-pinus/pinus/wiki/Pinus%E4%BD%BF%E7%94%A8%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C)

实战
----------------
可运行的
https://github.com/yangfch3/lordofpomelo


*  treasures
  - [treasures实战](Treasures-介绍)
  - [pinus 与 bearcat 实战](https://github.com/bearcatnode/treasures)
*  lordofpinus
  - [lordofpinus介绍](LordOfPinus-介绍) 
  - [lordofpinus安装指南](LordOfPinus-安装指南)
  - [lordofpinus服务器介绍](LordOfPinus-服务器介绍)
  - [lordofpinus代码组织](LordOfPinus-代码组织)
  - [lordofpinus启动流程](LordOfPinus-启动流程)
  - [lordofpinus运行截图](http://pinus.netease.com/demo.html)
  - [线上体验lordofpinus](http://pinus.netease.com/lordofpinus/)

性能测试报告
----------------
* [pinus性能分析](Pinus-性能测试 "pinus性能分析")
* [pinus rpc性能测试报告](https://github.com/node-pinus/pinus/wiki/pinus-rpc%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A)
* [pinus-rpz-zeromq性能测试报告](https://github.com/node-pinus/pinus/wiki/pinus-rpc-zeromq%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A)

版本发布说明
------------------
* [pinus 1.0版新特性](https://github.com/node-pinus/pinus/wiki/pinus-1.0%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.9版新特性](https://github.com/node-pinus/pinus/wiki/pinus-0.9%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.8版新特性](https://github.com/node-pinus/pinus/wiki/pinus-0.8%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.7版新特性](https://github.com/node-pinus/pinus/wiki/pinus-0.7%E7%89%88%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.6版新特性](https://github.com/node-pinus/pinus/wiki/pinus-0.6%E7%89%88%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.5版新特性](https://github.com/node-pinus/pinus/wiki/Pinus-0.5%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.4版新特性](https://github.com/node-pinus/pinus/wiki/Pinus-0.4%E6%96%B0%E7%89%B9%E6%80%A7)
* [pinus 0.3版新特性](https://github.com/node-pinus/pinus/wiki/Pinus-0.3新特性)
* [pinus 0.2到0.3版升级指南](https://github.com/node-pinus/pinus/wiki/Pinus-0.2到0.3升级指南)

API参考
-----------------
* [pinus API](http://pinus.netease.com/api.html "pinus API")
* [客户端API](pinus客户端开发#web端api简介 "pinus 客户端开发")

相关文章
-----------------

* [node.js之网游服务器实践](http://www.infoq.com/cn/articles/nodeJs-online-game)
* [深入浅出node.js游戏服务器开发1---基础架构与框架介绍](http://www.infoq.com/cn/articles/game-server-development-1)
* [深入浅出Node.js游戏服务器开发2--分布式聊天服务器搭建](http://www.infoq.com/cn/articles/game-server-development-2)
* [深入浅出node.js游戏服务器开发3——基于Pinus的MMO RPG开发](http://www.infoq.com/cn/articles/game-server-development-3)
* [深入浅出node.js游戏服务器开发4——Pinus框架的设计动机与架构介绍](http://www.infoq.com/cn/articles/design-motivation-and-introduction-of-Pinus-framework)

演示
----------

* hujs 2012 [slide](http://pomelo.netease.com/resource/ppt/Game server development in node hujs.pptx),   [video](http://www.infoq.com/cn/presentations/Game-Server-node)
* [velocity 2012 (slide)](http://pomelo.netease.com/resource/ppt/Building fast, scalable game server in node.pptx)
* [nodeParty 杭州站 2012 (pdf)](http://pomelo.netease.com/resource/ppt/Performance practice of pinus.pdf)
* [netease 2012 (slide)](http://pomelo.netease.com/resource/ppt/Scalable game server framework on node.pptx)
* [nodeParty 上海站 2013 (slide)](http://pomelo.netease.com/resource/ppt/MMO RPG development based on Pinus.pptx)
* [QCon北京 2013 (slide)](http://vdisk.weibo.com/s/zcoJj)

客户端
--------------

* **Javascript**

   * websocket version: [NetEase/pomelo-jsclient-websocket](https://github.com/NetEase/pomelo-jsclient-websocket) 

   * socket.io version: [NetEase/pomelo-jsclient-socket.io](https://github.com/NetEase/pomelo-jsclient-socket.io) 

* **C**

   * socket vesion: [NetEase/libpomelo](https://github.com/NetEase/libpomelo/)

* **iOS**

   * socket.io version: [NetEase / pomelo-iosclient](https://github.com/NetEase/pomelo-iosclient)

   * socket version: [ETiV / PomeloClient-iOS-WebSocket](https://github.com/ETiV/PomeloClient-iOS-WebSocket)

   * websocket :[GeforceLee / Websocket-Pomelo](https://github.com/GeforceLee/Websocket-Pomelo)

* **Android & Java**

   * [NetEase / pomelo-androidclient](https://github.com/NetEase/pomelo-androidclient)

   * [jzsues / pomelo-websocket-java-client](https://github.com/jzsues/pomelo-websocket-java-client)

   * [fanyingmao / pomelo-android-websocket-demo](https://github.com/fanyingmao/pomelo-android-websocket-demo)

* **unity3d**

   * socket.io version: [NetEase / pomelo-unityclient](https://github.com/NetEase/pomelo-unityclient)

   * socket version: [NetEase / pomelo-unityclient-socket](https://github.com/NetEase/pomelo-unityclient-socket)

   * unity chat of pomelo 示例 [doctording/pomelo_unity_chat_demo](https://github.com/doctording/pomelo_unity_chat_demo)


* **flash**

   * socket.io version: [stokegames / pomelo-flashclient](https://github.com/stokegames/pomelo-flashclient)

   * socket version: [D-Deo / pomelo-flash-tcp](https://github.com/D-Deo/pomelo-flash-tcp)

* **cocos2dx**

  * c++: [NetEase / pomelo-cocos2dchat](https://github.com/NetEase/pomelo-cocos2dchat)

成功案例
--------------

* [pinus成功案例](https://github.com/node-pinus/pinus/wiki/Pinus%E6%88%90%E5%8A%9F%E6%A1%88%E4%BE%8B)