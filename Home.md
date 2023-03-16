## 本wiki是完全从从pomelo复制过来的,做了关键字替换 `pomelo`->`pinus`



<br/>

**[中文文档](wiki/Home-in-Chinese)**

--- 
* [pinus-使用pomelo插件](pinus-使用pomelo插件)

* [pinus配置使用pm2启动并配置log4js不写日志文件](pinus配置使用pm2启动并配置log4js不写日志文件)

* [pinus手动热更新方法](pinus手动热更新方法)


---

## 其它内容请移步pomelo的wiki

https://github.com/NetEase/pomelo/wiki

---


Getting Started
-----------

* [Welcome to Pinus](wiki/Welcome-to-Pinus "Welcome-to-Pinus")
* [Installation](wiki/Installation "Installation")
* [HelloWorld of Pinus](wiki/HelloWorld-of-Pinus "HelloWorld-of-Pinus")

Overview
----------

* [Design Motivation](wiki/Pinus-design-motivation "Pinus-design-motivation")
* [Framework Overview](wiki/Pinus-framework-overview "Pinus-framework-overview")
* [Tools & Libraries](wiki/Pinus-tools-libraries-introduction "Pinus-tools-libraries-introduce")
* [Client Platform Support](wiki/client-platform-supported "client-platform-supported")

Tutorial
------------------

* [Preface](wiki/Preface "Preface")
* [Terminologies](wiki/Terminologies "Terminologies")
* [Chat Source Code & Installation](wiki/Getting-Source-Code-&-Installation "Getting-Source-Code-&-Installation")
* [Server Scalability](wiki/Server-Scalability "Server-Scalability")
* [Adding a Filter](wiki/Adding-a-Filter "Adding-Filter")
* [Route Compression](wiki/Route-Compression "Route-Compression")
* [Protobuf Compression](wiki/Protobuf-compression "Protobuf-Compression")
* [RPC Invocation](wiki/RPC-Invocation "RPC-Invocation")
* [Adding a Component](wiki/Adding-a-component "Add-a-Component")
* [Adding an Admin-Module](wiki/Adding-an-Admin-Module "Adding-an-Admin-Module")
* [Summary](wiki/Tutorial-Summary "Tutorial-Summary")

User Guide
--------------
* [Pinus Style & Conventions](wiki/Style-and-Conventions "Style-and-Conventions")
* Framework Analysis
  - [Framework Class Diagram](wiki/Framework-Class-Diagram "Framework-Class-Diagram")
  - [Builtin Components Introduction](wiki/Builtin-Components "Builtin-Components")
  - [Framework Execution Flow](wiki/Framework-Execution-Flow "Framework-Execution-Flow")
  - [Server Administration Framework](wiki/Server-Administration-Framework "Server-Administration-Framework")
  - [Frontend Server & Communication with Client](wiki/Communication-with-Client "Communication-with-Client")
  - [Backend Server](wiki/Backend-Server "Backend-Server")
  - [RPC Framework](wiki/RPC-Framework "RPC-Framework")
  - [Message Compression](wiki/Message-Compression "Message-Compression")
* [Log Management](wiki/Log-Management "Log-Management")
* [Understanding Connector](wiki/Understanding-Connector "Understanding-Connector")
* [Communication Protocol](wiki/Communication-Protocol "Communication-Protocol")
* [Application Configuration](wiki/Application-Configuration "Application-Configuration")
* [Plugin](wiki/plugin)
* [Client Development](wiki/Client-Development "Client-Development")
* [Performance](wiki/Pinus-performance "pinus performance")
* [Distributed deployment](wiki/Distributed-deployment-of-pinus "distributed deployment of pinus")
* Tools & Libraries 
  - [Pinus command line tool](wiki/Pinus-command-line-tool "Pinus-command-line-tool")
  - [Pinus-cli](wiki/Pinus-cli-Usage "Pinus-cli-Usage")
  - [Pinus-admin-web](wiki/Pinus-admin-web-tool-Usage "Pinus-admin-web-tool-Usage")
  - [Pinus-daemon](wiki/Pinus-daemon-usage "Pinus-daemon-Usage")
  - [Pinus-robot](wiki/Pinus-robot-usage "Pinus-robot-Usage")
  - [Pinus-sync](wiki/Pinus-sync-usage "Pinus-sync-Usage")

Practices
----------------

* Treasures
  - [Treasures Practices](wiki/Treasures-introduction)
* Lordofpinus
  - [Lordofpinus Introduction](wiki/LordOfPinus-introduction)
  - [Lordofpinus Installation Guide](wiki/LordOfPinus-installation-guide)
  - [Lordofpinus Server Introduction](wiki/LordOfPinus-server-introduction)
  - [Lordofpinus Code Organization](wiki/LordOfPinus-code-organization)
  - [Lordofpinus Starting Process](wiki/LordOfPinus-startup-Process)
  - [Install lordofpinus on amazon EC2](wiki/LordofPinus-install-amazon-ec2)
  - [Lordofpinus Snapshots](http://pinus.netease.com/demo.html)
  - [Play LordOfPinus online](http://pinus.netease.com/lordofpinus/)

Release Notes 
------------------
* [Pinus 0.9 version](wiki/Pinus's-new-features-in-version-0.9)
* [Pinus 0.8 version](wiki/Pinus's-new-features-in-version-0.8)
* [Pinus 0.7 version](wiki/Pinus's-new-features-in-version-0.7)
* [Pinus 0.6 version](wiki/Pinus's-new-features-in-version-0.6)
* [Pinus 0.5 version](wiki/Pinus's-new-features-in-version-0.5)
* [Pinus 0.4 version](wiki/Pinus-0.4-new-features)
* [Pinus 0.3 version](wiki/Pinus-0.3-new-features)
* [Pinus 0.2 to version 0.3 Update Guide](wiki/Pinus-update-tutorial-from-0.2-to-0.3)

API Reference
-----------------
* [Pinus API](http://pinus.netease.com/api.html "pinus API")
* [Client API](wiki/Client-Development#wiki-clientAPI "pinus client development ")

Presentations & Slides
----------------------

* jsconf eu 2013 [slide](http://www.slideshare.net/xieccy/game-server-development-in-nodejs-in-jsconf-eu), [video](http://www.youtube.com/watch?v=NpC1GbPw-fk)
* lxjs 2013 [slide](http://www.slideshare.net/xieccy/game-server-development-in-nodejs), [video](http://www.youtube.com/watch?v=nvUGXjGrhg4)

Clients
--------------

* **Javascript**

   * Websocket version: [pinusnode / pinus-jsclient-websocket](https://github.com/pinusnode/pinus-jsclient-websocket)

   * Socket.io version: [pinusnode / pinus-jsclient-socket.io](https://github.com/pinusnode/pinus-jsclient-socket.io)

* **C**

   * Socket vesion: [node-pinus / libpinus](https://github.com/node-pinus/libpinus/)

* **iOS**

   * Socket.io version: [node-pinus / pinus-iosclient](https://github.com/node-pinus/pinus-iosclient)

   * Socket version: [ETiV / PinusClient-iOS-WebSocket](https://github.com/ETiV/PinusClient-iOS-WebSocket)
   * WebSocket version: [GeforceLee / Websocket-Pinus](https://github.com/GeforceLee/Websocket-Pinus)

* **Android & Java**

   * [node-pinus / pinus-androidclient](https://github.com/node-pinus/pinus-androidclient)

   * [Jzsues / pinus-websocket-java-client](https://github.com/jzsues/pinus-websocket-java-client)

* **Unity3d**

   * Socket.io version: [node-pinus / pinus-unityclient](https://github.com/node-pinus/pinus-unityclient)

   * Socket version: [node-pinus / pinus-unityclient-socket](https://github.com/node-pinus/pinus-unityclient-socket)

* **Flash**

   * Socket.io version: [stokegames / pinus-flashclient](https://github.com/stokegames/pinus-flashclient)

   * Socket version: [D-Deo / pinus-flash-tcp](https://github.com/D-Deo/pinus-flash-tcp)

* **Cocos2dx**

   * C++: [node-pinus / pinus-cocos2dchat](https://github.com/node-pinus/pinus-cocos2dchat)

Successful cases
--------------
  * [pinus successful cases](https://github.com/node-pinus/pinus/wiki/Pinus%E6%88%90%E5%8A%9F%E6%A1%88%E4%BE%8B)
