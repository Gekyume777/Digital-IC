# BUS篇之AHB总线协议基础
> 相比起APB总线，AHB总线要复杂得多，相应地，功能也强大地多。AHB总线是SoC的核心，他可以将片上的高速计算、存储单元连接在一起，构成一个整体。本篇主要解释AHB架构，数据传输方法会新开一篇。

## AHB版本变化
目前AHB协议有AHB2、AHB-lite、AHB5协议，AHB-lite的变化是在AHB2的基础上做了减法，而AHB5的变化是在AHB-lite的基础上做了加法。实际使用时可能不会分得太清，系统中需要某些信号可能就直接加上去了，不需要的可能直接就删除了，并不会太严格的说这是第几代AHB协议。但本着学习的目的，我还是想做下三代AHB协议的对比。

先回顾一下，AMBA总线的进化史，来理解一下AHB的变化
![AMBA总线的进化史](https://i-blog.csdnimg.cn/blog_migrate/4ef7888e0d6091c9a651c4dffbf5fa17.png)
- AMBA1.0：ASB协议和APB协议
- AMBA2.0：AHB协议、ASB协议和APB协议
- AMBA3.0：增加了AXI协议
- AMBA4.0：增加了ACE协议

本文主要基于AMBA2介绍AHB总线

### 各版本的AHB总线信号对比图
![AHB信号对比图](https://img2023.cnblogs.com/blog/1536533/202311/1536533-20231107212948691-1639893664.png)

### AHB2到AHB-lite
AHB2到AHB-lite的变化较大，架构都变了。
**AHB2架构**
- AHB2架构支持多Master操作，因此架构中有一个Arbiter和三个mux。
- Arbiter用于仲裁哪一个Master占据线权。因此AHB2协议中有一类Arbiter信号，如HBUSREQx、HLOCKx、HGRANTx、HSPLITx、HMASTERLOCK、HMASTER。
- mux是多路选择器，Addr mux和Write Data mux由Arbiter信号来确定选择，而Read mux由Decoder来确定选择。
- ![AHB2架构](https://img2023.cnblogs.com/blog/1536533/202304/1536533-20230409201209247-1696981432.png)

**AHB-lite架构**
AHB-lite在AHB2的基础上进行了简化，去除了Arbiter和其控制的Addr mux、Write mux。原先Arbiter的那些信号也就大多去除了，只留下了HMASTERLOCK信号，该信号作用是指明该主机正在执行锁定顺序的传输。（也就是说一般来说AHB-lite是单master）
![AHB-lite架构](https://img2023.cnblogs.com/blog/1536533/202304/1536533-20230409201342438-1508149.png)

**多Master的AHB-lite架构**
AHB-lite架构本身不再支持多主机操作，但不意味着AHB-lite无法实现多Master。协议中提供了多Master操作方案，即添加一个Multi-layer interconnect组件来实现多个Master和Slave的互联。
![多Master的AHB-lite架构](https://img2023.cnblogs.com/blog/1536533/202304/1536533-20230409201420554-527167663.png)

### AHB-lite到AHB5
AHB-lite到AHB5的变化不大，和APB的升级类似，AHB5的升级是为了适应SOC需求，新增了一些信号罢了。详细可以看上面的信号对比表格。

## AHB总线的宏观构造
### 总线组成
完整的AHB总线由以下四个部分组成:
- AHB主设备Master：发起一次读/写操作，某一时刻只允许一个主设备使用总线；
- AHB从设备Slave：响应一次读/写操作，通过地址映射来确定使用哪一个从设备；
- AHB仲裁器Arbiter：允许某一个主设备控制总线；
- AHB译码器Decoder：通过地址译码来决定哪一个从设备；
### 总线互连
![AHB总线互连](https://i-blog.csdnimg.cn/blog_migrate/fe5c16958ed77f96b4c123e224c78a88.png)
总线可以分为三组：
- 写数据总线（HWDATA）
- 读数据总线（HRDATA）
- 地址控制总线（HADDR）

### 操作概述
#### 发起传输
1. 有需要占用总线的Master想arbiter发出请求，arbiter通过仲裁授权给指定的Master，任何一个时间周期只能由一个master接入总线，对指定的slave进行读写操作。
2. 对于获得总线授权的master开始AHB传输，首先发出地址和控制信号，提供地址信息、传输方向、带宽和burst类型。
3. 总线统一规划slave的地址，译码器根据地址和控制信号确定哪个slave与master进行数据通信。数据传输通过数据总线来完成。
   
#### 数据周期
为了避免出现**三态总线**，AHB将读写总线分开，写数据总线用于从master到slave的数据传输，读数据总线用于从slave到master的数据传输，每笔传输包括一个地址和控制周期，一个或多个数据周期，地址和控制周期不能被扩展，因此slave必须在一个周期内采样地址信号。数据周期可以通过HREADY扩展，当HREADY为低时管传输加入一个等待状态使slave获得额外的时间来提供或采样数据，另外slave通过响应信号HRESP反映传输状态。

#### 其他
AHB支持批量式数据传送，可以自动递增地址，递增地址方式分别为：**持续递增**和**绕回传送**。（绕回传送指读写到严格边界的时候，回到起始地址进行读写，前者则是严格递增）

一般情况下master完成完整的burst传输，arbiter才会授权给其他的master接入总线，然而为了避免过大的判决延迟，arbiter也可能打断burst传输，这种情况下master必须再次接入总线完成终端的burst剩下部分的传输。


