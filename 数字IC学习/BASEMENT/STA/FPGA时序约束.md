# STA篇之FPGA时序约束
> 时序引擎能够正确分析4种时序路径的前提是，用户已经进行了正确的时序约束。时序约束本质上就是告知时序引擎一些进行时序分析所必要的信息，这些信息只能由用户主动告知，时序引擎对有些信息可以自动推断，但是推断得到的信息不一定正确。

时序分析篇已经展示了四种场景的时序路径（外内 内外 内内 外外）
- 第一种路径需要约束Input_delay；
- 第二种路径需要约束时钟；
- 第三种路径需要约束output_delay；
- 第四种路径需要约束Max_delay/Min_delay；
![四种时序路径](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA8Kn3v8LlcwFYicictyz92ibVWstnRzCfYzYFmEic5rOlqOJR3FkHOialG6A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

## 时钟约束
### 时钟约束类型
首先用户必须要正确的约束时钟，时序引擎才能根据时钟信息进行各种时序检查。用户可以通过tcl语法可以写出.xdc/.sdc后缀的时序约束文件完成约束工作。用户约束时钟时，一般有**两种类型**的时钟需要约束。

- **主时钟（Primary Clock）**
主时钟（Primary Clock）有两种类型：第一种是从FPGA的全局时钟输入引脚输入的时钟；第二种是从高速收发器（​​GTY/GTM等用于芯片通信的硬核收发器）输出给用户的恢复时钟

- **生成时钟（Generated Clock）**
生成时钟（Generated Clock）有两种类型：第一种是由FPGA的专用时钟管理模块（PLL/MMCM）产生的时钟（这种时钟可以由时序引擎自动推断出来）；第二种是由用户通过LUT或寄存器产生的时钟（这种时钟必须由用户手动约束）。

主时钟和生成时钟嗯对主要区别是来源，主时钟来源于芯片外部输入，生成时钟是由FPGA通过内部逻辑从主时钟派生的。

**1. 主时钟（Primary Clock）约束**
在tcl中可以使用`Create_clock`对主时钟进行时序约束，而主时钟又分为以下两种。
第一种是从FPGA的全局时钟输入引脚输入的时钟：
当全局时钟输入引脚是sysclk，时钟周期10ns，占空比50%，相移0度，有
```
create_clock -period 10 [get_ports sysclk]
```
![系统主时钟1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAF0K2vn2vf4j5GoMrG9n14EzkaiczmE7gHem0pQiaGzfrWial1x1CYxwicA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
当全局时钟输入引脚是`ClkIn`，时钟周期10ns，占空比25%，相移90度，有
```
create_clock -name devclk -period 10 -waveform {2.5 5} [get_ports Clkin]
```
![系统主时钟2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAWGkCMRIQ8ib2XJliawPse3RWFM1Cm51B6kXVPmiaJDYqlDatY0dRczcEg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
第二种是从高速收发器输出给用户的恢复时钟 
当全局时钟输入引脚是sysclk，时钟周期3.3ns，占空比50%，相移0度，有
```
create_clock -name rxvclk -period 3.33  [get_pins gt0/RXOUTCLK]
```
![高速收发器时钟](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAaHspH7dcBEuyOte4lpughEkOEicjxlIpMHniaU5xFqqLS0cYabVFzTGQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

**2.生成时钟（Generated Clock）约束**
在tcl中可以使用`Create_clock`对生成时钟进行时序约束，每个生成时钟都会对应一个时钟源（Master_clk），这个时钟源可以是Primary Clock或者另一个Generated Clock。
在约束生成时钟时，用户不需要描述生成时钟的周期和波形，只需要描述由Master_clk经过了怎样的变化而产生的生成时钟即可。比如经过**分频（-devide_by）**，**倍频(-multiply_by)**，**反相（-invert）**，**相移（-edge_shift）** 等等操作。
下面展示几种生成时钟的约束方法，包括Master_clk是不同源的情况，其中-source用于指定Master_clk是最重要的参数，再通过其他参数描述Master_clk产生的变化。**其中divide和multiply操作是直接给时钟信号倍频，edge是做边沿映射，后者既能做倍频又能做相移。**
![生成时钟1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAr4ibhicRMseWmOeTUSjBMwf3EMfKKajnZsflNpu7K4MynB0ibwlG2mX6A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
```
create_clk -name clkin -period 10ns [get_ports] #generate main(master) clk

#option 1 将源时钟clkin二分频 并连接到REGA/Q物理端口
create_generated_clock -name clkdiv2 source [get_ports clkin] -divide_by 2  [get_pins REGA/Q]

#option 2 将REGA/C端口时钟二分频 并连接到REGA/Q物理端口
create_generated_clock -name clkdiv2 source [get_ports clkin] -divide_by 2  [get_pins REGA/Q]

#option 3 将REGA/C端口时钟二分频(采用指定边沿形式) 并连接到REGA/Q物理端口
create_generated_clock -name clkdiv2 -source [get_pins REGA/C] -edge {1 3 5}  [get_pins REFA/Q] 
```
当生成时钟需要进行相移时，使用-edge_shift选项。并且`-edge_shift`不能与`-divide_by`/`-multipl_by`/`-invert`同时使用。
![生成时钟2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA8xEYbkA37E4MiaJhrgLM4cYhsvZRiafFBae8mQibboD4HObdYodsFdkDw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
```
create_clock -name clkin -period 10 [get_ports clkin]

create_generated_clock -name clkshift -source [get_pins mmcm0/CLKIN] edge {1 2 3} -edge_shift \
 {2.5 0 2.5} [get pins mmcm0/CLKOUT]
```

时序引擎默认情况下会分析所有时钟之间的时序路径，用户可以通过时钟分组`set_clock_group`命令或伪路径`set_false_path`命来关闭一部分路径的时序分析。
> 使用`set_clock_group`命令，时序引擎会将不同分组的时钟之间的路径分析关闭，相同分组的时钟之间的路径仍然存在。

> 使用`set_false_path`命令，时序引擎会忽略两个时钟的双向路径，被忽略的路径不一定能够正常工作，需要用户确保该路径使用了两级触发器同步或按照异步数据传输方式传输数据。用户负责保证这些被忽略的路径可以正常工作。

### 两个时钟之间的关系
**1. 同步时钟（synchronous clock）** 
**两个时钟之间的相对相位关系是固定的**（两个时钟来源于同一个Primary clock），并且这两个时钟的频率的最小公共周期是个整数。
比如一个生成时钟（200M）和该生成时钟的Master_clk（100M）之间就属于同步时钟关系，因为这两个时钟的相位关系肯定是确定的，并且可以找到两个时钟的最小公共周期。通常情况下，一个Primary Clock和它产生的生成时钟之间都属于同步时钟关系，除非找不到最小公共周期。属于同步时钟关系的两个时钟之间的路径是可以进行时序分析的。

**2. 异步时钟（ asynchronous clock）** 
**两个时钟之间的相对相位关系不确定。** 比如FPGA上两个晶振分别产生两个Primary clock（相对相位关系不固定），这两个Primary clock分别从FPGA的两个全局时钟引脚输入给两个MMCM，由两个MMCM分别产生的生成时钟之间属于异步时钟。一般情况下，不同的Primary clock之间都属于异步时钟，这些Primary clock分别产生的生成时钟之间也属于异步时钟关系。**属于异步时钟关系的两个时钟之间的路径无法进行正确的时序分析。**
一般情况下，如果用户不通过时钟分组对时钟之间的关系进行约束，时序引擎会默认所有的时钟之间都属于同步时钟关系。

**3. 不可扩宽的时钟（unexpandable clock）**
对于这类时钟，**时序引擎无法在1000个时钟周期内找到两个时钟的公共周期**，时序引擎就会从这1000个时钟周期中找到建立时间需求最差的情况，并进行时序分析，然而它不一定FPGA实际允许过程中建立时间需求最差的情况，因为在1000个时钟周期外可能还会有建立时间需求更差的情况，这样一来，时序引擎的分析结果就无法保证该路径一定不会出现问题，所以时序引擎的分析结果也就变的无意义。
比如说由同一个Primary Clock驱动的两个MMCM的生成时钟分别是clk0（5.125ns）和clk1（6.666ns），虽然它们的相对相位关系是固定的，但是时序引擎无法保证对两个时钟之间路径的分析属于最差情况，这种情况和异步时钟之间的时序分析类似，时序分析的结果都看起来正常，但是这个结果确是不可信的。**所以对这种时钟的处理方式与处理异步时钟是相同的，用户都需要进行跨时钟域的操作。**

总结：异步时钟和不可扩展的时钟之间的路径都无法进行正确的时序分析，所以在时序分析之前，需要使用set_clock_group对时钟进行分组，从而将这些无法进行正确时序分析的路径忽略掉。

## 时钟分组实例分析
1. 第一个Primary clock clk0从FPGA的全局时钟引脚进入了一个MMCM，MMCM生成了两个生成时钟userclk，itfclk 
2. 第二个Primary clock clk1是一个高速收发器输出的恢复时钟，将该恢复时钟输入进一个MMCM，MMCM生成了两个生成时钟gtxclkrx， gtxclktx

使用set_clock_groups对时钟进行分组
```
set_clock_groups -name async_clk0_clk1 -asynchronous -group {clk0 usrclk itfclk} \
-group {clk1 gtxclkrx gtxclktx}

set_clock_groups -name async_clk0_clk1 -asynchronous \
-group {get_clocks -include_generated_clocks clk0} \
-group {get_clocks -include_generated_clocks clk1} 
```
下面展示的是时钟约束后时序引擎如何进行第二种路径时序分析（外内）
![时序约束后的第二种路径时序分析1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwALvuO2vMEyJJfJawKsDtbneysAKIhtqDZ7ZHTMF40MFc2yTeRbsSazw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![时序约束后的第二种路径时序分析2](https://mmbiz.qpic.cn/mmbiz_jpg/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwATVSoZWBUrZiaAtNia9zOyicmzyiawu4QN1icjp2aLhmFVcBEZy8k4TYkHkg/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)

## Input/Output延时约束
### 什么是Input delay？如何计算它？如何约束它？
**1. Input delay的概念**
​​Input Delay（输入延迟）​​ 是时序约束中的核心概念，用于定义​​外部信号到达FPGA输入端口的时间点相对于捕获时钟边沿的位置​​。其本质是描述 **​​“FPGA外部输入电路的延迟”​**​，确保FPGA内部时序分析能准确覆盖整个系统路径。set_input_delay这个命令规定了设计接口中一个时钟边沿相关的输入端口的输入路径延迟。当考虑到板上应用，这个延迟代表了以下两者间的相位差：
- 数据​电路板外部器件​出发，传输到FPGA器件输入引脚​​的传播时间.
- 与​​相关参考板级时钟​​之间的相对时间关系。
  
总的来说，输入延迟的值可以是积极的也可以是消极的，取决于板上输入接口的时钟和数据的相对相位。
**2.Input delay的计算**
![Input delay计算1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAWNZr3CiaibWhSxcpkiau5JCLenNibPuuEOtxmicvquBJ32Hb0EtxkrV9OicQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Input delay计算2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAOXIoMwhe7GZ2b7XMZia7EAl61YkuEOgQAJpT5JrJ22Fsd7LzO2ic1kibw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
```
Max Input Delay = Tco(Max) + Tpcb(Max) - Clk skew(Min)
```
![Input delay计算3](https://mmbiz.qpic.cn/mmbiz_jpg/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAmG0jLiaIvSbzmgYeXRUnmCxliaWyBN3sP2dpFTia6aCrOEWooQ6yx8dRQ/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
```
Min Input Delay = Tco(Min) + Tpcb(Min) - Clk skew(Max)
```
![Input delay计算4](https://mmbiz.qpic.cn/mmbiz_jpg/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAfYTHIcud6v7Iu4xdJjuqZcSrku4C4iajTNiaMlMRmFKG0AdU2oGoC6jg/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
**2.Input delay的约束**
定义主时钟，并将主时钟与对应端口关联，设定它们之间的延迟（单边沿 最大最小延迟）
```
# 定义系统主时钟：命名为sysClk，周期10ns（100MHz），作用于CLK0端口
create_clock -name sysClk -period 10 [get_ports CLK0]

# 设置DIN端口输入延迟（简易版，仅指定固定值2ns）
# set_input_delay -clock sysClk 2 [get_ports DIN]  

# 设置DIN端口最大输入延迟（对应建立时间检查）：信号最晚4ns到达
set_input_delay -clock sysClk -max 4 [get_ports DIN]

# 设置DIN端口最小输入延迟（对应保持时间检查）：信号最早1ns到达
set_input_delay -clock sysClk -min 1 [get_ports DIN]
```
定义DDR时钟，并将DDR时钟与对应端口关联，设定它们之间的延迟（双边沿 最大最小延迟）
```
# 定义DDR接口时钟：命名为clk_ddr，周期6ns（166.7MHz），作用于DDR_CLK_IN端口
create_clock -name clk_ddr -period 6 [get_ports DDR_CLK_IN]

# 设置DDR_IN上升沿最大输入延迟（DDR读写需双沿约束）
set_input_delay -clock clk_ddr -max 2.1 [get_ports DDR_IN]

# 追加DDR_IN下降沿最大输入延迟（-add_delay表示追加而非覆盖前值）
set_input_delay -clock clk_ddr -max 1.9 [get_ports DDR_IN] -clock_fall -add_delay

# 设置DDR_IN上升沿最小输入延迟
set_input_delay -clock clk_ddr -min 0.9 [get_ports DDR_IN]

# 追加DDR_IN下降沿最小输入延迟
set_input_delay -clock clk_ddr -min 1.1 [get_ports DDR_IN] -clock_fall -add_delay
```

### 什么是Output delay？如何计算它？如何约束它？
**1.Output delay的概念**
​​**Output Delay（输出延迟）**​​ 是时序约束中的核心概念，用于定义​​外部信号到达FPGA输出端口的时间点相对于捕获时钟边沿的位置​​。其本质是描述 **​​“FPGA外部输出电路的延迟”​**。`set_output_delay`命令用于指定设计接口处**输出端口相对于时钟沿的输出路径延迟**。当考虑应用电路板时，此延迟表示以下两者之间的​​相位差​​：

- 数据从 ​​FPGA器件输出引脚​​ 出发，经过电路板传输至​​外部器件​​的传播时间.
- 与​​相关参考板级时钟​​之间的相对时间关系。

总的来说，输入延迟的值可以是积极的也可以是消极的，取决于板上输出接口的时钟和数据的相对相位。
**1.Output delay的计算**
![Output delay计算1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAiaQy19LnCB0boJeqplWDxWr1mUR0VlFt0lCc9pmkxwhaVLxMrS3kVxA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Output delay计算2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwABdAGwO3tZB4cfmGUPX1qviaqU7mNZDGtrylWJOzbJr2JJ8MbtSdmxeA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
```
Max Output Delay = Tpcb(Max) + Tsu - Clk skew(Min) 
```
![Output delay计算3](https://mmbiz.qpic.cn/mmbiz_jpg/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwALklalRuoMuicS0xickKMBxrl3TARWH65ibXaqFEU0OAnMbjf5pAC6xCmQ/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
```
Min Output Delay = Tpcb(Min) - Th - Clk skew(Max)  
```
![Output delay计算4](https://mmbiz.qpic.cn/mmbiz_jpg/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAXjjjpAYUTQ3w7g3S8T6WwiaT61UiciaibzZDwAGal6wDtYwhpGGjyEZAGQ/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)

**Output delay的约束**
定义主时钟，并将主时钟与对应端口关联，设定它们之间的延迟（单边沿 ）
```
# 创建名为'sysClk'的主时钟，周期10ns (100MHz)，绑定到物理端口'CLK0'
create_clock -name sysClk -period 10 [get_ports CLK0]


# 设置输出端口'DOUT'的最大输出延迟为6ns (用于建立时间检查)
set_output_delay -clock sysClk 6 [get_ports DOUT]  # 可优化为 -max -min结构
```
定义DDR时钟，并将DDR时钟与对应端口关联，设定它们之间的延迟（双边沿 最大最小延迟）
```
# 创建DDR时钟'clk_ddr'，周期6ns (166.7MHz)，绑定到端口'DDR_CLK_IN'
create_clock -name clk_ddr -period 6 [get_ports DDR_CLK_IN]

# 设置上升沿最大输出延迟 (建立时间检查)
set_output_delay -clock clk_ddr -max 2.1 [get_ports DDR_OUT]

# 设置下降沿最大输出延迟 (建立时间检查) 
# -clock_fall: 指定下降沿捕获
# -add_delay: 追加约束而非覆盖前值
set_output_delay -clock clk_ddr -max 1.9 [get_ports DDR_OUT] -clock_fall -add_delay

# 设置上升沿最小输出延迟 (保持时间检查)
set_output_delay -clock clk_ddr -min 0.9 [get_ports DDR_OUT]

# 设置下降沿最小输出延迟 (保持时间检查)
set_output_delay -clock clk_ddr -min 1.1 [get_ports DDR_OUT] -clock_fall -add_delay
```

## Multicycle（多周期）约束
### 为什么要进行Multicycle约束？
时序引擎默认情况下会在建立时间需求/保持时间需求最差的情况下进行时序分析，而时序引擎选择的这种需求不一定是用户真正希望的，而且时序引擎默认选择的这种需求是非常严苛的，甚至是根本无法满足的。此时就需要用户进行Multicycle约束，手动修改建立时间需求/保持时间需求。
用户希望放松某些路径的约束力度，就可以通过Multicycle约束调整建立时间需求/保持时间需求。用户可以使用`set_multicycle_path`命令进行约束,其格式如下：
```
set_multicycle_path <path_multiplier> [-setup|-hold] [-start|-end] \
 [-from <startpoint>] [-to <endpoint>] [-through <pins|cells|nets>]
```
- 默认情况下，建立时间（setup）path_multiplier是相对于​​目标时钟（destination clock）​​定义的。要修改为相对于​​源时钟（source clock）​​的建立时间要求，需使用-start选项。
- 类似地，保持时间（hold）path_multiplier默认是相对于​​源时钟（source clock）​​定义的。要修改为相对于​​目标时钟（destination clock）​​的保持时间要求，需使用-end选项。
  
除此以外setup的path_multiplier默认往前且选用end做参考时钟，hold的path_multiplier默认往后且选用start做参考时钟，具体原因在后面再解释。

### 如何进行正确Multicycle约束？
> 根据原时钟和目的时钟的关系可以把Multicycle约束分为多种

**1. 在源时钟和目的时钟相同的情况下进行Multicycle约束**
![Multicycle约束单clk1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAFn7EuzTTTQoIh0FFdEGPqFqR0EZuKuW02rkMQD5fX3QMz0gw4dUIUg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Multicycle约束单clk2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAQPgmoOXopeJibqx4DgpoMBKZ1XhVIQzQ4ibZWWkx3ldz4yz6FWJ51kBw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
假设每两个时钟发起一次数据，每两个时钟捕获一次数据，代码如下：
```
#设置此路径只需满足 ​​2个目标时钟周期​​的建立时间要求
set_multicycle_path 2 -setup -from [get_pins data0_reg/C] to [get_pins data1_reg/D]
```
综合出以下电路，反相器每两个clk输出一次1使能enable，即两个clk捕获一次数据。
![Multicycle约束两clk1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwADjlX3hn5grxCfJq9xibluCokQ2ibgHHnkQnIaXRh3c4VYPN4czYDpIrQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
电路时序波形如下，相当于时钟周期翻了一倍
![Multicycle约束两clk2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAaxy4gsPcJ55H13r9bnn5llLlNPp9iaGL19BvxeJLPesawD7Y1vvZoSA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
设置此路径只需满足 ​​1个目标时钟周期​​的保持时间要求
```
#设置此路径只需满足 ​​1个目标时钟周期​​的保持时间要求
set_multicycle_path 1 -hold -end -from [get_pins data0_reg/C] to [get_pins data1_reg/D]
```
![Multicycle约束保持时间1clk](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwArd3libqZUNJZAXibQwfFiastYKwLHS8iaOSZ1rQ3HyusMNPlCpjTh6bfrw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
假设每四个时钟发起一次数据，每四个时钟捕获一次数据，代码如下
```
#设置此路径只需满足 ​​4个目标时钟周期​​的建立时间要求
set_multicycle_path 4 -setup -from [get_pins data0_reg/c] -to [get_pins data1_reg/D]

#设置此路径只需满足 ​​3个目标时钟周期​​的保持时间要求
set_multicycle_path 3 -hold -from [get_pins data0_reg/c] -to [get_pins data1_reg/D]
```
值得一提的是，由于四个时钟周期才发起并捕捉一次数据，那么保持时间似乎显得有点无关紧要了，毕竟数据来的时间很晚，不太需要考虑保持时间时序裕度的问题，时序图象如下：
![Multicycle约束四clk1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAYJ6gEEsWm8hMvMcvMiaoumeicRwsibc5ZzjQmrKP22IrlUpNPg0N24byQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
只调整setup需求，Holdup需求会发生相应的变化，但是变化结果是错误的
```
#设置此路径只需满足 ​​5个目标时钟周期​​的建立时间要求
set_multicycle_path 5 -setup -from [get_clocks CLK1] to [get_clocks CLK2]
```
![Multicycle约束5clk1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAgA6RuKGn7OC0TyM8BAHiazHHFWIpX5YYQMpKYMbXRNuHXKiba8g5iaHeg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

进一步调整Holdup需求
```
#设置此路径只需满足 ​​4个目标时钟周期​​的保持时间要求
set_multicycle_path 4 -hold -end -from [get_pins data0_reg/C] to [get_pins data1_reg/D]
```
![Multicycle约束5clk2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAdic7r5uKvyW7jw9GT6CNYanqde7w4OGUBIic07Xf9PgASneibMWVLrciag/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

老实说这里的波形图片搞得我有点头晕，思考过后重新梳理了一遍。这个setup是指发起沿对应捕获沿的建立时间要求（用双触发器模型理解）。然后hold是会自动跟随的（时钟保持一个clk差值），但实际上hold的裕度计算方式应该不会随着建立时间的保持时间要求改变而改变。

打个比方从触发器A到触发器B，原本是1个时钟周期捕获一次，放宽到5个时钟周期捕获一次。那么建立时间要求就从A的clk1上升沿到B的clk2上升沿变化到A的clk1上升沿到B的clk6上升沿，根据这条路径来计算建立时间是否满足。反观保持时间，当每周期捕获一次的时候，计算的是A的clk1上升沿开始，到数据抵达的时间和B的clk1开始加上hold的时间做对比。再变成五周期捕获一次后，计算方式不变，**本质上来说，是因为数据并没有滞后抵达，只是捕获时间滞后了。**

这就解释了前面说的为什么setup的path_multiplier默认往前，hold的path_multiplier默认往后，为需要抵消掉setup放宽后，hold产生的错误差值。（但是为什么不直接让hold不动呢，这是个值得思考的问题，或许有我还没考虑到的情况）

**2. 在源时钟和目的时钟频率相同且有正向偏移的情况下（正向偏移0.3ns）**
下图展示同频不同相（目的时钟正偏），本质仍然是同步时钟（异步时钟是无法一起做时序分析的）
![Multicycle约束同频不同相1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAk7jjRZ6wVQCUhLPdFiaS4cgYRbeKSGtzBkpvyDDnkiaKMqtAcuwWasFg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Multicycle约束同频不同相2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAM8OjB4z0KFhsJWtDJr86snNQCUlribd4mgibOkNELicvnV5wA4kyMKb4Q/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
先调整setup需求，holdup需求发生相应的变化，变化的结果是正确的
```
#设置此路径只需满足 ​​2个目标时钟周期​​的建立时间要求
set_multicycle_path 2 -setup -from [get_clocks CLK1] to [get_clocks CLK2]
```
![Multicycle约束同频不同相2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAaNvUeDwiakjECPfnM0PfVOs00Piauch4eO4uqXGzDUzJzKsJ8PkeaENA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
这里的hold解决了我刚刚的疑惑，hold的确和setup会默认保持一个clk的差值，并且在图示的情况下这种自动跟随变化的结果是正确的，保持反而是错的，所以的确有多种情况存在。可以得出结论，在同频同相的情况下，hold的调整应该是setup的path_multiplier - 1才对。

**3. 在源时钟和目的时钟频率相同且有负向偏移的情况下（负向偏移0.3ns）发生负向偏移时，通常不需要进行Multicycle的约束，除非负向偏移过大。**
下图展示同频不同相（目的时钟反偏），本质仍然是同步时钟（异步时钟是无法一起做时序分析的）
![Multicycle约束同频不同相3](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAk7jjRZ6wVQCUhLPdFiaS4cgYRbeKSGtzBkpvyDDnkiaKMqtAcuwWasFg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Multicycle约束同频不同相4](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAeic56icjFEekK6cGDZxXkZIJHN1xMKfVgzEvMWOHr1ljfZbZAdtxfzYg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
这种情况下对保持时间是宽松的，但是对建立时间更苛刻了，为什么这种情况下不做Multicycle约束呢，留个问号。

**4. 在源时钟和目的时钟频率不同的情况下（源时钟慢，目的时钟快）**
![Multicycle约束不同频同相慢快1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAvKkuYcJCJr9UqeGibicJthVSkuibyfOmhNibrgp965b7nhqIIXAnr0TshQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
![Multicycle约束不同频同相慢快2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA1Soz2AD6lv6sJmkl080GSgGzQn3Hia1YuMqibcPkWlibrn1GtFAcf5QRg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
调整setup需求（只能用-end，不能用-start），Holdup需求发生相应的变化，变化的结果是错误的。
```
#设置此路径只需满足 ​​3个目标时钟周期​​的建立时间要求
set_multicycle_path 3 -setup -from [get_clocks CLK1] to [get_clocks CLK2]
```
![Multicycle约束不同频同相慢快3](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAFYNpbZ3Sbpjkich63lAJOVHpcialnqDetKCtZnA7mFF9zAmwX3cOcasQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
进一步调整Holdup需求。（只能用-end，不能用-start）
```
#设置此路径只需满足 2个目标时钟周期​​的保持时间要求
set_multicycle_path 2 -hold -end -from [get_clocks CLK1] to [get_clocks CLK2]
```
![Multicycle约束不同频同相慢快4](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAIGYy7ibPcksibWD7snKeS12SctRROSj6plicYibORv9XlkFP7iaullNicgrA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
hold的改进方法和同频同相大致一样。

**5. 在源时钟和目的时钟频率不同的情况下（源时钟快，目的时钟慢）**
![Multicycle约束不同频同相快慢1](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA3dOlv1sxR9kqv2By66ibvoBBrsgJN7eSicy87cLnpZqD4iaFaRFPwGEpw/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1)
![Multicycle约束不同频同相快慢2](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAISEgwlGEBSlcyl37D1icKxXEmGT7RC6Z4dbp6mBPZXIXHYGpyiaXE8wg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
同时调整setup需求（只能用-start，不能用-end）和Holdup需求（只能用-start，不能用-end），在不同频率的情况下，只能用快的一方。
```
#设置此路径只需满足 3个目标时钟周期​​的建立时间要求
set_multicycle_path 3 -setup -start -from [get_clocks CLK1] to [get_clocks CLK2]

#设置此路径只需满足 2个目标时钟周期​​的保持时间要求
set_multicycle_path 2 -hold -from [get_clocks CLK1] to [get_clocks CLK2]
```
![Multicycle约束不同频同相快慢3](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwAfkOiaSnspZR6TIB9GyKZLsZVXnglaUUD5uTugsEpOkpCHuib5PhGiaicgA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

## FalsePath约束
### 什么样的路径属于FalsePath？
>注：使用`set_false_path`命令

FalsePath路径是指该路径在拓扑结构中的确存在，但是满足以下任一条件的路径：
- 在实际运行过程中，该路径不工作。
- 该路径不需要进行时序分析。
比如：已经做了两级触发器同步的跨时钟域路径 
只在上电时工作一次的寄存器
异步复位路径或用于测试的路径

注意：如果用户的目的只是放松某条路径的时序约束，可以用`set_multicycle_path`命令进行约束，不要使用`set_false_path`。
设置FalsePath的好处：
- 减小综合/实现/时序分析的时间。
- 极大的提升工具对设计的综合/实现/优化的结果。
```
set_false_path [-setup] [-hold] [-from <node_list>] [-to <node_list>] [-though <node_list>]
```
`-from/-to`的`node_list`必须是有效的时序路径的起点和终点，或是时钟。`-through`的`node_list`可以是`ports/pins`

### FalsePath约束举例？
1. 将异步复位信号设置为伪路径 
```
set_false_path -from [get_port reset] -to [all_registers]
```
2. 将CLKA到CLKB的单向路径设置为伪路径 
 ```
set_false_path -from [get_clocks CLKA] -to [get_clocks CLKB]
```
3. 将CLKA到CLKB以及CLKB到CLKA的双向路径设置为伪路径 
 ```
set_false_path -from [get_clocks CLKA] -to [get_clocks CLKB]
set_false_path -from [get_clocks CLKB] -to [get_clocks CLKA]
```
>注：当有多个异步时钟之间的路径需要设置为伪路径时，推荐使用set_clock_group命令。
 ```
set_false_path -though [get_pins MUX1/a0] -though [get_pins MUX2/a1] 
```
凡是经过MUX1/a0，到MUX2/a1的时序路径都会被忽略，采用`-through`的好处是不需要具体指定时序路径的起点和终点，`-through`的顺序需要注意，上述命令描述的是先经过MUX1/a0，然后再经过MUX2/a1。
![FalsePath](https://mmbiz.qpic.cn/mmbiz_png/YS6X1JBewQmA2YpFJU7vxNOdiaXYqExwA2f3O7xOIlF0lxPqNAOWFuGbggFL5AblV1VVp68Jmz5C47SvapPWpuA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

做一个简单的总结，在进行时序约束的时候可以分三步走：
```
时钟约束 -> 端口约束 ->时序例外
```
时钟约束包括主时钟和生成时钟的约束，端口约束包括输入和输出端口的约束，时序例外则主要是放松路径（例如多周期约束）和无效路径。
