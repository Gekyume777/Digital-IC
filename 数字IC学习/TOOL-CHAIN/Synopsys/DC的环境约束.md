# Synopsys篇之DC的环境约束
> 使用Design Compiler，最难的就是掌握各种复杂的约束条件，实际上，这正是IC设计的核心流程。RTL设计只是完成设计的基本逻辑框架，而不是直接得到我们想要的电路。想要得到符合预期的电路结构，就需要加以恰当的环境约束和时序约束，综合器才能根据我们的约束条件和HDL源代码综合出我们理想中的电路。

## 环境约束基础
### 什么是环境约束
简单来说，环境约束定义了芯片工作的外部环境条件，包括：

- 输入信号的驱动能力
- 输出端口的负载条件
- 工艺、电压、温度(PVT)变化
- 寄生参数的影响

一块芯片被设计、制造、封装，最后还是要被焊在载板上运行的。因此，环境约束实际上就是定义了这块芯片在什么样的环境下工作。

### 为什么需要环境约束？
缺少环境约束会导致的问题有：
- 驱动能力估算不准
- 负载建模不当	
- 工艺角设置错误	

正确环境约束的好处有：
- 准确的延迟计算
- 正确的功耗评估
- 满足各种工作条件

时序约束定义了芯片的性能目标，环境约束定义了芯片的工作条件。RTL文件、环境约束文件、时序约束文件三者构成了一份数字IC设计。

## 环境约束概括
基本环境约束可以分为四个部分，分别是输入端口的驱动约束，以及输出端口的负载约束，工艺环境约束和寄生参数约束，其中前两者是最基本的。

1. 输入端口约束
   
首先是输入转换时间设置,用于定义输入信号的边沿转换速度
```bash
# 设置输入端口A的转换时间为120ps
set_input_transition 0.12 [get_ports A]
 
# 批量设置多个输入端口
set_input_transition 0.15 [get_ports {data_in[*] addr_in[*]}]

下面数据可以用于参考：
快速信号: 0.05~0.1ns
标准信号: 0.1~0.2ns
慢速信号: 0.2~0.5ns
```
然后是输入驱动单元设置，指定驱动输入端口的外部单元类型
```bash
# 使用库中的OR3B单元驱动端口A
set_driving_cell -lib_cell OR3B [get_ports A]
 
# 使用特定库的驱动单元
set_driving_cell -library my_lib -lib_cell BUFX2 [get_ports clk_in]
 
# 设置驱动强度 (如果不指定具体单元)
set_drive 2.0 [get_ports reset_n]
```
定义信号的转换速度可以知道信号的跳变时间，定义驱动单元可以知道外部驱动的强度。

2. 输出端口环境约束
   
基本负载设置
```bash
# 方法1: 直接设置负载值 (30fF)
set_load [expr 30.0/1000] [get_ports B]
 
# 方法2: 基于库单元的负载
set_load [load_of my_lib/AN2/A] [get_ports B]
 
# 方法3: 设置等效扇出负载 (3个反相器负载)
set_load [expr {[load_of my_lib/inv1a0/A]*3}] [get_ports B]
```
高级负载配置
```bash
# 设置不同工艺角的负载
set_load -max [expr 50.0/1000] [get_ports data_out]  # 最大负载
set_load -min [expr 20.0/1000] [get_ports data_out]  # 最小负载
 
# 针对差分信号的负载设置
set_load [expr 25.0/1000] [get_ports {diff_out_p diff_out_n}]
```
负载的设置关键是电容值，三种基本负载设置方法方法其实都是在赋予负载一个合适的电容值。而高级负载配置中的工艺角是一种验证手段，提出了最大和最小的复杂情况。

总结来说基本环境配置包括输入和输出两端，最基本的东西就是输入驱动和输出负载。

## 输入驱动约束详解
输入端的约束可以分为两部分，驱动约束和电气特性约束。

驱动约束是什么呢？假设芯片有一个端口A，它在SoC上连接到B，那么为了综合处合适的端口电路，我们是需要知道端口B的电气条件的。但是现在我们在设计芯片的过程中，没有一个准确的B参与综合，所以我们需要根据我们所“估算的B”，来为A端口设计一个驱动约束，给它匹配一个合适的驱动强度，让他明白它所面临的外部条件。

电气特性约束是什么呢？这个东西对于我们来说最好理解也最难理解，其实就是各种需要考虑的电学特性约束，主要包括输入端口不可避免的负载电容值（不只是输出端有负载电容），还有信号的转换时间。

### 驱动能力建模详解
驱动单元选择原则
```bash
#==========================================
# 驱动单元选择策略
#==========================================
 
# 高速信号：选择强驱动单元
set_driving_cell -lib_cell BUFX8 [get_ports high_speed_clk]
 
# 普通数据信号：选择标准驱动
set_driving_cell -lib_cell BUFX2 [get_ports {data[*]}]
 
# 控制信号：可选择较弱驱动
set_driving_cell -lib_cell BUFX1 [get_ports {ctrl_sig[*]}]
 
# 低功耗信号：选择最小驱动
set_driving_cell -lib_cell BUFX0P5 [get_ports sleep_mode]
```

复杂驱动场景处理
```bash
# 场景1: 三态总线驱动
set_driving_cell -lib_cell TBUFX2 [get_ports bus_data[*]]
set_driving_cell -library my_lib -lib_cell TBUFX2 \
    -pin Y [get_ports bus_data[*]]
 
# 场景2: 双向端口
set_driving_cell -lib_cell BUFX4 [get_ports bidir_port]
set_load [load_of my_lib/BUFX2/A] [get_ports bidir_port]
 
# 场景3: 多电压域接口
set_driving_cell -lib_cell LVT_BUFX4 [get_ports lvt_input]
set_input_transition 0.08 [get_ports lvt_input]  # 更快的转换
```

驱动能力建模的过程就是根据需求，在工艺库里找时候的驱动匹配。标准单元库会提供​​同一功能、不同驱动强度​​的一系列单元，BUFX后面的数字越大，驱动能力越强。

### 电气特性约束
最大电容约束
```bash
# 定义最大输入负载基准
set MAX_INPUT_LOAD [expr [load_of ssc_core_slow/and2a1/A]*10]
 
# 获取除时钟外的所有输入端口
set all_in_ex_clk [remove_from_collection [all_inputs] [get_ports clk]]
 
# 应用最大电容约束
set_max_capacitance $MAX_INPUT_LOAD $all_in_ex_clk
```

最大转换时间约束
```bash
# 设置全局最大转换时间
set MAX_TRAN 0.5
set_max_transition $MAX_TRAN [current_design]
 
# 对特定网络设置更严格的转换时间
set_max_transition 0.2 [get_nets clk_tree*]
```
转换时间越大，意味着高低电平跳变所需要的时间越长，这是不好的时序条件。因此最大转换时间约束定义了IC所面临的最极端情况。

## 输出负载约束详解
### 负载类型与计算

负载计算方法
```bash
#==========================================
# 负载计算实例
#==========================================
 
# 1. 直接容性负载 (PCB走线 + 接收器输入)
set pcb_cap 15.0   # PCB走线电容 (fF)
set rx_cap 8.0     # 接收器输入电容 (fF)
set total_cap [expr ($pcb_cap + $rx_cap)/1000]  # 转换为pF
set_load $total_cap [get_ports data_out]
 
# 2. 基于扇出的负载计算
set fanout_num 4   # 驱动4个接收器
set unit_load [load_of std_cell_lib/BUFX1/A]
set total_load [expr $fanout_num * $unit_load]
set_load $total_load [get_ports addr_out[*]]
 
# 3. 混合负载模型
set wire_cap [expr 20.0/1000]  # 连线电容
set gate_load [expr 2*[load_of my_lib/NAND2/A]]  # 门电容
set_load [expr $wire_cap + $gate_load] [get_ports ctrl_out]
```

不同接口的负载策略
```bash
# DDR接口：严格阻抗匹配
set_load [expr 50.0/1000] [get_ports {ddr_dq[*] ddr_dqs[*]}]
 
# LVDS接口：差分负载
set_load [expr 100.0/1000] [get_ports lvds_p]  # 100ohm差分
set_load [expr 100.0/1000] [get_ports lvds_n]
 
# GPIO接口：可变负载
set_load -max [expr 30.0/1000] [get_ports gpio[*]]  # 最大负载
set_load -min [expr 5.0/1000] [get_ports gpio[*]]   # 最小负载
```

输出端口不必讨论电平跳变时间了，因为信号是从里面往外跑的，这意味着信号的跳变时间应该是一个内部条件，不应该在环境约束的考虑范围中。我们需要关注的只是输出负载，根据不懂的输出电路进行负载建模。

总结来说，输入和输出端口的约束建模其实就是在对驱动电路和负载电路进行一个建模。

## 工艺环境约束
工艺环境约束定义了综合的工艺库所需要考虑的一些条件，其实我学这里的时候也是有点无从下手，我认为工艺约束不是数字IC工程师单独完成的工作，而是数字工程师需要配合其它工程师一起做的。

后端/CAD团队​​：他们负责管理工艺库。他们会根据所选用的工艺（如TSMC 7nm），准备一套齐全的、分类好的库文件（.db文件），并提供一份文档说明。作为数字IC前端工程师，需要正确地调用后端提供的库文件。

### PVT条件设置
PVT指代 Process (工艺)​、Voltage (电压)​和Temperature (温度)​。

操作条件配置
```bash
#==========================================
# PVT工艺角设置
#==========================================
 
# 最坏情况 (Worst Case)
set_operating_conditions -max "WCCOM"     # Worst Case Commercial
set_operating_conditions -max "WCIND"     # Worst Case Industrial  
 
# 最好情况 (Best Case)
set_operating_conditions -min "BCCOM"     # Best Case Commercial
 
# 典型情况 (Typical Case)  
set_operating_conditions "TYPCOM"         # Typical Commercial
 
# 自定义操作条件
set_operating_conditions -max_library slow_lib -max slow_case \
                        -min_library fast_lib -min fast_case
```

多角度分析设置
```bash
# 定义分析角度
set_operating_conditions -analysis_type on_chip_variation \
    -max "SS_1P08V_125C" \
    -min "FF_1P32V_M40C"
 
# 电压温度扫描
foreach voltage {1.08 1.2 1.32} {
    foreach temp {-40 25 125} {
        set condition "V${voltage}_T${temp}"
        # 应用相应的library和条件
    }
}
```
电源和温度约束
```bash
# 电源电压设置
set_voltage 1.2 -object VDD
set_voltage 0.0 -object VSS
 
# 温度设置  
set_temperature 125   # 工业级高温
set_temperature -40   # 工业级低温
set_temperature 25    # 室温典型值
 
# 过程变化建模
set_process_variation slow  # 慢工艺角
set_process_variation fast  # 快工艺角
```

## 寄生参数约束
广义上了来说，寄生参数​​是指在集成电路中，那些并非由设计者有意引入，而是由​​器件物理结构和互连线​​本身所固有的、不可避免的​​电阻（R）、电容（C）、电感（L）​​ 效应。

我们需要主要考虑的寄生参数，来自于布局布线，在综合流程中的寄生参数约束，其实就是对预估的布局布线产生的寄生参数进行一个建模。

### 连线建模方法
线负载模型 (Wire Load Model)
```bash
#==========================================
# 线负载模型配置
#==========================================
 
# 自动选择线负载模型
set auto_wire_load_selection true
 
# 手动指定线负载模型
set_wire_load_model -name "10K_hvratio_1_4" -library my_tech_lib
 
# 基于面积的线负载选择
set_wire_load_mode "segmented"    # 分段模型
set_wire_load_mode "enclosed"     # 封闭模型
set_wire_load_mode "top"          # 顶层模型
```

# 线负载模型的影响

| 模型类型      | 适用场景     | 精度   | 计算速度 |
|---------------|--------------|--------|----------|
| Conservative  | 早期设计     | 较低   | 最快     |
| Best Case     | 优化分析     | 中等   | 快       |
| Worst Case    | 时序收敛     | 较高   | 中等     |

### 高精度寄生参数
SPEF/SDF文件应用
```bash
# 读取后端提供的寄生参数
read_parasitics -format SPEF layout.spef
 
# 读取标准延迟格式文件
read_sdf -load_delay net timing.sdf
 
# 设置寄生参数的使用模式
set_app_var timing_enable_multiple_clocks_per_reg true
```

主要参考下面这篇文章：
https://www.cnblogs.com/wenyangblog/p/18984535#dc%E7%8E%AF%E5%A2%83%E7%BA%A6%E6%9D%9F%E5%AE%8C%E6%95%B4%E6%8C%87%E5%8D%97


