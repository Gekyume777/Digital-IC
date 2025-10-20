# BUS篇之AHB-Slave代码解析
> 该篇章主要解析AHB的从机代码结构与实现，以一个AHB接口的SRAM为例

## 顶层结构
AHB从机应答来自系统主主机发起的传输。从机使用从译码器输出的 HSELx 信号来决定它什么时候作应答。其它传输需要的信号，如地址与控制信息由主机产生。

下图为一个AHB从机的接口框图：
![AHB无等待传输（无反压）](https://pica.zhimg.com/v2-d012d573fba27485278bdde3b7fdea54_1440w.jpg)

以下代码是AHB-SRAM 控制器的顶层封装，桥接 AHB 总线协议和 SRAM 存储器控制逻辑。

```verilog
`timescale 1ns / 1ps

module ahb_sram #( 
    parameter                       SYNC_RESET = 1,
    parameter                       AHB_DWIDTH = 32,
    parameter                       AHB_AWIDTH = 32,
    parameter 		            SIZE_IN_BYTES = 2048,
    parameter                       ADD_WIDTH = $clog2(SIZE_IN_BYTES)   
)
(
    //----------------------------------
    // IO Declarations
    //----------------------------------
    // Inputs
    input                           HCLK,\\时钟
    input                           HRESETN,\\复位
    input                           HSEL,\\从设备选择使能
    input                           HREADYIN,\\ready-in是干什么的？？？
    input [1:0]                     HTRANS,\\AHB传输状态
    input [2:0]                     HBURST,\\AHB传输状模式
    input [2:0]                     HSIZE,\\传输大小
    input [AHB_DWIDTH-1:0]          HWDATA,\\数据
    input [AHB_AWIDTH-1:0]          HADDR,\\地址
    input                           HWRITE,\\读写控制
    // Outputs
    output [AHB_DWIDTH-1:0]         HRDATA,\\数据
    output [1:0]                    HRESP,\\异常
    output                          HREADYOUT\\ready-out
);

    //----------------------------------
    // Variable Declarations
    //----------------------------------
    wire [ADD_WIDTH-1:0]            HADDR_cal;
    wire [2:0]                      ahbsram_size;
    wire [ADD_WIDTH-1:0]            ahbsram_addr;
    wire [31:0]                     ahbsram_wdata;
    wire                            ahbsram_write;
    wire [31:0]                     sramahb_rdata;
    wire                            sramahb_ack;

    //----------------------------------
    // Start of Main Code
    //----------------------------------
    assign HADDR_cal = HADDR[ADD_WIDTH-1:0];

    // Instantiations
    ahb_sram_if #(
        .AHB_DWIDTH                 (AHB_DWIDTH),
        .AHB_AWIDTH                 (AHB_AWIDTH),
        .ADD_WIDTH                  (ADD_WIDTH), 
        .SYNC_RESET                 (SYNC_RESET)
    )       
    u_ahb_sram_if (        
        .HCLK                       (HCLK),
        .HRESETN                    (HRESETN),
        .HSEL                       (HSEL),
        .HTRANS                     (HTRANS),
        .HBURST                     (HBURST),
        .HWRITE                     (HWRITE),
        .HWDATA                     (HWDATA),
        .HSIZE                      (HSIZE),
        .HADDR                      (HADDR_cal),
        .HREADYIN                   (HREADYIN),
        // From SRAM Control signals
        .sramahb_ack                (sramahb_ack),
        .sramahb_rdata              (sramahb_rdata),
        // Outputs      
        .HREADYOUT                  (HREADYOUT),
        .HRESP                      (HRESP),
        // To SRAM Control signals
        .ahbsram_req                (ahbsram_req),
        .ahbsram_write              (ahbsram_write),
        .ahbsram_wdata              (ahbsram_wdata),
        .ahbsram_size               (ahbsram_size),
        .ahbsram_addr               (ahbsram_addr),
        .HRDATA                     (HRDATA)
    );

    sram_ctrl_if #(
        .ADD_WIDTH                  (ADD_WIDTH),
        .SYNC_RESET                 (SYNC_RESET)
    )       
    u_sram_ctrl_if (     
        .HCLK                       (HCLK),
        .HRESETN                    (HRESETN),
        // From AHB Interface signals
        .ahbsram_req                (ahbsram_req),
        .ahbsram_write              (ahbsram_write),
        .ahbsram_wdata              (ahbsram_wdata),
        .ahbsram_size               (ahbsram_size),
        .ahbsram_addr               (ahbsram_addr),
        // Outputs
        // To AHB Interface signals
        .sramahb_ack                (sramahb_ack),
        .sramahb_rdata              (sramahb_rdata)
    );

endmodule
```
### AHB 接口模块：ahb_sram_if​​
​功能​​：实现 AHB 协议解析与握手控制
- 解析 AHB 传输类型（HTRANS）、突发类型（HBURST）、传输尺寸（HSIZE）
- 生成读写请求信号，管理 AHB 应答（HREADYOUT, HRESP）
- 桥接 SRAM 控制接口和 AHB 数据通路

### SRAM 控制模块：sram_ctrl_if​​
​​功能​​：执行 SRAM 物理访问操作
- 接收读写请求、地址、数据、尺寸
- 生成 SRAM 的读写时序
- 返回读数据和操作应答

## AHB-SRAM接口模块
下面的代码时AHBB-SRAM的借口模块，用于将SRAM和AHB总线连接上来，使其成为AHB总线结构里的一个从机，其实现复杂度要比APB复杂很多。
```verilog
`timescale 1ns / 1ps

module ahb_sram_if #( 
    parameter                       AHB_DWIDTH = 32,
    parameter                       AHB_AWIDTH = 32,
    parameter                       ADD_WIDTH = 11,
    parameter                       SYNC_RESET = 0
)
(
    //----------------------------------
    // IO Declarations
    //----------------------------------
    // Inputs
    input                           HCLK,
    input                           HRESETN,
    input                           HSEL,
    input                           HREADYIN,
    input [1:0]                     HTRANS,
    input [2:0]                     HBURST,
    input [2:0]                     HSIZE,
    input [ADD_WIDTH-1:0]           HADDR,
    input [AHB_DWIDTH-1:0]          HWDATA,
    input                           HWRITE,
    input                           sramahb_ack,
    input [AHB_DWIDTH-1:0]          sramahb_rdata,
    // Outputs
    output                          HREADYOUT,
    output [1:0]                    HRESP,
    output reg [AHB_DWIDTH-1:0]     HRDATA,
    
    output                          ahbsram_req,
    output                          ahbsram_write,
    output [AHB_AWIDTH-1:0]         ahbsram_wdata,
    
    output [2:0]                    ahbsram_size,
    output [ADD_WIDTH-1:0]          ahbsram_addr
);

    //----------------------------------
    // Local Parameter Declarations
    //----------------------------------
    // State Machine parameters
    localparam                      IDLE = 2'b00;
    localparam                      AHB_WR = 2'b01;
    localparam                      AHB_RD = 2'b10;

    parameter                       RESP_OKAY = 2'b00;
    parameter                       RESP_ERROR = 2'b01;

    // AHB HTRANS definition
    parameter                       TRN_IDLE = 2'b00;
    parameter                       TRN_BUSY = 2'b01;
    parameter                       TRN_SEQ = 2'b11;
    parameter                       TRN_NONSEQ = 2'b10;

    parameter                       SINGLE = 3'b000;
    parameter                       INCR = 3'b001;
    parameter                       WRAP4 = 3'b010;
    parameter                       INCR4 = 3'b011;
    parameter                       WRAP8 = 3'b100;
    parameter                       INCR8 = 3'b101;
    parameter                       WRAP16 = 3'b110;
    parameter                       INCR16 = 3'b111;

    //----------------------------------
    // Variable Declarations
    //----------------------------------
    reg [1:0]                       HTRANS_d;
    reg [2:0]                       HBURST_d;
    reg [2:0]                       HSIZE_d;
    reg [ADD_WIDTH-1:0]             HADDR_d;
    reg [AHB_DWIDTH-1:0]            HWDATA_d;
    reg                             HWRITE_d;
    reg                             HSEL_d;
    reg                             HREADYIN_d;
    reg [1:0]                       ahbcurr_state;
    reg [1:0]                       ahbnext_state;

    reg                             latchahbcmd;
    reg                             ahbsram_req_int;
    reg                             ahbsram_req_d1;   
    reg [AHB_DWIDTH-1:0]            HWDATA_cal;

    reg [4:0]                       burst_count;
    reg [4:0]                       burst_count_reg;
    reg [4:0]                       count;

    wire                            aresetn;
    wire                            sresetn;

    //----------------------------------
    // Start of Main Code
    //----------------------------------
    assign aresetn = (SYNC_RESET==1) ? 1'b1 : HRESETN;
    assign sresetn = (SYNC_RESET==1) ? HRESETN : 1'b1;

    // Generation of valid AHB Command which triggers the AHB Slave State Machine
    assign validahbcmd = HREADYIN & HSEL & (HTRANS == TRN_NONSEQ);

    // Generation of HRESP
    assign HRESP = RESP_OKAY;

    always @(*) 
    begin
        HWDATA_cal = HWDATA;
    end
    
    // Latch all the AHB signals
    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            HADDR_d    <= {20{1'b0}};
            HWDATA_d   <= {32{1'b0}};
            HTRANS_d   <= 2'b00;
            HSIZE_d    <= 2'b00;
            HBURST_d   <= 3'b000;
            HWRITE_d   <= 1'b0;
            HSEL_d     <= 1'b0;
            HREADYIN_d <= 1'b0;
        end
        else if (HREADYIN == 1'b1 & HSEL == 1'b1 & HREADYOUT == 1'b1) begin
            HADDR_d    <= HADDR;
            HTRANS_d   <= HTRANS;
            HSIZE_d    <= HSIZE;
            HBURST_d   <= HBURST;
            HWRITE_d   <= HWRITE;
            HWDATA_d   <= HWDATA_cal;         
            HSEL_d     <= HSEL;
            HREADYIN_d <= HREADYIN;
        end
    end
    
    // Current State generation
    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            ahbcurr_state <= IDLE;
        end
        else begin
            ahbcurr_state <= ahbnext_state;
        end
    end
    
    // Next State and output decoder logic
    always @(*) 
    begin
        latchahbcmd = 1'b0;
        ahbsram_req_int = 1'b0;
        ahbnext_state = ahbcurr_state;
        
        case (ahbcurr_state)
            IDLE : begin
                if (HREADYIN == 1'b1 && HSEL == 1'b1 && ((HTRANS == TRN_NONSEQ) || HTRANS == TRN_SEQ)) begin
                    latchahbcmd = 1'b1;
                    if (HWRITE == 1'b1) begin
                        ahbnext_state = AHB_WR;           
                    end 
                    else begin
                        ahbnext_state = AHB_RD;           
                    end
                end 
                else begin
                    ahbnext_state = IDLE;           
                end
            end

            AHB_WR : begin
                latchahbcmd = 1'b0;
                ahbsram_req_int = 1'b1;
                
                if (sramahb_ack == 1'b1) begin
                    if (count == burst_count_reg) begin
                        ahbnext_state = IDLE;
                    end 
                    else begin
                        ahbsram_req_int = 1'b0;
                    end
                end

            end
            
            AHB_RD : begin
                latchahbcmd = 1'b0;
                ahbsram_req_int = 1'b1;
                if (sramahb_ack == 1'b1) begin
                    ahbnext_state = IDLE;
                end
            end

            default : begin
                ahbnext_state = IDLE;
            end
        endcase  
    end

    // LOGIC FOR BURST COUNT
    always @(*) //burst reg确定
    begin
        burst_count = burst_count_reg;
        if (HSEL == 1'b1  && HTRANS == TRN_NONSEQ && HREADYIN == 1'b1 && HREADYOUT == 1'b1) begin
            case (HBURST)
                SINGLE : 
                    burst_count = 5'b00001;
                WRAP4,INCR4 : 
                    burst_count = 5'b00100;
                WRAP8,INCR8 : 
                    burst_count = 5'b01000;
                WRAP16,INCR16 : 
                    burst_count = 5'b10000;
                default : 
                    burst_count = 4'b0001;
            endcase
        end
    end

    always @(posedge HCLK or negedge aresetn) //burst reg 赋值
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            burst_count_reg <= 'h0;
        end 
        else begin
            burst_count_reg <= burst_count;
        end
    end

    always @(posedge HCLK or negedge aresetn) //burst reg 计数
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            count <= 5'h0;
        end 
        else begin
            if (count == burst_count_reg) begin
                count <= 5'h0;
            end 
            else if (ahbsram_req == 1'b1) begin
                count <= count + 1'b1;
            end 
            else begin
                count <= count;
            end
        end
    end

    assign HREADYOUT = !ahbsram_req_int;
    
    // Generation of signals required for SRAM
    assign ahbsram_write = ahbsram_req ? HWRITE_d : 1'b0;   
    assign ahbsram_wdata = HWDATA;     
    assign ahbsram_addr = ahbsram_req ? HADDR_d : HADDR_d;     
    assign ahbsram_size = ahbsram_req ? HSIZE_d : HSIZE_d;  
 //意义不明的赋值逻辑？？？

    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            ahbsram_req_d1 <= 1'b0;
        end
        else begin
            ahbsram_req_d1 <= ahbsram_req_int;
        end
    end

    // Generate the request to the SRAM contol logic when there is AHB read or write request
    assign ahbsram_req = ahbsram_req_int & !ahbsram_req_d1; 

    // HRDATA generation   
    always @(*) 
    begin
        if (HREADYOUT && HREADYIN) begin
            HRDATA = sramahb_rdata;
        end  
        else begin
            HRDATA = sramahb_rdata;
        end
    end

endmodule
```

## SRAM控制模块
这个模块相对简单一点，核心逻辑是状态机、传输大小和控制信号生成。
```verilog
`timescale 1ns / 1ps

module sram_ctrl_if #( 
    parameter                       AHB_DWIDTH = 32,
    parameter                       ADD_WIDTH = 11,
    parameter                       SYNC_RESET = 0
)
(
    //----------------------------------
    // IO Declarations
    //----------------------------------
    // Inputs
    input                           HCLK,
    input                           HRESETN,

    input                           ahbsram_req,
    input                           ahbsram_write,
    input [2:0]                     ahbsram_size,
    input [ADD_WIDTH-1:0]           ahbsram_addr,
    input [AHB_DWIDTH-1:0]          ahbsram_wdata,
    
    // Outputs
    output                          sramahb_ack,
    output reg [AHB_DWIDTH-1: 0]    sramahb_rdata
);

    //----------------------------------
    // Local Parameter Declarations
    //----------------------------------
    // State Machine parameters
    localparam                      S_IDLE = 2'b00;
    localparam                      S_WR = 2'b01;
    localparam                      S_RD = 2'b10;

    //----------------------------------
    // Variable Declarations
    //----------------------------------
    reg [3:0]                       sram_wen_mem;
    reg [1:0]                       sramcurr_state;
    reg [1:0]                       sramnext_state;
    reg                             sram_wen;
    reg                             sram_ren;
    reg                             sramahb_ack_int;
    reg                             sram_ren_d;
    reg                             sram_done;   
    wire [AHB_DWIDTH-1:0]           ram_rdata;

    wire                            aresetn;
    wire                            sresetn; 

    //----------------------------------
    // Start of Main Code
    //----------------------------------
    assign aresetn = (SYNC_RESET == 1) ? 1'b1 : HRESETN;
    assign sresetn = (SYNC_RESET == 1) ? HRESETN : 1'b1;

    // Current State generation
    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            sramcurr_state <= S_IDLE;
        end
        else begin
            sramcurr_state <= sramnext_state;
        end
    end
    
    // Next State and output decoder logic
    always @(*) 
    begin
        sramahb_ack_int = 1'b0;
        sram_wen = 1'b0;
        sram_ren = 1'b0;
        sramnext_state = sramcurr_state;
        case (sramcurr_state)
            S_IDLE : begin
                if (ahbsram_req == 1'b1) begin
                    if (ahbsram_write == 1'b1) begin
                        sramnext_state = S_WR;           
                        sram_wen = 1'b1;
                    end
                    else begin
                        sram_ren = 1'b1;
                        sramnext_state = S_RD;           
                    end
                end
            end

            S_WR : begin
                if (sram_done == 1'b1) begin
                    sramnext_state = S_IDLE;
                    sramahb_ack_int = 1'b1;
                end
            end
            
            S_RD : begin
                if (sram_done == 1'b1) begin
                    sramnext_state = S_IDLE;
                    sramahb_ack_int = 1'b1;
                end
            end

            default : begin
                sramnext_state = S_IDLE;
            end
        endcase     
    end
    //根据传输大小生成适当的字节使能信号
    always @(*) 
    begin
        sram_wen_mem = 4'b0000;
        if (ahbsram_size == 3'b010) begin
            sram_wen_mem = {4{sram_wen}};\\字传输
        end
        else if (ahbsram_size == 3'b001) begin\\半字传输
            case (ahbsram_addr[1])
                1'b0 : begin
                    sram_wen_mem[0] = sram_wen;
                    sram_wen_mem[1] = sram_wen;
                    sram_wen_mem[2] = 1'b0;
                    sram_wen_mem[3] = 1'b0;
                end
                1'b1 : begin
                    sram_wen_mem[0] = 1'b0;
                    sram_wen_mem[1] = 1'b0;
                    sram_wen_mem[2] = sram_wen;
                    sram_wen_mem[3] = sram_wen;
                end
            endcase      
        end     
        else if (ahbsram_size == 3'b000) begin\\字节传输
            case (ahbsram_addr[1:0])
                2'b00 : begin
                    sram_wen_mem[0] = sram_wen;
                    sram_wen_mem[1] = 1'b0;
                    sram_wen_mem[2] = 1'b0;
                    sram_wen_mem[3] = 1'b0;
                end
                2'b01 : begin
                    sram_wen_mem[0] = 1'b0;
                    sram_wen_mem[1] = sram_wen;
                    sram_wen_mem[2] = 1'b0;
                    sram_wen_mem[3] = 1'b0;
                end
                2'b10 : begin
                    sram_wen_mem[0] = 1'b0;
                    sram_wen_mem[1] = 1'b0;
                    sram_wen_mem[2] = sram_wen;
                    sram_wen_mem[3] = 1'b0;
                end
                2'b11 : begin
                    sram_wen_mem[0] = 1'b0;
                    sram_wen_mem[1] = 1'b0;
                    sram_wen_mem[2] = 1'b0;
                    sram_wen_mem[3] = sram_wen;
                end
            endcase       
        end
        else begin
            sram_wen_mem = {4{sram_wen}};
        end             
    end

// SRAM Instantiations
    sram_model #(
        .SYNC_RESET                 (SYNC_RESET),
        .ADDR_WIDTH                 (ADD_WIDTH)
    )
    u_sram_model (
        .writedata                  (ahbsram_wdata),
        .readdata                   (ram_rdata[31:0]),
        .wren                       (sram_wen_mem),
        .rden                       (sram_ren),
        .writeaddr                  (ahbsram_addr[ADD_WIDTH-1:2]),
        .readaddr                   (ahbsram_addr[ADD_WIDTH-1:2]),
        .clk                        (HCLK),
        .resetn                     (HRESETN)
    );
//读数据寄存:在sram_ren有效的下一个时钟周期（通过sram_ren_d延迟一拍），采样SRAM的读数据，并寄存到sramahb_rdata
    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            sramahb_rdata <= 32'h0;
        end
        else if (sram_ren_d == 1'b1) begin
            sramahb_rdata <= ram_rdata;
        end
        else begin
            sramahb_rdata <= sramahb_rdata;
        end
    end

    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            sram_ren_d <= 32'h0;
        end
        else begin
            sram_ren_d <= sram_ren;
        end
    end
    //操作完成标志（sram_done）
    // Generate the SRAM done when the SRAM wren/rden is done
    always @(posedge HCLK or negedge aresetn) 
    begin
        if ((aresetn == 1'b0) || (sresetn == 1'b0)) begin
            sram_done <= 1'b0;
        end
        else if (sram_wen || sram_ren) begin
            sram_done <= 1'b1;
        end
        else begin
            sram_done <= 1'b0;
        end
    end

    // Generate the SRAM ack 
    assign sramahb_ack = sramahb_ack_int;

endmodule
```

## SRAM模型
采用一个支持字、半字、字节传输的全双工SRAM模型。
```verilog
`timescale 1ns / 1ps

module sram_model #(
    parameter                   SYNC_RESET = 0,
    parameter                   ADDR_WIDTH = 16
)
(
    //----------------------------------
    // IO Declarations
    //----------------------------------
    input [31:0]                writedata,
    output [31:0]               readdata,
    input [3:0]                 wren,
    input                       rden,
    input [ADDR_WIDTH-1:2]      writeaddr,
    input [ADDR_WIDTH-1:2]      readaddr,
    input                       clk,
    input                       resetn
);

    //----------------------------------
    //--Local Parameter Declarations
    //----------------------------------
    localparam                  AWT = ((1<<(ADDR_WIDTH-2))-1);

    //----------------------------------
    // Variable Declarations
    //----------------------------------
    reg [7:0]                   bram0[AWT:0];
    reg [7:0]                   bram1[AWT:0];
    reg [7:0]                   bram2[AWT:0];
    reg [7:0]                   bram3[AWT:0];

    reg [ADDR_WIDTH-3:0]        addr_q1;
    reg                         rden_r = 1'b0;
    wire [31:0]                 readdata_i;

    wire                        aresetn;
    wire                        sresetn;

    //----------------------------------
    // Start of Main Code
    //----------------------------------
    assign aresetn = (SYNC_RESET == 1) ? 1'b1 : resetn;
    assign sresetn = (SYNC_RESET == 1) ? resetn : 1'b1;

    always @(posedge clk)
    begin
        rden_r <= rden;
    end

    // Infer Block RAM 
    always @(posedge clk)
    begin
        if (wren[0])
            bram0[writeaddr] <= writedata[7:0];
        if (wren[1])
            bram1[writeaddr] <= writedata[15:8];
        if (wren[2])
            bram2[writeaddr] <= writedata[23:16];
        if (wren[3])
            bram3[writeaddr] <= writedata[31:24];
    end

    always @(posedge clk)
    begin
        addr_q1 <= readaddr[ADDR_WIDTH-1:2];
    end 

    assign readdata_i = {bram3[addr_q1],bram2[addr_q1],bram1[addr_q1],bram0[addr_q1]};

    assign readdata = rden_r ? readdata_i : {32{1'b0}};

endmodule
```