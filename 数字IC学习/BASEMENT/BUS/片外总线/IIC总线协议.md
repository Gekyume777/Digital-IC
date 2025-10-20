# BUS篇之IIC总线协议
> IIC(Inter-Integrated Circuit)和 SPI(Serial Peripheral Interface)是低端数字通讯领域最常用的总线。原因是这两种通信协议非常适合近距离低速芯片间通信。Philips(for IIC)和Motorola(for SPI)出于不同背景和市场需求制定了这两种标准通信协议，本节主讲IIC协议。


## IIC的基本知识
与SPI的单主设备不同，IIC是多主设备的总线，IIC没有物理的芯片选择信号线，没有仲裁逻辑电路，只使用两条信号线——serial data(SDA)和serial clock(SCL),IIC协议规定：
- 每一支IIC设备都有一个唯一的七位设备地址。
- 数据帧大小为8位的字节。
- 数据(帧)中的某些数据位，用于控制通信的开始、停止、方向(读写)和应答机制。
  
IIC数据传输速率有标准模式(100kbps)、快速模式(400kbps)和高速模式(3.4Mbps），另外一些变种实现了低速模式(10kbps)和快速+模式(1Mbps)。

物理实现上，IIC总线由两根信号线和一根地线组成。两根信号线都是双向传输的，参考下图。IIC协议标准规定发起通信的设备称为主设备，主设备发起一次通信后，其它设备均为从设备。
### IIC的通讯逻辑
![IIC物理实现](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O069X9NOwj5kGKYhbEzD1Vic8RvbtmribicKqKURAmjV7vmBqyZHD66rIZkg/640?wx_fmt=jpeg&randomid=a6iqz5jx&tp=webp&wxfrom=5&wx_lazy=1)
当然，作为数字IC设计师，我们不太关注物理实现，IIC的通讯逻辑过程才是我们需要充分掌握的，IIC通讯的流程总结如下：

**1. 首先，主设备发一个START信号，这个信号就像对所有其它设备喊：请大家注意！然后其它设备开始监听总线以准备接收数据。**

**2. 接着，主设备发送一个7位设备地址加一位的读写操作的数据帧。当所设备接收数据后，比对地址自己是否目标设备。如果比对不符，设备进入等待状态，等待STOP信号的来临；如果比对相符，设备会发送一个应答信号——ACKNOWLEDGE作回应。**

**3. 当主设备收到ACKNOWLEDGE后便开始传送或接收数据。数据帧大小为8位，尾随一位的应答信号。主设备发送数据，从设备应答；相反主设备接数据，主设备应答。当数据传送完毕，主设备发送一个STOP信号，向其它设备宣告释放总线，其它设备回到初始状态。**

总结来说，IIC是一种非严格主从关系的总线协议。每台设备都可以作为主机，只需要 **发起需求->得到响应->开始传输->结束传输** 的简单步骤，就可以完成数据交换。其数据帧格式如下所示：
![IIC数据帧格式](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06QfSBFibibUwFPuXNgSKqozP7ibk5jBaEMn7xTLdU26nYFjDh1fKVfADcw/640?wx_fmt=jpeg&randomid=zp6l2lom&tp=webp&wxfrom=5&wx_lazy=1)

### IIC的通讯优势
基于IIC总线的物理结构，总线上的START和STOP信号必定是唯一的。另外，IIC总线标准规定：SDA线的数据转换必须在SCL线的低电平期，在SCL线的高电平期，SDA线的上数据是稳定的。（防止亚稳态）
![IIC的SDA和SCL配合](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06a1oL1CWxOW6LcqIx26O24ULvxLuUoMWqPJEcLnKLL6uUcLK4k5GtAw/640?wx_fmt=jpeg&randomid=90jdktyt&tp=webp&wxfrom=5&wx_lazy=1)
在物理实现上，SCL线和SDA线都是漏极开路(open-drain)，通过上拉电阻外加一个电压源。当把线路接地时，线路为逻辑0，当释放线路，线路空闲时，线路为逻辑1。基于这些特性，IIC设备对总线的操作仅有“把线路接地”——输出逻辑0。

IIC总线设计只使用了两条线，但相当优雅地实现任意数目设备间无缝通信，堪称完美。我们设想一下，如果有两支设备同时向SCL线和SDA线发送信息会出现什么情况。

基于IIC总线的设计，线路上不可能出现电平冲突现象。如果一支设备发送逻辑0，其它发送逻辑1，那么线路看到的只有逻辑0。也就是说，如果出现电平冲突，发送逻辑0的始终是“赢家”。

总线的物理结构亦允许主设备在往总线写数据的同时读取数据。这样，任何设备都可以检测冲突的发生。当两支主设备竞争总线的时候，“赢家”并不知道竞争的发生，只有“输家”发现了冲突——当它写一个逻辑1，却读到0时——而退出竞争。

### 十位设备地址
任何IIC设备都有一个7位地址，理论上，现实中只能有127种不同的IIC设备。实际上，已有IIC的设备种类远远多于这个限制，在一条总线上出现相同的地址的IIC设备的概率相当高。为了突破这个限制，很多设备使用了双重地址——7位地址加引脚地址(external configuration pins)。IIC标准也预知了这种限制，提出10位的地址方案。

10位的地址方案对IIC协议的影响有两点：
- 第一，地址帧为两个字节长，原来的是一个字节。
- 第二，第一个字节前五位最高有效位用作10位地址标识，约定是“11110”。
  
![IIC的十位地址常规位](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06J94dgR1ibeFjANUyUBckvO3sNdibwP3j6FicaZIC8LibTrOUA532q8Ucuw/640?wx_fmt=jpeg&randomid=gz03vhlj&tp=webp&wxfrom=5&wx_lazy=1)
除了10位地址标识，标准还预留了一些地址码用作其它用途，如下表：
![IIC的十位地址预留位](https://mmbiz.qpic.cn/sz_mmbiz_jpg/3nsLG1HndEeFKMMUKuAIvJcDibByC1O06LhxLgXhexPJOwavO3a8hlbE9qkU8l5KnAHb0hMlUxP2sPTnqlUYABQ/640?wx_fmt=jpeg&randomid=ky2hku8t&tp=webp&wxfrom=5&wx_lazy=1)

#### 时钟拉伸
在IIC通信中，依旧是主设备决定了时钟速度。因为时钟脉冲信号是由主设备显式发出的。但是，当从设备没办法跟上主设备的速度时，从设备需要一种机制来请求主设备慢一点，这种机制称为时钟拉伸。而基于IIC结构的特殊性，这种机制得到实现。当从设备需要降低传输的速度的时候，它可以按下时钟线，逼迫主设备进入等待状态，直到从设备释放时钟线，通信才继续。

#### 高速模式
原理上讲，使用上拉电阻来设置逻辑1，会限制总线的最大传输速度。而速度是限制总线应用的因素之一。这也说明为什么要引入高速模式(3.4Mbps)。在发起一次高速模式传输前，主设备必须先在低速的模式下(例如快速模式)发出特定的“High Speed Master”信号。为缩短信号的周期和提高总线速度，高速模式必须使用额外的I/O缓冲区。另外，总线仲裁在高速模式下可屏蔽掉。更多的信息请参与总线标准文档。

### I²C Master Controller代码设计
基于上述的I²C协议时序图，用Verilog实现一个完整的I²C主机控制器。
```verilog
// =======================================================
// I²C Master Controller
// Features:
// 1. Supports standard-mode (100kbps) and fast-mode (400kbps)
// 2. Implements 7-bit addressing
// 3. Supports multi-byte reads and writes
// 4. Full ACK/NACK detection
// 5. Configurable clock stretching support
// =======================================================

module i2c_master (
    input        clk,          // System clock (min 10MHz)
    input        reset_n,      // Active-low reset
    input        enable,       // Master enable (start transmission)
    input        rw,           // Read/Write control (0: Write, 1: Read)
    input [6:0]  slave_addr,   // 7-bit slave address
    input [7:0]  data_in,      // Data to write (if rw=0)
    output reg [7:0] data_out, // Data read (if rw=1)
    output reg   busy,         // Master busy flag
    output reg   ack_error,    // ACK error flag (0=ACK, 1=NACK)
    output       sda,           // I2C Serial Data (bidirectional)
    output       scl            // I2C Serial Clock
);

// ================== Parameters ==================
parameter MODE = 1; // 0: Standard Mode (100kHz), 1: Fast Mode (400kHz)
parameter CLOCK_STRETCH_TIMEOUT = 16; // Max cycles to wait for clock stretching

// FSM States
typedef enum logic [3:0] {
    IDLE,
    START_CONDITION,
    ADDR_WRITE,
    ADDR_ACK,
    DATA_WRITE,
    DATA_ACK,
    DATA_READ,
    SEND_ACK,
    STOP_CONDITION,
    RESTART_CONDITION
} i2c_state_t;

// ================== Internal Signals ==================
i2c_state_t state, next_state;
reg         scl_enable;       // Enable SCL generation
reg         scl_out;          // SCL output value
reg         sda_out;          // SDA output value
reg         sda_oe;           // SDA output enable (0=input, 1=output)
reg [2:0]   bit_counter;      // Bit counter (0-7)
reg [7:0]   shift_reg;        // Shift register for data
reg [7:0]   clock_divider;    // Clock prescaler
reg         write_mode;       // Current operation mode (cached during restart)
reg [15:0]  timeout_counter;  // Clock stretching timeout

// Bidirectional SDA handling
assign sda = sda_oe ? sda_out : 1'bz; // Tri-state control
assign scl = scl_out;                  // SCL output

// ================== Clock Prescaler ==================
// Generate I2C clock from system clock
always @(posedge clk or negedge reset_n) begin
    if (!reset_n) begin
        clock_divider <= 0;
        scl_out <= 1'b1; // Idle SCL high
    end else if (scl_enable) begin
        if (clock_divider == (MODE ? 12 : 50) - 1) begin
            clock_divider <= 0;
            scl_out <= ~scl_out; // Toggle SCL
        end else begin
            clock_divider <= clock_divider + 1;
        end
    end else begin
        // Hold SCL high when not enabled
        clock_divider <= 0;
        scl_out <= 1'b1;
    end
end

// ================== State Machine ==================
always @(posedge clk or negedge reset_n) begin
    if (!reset_n) begin
        state <= IDLE;
        busy <= 1'b0;
        ack_error <= 1'b0;
        sda_oe <= 1'b0;
        sda_out <= 1'b1;
        scl_enable <= 1'b0;
        bit_counter <= 3'd0;
        shift_reg <= 8'h00;
        data_out <= 8'h00;
        write_mode <= 1'b0;
        timeout_counter <= 0;
    end else begin
        state <= next_state;
        
        // Main state machine
        case (state)
            IDLE: begin
                busy <= 1'b0;
                ack_error <= 1'b0;
                scl_enable <= 1'b0;
                sda_oe <= 1'b0; // Release SDA
                sda_out <= 1'b1;
                
                if (enable) begin
                    busy <= 1'b1;
                    write_mode <= rw;
                    next_state <= START_CONDITION;
                    sda_oe <= 1'b1;
                end
            end
            
            // Start condition: SDA high-to-low transition while SCL is high
            START_CONDITION: begin
                if (scl_out) begin
                    sda_out <= 1'b0; // Pull SDA low
                    next_state <= ADDR_WRITE;
                    shift_reg <= {slave_addr, rw}; // Addr + R/W bit
                    bit_counter <= 3'd7; // MSB first
                    scl_enable <= 1'b1; // Start SCL generation
                    timeout_counter <= 0;
                end
            end
            
            // Write address + R/W bit
            ADDR_WRITE: begin
                if (scl_out) begin
                    // On SCL high, prepare next bit
                    sda_out <= shift_reg[7]; // Output MSB
                    
                    if (bit_counter == 0) begin
                        next_state <= ADDR_ACK;
                        sda_oe <= 1'b0; // Release SDA for ACK
                    end else begin
                        shift_reg <= {shift_reg[6:0], 1'b0}; // Shift left
                        bit_counter <= bit_counter - 1;
                    end
                end
            end
            
            // Check ACK for address phase
            ADDR_ACK: begin
                if (scl_out) begin
                    // On SCL high, check for ACK
                    if (!sda) begin // ACK received (slave pulled low)
                        ack_error <= 1'b0;
                        
                        // Determine next operation
                        if (write_mode) begin
                            next_state <= DATA_READ; // Read operation
                            shift_reg <= 8'h00; // Prepare to read data
                        end else begin
                            next_state <= DATA_WRITE; // Write operation
                            shift_reg <= data_in; // Load data to write
                        end
                        
                        bit_counter <= 3'd7;
                    end else begin // NACK (slave didn't respond)
                        ack_error <= 1'b1;
                        next_state <= STOP_CONDITION;
                    end
                end else begin
                    // Wait for clock stretching
                    if (!scl) begin // SCL held low
                        timeout_counter <= timeout_counter + 1;
                        if (timeout_counter >= CLOCK_STRETCH_TIMEOUT) begin
                            next_state <= STOP_CONDITION; // Timeout
                            ack_error <= 1'b1;
                        end
                    end
                end
            end
            
            // Write data byte to slave
            DATA_WRITE: begin
                if (scl_out) begin
                    sda_oe <= 1'b1; // Drive SDA
                    sda_out <= shift_reg[7]; // Output MSB
                    
                    if (bit_counter == 0) begin
                        next_state <= DATA_ACK;
                        sda_oe <= 1'b0; // Release SDA for ACK
                    end else begin
                        shift_reg <= {shift_reg[6:0], 1'b0}; // Shift left
                        bit_counter <= bit_counter - 1;
                    end
                end
            end
            
            // Check ACK for data phase
            DATA_ACK: begin
                if (scl_out) begin
                    if (!sda) begin // ACK received
                        ack_error <= 1'b0;
                        
                        if (enable) begin
                            // Load next data byte
                            shift_reg <= data_in;
                            bit_counter <= 3'd7;
                            next_state <= DATA_WRITE;
                        end else begin
                            next_state <= STOP_CONDITION;
                        end
                    end else begin // NACK
                        ack_error <= 1'b1;
                        next_state <= STOP_CONDITION;
                    end
                end
            end
            
            // Read data byte from slave
            DATA_READ: begin
                if (scl_out) begin
                    shift_reg <= {shift_reg[6:0], sda}; // Sample on rising edge
                    
                    if (bit_counter == 0) begin
                        data_out <= {shift_reg[6:0], sda}; // Complete byte
                        next_state <= SEND_ACK;
                        sda_oe <= 1'b1; // Prepare to send ACK
                    end else begin
                        bit_counter <= bit_counter - 1;
                    end
                end
            end
            
            // Send ACK to slave after read
            SEND_ACK: begin
                sda_oe <= 1'b1;
                
                if (scl_out) begin
                    if (enable && !rw) begin
                        // Restart condition for read->write sequence
                        next_state <= RESTART_CONDITION;
                    end else begin
                        // Send ACK (0=continue, 1=stop)
                        sda_out <= ~enable; // 0 to continue reading, 1 to stop
                        
                        if (enable) begin
                            bit_counter <= 3'd7;
                            next_state <= DATA_READ;
                        end else begin
                            next_state <= STOP_CONDITION;
                        end
                    end
                end
            end
            
            // Stop condition: SDA low-to-high transition while SCL is high
            STOP_CONDITION: begin
                sda_oe <= 1'b1;
                
                if (scl_out) begin
                    sda_out <= 1'b0; // Ensure SDA is low before release
                end else begin
                    sda_out <= 1'b1; // Release SDA high
                    scl_enable <= 1'b0;
                    next_state <= IDLE;
                end
            end
            
            // Restart condition: Generate new start without stopping
            RESTART_CONDITION: begin
                // First return SCL high
                if (!scl_out) begin
                    sda_oe <= 1'b0; // Release SDA
                    sda_out <= 1'b1;
                end else begin
                    sda_oe <= 1'b1;
                    sda_out <= 1'b0; // Pull SDA low (creating start condition)
                    write_mode <= rw; // New operation mode
                    shift_reg <= {slave_addr, rw}; // Addr + R/W bit
                    bit_counter <= 3'd7;
                    next_state <= ADDR_WRITE;
                end
            end
            
            default: next_state <= IDLE;
        endcase
    end
end

// ================== Tri-state Control for SDA ==================
// SDA is open-drain, so we can only drive low
always @(posedge clk or negedge reset_n) begin
    if (!reset_n) begin
        sda_out <= 1'b1;
    end
end

endmodule
```

这段代码很复杂，老实说我自己都没看。不过无妨，我对于前述理解其实只有一个疑问，那就是只有两根数据线的情况下，start、stop、这些信号是怎么传输的。实际上，这些信号不是通过时钟沿传递的比特位，而是特殊的​​电平变化事件，简直是天才了!
- Start信号是SCL高电平时，SDA：1->0
- Stop信号是SCL高电平时，SDA：0->1
  
这也意味着每一个主机内部的FSM是必不可少的，否则无法完成对特殊的​​电平变化事件的判断和应答。除此以外，ack也是特殊信号，其是数据传输后的一个周期固定的应答机制。
```
地址周期: ACK=0  → 从机确认地址准备响应
数据1后: ACK=0  → 主机确认收到数据
数据2后: ACK=1  → 主机发送NACK表示不再读取
```