# Synopsys篇之Primetime静态时序分析
>  PrimeTime（PT）是Synopsys的sign-off quality的静态时序分析工具。PrimeTime可以集成于逻辑综合和物理综合的流程，让设计者分析并解决复杂的时序问题，并提高时序收敛的速度

## 概述
STA（静态时序分析）是一种基于路径的分析方法，相比起DTA（动态时序分析）覆盖率更高，速度更快。其两个主要特征分别是基于路径分析和基于约束驱动。

### 时序路径分类
在FPGA时序分析基础中，我们已经提到过四种时序路径，分别是寄存器到寄存器、输入到输出、输入到寄存器、寄存器到输出，这一点在IC STA流程中是一样的，PT也是基于这四种路径进行分析。
![时序路径](https://i-blog.csdnimg.cn/blog_migrate/f59571973ffc015eedbc255720844133.png)
### 时序分析准备
在进行时序分析前，首先需要准备以下文件：
- 综合网表+工艺库
- 时序约束文件
- 寄生参数文件
![时序文件](https://i-blog.csdnimg.cn/blog_migrate/bd8d5c777a573924fbbac11f2e61e621.png)

寄生参数文件一般是在布局布线阶段生成的，所以在前端STA一般使用​​粗略预估的线负载模型​（WLM）​来代替真实的寄生参数，在后端流程中，完成布局布线后会基于真实生成的寄生参数文件在做一次STA。

工艺库会提供WLM，基于WLM就可以做虚拟的寄生参数评估，其使用方法是在综合或者时序分析流程中对工艺库中的WLM进行指定，那么在综合\STA的过程中就会自动进行寄生参数的评估，指令如下:
```tcl
# 设置整个设计使用的线负载模型名为 "tsmc18_wl10"（举例）
set_wire_load_model -name "tsmc18_wl10"
# 同时设置模式为"enclosed"，意思是选择能包围当前设计的最小面积所对应的模型
set_wire_load_mode enclosed
```
完成时序分析后通过`report_global_timing`命令就可以查看所有违例的时序路径。
![时序违例](https://i-blog.csdnimg.cn/blog_migrate/2ce6e8e55795cc68f94d2bb0bed83585.png)

或者通过`report_analysis_coverage`命令直接查看时序分析报告汇总。
![时序报告](https://i-blog.csdnimg.cn/blog_migrate/9c739fd65584ccfe97837c02efcda575.png)

这个报告相比起完整的报告更简单精炼，可以速览四种时序路径的最差时序裕量和总时序裕量，以及总共的时序违例路径数。

## PT 的 Analysis Flow
### 速览
PrimeTime的时序分析主要有以下几步：
```
载入设计与相关库文件 -> 读入相关寄生参数 -> 载入约束文件，包括时序约束 
-> 进行分析并产生报告 -> 保存session -> 退出 -> 恢复session
```
![Analysis Flow](https://i-blog.csdnimg.cn/blog_migrate/449a110573c0f4b1101f8f4acd419ae1.png)

### 读入设计与相关库文件
通过`read_verilog`读入设计文件，并通过`current design`指定顶层，最后通过`list_designs`查看读入的文件，读入的文件通过角标可以确认状态：
- \* ：指明该design是current design
- L：指明该design已经链接
- N：指明该design不在memory中（未载入PT中）
- l：指明该design部分链接

![读入文件](https://i-blog.csdnimg.cn/blog_migrate/9bc9cd059c927cc00e62e445e9f3c3a1.png)

在PT读入设计及相关库文件之前，常常设置两个路径变量，以方便地解决文件查找的问题：

1. 指定Prime Time搜索设计、逻辑库和其他设计数据的目录，如时序模型。通过设置search_path变量来完成此任务,Prime Time会按照你指定的顺序搜索这些目录：

```tcl
pt_shell> set_app_var search_path "目录路径"
```

2. 通过设置 link_path 变量来指定 PrimeTme 在设计层次中寻找库文件。

```tcl
pt_shell> set_app_var link_path "目录路径"
```
该变量可以包含短线（-）、库名和文件名。*指示PrimeTime在内存中搜索设计。Prime Tme按照你指定的顺序搜索库。主库是link_path中的第一个库。

使用link_design就可以读入相关的库文件：

![link_design](https://i-blog.csdnimg.cn/blog_migrate/2e0b0fde523cbfbfad06b2fdaf1828ee.png)

### 读入寄生参数文件

刚刚我们说过在前端STA，寄生参数是虚拟建模的，在完成布局布线后我们才有寄生参数文件，此时利用`read_parasitics`命令即可读入寄生参数相关文件，使用-format即可指定读入的文件格式：
![寄生参数文件指定](https://i-blog.csdnimg.cn/blog_migrate/76853eee7edcda1fca90bcdb51571343.png)

PrimeTime支持多种文件格式，推荐使用GPD以及SPEF格式的文件。在读入寄生参数后，我们可以利用以`report_annotated_parasitics`命令来检查寄生参数标记的情况：
![寄生参数文件指定](https://i-blog.csdnimg.cn/blog_migrate/4f567d2945d8e6f62a97cc2d3e5d86bd.png)

生成的报告将nets分成internal（内部）和boundary（边界）两种。Lumped、RC pi、RC network分别是三种不同的注释模型，其中RC network精度最高，报告中这个注释的越多越好，但是我也还没搞清楚每一个具体是什么东西。



需要注意的是，`read_parasitics`命令会自动显示该报告，我们也可以在`read_parasitics`时检查PARA- RC-Warnings。任何未被标记的pin to pin nets都需进一步检查。Driveless 和Loadless nets 通常是未使用的pin造成的，这些未标记的nets一般来说是正常的。

### 读入约束文件
1. 使用`read_sdc`命令读入设计约束文件，相比起综合流程，这里的SDC更完整而准确
   
![读约束](https://i-blog.csdnimg.cn/blog_migrate/27cc9dc48a7c705cb44986ccac0d8662.png)

2. 读入约束文件后，需要进行约束完整性的检查，使用`check_timing -verbose`命令
   
![检查约束](https://i-blog.csdnimg.cn/blog_migrate/53b9007c0e4df6b6072967ae6e4bce0e.png)

3. 最后，一些单周期静态STA的例外情况需要单独进行分析:`False path` `Multi-cycle path` `set_max_delay and set_min_delay`。而没有正确指定的例外情况需要忽略，使用`report_exceptions -ignore`命令进行查看：
   
![查看未忽略的时序例外](https://i-blog.csdnimg.cn/blog_migrate/ce2fd01cc4105c1fe2411bceb61455fb.png)

### 进行分析
分析命令如下：
![时序分析命令](https://i-blog.csdnimg.cn/blog_migrate/261263a66946ac6b1e3097db6e9077e6.png)

配合一些参数，可以让`report_timing`汇报更清晰的数据：
![时序分析命令参数](https://i-blog.csdnimg.cn/blog_migrate/24ac34b758067a659dbe36a029287c9d.png)

### 保存、退出、恢复
使用`save_session`可以保存当前session：
```tcl
pt_shell>save_session $session_directory
```
一个保存好的session包含以下信息用于恢复:
>链接的设计和加载的库
时钟、时序例外和其他约束条件
操作条件
反标SDF的延迟和寄生参数
变量设置
网表编辑（insert buffer、size cell、swap cell）。
分析数据
交叉耦合（cross-coupled）的延迟数据和噪声数据


其目录格式如下（以orca项目为例）：
![session目录格式](https://i-blog.csdnimg.cn/blog_migrate/fea03a06578bb9ab3a49ee1994a7d504.png)

下面两个命令用于推出primetime：
![退出](https://i-blog.csdnimg.cn/blog_migrate/6edb0676c45a2bd81ad8b1b77e2096ce.png)

下次工作使用restore_session可以保存session
```tcl
pt_shell>restore_session $session_directory
```

## 配置文件及脚本
我还没有给PT写配置文件，在这就简单介绍一下结构吧，等我写完再补充。

setup file是PrimeTime的配置文件，其文件名为 .synopsys_pt.setup，当PT运行时会自动执行，完成配置工作。setup file一共有三个层级，其优先级如下：

![配置文件优先级](https://i-blog.csdnimg.cn/blog_migrate/ac3596f1dbdfdf440489e4b5b336dd4b.png)

可以使用synopsys提供的RMgen（reference methodology generate）工具生成PT运行脚本的模板，其文件机构如下：

![PT运行脚本的模板结构](https://i-blog.csdnimg.cn/blog_migrate/9d44e9eaa856aa10c14e23ef732a9204.png)

其中，pt.tcl就是PT的运行脚本，脚本内容包括了运行前的全流程。

