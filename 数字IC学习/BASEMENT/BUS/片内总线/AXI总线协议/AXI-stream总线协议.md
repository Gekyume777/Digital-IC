# BUS篇之AXI-stream总线协议
> AXI-stream放在了最后，在我学习stream协议之前我一直以为它是最难的，因为它的应用场景是高性能数据流，但是事实是他是最简单的，甚至比AXI-lite更简单。

## 基础提及
AXI4-Stream跟AXI4的区别在于AXI4-Stream没有地址接口，这样就不涉及读写数据的概念了，只有简单的发送与接收说法，减少了延时，允许无限制的数据突发传输规模。AXI4-Stream的核心思想在于流式处理数据。
### AXI-stream的应用场景介绍
因为AXI各版本的对比已经在《AXI总线协议基础》篇章讲过，就不多说了。其中AXI-Stream主要用于高速数据流传输，非存储映射接口；

在这里我们首先解释一下存储映射 （Memory Map）这 一概念。如果一个协议是存储映射的，那么主机所发出的会话（无论读或写）就会标明一个地址。这个地址对应系统存储空间中的一个地址，标明是针对该存储空间的读写操作。这个非常好理解，前面我们讲解AXI协议的时候，都是针对某个地址进行读写，那它就是存储映射的。
![存储映射](https://pica.zhimg.com/v2-ee755e89cbb2192a5c662319ef2f6ed4_1440w.jpg)

AXI-Stream接口在进行数据传输时不需要地址，在主从设备之间直接连续读写数据，主要用于如高速视频、高速 AD 、PCIe、DMA接口等需要高速数据传输的场合。我们通常把源端即数据发送的一方称为上游，另一方称为下游。

### AXI-stream的应用场景实例
下图是一个集成了各种AXI协议的SoC系统，这是一个典型的图像采集处理显示的系统，很多FPGA开发板的教学文档，实际上都会有该项目。
可以看到通过摄像头采集信息，其经过原始的处理以后会通过流数据（这里实际上可以有很多种流数据形式，我们以AXI-stream为例）的形式传输到Filter模块，这个Filter模块可能会进行图像的滤波，Crop等等操作。然后Transform模块可能又会进行插值操作，格式转换操作等等。但其输出往往还是AXI-stream，不能直接写到DDR，怎么办？
![AXI-stream的应用场景实例2](https://pic3.zhimg.com/v2-cb0f6290ca0c6d04cb1c57e8c2b203a2_1440w.jpg)
这个时候我们就需要一个DataMover模块，将Stream流数据转换为标准的AXI写请求，将数据搬运到指定的地址空间。再通过另外一个AXI DataMover将该地址空间的数据搬运出来，进行后处理，最后输出HDMI显示。DataMover这个模块非常有用，在这种图像/信号处理系统当中用的非常多非常多。（为什么需要写到地址空间再读回来呢？这种情况一般是帧率不匹配，所以需要借助DDR存储数据。此外这个DataMover可以用VDMA代替，更加适配图像相关的应用场景。
![AXI-stream的应用场景实例3](https://pica.zhimg.com/v2-37a2873dca577df2c1cce7c8ddc74d22_1440w.jpg)
加上DataMover的架构如上图所示，stream数据流就可以发出标准的AXI写请求了。

## AXI-Stream接口信号
AXI-Stream的接口信号如下图所示，AXI-Stream是点对点的接口，包括Master一方和Slave一方。同样的，其也采用握手协议，这里握手成功则代表数据成功传输，相应的可以更新下一组数据。
![AXI-Stream接口信号](https://pic4.zhimg.com/v2-7f2c51e31c29d9924557833bf7e11145_1440w.jpg)
这意味着几件事情：
1. AXI-Stream没有仲裁需求
2. AXI-Stream没有地址通道
3. AXI-Stream只有一条数据总线
看到这里，应该可以理解为什么我说AXI-Stream是最简单的AXI了吧。具体的信号内容，在数据流那里再解释。

### AXI-Stream握手机制
AXI的握手机制大差不差，都是两边同时拉高的时候为有效周期，并且分为三种情况。
#### 情况1 TVALID在TREADY之前拉高
这也是最常见的一种情况，后级因为种种原因暂时处理不了新的数据，因此会反压住前级模块，前级必须维持住VALID和INFORMATION不变，直到握手成功才允许更新，当握手成功也就意味着下级模块拿到了前级传的数据。
实际上在很多情况下，是不允许反压的。比如DSP系统，要求实时的源源不断的处理数据，这种情况下一旦反压，新的数又来了，就会丢数。一般这种系统出现这种情况是因为工作异常导致的，会直接报中断处理。
![AXI-Stream握手协议1](https://pica.zhimg.com/v2-c2541efc3d88c9a5e73508375662de68_1440w.jpg)

#### 情况2 TREADY在TVALID之前拉高
这种情况后级模块随时可以接收数据，一直在等着前级模块给数，比如前级模块还未开始工作，刚对其进行配置允许其采集数据，便是这样的情况。
![AXI-Stream握手协议2](https://pica.zhimg.com/v2-a07bce73aed173843aa426b08868254c_1440w.jpg)

#### 情况3 TVALID和TREADY同时拉高
该情况下，拉高当拍直接握手成功。
![AXI-Stream握手协议3](https://pic1.zhimg.com/v2-da47a1246a7f7eb584fcc7224a32b0e0_1440w.jpg)

同样的，VALID的逻辑生成，一定不能够依赖于READY，否则很有可能会造成死锁。但是反过来READY是可以依赖于VALID的，可以看到VALID拉高READY再拉高，不过现在一般也不这么做了，基本都是完全解耦的。

### AXI-Stream数据流
解释几个名词概念：
1. Transfer：一次握手成功就是一次Transfer，代表一笔最小粒度的数据传输发生；
2. Packet：一组信息传输成功，所谓的Packet可能包含一个Transfer也有可能是多个Transfers。这个概念类似于之前的一次Burst传输即Transaction；
3. Frame：AXI-Stream中最高层次的一组数据，代表了多个Packet。用的很少，一般只在视频图像传输中使用，代表一帧图像，其他时候可以不管；

接下来解释AXI-stream具体的信号功能，再把这张图拿上来
![AXI-Stream接口信号](https://pic4.zhimg.com/v2-7f2c51e31c29d9924557833bf7e11145_1440w.jpg)
像是数据信号、握手信号这种简单信号就不解释了，这里只解释一些需要辅助理解的信号：


- `TSTRB`，所谓的Strobe就是闸门，其每一个bit和DATA的每一个字节相对应，用来表示DATA的数据是否有效。

- `TLAST`，这个信号用来表示一组数据即Packet的最后一笔Transfer，当TLAST拉高，则代表整个的传输结束了。

- `TKEEP`，其也是说明总线上的数据是不是有效的。每一个bit和DATA的每一个字节相对应

那么`TSTRB`和`TSTRB`有什么区别呢？首先解释三个名词：
1. Data byte：代表这个字节的数据是需要传输且有效的；
2. Position byte：代表这个字节的数据是需要传输的，实际上是无效的，只不过需要用来占位置，大家就理解成补0那种操作即可；
3. Null byte：完全没用，可以丢弃；

然后我们再看一下，实际上TKEEP和TSTRB是要组合在一起使用的，其共有三种含义：
![TKEEP和TSTRB](https://picx.zhimg.com/v2-efe7cac631665fb2695c65daeec20e07_1440w.jpg)
也就是**这两个信号组合起来表示1byte数据的状态**，至于为什么取两个名字，下面举例说明：
`NULL Byte`：可以看到Null Byte啥作用都没有，直接没用上，传完第0Byte，传了个Null Byte，再传了个第1Byte，下游是知道应该怎么处理这个DATA信息的。
![NULL Byte](https://picx.zhimg.com/v2-7504462f098c99f1c3efae3c0f5b0ab9_1440w.jpg)
`Position Byte`：可以看到Position实际上是占据了这个位置的，相当于作为第二Byte来使用，虽然里面的数据是无效的。这种情况一般是传输队形要求固定，但每一组数据的某个Byte可以不看，就用以下的Position Byte。
![Position Byte](https://pic2.zhimg.com/v2-daaf2eddd9b5932a65aa50bd85ea0b49_1440w.jpg)

#### Position byte的实例
以下例子可以说明一下Position byte具体应用场景：
1. Data Mark：比如在视频处理当中，可以使用Position Byte当做一帧的开头；
2. Error Detection：每过多少比特插入一个Position Byte用于检测错误。如果不符合规律说明丢数之类的问题；
3. Data Group：就比如上图中，一次传4个Byte的数据，但是有一组或者两组数据是无效的，这样就可以用Position Byte。让数据的Group是规律的，同时Slave也可以感知到某个数据是无效的。

我们看下面这样的一个例子，该例子对应于上面的Data Mark。我们有这样的一个图片，总共16个Pixel，一共是4行4列。我们希望发过去，Slave那边知道这是一次传输的开始，因为它那边可能也不知道这是无用数据还是真正要用的数据。

这种情况下我们就可以在起始加入一个Position Byte。这样Slave一看，就知道一帧图开始了。然后正常的收数据，当第五次Transfer的时候（W4），后面3个Byte都是可以丢弃的，即设置为Null Byte。就这样五次Transfer作为一次循环。相比原始图像而言，可能浪费了一个周期，但是某些应用场景下Slave就是需要感知一帧图像的开始，使用这种方式就非常的合适。
![Position Byte实例](https://pic2.zhimg.com/v2-a75f55e32422dbfeb0b6cc1cc05ac105_1440w.jpg)

- `TID`信号一般是用来当分组使用，例如slave接收的数据是三路数据，类似于三相电路的机制，所以要分为0、1、2三组，通过TID进行区分，以方便后级的处理。大家也可以根据自己的应用场景，灵活的使用该信号。

- `TDEST`信号为数据流提供路由信息，但是我们刚刚说了AXI-stream是点对点的，所以很少用到这个。
![TDEST](https://pic2.zhimg.com/v2-80b62de2ab1ff9b97ad25afa485bd06d_1440w.jpg)
比如上图的例子，通过TDEST信号，就可以知道是发到哪个Slave。（实际上该信号用的很少很少
TUSER其实跟TID差不多，实际上都是附带一些额外想传输的信息而已，该信号更加的灵活，用户可以附带自己想要传输的额外信息。