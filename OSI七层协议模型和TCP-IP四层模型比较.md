### OSI参考模型与TCP/IP参考模型

ISO制定的OSI参考模型的过于庞大、复杂招致了许多批评。与此对照，由技术人员自己开发的TCP/IP协议栈获得了更为广泛的应用。如图所示，是OSI参考模型与TCP/IP参考模型对比示意图。

![OSI参考模型与TCP/IP参考模型对比](https://github.com/wenhao90/Socket/blob/master/images/1.jpg)

TCP/IP参考模型简化了OSI参考模型，其将OSI参考模型的应用层、表示层、会话层合并为TCP/IP参考模型的应用层，将OSI参考模型的数据链路层、物理层合并为TCP/IP参考模型的主机到网络层。


## TCP/IP参考模型

###TCP/IP参考模型的层次结构

TCP/IP协议栈是美国国防部高级研究计划局计算机网（Advanced Research Projects Agency Network，ARPANET）和其后继因特网使用的参考模型。ARPANET是由美国国防部（U.S．Department of Defense，DoD）赞助的研究网络。最初，它只连接了美国境内的四所大学。随后的几年中，它通过租用的电话线连接了数百所大学和政府部门。最终ARPANET发展成为全球规模最大的互连网络-因特网。最初的ARPANET于1990年永久性地关闭。

TCP/IP参考模型分为四个层次：应用层、传输层、网络互连层和主机到网络层。如下图所示。

![](https://github.com/wenhao90/Socket/blob/master/images/2.jpg)

在TCP/IP参考模型中，去掉了OSI参考模型中的会话层和表示层（这两层的功能被合并到应用层实现）。同时将OSI参考模型中的数据链路层和物理层合并为主机到网络层。下面，分别介绍各层的主要功能。

#### 1.主机到网络层

实际上TCP/IP参考模型没有真正描述这一层的实现，只是要求能够提供给其上层：网络互连层一个访问接口，以便在其上传递IP分组。由于这一层次未被定义，所以其具体的实现方法将随着网络类型的不同而不同。　　

#### 2.网络互连层

网络互连层是整个TCP/IP协议栈的核心。它的功能是`把分组发往目标网络或主机`。同时，为了尽快地发送分组，可能需要沿不同的路径同时进行分组传递。因此，分组到达的顺序和发送的顺序可能不同，这就需要上层必须对分组进行排序。　

网络互连层定义了分组格式和协议，即IP协议（Internet Protocol）。　　

网络互连层除了需要完成路由的功能外，也可以完成将不同类型的网络（异构网）互连的任务。除此之外，网络互连层还需要完成拥塞控制的功能。　　

#### 3.传输层

在TCP/IP模型中，传输层的功能是`使源端主机和目标端主机上的对等实体可以进行会话`。在传输层定义了两种服务质量不同的协议。即：`传输控制协议TCP（transmission control protocol）`和`用户数据报协议UDP（user datagram protocol）`。　　

+ TCP协议是一个面向连接的、可靠的协议。它将一台主机发出的字节流无差错地发往互联网上的其他主机。在发送端，它负责把上层传送下来的字节流分成报文段并传递给下层。在接收端，它负责把收到的报文进行重组后递交给上层。TCP协议还要处理端到端的流量控制，以避免缓慢接收的接收方没有足够的缓冲区接收发送方发送的大量数据。　　

+ UDP协议是一个不可靠的、无连接协议，主要适用于不需要对报文进行排序和流量控制的场合。　

#### 4.应用层　　

TCP/IP模型将OSI参考模型中的会话层和表示层的功能合并到应用层实现。　　

应用层面向不同的网络应用引入了不同的应用层协议。其中，有基于TCP协议的，如文件传输协议（File Transfer Protocol，FTP）、虚拟终端协议（TELNET）、超文本链接协议（Hyper Text Transfer Protocol，HTTP），也有基于UDP协议的。


### TCP/IP报文格式　

#### 1.TCP/IP报文格式

IP协议是TCP/IP协议族中最为核心的协议。它提供不可靠、无连接的服务，也即依赖其他层的协议进行差错控制。在局域网环境，IP协议往往被封装在以太网帧中传送。而所有的TCP、UDP、ICMP、IGMP数据都被封装在IP数据报中传送。如图所示：

![TCP/IP报文封装](https://github.com/wenhao90/Socket/blob/master/images/3.jpg)

#### 2.IP报文格式

![IP头部格式](https://github.com/wenhao90/Socket/blob/master/images/4.jpg)




















原文网址：http://blog.csdn.net/sprintfwater/article/details/8751453