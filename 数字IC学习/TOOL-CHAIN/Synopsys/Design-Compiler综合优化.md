# Synopsys篇之Design Compiler综合优化
> Design Compiler是Synopsys公司旗下的数字IC综合器，是目前世界上最主流的商业IC综合器之一，该篇章主要讲解DC的使用，并且会对其中需要写的一些文件、约束进行简单的讲解。

## DC的工作流程
Design Compiler（以下简称DC）是Synopsys公司用于做电路综合的核心工具，可以将HDL描述的电路转换为基于工艺库的门级网表。

**DC在综合过程中会把电路划分为以下处理对象：**　　　　

1. Design：待综合的对象（module）；
2. Port：Design最外部的端口；
3. Clock：时钟；
4. Cell：被例化的模块；
5. Reference：例化的原电路。

![DC的处理对象划分](https://pic3.zhimg.com/v2-d656d11449c1cce5dfea71318b5d37fc_1440w.jpg)

**逻辑综合分为三个阶段：**

1. 转译（Translation）：把电路转换为EDA内部数据库，这个数据库跟工艺库是独立无关的；　　　　
2. 优化（Optimozation）：根据工作频率、面积、功耗来对电路优化，来推断出满足设计指标要求的门级网表；　
3. 映射（Mapping）：将门级网表映射到晶圆厂给定的工艺库上，最终形成该工艺库对应的门级网表。　　　　

![DC的综合流程](https://pic1.zhimg.com/v2-5318012f149345d562cfa255c6034d94_1440w.jpg) 

## DC的使用流程
### 概括
下面这张图片概括了DC的使用流程，和上面那张图不一样，这张图明确指示了你应该怎么做来完成一次综合。
![DC的使用流程](https://picx.zhimg.com/v2-edb17a2161e5ea648c9f226eafd05c3f_1440w.jpg) 

### 解释
用人话来总结一下上面这张图片，可以归纳为下述流程
```
启动DC -> 设置工艺库 -> 读取RTL设计 -> 设置环境约束 -> 设置时序约束 -> 进行编译 -> 进行分析
```
#### 启动
首先启动DC就是一条命令，进入shell模式用TCL交互或者进入version模式用UI交互。

#### 设置工艺库
设置工艺库开始就有点麻烦了，首先你需要明白工艺库的种类：

- Target Library
综合工具在逻辑映射阶段选取逻辑正确的cell来映射，只包含标准单元库，为synthesis用途，这是最重要的一个工艺库
- Link Library
处理标准单元库，还包含压焊块工艺库和其他宏单元（fifo ram), 选取对应设计中reference的cell来映射，例如一些大的macro，Link库可以直接使用Target库。
- Symbol Library
包括设计原理图中表示库单元的图形符号，不要原理图就不用设置这个。

- DesignWare Library
预编译的库，包括HDL中基础的操作符号（例如加减乘除），这个不需要设置，工具会自动加载standard.sldb基础库；如果已经购买license，还会自动加入dw_foundation.sldb库。

| 库名称           | 介绍         | 必须 | DC   | DC Ultra | DCG  | DCNXT |
|------------------|--------------|------|------|----------|------|-------|
| Target Library   | 标准单元库   | 是   | 需要 | 需要     | 需要 | 需要  |
| Link Library     | 解析 Macro 库 | 是   | 需要 | 需要     | 需要 | 需要  |
| Symbol Library   | 图形库       | 否   | 非必需 | 非必需   | 非必需 | 非必需 |
| DesignWare Library | 基础运算库   | 否   | 非必需 | 非必需   | 非必需 | 非必需 |
| Milkyway Database + |              | 否   | ---  | ---      | 需要 | ---   |
| ALIB             | 自动生成     | 是   | ---  | 需要     | 需要 | 需要  |

我们仔细看看这图，就发现使用DC的话，关注Target和Link这两个库就足以（甚至我平时直接两个库都用一个库），设置工艺库本身并不难，难的是根据需求确定并找到一个合适的工艺库。

在设置工艺库这个过程中，你需要做的是定义Search Path，指定的library如果没有路径，默认在search path中搜索，找到第一个结果即停止。search path默认是两个路径 当前路径 and $SYNOPSYS/libraries/ syn路径。

#### 读取RTL设计
读取RTL也就是一条命令的事情

有两种读入方式：

使用read指令来读,使用analyze和elaborate指令。DC的read指令支持多种硬件描述格式，不同模式下读取不同格式文件有以下区别：

1. dc_shell工作模式：读取不同的文件格式只需要带上不同的参数： 
```
shell read -format verilog[db、vhdl etc.] file
```
2. tcl工作模式：读取不同的文件格式需要使用不同的命令：
``` 
shell read_db file.db
read_verilog file.v 
read_vhdl file.vhd
```
一般直接使用`read_verilog`就可以读verilog文件了。

同时使用analyze和elaborate指令:

analyze：分析HDL的源程序并将分析产生的中间文件存于work（或用户指定）的目录下； shell analyze -format sverilog {a.sv b.sv chip_top.sv}

elaborate：在产生的中间文件中生成verilog的模块或VHDL的实体，缺省状态下读取的是work目录中的文件。 shell elaborate chip_top

analyze&elaborate允许设计者在设计的GTECH建立之前，首先分析设计的语法错误和进行HDL代码转换。analyze做语法检查，产生“.syn”文件存储在work路径下的定义设计库内，可供elaborate使用，不必重复分析；read不行。

analyze&elaborate之后没必要设置顶层文件，也没必要进行link操作。

另外只有elaborate可以设定顶层文件的parameter：
```
elaborate   chip_top -parameter "DATA_WIDTH = 8,ADDR_WIDTH = 8"
```

如果有用到一些IP，还需要执行一步连接操作。读取完所要综合的模块之后，需要用link命令将读到DC存储区中的模块或实体连接起来。在“.synopsys_dc.setup”文件中添加link_library，告诉DC到哪去找这些模块，同时还要注意search_path中的路径是否指向该模块或单元电路所在的目录。

#### 环境约束
环境约束怎么写会单开一篇细谈

主要包括：
- 设置操作条件
- 设置驱动强度
- 设置线载模型
- 设置load值

#### 时序约束
时序约束怎么写会单开一篇细谈

主要包括：
- 面积约束
- 时序约束
- DRC约束

#### 综合
前面的流程做完后综合就是一个`compile`命令的事情

综合后的结果包括：

- 整个工程以ddc格式保存下来以供后续查看和修改；
- 网表netlist，用于布局布线和仿真；
- sdf文件，标注了用到的标准单元的延迟值，后仿真也需要用到；
- 面积报告，包含时序电路、组合电路和总电路面积；
- 约束报告，给出了综合过程中哪些，没有满足要求；
- 时序报告，包含建立时间和保持时间。
  
#### 分析
分析也是比较复杂的事情，也会单开一篇。

主要就是基于综合结果进行优化，DC进行优化的目的是权衡timing和area约束，以满足用户对功能、速度和面积的要求。
