# BUS篇之Uart总线协议
> Uart全称为通用异步收发器(Universal Asynchronous Receiver/Transmitter)，是一种串行、异步、全双工的通信协议。特点是通信线路简单，适用于远距离通信，但传输速度慢。

## Uart的基本知识
UART 通道有两条数据线。每个设备上都有一个 RX 引脚和一个 TX 引脚（RX 用于接收，TX 用于发送）。每个设备的 RX 引脚都连接到另一个设备的 TX 引脚。请注意，没有共享时钟线！这是通用异步接收方发送方的“异步”方面。
![串口连接](https://i-blog.csdnimg.cn/blog_migrate/641f6d5e7b1c9559762c037d3529e8b4.png)
UART作为一种异步串行通信协议，其工作原理是逐位传输传输数据的每个二进制位。在UART通信协议中，当信号线上的状态为高时，代表“1”，当信号线上的状态为低时，代表“0”。

例如，当采用UART通信协议传输一字节数据时，信号线上会产生八种高低电平组合。

- 串行通信是指利用一根传输线逐位依次传输数据，也可以用两根信号线组成全双工通信，如rs232。特点是通信线路简单，使用简单的电缆即可实现通信，成本降低，适合远距离通信的应用，但传输速度慢。
- 异步通信以一个字符为传输单位。通信中两个字符之间的时间间隔不固定，但同一字符中两个相邻位之间的时间间隔是固定的。一般来说，两个UART设备之间的通信不需要时钟线。此时，需要在两个UART设备上指定相同的传输速率，以及空闲位、起始位、奇偶校验位和结束位，即遵循相同的协议。
- 数据传输速率以波特率表示，即每秒传输的位数。例如，如果数据传输速率为120个字符/秒，每个字符为10位（1个起始位、7个数据位、1个校验位、1个停止位），则其传输的波特率为10×120 = 1200 个字符/秒 = 1200 波特率。

### Uart的数据格式
数据通讯格式如下：
![串口数据格式](https://i-blog.csdnimg.cn/blog_migrate/2fb8ca389e19a74fb871b0543c7719d8.png)
起始位：
![串口数据格式起始位](https://i-blog.csdnimg.cn/blog_migrate/1a1ef74169b1b3f8ff4e48a7db5af98d.png)
每次通信开始时，发送方发送一个逻辑“0”信号（VOL），表示传输字符的开始。由于总线空闲时为高电平，因此在开始通信时先发送一个与空闲状态明显不同的信号，即VOL。

数据位：
![串口数据格式数据位](https://i-blog.csdnimg.cn/blog_migrate/e8c9a07a9cf5ac47eb15a1cc8c3329dc.png)
起始位之后是我们要传输的数据。数据位可以是5、6、7、8、9位等组成一个字符（通常是8位）。如ASCII码（7位）、扩展BCD码（8位）。首先发送最低位，最后发送最高位。用低电平 表示“0”，高电平表示“1”，完成数据位的传输。

奇偶校验位：
![串口数据格式奇偶校验位](https://i-blog.csdnimg.cn/blog_migrate/a35b78158a2e99bbc6cbc2e438fc5094.png)
将该位添加到数据位后，“1”位的个数应为偶数（偶校验）或奇数（奇校验），以验证数据传输的正确性。校验位实际上就是调整数，串口校验分为几种方式：

1. 无奇偶校验

2. 奇校验：如果数据位中“1”的个数为偶数，则奇偶校验位为“1”，如果“1”的个数为奇数，则奇偶校验位为“0”。

3. 偶校验：如果数据中“1”的个数为偶数，则奇偶校验位为“0”，如果数据中“1”的个数为奇数，则奇偶校验位为“1”。

4. 标记奇偶校验：校验位始终为1（不常用）。

5. 奇偶校验：奇偶校验位始终为0（不常用）。

停止位：
![串口数据格式停止位](https://i-blog.csdnimg.cn/blog_migrate/b2eaa076997cfe5dd2e0ee9ad7715e42.png)
它是字符数据的结束标记。它可以是 1 位、1.5 位或 2 位 VOH。由于数据在传输线上是定时的，并且每个设备都有自己的时钟，所以在通信时两个设备之间很可能会出现小的不同步。因此停止位不仅表示传输的结束，而且还为计算机提供了纠正时钟的机会。停止位越多，数据传输越稳定，但数据传输速度越慢。

### Uart协议层
在协议层中，规定了数据包的内容，由起始位、主要数据、校验位和停止位组成。双方的数据包格式必须约定一致，才能正常发送和接收数据。
例如mavlink协议：
![mavlink协议](https://i-blog.csdnimg.cn/blog_migrate/c3d1c1f4c2b1a368a54e817b5cebf312.png)

### 波特率计算
由于异步通信中没有时钟信号，因此两个通信设备需要就波特率达成一致。常见的有4800、9600、115200等。
![波特率计算](https://i-blog.csdnimg.cn/blog_migrate/a8fb5b4791aeabbd3f51fc81ffe83da8.png)

### 异常处理
#### 数据校验
有效数据后有一个可选的数据校验位。由于数据通信比较容易受到外界干扰，导致传输数据出现倾斜，可以在传输过程中添加校验位来解决这个问题。校验方式有奇校验、偶校验、0校验（空格）、1校验（标记）、无奇偶校验。

奇校验要求有效数据和奇偶校验位中“1”的数量为奇数。

例如，8位有效数据为01101001，共有4个“1”。如果校验位为“1”，则最后发送的数据为8位有效数据加1位校验位，共9位。偶校验和奇校验的要求正好相反。要求帧数据中“1”的个数和奇偶校验位均为偶数，如数据帧：11001010，此时数据帧中“1”的个数为4个，因此偶校验位为“0”。0校验表示无论有效数据的内容是什么，校验位始终为“0”，1校验表示校验位始终为“1”。

#### 错误状态
以下是使用 UART 时可能遇到的一些错误

1. 帧错误

UART 状态和控制寄存器将指示各种状态条件，包括与传输相关的错误状态。了解此协议可以更轻松地理解错误状态。其中包括帧错误，当接收器在预期位时间没有看到停止位时就会发生帧错误。如果在预期停止位时数据线未处于预期的高状态（取决于设置 UART 的数据和奇偶校验位的数量），则 UART 将发出帧错误信号。

2. 奇偶校验错误

仅当 UART 处于奇偶校验模式时才会引发奇偶校验错误。在奇偶校验模式下，会发送一个额外位来保存所有传输数据位的奇偶校验（偶数或奇数）。如果数据位有错误（1 代表 0 或 0 代表 1），则奇偶校验位将错误，并且将抛出指定错误的错误。

3. 溢出错误

当接收器在下一个字符到达之前不进行处理（从输入缓冲区中删除一个字符）时，就会发生溢出错误。

4. 中断条件

中断条件不一定是错误。当接收器输入处于逻辑低状态超过一定持续时间（通常超过一个字符时间）时，就会发生这种情况。对于接收者来说，它看起来像是一个带有帧错误的全零字符。这是针对软件复位电路的黑客攻击。在python代码中，可以看到reset是通过发送break来触发的。这会将数据线拉低足够长的时间，以便将 MCLR 拉低并使电路板复位。

### Uart、IIC和SPI的对比
![协议对比](https://image.200502.xyz/i/2025/07/31/qs021y.webp
)

## Uart的RTL实现
### Uart的TX代码实现
```verilog
module uart_tx
#(
   parameter CLK_FRE = 50,         //时钟频率，默认时钟频率为50MHz
   parameter DATA_WIDTH = 8,       //有效数据位，缺省为8位
   parameter PARITY_ON = 0,        //校验位，1为有校验位，0为无校验位，缺省为0
   parameter PARITY_TYPE = 0,      //校验类型，1为奇校验，0为偶校验，缺省为偶校验
   parameter BAUD_RATE = 9600      //波特率，缺省为9600
)
(   input                       i_clk_sys,      //系统时钟
   input                       i_rst_n,        //全局异步复位
   input [DATA_WIDTH-1 : 0]    i_data_tx,      //传输数据输入
   input                       i_data_valid,   //传输数据有效
   output reg                  o_uart_tx       //UART输出
   );
   
       
   //状态机定义
           reg [2:0] r_current_state;  //当前状态
           reg [2:0] r_next_state;     //次态
               
           localparam STATE_IDLE = 3'b000;         //空闲状态
           localparam STATE_START = 3'b001;        //开始状态
           localparam STATE_DATA = 3'b011;         //数据发送状态
           localparam STATE_PARITY = 3'b100;       //数据校验计算和发送
           localparam STATE_END = 3'b101;          //结束状态
           
           
           localparam CYCLE = CLK_FRE * 1000000 / BAUD_RATE;   //波特计数周期
           
           reg baud_valid;                         //波特计数有效位
           reg [15:0] baud_cnt;                    //波特率计数器 
           reg baud_pulse;                         //波特率采样脉冲
           
           reg [3:0]   r_tx_cnt;      //接收数据位计数
           
           //波特率计数器
           always@(posedge i_clk_sys or negedge i_rst_n)
               begin
                   if(!i_rst_n)
                       baud_cnt <= 16'h0000;
                   else if(!baud_valid)
                       baud_cnt <= 16'h0000;
                   else if(baud_cnt == CYCLE - 1)
                       baud_cnt <= 16'h0000;
                   else
                       baud_cnt <= baud_cnt + 1'b1;
               end
               
           //波特采样脉冲
           always@(posedge i_clk_sys or negedge i_rst_n)
               begin
                   if(!i_rst_n)
                       baud_pulse <= 1'b0;
                   else if(baud_cnt == CYCLE/2-1)
                       baud_pulse <= 1'b1;
                   else
                       baud_pulse <= 1'b0;
               end
           
           //状态机状态变化定义
           always@(posedge i_clk_sys or negedge i_rst_n)
               begin
                   if(!i_rst_n)
                       r_current_state <= STATE_IDLE;
                   else if(!baud_valid)
                       r_current_state <= STATE_IDLE;
                   else if(baud_valid && baud_cnt == 16'h0000)
                       r_current_state <= r_next_state;
               end
           
           //状态机次态定义
           always@(*)
               begin
                   case(r_current_state)
                       STATE_IDLE:     r_next_state <= STATE_START;
                       STATE_START:    r_next_state <= STATE_DATA;
                       STATE_DATA:
                           if(r_tx_cnt == DATA_WIDTH)
                               begin
                                   if(PARITY_ON == 0)
                                       r_next_state <= STATE_END;
                                   else
                                       r_next_state <= STATE_PARITY;       //校验位开启时进入校验状态
                               end
                           else
                               begin
                                       r_next_state <= STATE_DATA;
                               end
                       STATE_PARITY:   r_next_state <= STATE_END;
                       STATE_END:      r_next_state <= STATE_IDLE;
                       default:;
                   endcase
               end
   
   
   reg [DATA_WIDTH-1 : 0]      r_data_tx;
   reg                         r_parity_check;
   //状态机输出逻辑
   always@(posedge i_clk_sys or negedge i_rst_n)
       begin
           if(!i_rst_n)
               begin
                   baud_valid  <= 1'b0;
                   r_data_tx   <= 'd0;
                   o_uart_tx   <= 1'b1;
                   r_tx_cnt    <= 4'd0;
                   r_parity_check <= 1'b0;
               end
           else
               case(r_current_state)
                   STATE_IDLE:begin
                           o_uart_tx   <= 1'b1;
                           r_tx_cnt    <= 4'd0;
                           r_parity_check <= 4'd0;
                           if(i_data_valid)
                               begin
                                   baud_valid <= 1'b1;
                                   r_data_tx <= i_data_tx;
                               end
                       end
                   STATE_START:begin
                           if(baud_pulse)
                               o_uart_tx   <= 1'b0;
                       end
                   STATE_DATA:begin
                           if(baud_pulse)
                               begin
                                   r_tx_cnt <= r_tx_cnt + 1'b1;
                                   o_uart_tx <= r_data_tx[0];
                                   r_parity_check <= r_parity_check + r_data_tx[0];
                                   r_data_tx <= {1'b0 ,r_data_tx[DATA_WIDTH-1:1]};
                               end
                       end
                   STATE_PARITY:begin
                           if(baud_pulse)
                               begin
                                   if(PARITY_TYPE == 1)
                                       o_uart_tx <= r_parity_check;
                                   else
                                       o_uart_tx <= r_parity_check + 1'b1;
                               end
                       end
                   STATE_END:begin
                           if(baud_pulse)
                               begin
                                   o_uart_tx <= 1'b1;
                                   baud_valid <= 1'b0;
                               end
                       end
                   default:;
               endcase
       end

endmodule
```

### Uart的RX代码实现
```verilog
module uart_rx
#(
    parameter CLK_FRE = 50,         //时钟频率，默认时钟频率为50MHz
    parameter DATA_WIDTH = 8,       //有效数据位，缺省为8位
    parameter PARITY_ON = 0,        //校验位，1为有校验位，0为无校验位，缺省为0
    parameter PARITY_TYPE = 0,      //校验类型，1为奇校验，0为偶校验，缺省为偶校验
    parameter BAUD_RATE = 9600      //波特率，缺省为9600
)
(
    input                           i_clk_sys,      //系统时钟
    input                           i_rst_n,        //全局异步复位,低电平有效
    input                           i_uart_rx,      //UART输入
    output reg[DATA_WIDTH-1 :0]     o_uart_data,    //UART接收数据
    output reg                      o_ld_parity,    //校验位检验LED，高电平位为校验正确
    output reg                      o_rx_done       //UART数据接收完成标志
    );
    
    /*
    UART输入是异步输入，最好是同步到FPGA内部的时钟域
    可以省略，但在异步电路中，保持时钟域同步是一个良好习惯
    */
    reg sync_uart_rx;
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                sync_uart_rx <= 1'b1;
            else
                sync_uart_rx <= i_uart_rx;
        end
    
    /*
    连续采样五个接收路电平来判断rx是否有信号传来
    用五个采样信号来作为判断标准可以有效排除毛刺噪声带来的误判
    */
    reg [4:0] r_flag_rcv_start;
    wire w_rcv_start;
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                r_flag_rcv_start <= 5'b11111;
            else
                r_flag_rcv_start <= {r_flag_rcv_start[3:0], sync_uart_rx};
        end
    
    
    //状态机定义
    reg [2:0] r_current_state;  //当前状态
    reg [2:0] r_next_state;     //次态
        
    localparam STATE_IDLE = 3'b000;         //空闲状态
    localparam STATE_START = 3'b001;        //开始状态
    localparam STATE_DATA = 3'b011;         //数据接收状态
    localparam STATE_PARITY = 3'b100;       //数据校验状态
    localparam STATE_END = 3'b101;          //结束状态
    
    
    localparam CYCLE = CLK_FRE * 1000000 / BAUD_RATE;   //波特计数周期
    
    reg baud_valid;                         //波特计数有效位
    reg [15:0] baud_cnt;                    //波特率计数器 
    reg baud_pulse;                         //波特率采样脉冲
    
    reg [3:0]   r_rcv_cnt;      //接收数据位计数
    
    //波特率计数器
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                baud_cnt <= 16'h0000;
            else if(!baud_valid)
                baud_cnt <= 16'h0000;
            else if(baud_cnt == CYCLE - 1)
                baud_cnt <= 16'h0000;
            else
                baud_cnt <= baud_cnt + 1'b1;
        end
        
    //波特采样脉冲
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                baud_pulse <= 1'b0;
            else if(baud_cnt == CYCLE/2-1)
                baud_pulse <= 1'b1;
            else
                baud_pulse <= 1'b0;
        end
    
    //状态机状态变化定义
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                r_current_state <= STATE_IDLE;
            else if(!baud_valid)
                r_current_state <= STATE_IDLE;
            else if(baud_valid && baud_cnt == 16'h0000)
                r_current_state <= r_next_state;
        end
    
    //状态机次态定义
    always@(*)
        begin
            case(r_current_state)
                STATE_IDLE:     r_next_state <= STATE_START;
                STATE_START:    r_next_state <= STATE_DATA;
                STATE_DATA:
                    if(r_rcv_cnt == DATA_WIDTH)
                        begin
                            if(PARITY_ON == 0)
                                r_next_state <= STATE_END;
                            else
                                r_next_state <= STATE_PARITY;       //校验位开启时进入校验状态
                        end
                    else
                        begin
                                r_next_state <= STATE_DATA;
                        end
                STATE_PARITY:   r_next_state <= STATE_END;
                STATE_END:      r_next_state <= STATE_IDLE;
                default:;
            endcase
        end
    
    
    reg[DATA_WIDTH - 1 :0] r_data_rcv;
    reg r_parity_check;
    
    //状态机输出逻辑
    always@(posedge i_clk_sys or negedge i_rst_n)
        begin
            if(!i_rst_n)
                begin
                    baud_valid <= 1'b0;
                    r_data_rcv <= 'd0;
                    r_rcv_cnt <= 4'd0;
                    r_parity_check <= 1'b0;
                    o_uart_data <= 'd0;
                    o_ld_parity <= 1'b0;
                    o_rx_done <= 1'b0;
                end
            else
                case(r_current_state)
                    STATE_IDLE:begin
                            //闲置状态下对寄存器进行复位
                            r_rcv_cnt <= 4'd0;
                            r_data_rcv <= 'd0;
                            r_parity_check <= 1'b0;
                            o_rx_done <= 1'b0;
                            //连续检测到低电平时认为UART传来数据，拉高baud_valid
                            if(r_flag_rcv_start == 5'b00000)
                                baud_valid <= 1'b1;
                        end
                    STATE_START:begin
                            if(baud_pulse && sync_uart_rx)     //波特率采样脉冲到来时再次检测是否为低电平，如果不为低电平，认为前期误检测，重新进入IDLE状态
                                baud_valid <= 1'b0;
                        end
                    STATE_DATA:begin
                            if(baud_pulse)
                                begin
                                    r_data_rcv <= {sync_uart_rx, r_data_rcv[DATA_WIDTH-1 : 1]}; //数据移位存储
                                    r_rcv_cnt <= r_rcv_cnt + 1'b1;                          //数据位计数
                                    r_parity_check <= r_parity_check + sync_uart_rx;        //校验位做加法验证高电平的奇偶
                                end
                        end
                    STATE_PARITY:begin
                            if(baud_pulse)
                                begin
                                //校验检测，正确则o_ld_parity拉高，可输出给led检测，如果闪烁则表示有错误数据发生
                                    if(r_parity_check + sync_uart_rx == PARITY_TYPE)
                                        o_ld_parity <= 1'b1;
                                    else
                                        o_ld_parity <= 1'b0;
                                end
                            else
                                        o_ld_parity <= o_ld_parity;
                        end
                    STATE_END:begin
                            if(baud_pulse)
                                begin
                                //没有校验位或者校验位正确时才输出数据，否则直接丢弃数据
                                    if(PARITY_ON == 0 || o_ld_parity)
                                        begin
                                            o_uart_data <= r_data_rcv;
                                            o_rx_done <= 1'b1;
                                        end
                                end
                            else
                                begin
                                    o_rx_done <= 1'b0;
                                end
                            
                            if(baud_cnt == 16'h0000)
                                    baud_valid <= 1'b0;
                        end
                    default:;
                endcase
        end
    
    
endmodule

```


