# STA篇之FPGA时序分析
>FPGA时序这部分分成约束和分析两部分讲，本文主要讲时序分析。数字IC和FPGA的时序分析方法在核心原理上是一致的，可以比较平滑地迁移。时序约束能够让时序引擎正确地分析时序路径，在时序引擎完成时序分析后，我们再根据输出的时序报告进行时序分析，改进我们的设计电路，这就是时序分析的完整流程。
## 时序分析
时序分析本质上就是一种时序检查，目的是检查设计中所有的D触发器是否能够正常工作。时序分析其实就是分析四个东西，检查D触发器的同步端口（数据输入端口）的变化是否满足建立时间要求（Setup）和保持时间要求（Hold）；检查D触发器的异步端口（异步复位端口）的变化是否满足恢复时间要求（Recovery）和移除时间要求（Removal）。
**恢复时间（Recovery Time）** ​​是​​异步信号撤销时刻​​到​​后续时钟有效沿​​之间的最小时间间隔，防止撤销过晚。（保证触发器在异步信号撤销后，有足够时间​​退出复位状态并响应时钟沿）
**移除时间（Removal Time）​** 时钟有效沿​​到​​异步信号撤销时刻​​之间的最小时间间隔，防止撤销过早。（防止异步撤销信号​​过早移除​​导致触发器内部状态冲突，类似数据保持时间）

![时序分析](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAMD0MKae3IDtckdyUSXF2LPrpfV43PU0ve770ibiaq8ic9bZhuibT66IS5A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
### 静态时序分析（STA）
采用穷尽分析方法来提取出整个电路存在的所有时序路径，计算信号在这些路径上的传播延时，检查信号的建立和保持时间是否满足时序要求，通过对最大路径延时和最小路径延时的分析，找出违背时序约束的错误。它不需要输入向量就能穷尽所有的路径，且运行速度很快、占用内存较少，不仅可以对芯片设计进行全面的时序功能检查，而且还可利用时序分析的结果来优化设计，因此静态时序分析已经越来越多地被用到数字集成电路设计的验证中。

### 动态时序分析（DTA）
将布局布线生成的布线延迟信息反标注到门级网表中进行仿真，检查是否存在时序违例。此时的仿真包括门延迟和布线延迟信息，能够较好反应芯片的实际工作情况。因为不可能产生完备的测试向量，覆盖门级网表中的每一条路径。因此在动态时序分析中，无法暴露一些路径上可能存在的时序问题。

静态和动态时序分析的主要区别是**是否存在输入向量**，个人理解是动态时序分析更贴近真实电路场景并且和定制性更高，但是问题是无法覆盖所有网表路径。

### 关于工具
> 静态时序分析使用的工具：
1. Xilinx Vivado Intergreated Design Environment Time Engine
2. Altera Quartus II Timequest
3. DC、Primetime（Sysnopsys）等

> 动态时序分析使用的工具：
1. Mentor Modelsim 
2. Cadence NC-Verilog 
3. Sysnopsys  VCS

### 静态时序分析前的准备工作和基本术语
#### 准备工作
撰写基本的时序约束文件（.sdc文件），告知时序引擎一些必要的信息（比如时钟，输入输出延时等）。若没有正确的时序约束，那么时序分析的结果是没有意义的。

#### 基本术语
- 源时钟（Source Clock/Launch Clock，也称为发起时钟）
- 目的时钟（Destination Clock/Capture Clock，也称为捕获时钟）
- 发起沿（launch edge,源时钟产生数据的有效时钟沿）
- 捕获沿（capture edge,目的时钟捕获数据的有效时钟沿）
发起沿通常在0ns，捕获沿通常在下一个发起沿，发起沿和捕获沿通常相差一个时钟周期。
![发起沿和捕获沿](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAhTQzfecALlCs2mwrbE1NbGNQBEPfMVnf04UpQA6kRaMzOlK5KxoTFw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

### 时序路径的三要素
> 时序路径本质上就是一个触发器向另一个触发器传递数据的路径，那么所以实际上需要考虑的路径有三个，两个触发器之间的路径（数据路径），时钟源分别到两个触发器的路径。
- 源时钟路径：从源时钟的源节点（通常是FPGA的时钟输入引脚）到源寄存器的时钟端口的路径。当时序路径的起点是FPGA输入端口时，该时序路径是没有源时钟路径的。
- 数据路径：从时序路径的起点到时序路径的终点之间的数据传播路径。时序路径的起点可以是源寄存器的时钟端口或FPGA的输入端口，时序路径的终点可以是目的寄存器的输入端口或FPGA的输出端口。
- 目的时钟路径：从目的时钟的源节点（通常是FPGA的时钟输入引脚）到目的寄存器的时钟端口的路径。当时序路径的终点是FPGA的输出端口时，该时序路径是没有目的时钟路径的。

 ![时序路径](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAmUN58qp4YJAjIVdpCekm5E02M8AgmQNDPgq6QPh7NGc0CoTAK3w9nQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

### FPGA中常见的四种时序路径
  **第一种，从FPGA的输入端口到目的寄存器的数据输入端口。**
> 第一步数据由Board clock发起并在FPGA外部产生，第二步数据经过Input Delay的延迟后到达FPGA的输入端口，第三步据经过FPGA的Internal Delay后到达由目的时钟驱动的目的寄存器。

这种路径是没有源时钟路径的，用户需要约束Input Delay和时钟来告知时序引擎必要信息，时序引擎才能正确的分析这种路径。

  **第二种，从源寄存器的时钟端口到目的寄存器的数据输入端口。**
> 第一步数据由源时钟发起并在FPGA内部产生，第二步数据经过Data Path Delay后到达由目的时钟驱动的目的寄存器。

这种时序路径是最常见的，用户需要约束源时钟和目的时钟告知时序引擎必要的信息，时序引擎才能正确的分析这种时序路径。

  **第三种，从源寄存器的时钟端口到FPGA的输出端口。**
> 第一步数据由源时钟发起并在FPGA内部产生，第二步数据经过Internal Delay后到达输出端口，第三步数据经过Output Delay后被Board Clock捕获到。

这种路径是没有目的时钟路径的，用户需要约束Output Delay和时钟来告知时序引擎必要信息，时序引擎才能正确的分析这种路径。

  **第四种，从源寄存器的时钟端口到FPGA的输出端口。**
> 数据横穿FPGA，没有经过任何触发器，这种路径也叫in-to-out path，约束输入和输出延时的参考时钟可以使用虚拟时钟。

这种路径中只有数据路径，用户需要约束Input Delay和Output Delay，告知时序引擎必要的信息，时序引擎才能正确的分析这种时序路径。

 ![FPGA的四种时序路径](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA8Kn3v8LlcwFYicictyz92ibVWstnRzCfYzYFmEic5rOlqOJR3FkHOialG6A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

 ## 建立时间（Setup）检查

###  时序引擎如何进行Setup检查

> 确立建立时间要求 -> 计算数据的需求时间 -> 计算数据的到达时间 -> 计算时序裕量（slack）

**1. 确定建立时间要求（确定用于建立时间分析的发起沿和捕获沿）**
时序引擎会找出发起时钟和捕获时钟的最小公共周期，然后在最小公共周期内找到所有发起时钟沿和捕获时钟沿的所有可能的情况，并在所有可能的情况中挑选出最小的建立时间需求（大于0），从而确定了Launch edge和Capture edge。
 ![确定建立时间要求](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAGOticSEK8AyE1DN5sOaAMh0EcH0IiaWdpJtDAxpFHnenKyL3omfSDVPA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1) 
 要确定最小建立需求，需要分析发起沿和捕获沿的最小时间差值。图中展示了四种情况，分别是0ns-4ns,0ns-8ns,6ns-8ns,6ns-12ns显然最小的建立时间路径是6ns-8ns，Setup path requirement = 8ns - 6ns = 2ns.（该分析用于确定Launch edge和Capture edge）

 **2. 计算数据的需求时间**
destination clock path delay指示目的时钟的路径延迟，两个加项组成时钟最终抵达目的触发器的时间，clock uncertainty指示的是时钟进入触发器的不确定时延。
```
 Data required time(setup) = capture edge time  
                           + destination clock path delay 
                           - clock uncertainty  
                           - setup time
 ```

 **3. 计算数据的到达时间**
```
Data arrival time(setup) = launch edge time 
                          + source clock path delay 
                          + datapath delay 
```

 **4. 计算Setup的裕量（slack）**
```
Slack(setup) = data required time - data arrival time
```
这一流程展示了FPGA流程中时序裕量（setup）的计算方式。

###  Setup分析实例
1. Data Arrival time = lauch edge + Tclka + Tco + Tdata(Tlogic+Tnet)  
**Tclka是a的时钟偏斜 Tco是触发器输出延迟**

![Setup分析实例1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAx4eyuE4DniaNIVFTxYHPqzKFDia0XQRT7JyWTf2El6gvjYGufLqn2rPg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

2. Data Require Time = capture edge + Tclkb - Tsu
**Tclkb是b的时钟偏斜 Tsu是触发器的建立时间**

![Setup分析实例2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAMicwOEMibmYmfABOEVMRf3YP9KIl7djoAw2ZM2DcD7fenGV4pMlZRw5w/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

3. Setup Slack= Data Require Time  - Data Arrival Time

![Setup分析实例3](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAGiaCSibQoBHI6nWGiardvwp7kjhJwPicx4jl00D30pfdAQsfKuqJiaysZZQ/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1)

###  根据公式分析哪些因素会导致Setup Slack为负
> 原公式
> Setup Slack = （Capture edge – Launch edge）+ （destination clk delay – source clk delay）- Setup time - clk uncertainty – datapath delay
> 总结公式
> Setup Slack =  Setup Requirement（>0） + clk skew – Tsu – Tclk uncertainty – Tlogic – Tnet - Tco

**1. Setup Requirement 与实际情况不符（重要）**
建立时间需求过小，这种情况通常会在同步跨时钟域路径中出现，在**同步跨时钟域**路径中的源时钟频率与目的时钟频率的相位关系虽然是已知的，但是时序引擎默认选择的捕获沿通常都是错误的，需要用户通过多周期路径约束的方式手动修正建立时间需求。比如下图中，两个同频不同相的同步时钟，时序引擎默认选择的捕获沿是目的时钟第二个上升沿，导致建立时间需求非常小，最终肯定会导致时序违例。
![时序不满足情况1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAicLLHyY2ibGJXVS9vwHxkAFY2BuFyrwlibsys3FuJwicKlJOKe43OkVt9g/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1)

**2. clk skew为负值，且很大**
通常情况下，同一个时钟下的时钟歪斜不应该超过**300ps**，同步跨时钟域路径的时钟歪斜不应该超过**500ps**，异步跨时钟域路径的时钟歪斜一般比较大，因为它们的时钟源不同。当出现时钟偏斜大的情况时:
- 检查源时钟路径和目的时钟路径上是否干净，时钟路径上是否引入了组合逻辑，时钟路径是否使用了过多的BUFGCE（全局缓冲），时钟路径上是否级联了多个BUFGCE导致时钟延时变大。
- 检查源时钟路径和目的时钟路径所经过的模块是否相同，比如源时钟路径上经过 BUFGCE，PMMCM（混合模式时钟管理器），但是目的时钟路径上只经过了BUFGCE。

如下图所示，第一条路径的源时钟路径上有BUFGCE/MMCM/BUFGCE，而目的时钟路径上只有BUFGCE，所以源时钟路径和目的时钟路径的延时不同，导致时钟歪斜较大，应该尽量避免此类路径。第二条路径的源时钟和目的时钟都是来源于MMCM的不同的时钟，所以时钟歪斜较小。

![时序不满足情况2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwATFflp5CQ8ibwwZkn47m0ugPHsAurg73OCuUvx8qZicQWOO5tMzMxRy4Q/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1)

**3. Tsu/Tco大（重点）**
当设计中使用Block（DSP/Block RAM等）时，应该要注意以下问题。对于以这些Block为时序路径的起点或终点的时序路径，这些Block的Tsu/Th/Tco都比普通的寄存器大，而且这些Block的布线延时和时钟歪斜比较大。**所以当使用这些Block作为时序路径的终点时，它的起点一定要是触发器，** 比如说一个Block RAM的写数据信号，输入进Block前最好打一拍。**当使用这些Block作为时序路径的起点时，应该使用Block 内部的输出寄存器，比如使用由Block RAM组成的FIFO时，尽量不要使用首字置出的，而使用打一拍后输出的，** 使用后者可以显著降低Tco。**当时序路径为从一个Block到另一个Block时，中间需要进行打拍操作。当使用这些Block的控制端口时，应该保证这些控制信号的低扇出，如使用由Block RAM组成的FIFO时，应该尽量降低读/写能信/地址信号的扇出。**


**4. Tlogic大（重点）**
一般情况下，逻辑延时与时序路径的逻辑层级数息息相关，逻辑层级是指时序路径的起点和终点之间组合逻辑单元（LUT）的个数，而逻辑层级多一级意味着多1个LUT的延时加1条连接LUT的网线延时。通常一级逻辑层级的延时标准是1个LUT加1根网线的总延迟为0.5ns，如果某条路径的逻辑级数大于时钟周期/0.5ns，那么这条路径就被称为长路径。常用的处理长路径的方案有两种：
- 修改rtl代码，在长路径的逻辑中插入流水线，将长路径打破分为多条短路径；
- 使用综合工具的retiming优化方式，retiming实际上是寄存器重定向，原理是当某条长路径的相邻路径的建立时间裕量较大，那么它可以调整中间寄存器的位置，来调整布线延迟，通过适当增加相邻路径的布线延迟而减少长路径的布线延迟，使得那些时序违例较小的长路径通过这种微调实现时序收敛。需要强调的是，这种方式优化的力度非常有限，它只适合时序违例较小的长路径，对于一些延时特别大的长路径而言，也是无力回天。


**5. Tnet大**
一般情况下，布线延迟与设计整体或局部模块的资源利用率以及拥塞程度息息相关。
在正常情况下，一条网线的延时小于1ns，在发生拥塞的区域，网线的延时可能达到若干ns，导致布线延时显著增加。为了解决布线延迟大，需要从降低资源利用率和降低拥塞程度下手，比如某个模块使用了大量的寄存器堆，占用了大量的资源，此时应该考虑使用Block RAM代替这些寄存器堆；某个模块使用了大量的数据选择器，此时应该考虑如何优化这些数据选择器；某个模块的控制信号扇出比较大，与其他模块的互联很重，此时应该考虑如何降低这些信号的扇出；某条时序路径的起点或终点是Block，由于Block的位置比较固定，所以Block的布线延迟会大一些。最后需要强调的是，**一定要额外关注高扇出的网线也会对布线延时产生影响。**

## 保持时间（Holdup）检查
**1. 确定保持时间要求（确定发起时钟沿和捕获时钟沿）**
保持时间要求是以建立时间要求为基础的，保持时间要求有两种： 
> 当前建立时间的发起沿产生的数据不能被当前建立时间的捕获沿的前一个有效沿捕获
>  当前建立时间发起沿的下一个有效沿产生的数据不能被当前建立时间的捕获沿捕获
> 
![保持时间时序1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAg4l2aDxBBqDc1uibhj91F4KS3S06VQEeo9N4lsEsnKpnV4EleGDHkBg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
 根据所有的建立时间需求找到所有的保持时间需求，并从保持时间需求（可正可负）中找到最大的保持时间需求。
![保持时间时序2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAx2o6698XPicR0F4g6gO3tGsAteogcyicglqy8ibYwyteydb68AhAias4OA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

 **2. 计算数据的需求时间**
```
 Data required time(hold) = destination clock capture edge time
                           + destination clock path delay 
                           - clock uncertainty  
                           - hold time
 ```

 **3. 计算数据的到达时间**
```
Data arrival time(hold) = source clock kaybcg edge time
                        + source clock path delay 
                        + datapath delay 
```
 **4. 计算Hold up的时序裕量（slack）**
 Slack(hold) = Data arrival time - data required time

 ### Hold up分析实例
> Data Arrival time（new data） = lauch edge + Tclka + Tco + Tdata(Tlogic+Tnet) 
Data Require time = capture edge + Tclkb + Th  Hold up slack = Data Arrival time - Data Require time
![保持时间时序实例](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAzzTqw54C321LjzXJl0cUUuiah0DNDDZJzMNxX5SrK0gbG5ibicZXPxYCA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
Hold up Slack为负的情况比较少见，**当Setup Slack有较大裕量时，通常工具会自动插入延时来增加Hold up Slack。**
- 保持时间需求大于0（通常由**时序引擎选择错误的捕获沿导致**）
- 时钟歪斜大于300ps（通常由时钟路径上的组合逻辑导致） 
- Th过大（通常由时序路径终点为Block导致）

## 时序引擎如何进行recovery检查
```
Required Time:(recovery) = destination clock edge start time
                         + destination clock path delay
                         - clock uncertainty
                         - recovery time

Arrival Time(recovery) = source clock edge start time
                       + source clock path delay
                       + datapath delay

Slack(recovery) = Required Time - Arrival Time
```

## 时序引擎如何进行Removal检查
```
Required Time(removal) = destination clock edge start time
                       + destination clock path delay
                       + clock uncertainty
                       + removal time

Arrival Time(removal) = source clock edge start time
                      + source clock path delay
                      + datapath delay

Slack(removal) = Arrival Time-Required Time
```




