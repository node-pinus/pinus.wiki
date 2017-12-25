Pinus provides a series of tools and libraries for developers to help developers to develop, debug, and deploy. These tools and libraries provide a large range of functionalities including server management & control, stress testing, also some of libraries that is commonly used in any applications.

### Command-Line Tool of Pinus

This tool can help developers to develop applications more conveniently and more efficiently, its functionalities include creation of a project , start an application, stop an application, close an application, etc., please refer to [pinus command-line tool documentation](pinus-command-line-tool) for more detail .

### Pinus-cli

pinus-cli is a client that can be used to manage server cluster, it should connect and register to the master server at first, and then you can send commands to server cluster to do some management, such as starting a server dynamically at runtime, viewing a server's status. Please refer to [pinus-cli documentation ] (pinus-cli-usage) for more detail.

### Pinus-robot

pinus-robot is a framework used to run benchmark and stress testing, please refer to [pinus-robot documentation] (pinus-robot-usage) for more detail.

### Pinus-daemon

pinus-daemon provides a daemon service, you can use this service for distributed deployment and log collection. Please refer to [pinus-daemon documentation] (pinus-daemon-usage) for more detail.

### Pinus-admin-web

pinus-admin-web is a web client to monitor server cluster based on [pinus-admin] (https://github.com/node-pinus/pinus-admin), you can use it to monitor running status, performance, logs and other information of server cluster through a browser. Please refer to [pinus-admin-web tool documentation](pinus-admin-web-tool-usage) for more detail.

### Pinus-sync

pinus-sync is a module that used to manage synchronization for the data that should be persistented between memory and external storage systems. Please refer to [pinus-sync documentation](pinus-sync-usage) for more detail.

### Pinus-protobuf

pinus-protobuf is a variant implementation for [google protobuf](http://code.google.com/p/protobuf/) written in javascript language, and using a json file to substitute ".proto" file. It parses the json file at runtime dynamicly, avoiding compiling .proto file. It is used to pack the communicate message in pinus framework more compactly. Please refer to [pinus-protobuf] (https://github.com/pinusnode/pinus-protobuf) for more detail.
