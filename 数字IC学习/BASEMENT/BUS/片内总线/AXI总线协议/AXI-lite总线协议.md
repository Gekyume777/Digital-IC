# BUS篇之AXI-lite总线协议
> AXI-lite是AXI族里最简单的一个version，我们打算从AXI-lite开始学起，如何包括AXI-lite的底层原理，如何设计AXI-lite slave，如何调用AXI-lite接口。

## AXI-lite基础
### 核心特征
AXI_Lite顾名思义即简化版的AXI协议，是对完整的AXI协议裁剪后的AXI协议；
特点：

1. 突发长度永远是1，即只能单次读写，无法连续读写，常用于配置寄存器；
2. 由于删减了逻辑，其资源也消耗较少；
3. 地址映射，相较于AXI-Stream，AXI-Lite的每个数据读写都需要对应的地址；

### 系统框图
![AXI-lite系统框图](https://i-blog.csdnimg.cn/blog_migrate/0bb8de91457df933073930b4490614ed.png)
首先，AXI_Lite的读写通道分离，即AXI是一种全双工总线，在同一时刻可以同时进行读写操作；其次，写通道又分为 写地址通道，写数据通道，写响应通道；
读通道又分为，读地址通道，读数据通道；

## AXI-lite信号表
![AXI-lite写信号表](https://i-blog.csdnimg.cn/blog_migrate/077d0a7d321c298c16920f54ee164d10.png)
![AXI-lite读信号表](https://i-blog.csdnimg.cn/blog_migrate/f2178b9bbd2f51054faff638da5768bc.png)
看着很多，其实就是刚刚说的那五组信号基于握手协议的展开。

## AXI-lite的握手协议
为了理解AXI-lite的读写时序，首先需要理解基于valid-ready的握手机制。握手协议其实在很多场景都有出现，是IC设计师需要充分掌握的基础。
AXI 基于valid-ready的握手机制：
- 发送方（主）通过置高 vaild 信号表示地址/数据/控制信息已准备好，并保持在消息总线上；
- 接收方（从）通过置高 ready 信号表示接收方已做好接收的准备。在 ACLK 上升沿，若 vaild、ready 同时为高，则进行数据传输。

### 需要注意
**1. 死锁问题**
  发生在VALID等待从机的READY信号，同时READY也在等待主机的VALID信号；
  在这种情况下，VALID信号持续为0，等待READY信号的拉高；
  而READY信号也持续为0等待VALID信号的拉高；
  两个信号则同时处于低电平状态，则总线出现死锁；

因此valid和ready不能相互依赖，避免产生相互等待的死锁， 通常建议ready和valid完全独立，这样主从双方都有终止通信的能力。 若想要从机接收全部的来自主机的数据，可设 ready = H 。

**2. 数据变化**
有两个关键的逻辑
1. 数据有效的时间点从vail信号拉高开始，vail信号拉低结束
2. 数据更新时间从ready和vail均拉高的第一个时钟上升沿开始，任何一个拉低结束
   
根据 valid、ready 到达时间，可以分为 3 种情况，如右图。 应当注意到，在 valid 置高的同时，发送方就应该给出有效数据，并将有效数据保持在总线，而在之后的 ACLK 上升沿，若 valid、ready 均有效，则应更新有效数据。
![handshaking时序1](https://i-blog.csdnimg.cn/blog_migrate/643805d340bc262afe99969eefb83202.png)
![handshaking时序2](https://i-blog.csdnimg.cn/blog_migrate/25c80ea0a77be13ade07867a89034663.png)

注：关键时序图形的约定如下
![关键时序图形的约定](https://i-blog.csdnimg.cn/blog_migrate/8b8b5365ebb5f9c3be79e4a3eec97efa.png)
>​​Transient(瞬态):指信号在稳定状态之间变化时经历的​​短暂过渡过程​​或​​不稳定的振荡期​​。
Bus stable(总线稳定): 表示​​总线上的数据或地址信号处于一个有效的、明确不变的、可以被可靠读取的状态​​.

**为什么需要用握手协议？**
  为了解决亚稳态的问题，数据在跨时钟域传输时，往往会出现亚稳态，为了避免亚稳态被采样，常常采用握手协议来传输数据；AXI中的握手协议可以保证每个通道的数据传输时，大大减小出现亚稳态的概率；且数据传输在VALID与READY信号同时有效时立即发生；

## AXI-lite的读写时序
#### AXI-lite发生一次写操作的具体过程：

1. 首先主机将地址与数据分别放到写地址通道与写数据通道上，并将相应的VALID信号拉高，并等待从机发出响应信号；
2. 从机检测到写地址的VALID信号与写数据的VALID信号同时为高时，将数据写入到对应的寄存器中，并拉高READY信号，发出响应；
3. 主机检测到READY信号与响应信号后，拉低VALID信号；从机将READY信号拉低；
![AXI写时序](https://i-blog.csdnimg.cn/blog_migrate/1527dd6a02c82d128568d089e22f4a72.png)
写数据WDATA在AWREADY、AWVALID、WREADY、WVALID同时有效时被写入寄存器；
这一点和FULL很大不同，因为他只有单次突发，所以这样的效率更高，而不是等地址握手结束之后再数据握手。

#### AXI-lite发生一次读操作的具体过程：

1. 主机将读地址放到读地址通道上，并拉高VALID信号，等待从机的READY信号；
2. 从机检测到读地址的VALID信号后，对读地址进行采样，并拉高READY信号；
3. 从机将读数据放到读数据总线上，并拉高VALID信号，主机检测到VALID后，将读数据采样，并拉高READY信号；主机拉低VALID信号，从机拉低READY信号；
![AXI读时序](https://i-blog.csdnimg.cn/blog_migrate/392b9dab786f4e80a9b2b76e8e3354d1.png)
