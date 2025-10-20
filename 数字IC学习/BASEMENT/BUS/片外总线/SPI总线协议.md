# BUS篇之SPI总线协议
> IIC(Inter-Integrated Circuit)和 SPI(Serial Peripheral Interface)是低端数字通讯领域最常用的总线。原因是这两种通信协议非常适合近距离低速芯片间通信。Philips(for IIC)和Motorola(for SPI)出于不同背景和市场需求制定了这两种标准通信协议。本来想写在一起的，但是想想还是分开吧，本节主讲SPI协议。

## SPI的基本知识
SPI是一种四根信号线协议，信号线定义如下：
- SCLK：Serial Clock (output from master);

- MOSI;SIMO：Master Output，Slave Input;

- MISO;SOMI：Master Input，Slave Output;

- SS：Slave Select (active low)。
  
下图展示了主从设备的信号线连接
![SPI信号线连接](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06ibxRa1H5NCuUJytdLRibVankyPd7bBlFicTgYM4rFiaELIrjF6ZnbrviaPg/640?wx_fmt=jpeg&randomid=jfw5e3ul&tp=webp&wxfrom=5&wx_lazy=1)

SPI是**单主设备(single-master)通信协议**，这意味着总线中的只有一支中心设备能发起通信。当SPI主设备想读/写从设备时，它首先拉低从设备对应的SS线(SS是低电平有效)，接着开始发送工作脉冲到时钟线上，在相应的脉冲时间上，主设备把信号发到MOSI实现“写”，同时可对MISO采样而实现“读”，信号传输的时序如下图所示：

![SPI时序图](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06IheianVIq23wFiaRE6HCMZLicic5icvf2GnBqKKWcg8g03Y7YYFIjNulnbQ/640?wx_fmt=jpeg&randomid=vc21ueci&tp=webp&wxfrom=5&wx_lazy=1)

**1. SPI的工作模式和操作参数**
SPI有四种操作模式：模式0、模式1、模式2和模式3.它们的区别是定义了在时钟脉冲的哪条边沿转换(toggles)输出信号，哪条边沿采样输入信号，还有时钟脉冲的稳定电平值(即时钟信号无效时是高还是低)。每种模式由一对参数刻画，它们称为时钟极(clock polarity)CPOL与时钟期(clock phase)CPHA。**主从设备必须使用相同的工作参数——SCLK\CPOL和CPHA**，才能正常工作。如果有多个从设备，并且它们使用了不同的工作参数，那么主设备必须在读写不同从设备间重新配置这些参数。

**2. SPI的高自由度设计**
SPI不规定最大传输速率，没有地址方案；SPI也没规定通信应答机制，没有规定流控制规则。事实上，SPI主设备甚至并不知道指定的从设备是否存在。这些通信控制都得通过SPI协议以外自行实现。例如，要用SPI连接一支“命令-响应控制型”解码芯片，则必须在SPI的基础上实现更高级的通信协议。

SPI并不关心物理接口的电气特性，例如信号的标准电压。在最初，大多数SPI应用都是使用间断性时钟脉冲和以字节为单位传输数据的，但现在有很多变种实现了连续性时间脉冲和任意长度的数据帧。

## SPI的RTL设计
### SPI Master 模块 
下面设计了一个SPI协议的Master部分，从机数量为4个。
```verilog
module spi_master (
    input         clk,        // 系统时钟
    input         rst_n,      // 异步复位
    input         start,      // 传输启动信号
    input  [1:0]  slave_sel,  // 从机选择 (0-3)
    input  [7:0]  data_in,    // 待发送数据
    output        sclk,       // SPI时钟
    output        mosi,       // 主机输出线
    input  [3:0]  miso,       // 主机输入线（多从机并联）
    output [3:0]  ss_n,       // 从机选择信号（低有效）
    output        busy,       // 传输状态指示
    output [7:0]  data_out    // 接收数据
);

// ===== 参数定义 =====
parameter CLK_DIV = 3;        // 系统时钟分频系数（决定SCLK频率）
localparam IDLE     = 2'b00;  // FSM状态
localparam TRANSFER = 2'b01;  
localparam COMPLETE = 2'b10;  

// ===== 寄存器定义 =====
reg [1:0] state, next_state;
reg [3:0] ss_reg;             // 从机选择寄存器
reg [7:0] tx_data, rx_data;
reg [3:0] clk_cnt;
reg [2:0] bit_cnt;
reg sclk_reg, busy_reg;

// ===== 连续赋值 =====
assign sclk  = sclk_reg;
assign busy  = busy_reg;
assign mosi  = tx_data[7];    // 高位在前传输
assign ss_n  = ss_reg;
assign data_out = rx_data;

// ===== 状态机控制 =====
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) state <= IDLE;
    else state <= next_state;
end

always @(*) begin
    next_state = IDLE; //安全处理
    case (state)
        IDLE:     next_state = start ? TRANSFER : IDLE;
        TRANSFER: next_state = (bit_cnt == 7 && clk_cnt == CLK_DIV) ? COMPLETE : TRANSFER;
        COMPLETE: next_state = IDLE;
    endcase
end

// ===== 时钟分频与SCLK生成 =====
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        clk_cnt  <= 0;
        sclk_reg <= 0;
    end else if (state == TRANSFER) begin
        if (clk_cnt == CLK_DIV) begin
            clk_cnt  <= 0;
            sclk_reg <= ~sclk_reg;  // 翻转SCLK
        end else begin
            clk_cnt <= clk_cnt + 1;
        end
    end else begin
        sclk_reg <= 0;  // 空闲时SCLK为低电平（模式0）
        clk_cnt  <= 0;
    end
end

// ===== 数据传输控制 =====
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        tx_data  <= 0;
        rx_data  <= 0;
        bit_cnt  <= 0;
        busy_reg <= 0;
        ss_reg   <= 4'b1111;  // 默认所有从机禁用
    end else begin
        case (state)
            IDLE: begin
                busy_reg <= 0;
                ss_reg   <= 4'b1111;
                if (start) begin
                    tx_data  <= data_in;
                    busy_reg <= 1;
                    ss_reg   <= ~(1 << slave_sel);  // 激活选中的从机
                end
            end
            
            TRANSFER: begin
                if (clk_cnt == CLK_DIV && !sclk_reg) begin  // SCLK上升沿采样
                    rx_data <= {rx_data[6:0], miso[slave_sel]}; 
                end
                
                if (clk_cnt == CLK_DIV && sclk_reg) begin  // SCLK下降沿移位
                    tx_data <= {tx_data[6:0], 1'b0};
                    bit_cnt <= bit_cnt + 1;
                end
            end
            
            COMPLETE: begin
                busy_reg <= 0;
                ss_reg   <= 4'b1111;  // 传输结束关闭片选
            end
        endcase
    end
end

endmodule
```
解释一下这段代码，这段代码展示的是跨时钟域的SPI传输，Master的时钟频率是slave的8倍，每8个clk传递1位信号，并且每8位信号完成一次传输，因此**一次完整的数据传输（1字节传输）消耗64个Master clk周期。**
1. 时钟分频与SCLK生成模块精确控制了同步时钟的生成，其功能是在TRANSFER状态下实现了1/8主时钟速率的同步时钟。
2. FSM采用标准的两段式，采用同步时钟电路对state进行更新，非阻塞电路通过state、clk_cnt、bit_cnt确定next_state的状态。
3. 数据传输控制通过CDC的展延方法进行传输，当state == TRANSFER时，全双工并行读写。此时rx和tx根据时钟统计（clk_cnt）和生成的同步时钟（sclk_reg），每八个主时钟周期更新一次数据。
4. 所有用于对外传输数据的寄存器，通过wire连续赋值给到接口
5. 注意主从机的装载逻辑，注意各类控制信号的归位。

### SPI Slave 模块
下面的一段代码展示了SPI Slave 模块 (单个从机实现)
```verilog
module spi_slave (
    input       sclk,      // SPI时钟
    input       mosi,      // 主机输出数据
    input       ss_n,      // 片选信号（低有效）
    output reg  miso,      // 从机输出数据
    input       rst_n,     // 异步复位
    input [7:0] data_in,   // 从机待发送数据
    output reg [7:0] data_out  // 接收数据寄存器
);

// ===== 内部寄存器 =====
reg [7:0] rx_buffer;  // 接收移位寄存器
reg [7:0] tx_buffer;  // 发送移位寄存器
reg prev_sclk;        // SCLK边沿检测

// ===== SCLK边沿检测 =====
always @(posedge sclk or negedge rst_n) begin
    if (!rst_n) prev_sclk <= 0;
    else prev_sclk <= sclk;
end

wire sclk_rising  = ( sclk && !prev_sclk);
wire sclk_falling = (!sclk &&  prev_sclk);

// ===== 数据传输逻辑（模式0：SCLK上升沿采样） =====
always @(posedge sclk or negedge rst_n or posedge ss_n) begin
    if (!rst_n || ss_n) begin
        rx_buffer  <= 8'h00;
        data_out   <= 8'h00;
        tx_buffer  <= 8'h00;
    end else if (sclk_rising) begin
        // 上升沿采样MOSI
        rx_buffer <= {rx_buffer[6:0], mosi};
    end else if (sclk_falling) begin
        // 下降沿更新MISO（高位在前）
        miso <= tx_buffer[7];
        tx_buffer <= {tx_buffer[6:0], 1'b0};
    end
end

// ===== 片选控制 =====
always @(negedge ss_n) begin
    tx_buffer <= data_in;  // 片选激活时加载待发送数据
end

always @(posedge ss_n) begin
    data_out <= rx_buffer; // 片选取消时锁存接收数据
    miso <= 1'bz;          // 高阻态释放总线
end

endmodule
```
解释一下这段代码，SPI从机没有FSM也没有独立的主时钟，他的读写控制逻辑主要由Master的同步时钟决定SCLK边沿检测提取了上升下降沿，数据传输逻辑直接按照SCLK边沿进行读写，这种方法显而易见功耗比较低。但是有一个问题，Slave没有busy高低位，那怎么指示从设备从SPI读数据呢。（猜测是依赖片选）

### IIC与SPI对比

我们来对比一下IIC和SPI的一些关键点。


1. 总线拓扑结构\信号路由\硬件资源耗费

IIC只需两根信号线，而标准SPI至少四根信号，如果有多个从设备，信号需要更多。一些SPI变种虽然只使用三根线——SCLK、SS和双向的MISO/MOSI，但SS线还是要和从设备一对一根。另外，如果SPI要实现多主设备结构，总线系统需额外的逻辑和线路。用IIC构建系统总线唯一的问题是有限的7位地址空间，但这个问题新标准已经解决——使用10位地址。从第一点上看，IIC是明显的大赢家。


2. 数据吞吐\传输速度

如果应用中必须使用高速数据传输，那么SPI是必然的选择。因为SPI是全双工，IIC的不是。SPI没有定义速度限制，一般的实现通常能达到甚至超过10Mbps。IIC最高的速度也就快速+模式(1Mbps)和高速模式(3.4Mbps)，后面的模式还需要额外的I/O缓冲区，还并不是总是容易实现的。


3. 优雅性

IIC常被称更优雅于SPI。公正的说，笔者更倾向于认为两者同等优雅和健壮。IIC的优雅在于它的特色——用很轻盈的架构实现了多主设备仲裁和设备路由。但是对使用的工程师来讲，理解总线结构更费劲，而且总线的性能不高。


SPI的优点在于它的结构相当的直观简单，容易实现，并且有很好扩展性。SPI的简单性不足称其优雅，因为要用SPI搭建一个有用的通信平台，还需要在SPI之上构建特定的通信协议软件。也就是说要想获得SPI特有而IIC没有的特性——高速性能，工程师们需要付出更多的劳动。另外，这种自定的工作是完全自由的，这也说明为什么SPI没有官方标准。IIC和SPI都对低速设备通信提供了很好的支持，不过，SPI适合数据流应用，而IIC更适合“字节设备”的多主设备应用。
