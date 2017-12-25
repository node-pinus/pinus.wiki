pinus是基于Node.js的，目前pinus已经完全支持Windows、Linux、Mac等多种平台。

准备
========

* 确保你的机器可以上网,因为安装pinus的过程需要从网上下载其依赖的包。

* 确保你的系统上已经要安装了Node，目前最新的Node提供了已经编译好的二进制安装包，包括Windows，Mac和Linux等平台。想省事的话，直接去[这里](http://nodejs.org/download/ "下载Node安装包")下载对应的安装包，直接安装就好了。Node同时也提供了传统的从源码编译的方式安装，不过比起直接使用二进制的方式要麻烦。

安装pinus
===========

使用npm(node包管理工具)全局安装pinus: 

    $ npm install pinus -g

可以通过如下命令下载源代码的方式安装

    $ git clone https://github.com/node-pinus/pinus.git
    $ cd pinus
    $ npm install -g

其中-g表示全局安装，关于npm的使用问题，可以参考[npm的文档](https://npmjs.org/doc/ "npm的文档")，里面有详细的npm使用的介绍。如果安装过程中没有报错误，说明安装成功。

下面我们将通过一个[HelloWorld项目](pinus的HelloWorld "HelloWorld")来检验我们的安装是否成功。