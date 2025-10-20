# Synopsys篇之DC的时序约束
> 环境约束定义了芯片的工作条件，时序约束定义芯片的性能指标。在正式的STA之前，在综合阶段就需要定义一个基本的时序条件，综合器才能综合出我们预期的电路结构，综合时序约束、前端STA约束、后端STA约束，是一个越来越严苛、越来越精确的过程。

## 时序约束基础
在FPGA时序约束篇其实我们已经讲过时序约束了，基本的时序约束就是端口延迟约束和时钟约束。端口又分成输入输出端口，时钟又分成主时钟和生成时钟，同时要进行时钟分组来避免跨时钟域分析带来的错误。

在这里我们就针对DC来做一个简单的时序约束流程讲解。

## 时钟约束
### 主时钟
对主时钟进行约束可以分三步走，第一步先生成一个主时钟，确定它的基本信息，（如时钟周期、占空比等）；第二步是确定时钟不确定性调整建立、保持时间余量；第三步是确定时钟延迟。
完整的单时钟配置模板如下：
```bash
#==========================================
# 单时钟系统标准配置模板
#==========================================
 
# 清除之前的约束
reset_design
 
# 1. 创建主时钟 (100MHz)
create_clock -period 10.0 -name SYS_CLK [get_ports clk]
 
# 2. 设置时钟属性
set_clock_uncertainty -setup 0.3 [get_clocks SYS_CLK]
set_clock_uncertainty -hold 0.15 [get_clocks SYS_CLK] 
set_clock_transition 0.1 [get_clocks SYS_CLK]
 
# 3. 设置时钟延迟
set_clock_latency -source -max 2.5 [get_clocks SYS_CLK]
set_clock_latency -source -min 2.2 [get_clocks SYS_CLK]
set_clock_latency -max 1.0 [get_clocks SYS_CLK]
set_clock_latency -min 0.8 [get_clocks SYS_CLK]
 
# 4. 验证设置
report_clocks -attributes
```
其中，时钟属性的配置可以参考：
>Setup uncertainty: 0.2~0.5ns (取决于工艺和时钟质量)
Hold uncertainty: 0.1~0.2ns

### 生成时钟
#### 分频时钟配置
```bash
# 2分频时钟 (100MHz → 50MHz)
create_generated_clock -name CLK_50M \
    -source [get_ports clk_in] \
    -divide_by 2 \
    [get_pins freq_div/clk_out]
 
# 可编程分频器
create_generated_clock -name CLK_VAR \
    -source [get_ports ref_clk] \
    -divide_by $div_ratio \
    [get_pins div_inst/q]
```

#### PLL时钟配置
```bash
# PLL倍频时钟 (25MHz → 200MHz)
create_generated_clock -name PLL_CLK \
    -source [get_ports ref_clk] \
    -multiply_by 8 \
    [get_pins pll_inst/clkout]
    
# 带相位偏移的PLL时钟
create_generated_clock -name PLL_CLK_90 \
    -source [get_ports ref_clk] \
    -multiply_by 4 \
    -master_clock [get_clocks REF_CLK] \
    [get_pins pll_inst/clkout_90]
```

#### 虚拟时钟
使用场景: 纯组合逻辑约束、外部接口时序
```bash
# 创建虚拟时钟 (不绑定到具体端口)
create_clock -name VCLK_100M -period 10.0
 
# 用于约束组合逻辑路径
set_input_delay -clock VCLK_100M -max 3.0 [get_ports combo_in]
set_output_delay -clock VCLK_100M -max 2.0 [get_ports combo_out]
```

## 接口约束
### 输入延迟约束
基础输入约束
```bash
# 基本输入延迟 (外部器件到芯片的延迟)
set_input_delay -clock SYS_CLK -max 2.5 [get_ports data_in]
set_input_delay -clock SYS_CLK -min 2.0 [get_ports data_in]
```
高级输入约束
```bash
# 相对于时钟下降沿的约束
set_input_delay -clock SYS_CLK -clock_fall -max 2.0 [get_ports data_in]
 
# 包含网络延迟的约束
set_input_delay -clock SYS_CLK -max 2.5 -network_latency_included [get_ports data_in]
 
# 批量约束多个端口
set_input_delay -clock SYS_CLK -max 2.0 [get_ports {data_in[*] addr_in[*]}]
```
### 输出延迟约束
```bash
# 基本输出延迟 (芯片到外部器件的延迟)
set_output_delay -clock SYS_CLK -max 1.5 [get_ports data_out]
set_output_delay -clock SYS_CLK -min 1.0 [get_ports data_out]
 
# 移除特定端口约束 (如测试端口)
remove_output_delay [get_ports debug_*]
```
### DDR接口约束实例
```bash
#==========================================
# DDR3-1600 接口约束示例  
#==========================================
 
# DDR时钟 (800MHz, 1.25ns周期)
create_clock -period 1.25 -name DDR_CLK [get_ports ddr_ck]
 
# DQS选通信号 (与数据中心对齐)
create_clock -period 1.25 -name DDR_DQS [get_ports ddr_dqs]
 
# 数据信号约束 (中心对齐, ±0.25ns窗口)
set_input_delay -clock DDR_DQS -max 0.25 [get_ports ddr_dq[*]]
set_input_delay -clock DDR_DQS -min -0.25 [get_ports ddr_dq[*]]
set_input_delay -clock DDR_DQS -clock_fall -max 0.25 -add_delay [get_ports ddr_dq[*]]
set_input_delay -clock DDR_DQS -clock_fall -min -0.25 -add_delay [get_ports ddr_dq[*]]
 
# 地址/控制信号 (源同步)
set_output_delay -clock DDR_CLK -max 0.4 [get_ports {ddr_addr[*] ddr_ba[*]}]
set_output_delay -clock DDR_CLK -min -0.4 [get_ports {ddr_addr[*] ddr_ba[*]}]
```

## 多时钟域处理(时序例外)
### 多时钟定义
```bash
# 创建多个独立时钟域
create_clock -period 10.0 -name CLK_CPU [get_ports cpu_clk]    # 100MHz
create_clock -period 8.0 -name CLK_DSP [get_ports dsp_clk]     # 125MHz  
create_clock -period 20.0 -name CLK_PERI [get_ports peri_clk]  # 50MHz
```
### 时钟关系设置
异步时钟组
```bash
# 声明异步时钟组 (禁止跨域时序检查)
set_clock_groups -asynchronous \
    -group {CLK_CPU} \
    -group {CLK_DSP} \
    -group {CLK_PERI}
```
同步时钟组
```bash
# 声明同步时钟组 (允许跨域时序检查)
set_clock_groups -logically_exclusive \
    -group {CLK_MODE1} \
    -group {CLK_MODE2}
```
### 跨时钟域约束
```bash
# 设置跨域路径的max延迟约束
set_max_delay 5.0 -from [get_clocks CLK_A] -to [get_clocks CLK_B]
 
# 设置跨域路径的min延迟约束  
set_min_delay 1.0 -from [get_clocks CLK_A] -to [get_clocks CLK_B]
 
# 忽略特定跨域路径
set_false_path -from [get_clocks CLK_FAST] -to [get_clocks CLK_SLOW]
```

## 调试与优化
### 如何诊断时序综合失败
| 步骤 | 判断条件 | 操作 |
| :--- | :--- | :--- |
| 1 | **综合失败** | - |
| 2 | 检查时钟定义 | **时钟缺失** -> 添加 `create_clock` |
| | | **时钟正常** -> 进入下一步 |
| 3 | 检查约束是否过严 | **时序违例** -> 放松约束或优化RTL代码 |
| | | **约束合理** -> 进入下一步 |
| 4 | 检查库文件 | **库缺失** -> 配置正确的工艺库 |
| | | **库正常** -> 进入下一步 |
| 5 | - | 检查RTL代码是否存在其他设计问题 |
| 6 | - | **所有步骤处理后，重新综合** |
### 如何优化时序
| 检查类别 | 具体检查项 | 状态 |
| :--- | :--- | :--- |
| **时钟策略** | 时钟频率是否合理 | ☐ |
| | 时钟不确定性设置 | ☐ |
| | 时钟域划分 | ☐ |
| **约束质量** | 输入输出延迟准确性 | ☐ |
| | 虚假路径设置 | ☐ |
| | 多周期路径识别 | ☐ |
| **设计优化** | 关键路径流水线化 | ☐ |
| | 组合逻辑复杂度 | ☐ |
| | 扇出负载控制 | ☐ |

简单来说，时序约束就干三件事，端口约束、时钟约束、时钟分组。第一件事把输入输出端口的延迟给定义了；第二件事情将主时钟和生成时钟定义，然后确定他们的时间延迟和时钟不确定性以调整建立和保持时间余量；第三件事情就是把生成好的时钟进行分组，将不同时钟域的时钟进行分类，避免跨时钟域导致的综合失败。

参考这篇文章：
https://www.cnblogs.com/wenyangblog/p/18984535#dc%E7%8E%AF%E5%A2%83%E7%BA%A6%E6%9D%9F%E5%AE%8C%E6%95%B4%E6%8C%87%E5%8D%97