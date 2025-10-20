# BUS篇之AXI-lite代码解析
> 本文主要关注于AXI-lite Slave设计，从机本身是带AXI-lite接口的配置寄存器，本文将采用分层解析的方式展示设计思路。

## 设计思路
在设计开始之前，我们需要弄清楚以下几个问题：

#### 1. 什么时候发生写数据操作？
写数据发生的条件为**写数据和写地址同时有效。** 翻译成信号就是：**AXI_AWVALID、AXI_AWREADY、AXI_WVALID、AXI_WREADY**同时有效时，对数据进行写入。

在此之上，我们还需考虑一个问题，就是完成数据写入后的写响应阶段，在写响应传输的过程中，应该忽略总线上的数据，故引入一个arwen信号来指示当前时刻是否允许地址数据的写入，当BVALID与BREADY信号为高时，arwen有效；所以我们对写入条件进行修正，当AXI_AWVALID、AXI_AWREADY、AXI_WVALID、AXI_WREADY、arwen信号同时有效时，完成数据写入；

#### 2. 什么时候发生数据读操作？
数据读操作发生在读地址写入之后，从机将对应寄存器的数据放到读数据通道上；上述条件翻译后，就是当**AXI_ARREADY、AXI_ARVALID**有效时发生传输；

#### 3. 如何根据AXI_WSTRB信号完成数据的写入？
AXI_WSTRB指示写入数据的位宽，我们的数据写入也可不通过AXI_WSTRB指示，但为了接口设计的灵活性，我们通常会根据该信号对寄存器进行写入；我们只需查询对应位是否为1，将对应的位数写入寄存器即可；其对应关系如下：
![AXI_WSTRB指示](https://i-blog.csdnimg.cn/blog_migrate/0ef3484403097fefb7aea1a3985da5a2.png)
我们只需查询对应位是否为1，将对应的位数写入寄存器即可；我们只需查询对应位是否为1，将对应的位数写入寄存器即可；

## RTL设计
### 顶层架构
```verilog
module axi_lite_logic_top#(
    parameter integer     C_AXI_SLV_REG_NUM = 8,
    parameter integer     C_AXI_DATA_WIDTH = 32,
    parameter integer     C_AXI_ADDR_WIDTH = $clog2(C_AXI_SLV_REG_NUM*4)+1
    ) (
    //system signals definition
    input  wire                                     S_AXI_ACLK,
    input  wire                                 S_AXI_ARESENTN,  
    //write address signals definition      
    input  wire [C_AXI_ADDR_WIDTH - 1:0]         S_AXI_AWADDR,
    input  wire                                 S_AXI_AWVALID,
    output wire                                 S_AXI_AWREADY,
    //write data signals definition
    input  wire [C_AXI_DATA_WIDTH - 1:0]            S_AXI_WDATA,
    input  wire                                    S_AXI_WVALID,
    output wire                                    S_AXI_WREADY,   
    input  wire [(C_AXI_DATA_WIDTH/8) - 1:0]     S_AXI_WSTRB,
    //write response signals definition
    output wire [1:0]                            S_AXI_BRESP,
    output wire                                 S_AXI_BVALID,
    input  wire                                 S_AXI_BREADY,
    //read address signals definition
    input  wire [C_AXI_ADDR_WIDTH - 1:0]         S_AXI_ARADDR,
    input  wire                                S_AXI_ARVALID,
    output wire                                S_AXI_ARREADY,
    //read data signals definition
    output wire [C_AXI_DATA_WIDTH - 1:0]            S_AXI_RDATA,
    output wire                                    S_AXI_RVALID,
    input  wire                                 S_AXI_RREADY,
    //read response signals definition
    output wire                                  S_AXI_RRESP,
    //protect signals definition
    input  wire                                 S_AXI_ARPROT
);

    axi_lite_logic#(

    //axi-lite parameter definition start here
    //data width / address width
    .C_AXI_SLV_REG_NUM (C_AXI_SLV_REG_NUM),
    .C_AXI_DATA_WIDTH(C_AXI_DATA_WIDTH),
    .C_AXI_ADDR_WIDTH(C_AXI_ADDR_WIDTH)
    )axi_lite_logic_inist0
(
    //system signals definition
    .s_axi_aclk(S_AXI_ACLK),
    .s_axi_aresentn(S_AXI_ARESENTN),  
    //write address signals definition      
    .s_axi_awaddr(S_AXI_AWADDR),
    .s_axi_awvalid(S_AXI_AWVALID),
    .s_axi_awready(S_AXI_AWREADY),
    //write data signals definition
    .s_axi_wdata(S_AXI_WDATA),
    .s_axi_wvalid(S_AXI_WVALID),
    .s_axi_wready(S_AXI_WREADY),   
    .s_axi_wstrb(S_AXI_WSTRB),
    //write response signals definition
    .s_axi_bresp(S_AXI_BRESP),
    .s_axi_bvalid(S_AXI_BVALID),
    .s_axi_bready(S_AXI_BREADY),
    //read address signals definition
    .s_axi_araddr(S_AXI_ARADDR),
    .s_axi_arvalid(S_AXI_ARVALID),
    .s_axi_arready(S_AXI_ARREADY),
    //read data signals definition
    .s_axi_rdata(S_AXI_RDATA),
    .s_axi_rvalid(S_AXI_RVALID),
    .s_axi_rready(S_AXI_RREADY),
    //read response signals definition
    .s_axi_rresp(S_AXI_RRESP),
    //protect signals definition
    .s_axi_arprot(S_AXI_ARPROT)
);
endmodule
```
### 逻辑部分
```verilog
//AXI Slave interface
module axi_lite_logic#(

    //axi-lite parameter definition start here
    //data width / address width
    parameter integer     C_AXI_SLV_REG_NUM = 8,
    parameter integer     C_AXI_DATA_WIDTH = 32,
    parameter integer     C_AXI_ADDR_WIDTH = $clog2(C_AXI_SLV_REG_NUM*4)+1
    )
(
    //system signals definition
    input  wire                                     s_axi_aclk,
    input  wire                                 s_axi_aresentn,  
    //write address signals definition      
    input  wire [C_AXI_ADDR_WIDTH - 1:0]         s_axi_awaddr,
    input  wire                                 s_axi_awvalid,
    output wire                                 s_axi_awready,
    //write data signals definition
    input  wire [C_AXI_DATA_WIDTH - 1:0]            s_axi_wdata,
    input  wire                                    s_axi_wvalid,
    output wire                                    s_axi_wready,   
    input  wire [(C_AXI_DATA_WIDTH/8) - 1:0]     s_axi_wstrb,
    //write response signals definition
    output wire [1:0]                            s_axi_bresp,
    output wire                                 s_axi_bvalid,
    input  wire                                 s_axi_bready,
    //read address signals definition
    input  wire [C_AXI_ADDR_WIDTH - 1:0]          s_axi_araddr,
    input  wire                                 s_axi_arvalid,
    output wire                                 s_axi_arready,
    //read data signals definition
    output wire [C_AXI_DATA_WIDTH - 1:0]            s_axi_rdata,
    output wire                                    s_axi_rvalid,
    input  wire                                 s_axi_rready,
    //read response signals definition
    output wire                                  s_axi_rresp,
    //protect signals definition
    input  wire                                 s_axi_arprot
);

    localparam integer     ADDR_SHIFT = C_AXI_DATA_WIDTH/16;


    reg [C_AXI_ADDR_WIDTH - 1:0]    axi_awaddr;
    reg                            axi_awready;
    reg                                axi_wready;
    reg [1:0]                        axi_bresp;
    reg                             axi_bvalid;
    reg                                  aw_en;
    reg [C_AXI_ADDR_WIDTH - 1:0]    axi_araddr;
    reg                            axi_arready;
    reg                             axi_rvalid;
    reg [C_AXI_DATA_WIDTH - 1:0]     axi_rdata;
    reg [C_AXI_DATA_WIDTH - 1:0]  reg_data_out;


    wire                        register_wr_en;

    //register definition
    reg [(C_AXI_DATA_WIDTH - 1) : 0]  slv_reg[0:(C_AXI_SLV_REG_NUM-1)];

    //inner logic definition
    assign register_wr_en = axi_wready & s_axi_wvalid & axi_awready & s_axi_awvalid; 

    //inner signal connect
    assign s_axi_awready = axi_awready;
    assign s_axi_wready = axi_wready;
    assign s_axi_bresp = axi_bresp;
    assign s_axi_bvalid = axi_bvalid;
    assign s_axi_arready = axi_arready;
    assign s_axi_rdata = axi_rdata;
    assign s_axi_rvalid = axi_rvalid;
    assign s_axi_rresp = 2'b00;

    //---------------------------write address input logic--------------------------------//
    //transmit finish whe s_axi_awvalid=1 axi_awready = 1 s_axi_wvalid = 1
    always @(posedge s_axi_aclk) begin : address_input_proc_
        if(~s_axi_aresentn) begin
            axi_awaddr <= 'b0;
            axi_awready <= 1'b0;
            aw_en <= 1'b1;
        end 
        else begin
            if(aw_en && s_axi_awvalid && (~axi_awready) && (s_axi_wvalid))
            begin
                aw_en <= 1'b0;
                 axi_awaddr <= s_axi_awaddr;
                axi_awready <= 1'b1;    
            end
            else if(axi_bvalid && s_axi_bready)
            begin
                aw_en <= 1'b1;
            end
            else
            begin
                axi_awready <= 1'b0;
            end
        end
    end
    //-------------------------write data logic------------------------------------//
    always @(posedge s_axi_aclk) begin : write_data_signal_proc_
        if(~s_axi_aresentn) begin
            axi_wready <= 1'b0;
        end 
        else begin
            if(aw_en && s_axi_awvalid && s_axi_wvalid && ~axi_wready)
            begin
                axi_wready <= 1'b1;
            end
            else
            begin
                axi_wready <= 1'b0;
            end
        end
    end
    //------------------------write back response logic--------------------------//
    always @(posedge s_axi_aclk) begin : wr_back_logic_proc_
        if(~s_axi_aresentn) begin
            axi_bresp <= 'b0;
            axi_bvalid <= 1'b0;
        end 
        else begin
            if(s_axi_awvalid & axi_awready & s_axi_wvalid & axi_wready & (~axi_bvalid))
            begin
                axi_bresp <= 'b0;
                axi_bvalid <= 1'b1;
            end
            else
            begin
                axi_bresp <= 'b0;
                axi_bvalid <= 1'b0;
            end
        end
    end
    //-----------------------read address logic---------------------------------//
    always @(posedge s_axi_aclk) begin : read_address_proc_
        if(~s_axi_aresentn) begin
            axi_araddr <= 'b0;
            axi_arready <= 1'b0;
        end else begin
            if(~axi_arready & s_axi_arvalid)begin
                axi_araddr <= s_axi_araddr;
                axi_arready <= 1'b1;
            end
            else
            begin
                axi_arready <= 1'b0;
            end
        end
    end
    //------------------------read data logic--------------------------------//
    always @(posedge s_axi_aclk) begin : read_data_proc_
        if(~s_axi_aresentn) begin
            axi_rdata <= 'b0;
            axi_rvalid <= 1'b0;
        end else begin
            if(axi_arready & s_axi_arvalid & ~axi_rvalid)
            begin
                axi_rvalid <= 1'b1;
                axi_rdata <= reg_data_out;
            end
            else
            begin
                axi_rvalid <= 1'b0;
            end
        end
    end

    //------------------------write register logic-------------------------------//
    integer byte_index;
    integer reg_index;
    always @(posedge s_axi_aclk) begin : register_write_proc_
        if(~s_axi_aresentn) begin
            for(reg_index = 0;reg_index<C_AXI_SLV_REG_NUM;reg_index=reg_index+1)
            begin
                slv_reg[reg_index] <= 'b0;
            end
        end 
        else begin
            if(register_wr_en)
            begin
                for(reg_index = 0;reg_index<C_AXI_SLV_REG_NUM;reg_index=reg_index+1)
                begin
                    if(reg_index == (axi_awaddr >> ADDR_SHIFT))
                    begin
                        for(byte_index = 0;byte_index <= (C_AXI_DATA_WIDTH/8)-1;byte_index = byte_index + 1)
                            begin
                                if(s_axi_wstrb[byte_index] == 1'b1)
                                begin
                                    slv_reg[reg_index][(byte_index*8)+:8] <= s_axi_wdata[(byte_index*8)+:8];
                                end
                            end
                    end
                end
            end
        end
    end

    //------------------------read register logic-------------------------------//
    always @(*) begin : register_read_proc_
        if(~s_axi_aresentn) begin
            reg_data_out <= 'b0;
        end 
        else begin
            case(axi_araddr >> ADDR_SHIFT)
                'd0: reg_data_out <= slv_reg[0];
                'd1: reg_data_out <= slv_reg[1];
                'd2: reg_data_out <= slv_reg[2];
                'd3: reg_data_out <= slv_reg[3];
                'd4: reg_data_out <= slv_reg[4];
                'd5: reg_data_out <= slv_reg[5];
                'd6: reg_data_out <= slv_reg[6];
                'd7: reg_data_out <= slv_reg[7];
            endcase
        end
    end
endmodule

```

### 分步理解
#### 1. 写地址逻辑
```verilog
//---------------------------write address input logic--------------------------------//
    //transmit finish whe s_axi_awvalid=1 axi_awready = 1 s_axi_wvalid = 1
    always @(posedge s_axi_aclk) begin : address_input_proc_
        if(~s_axi_aresentn) begin
            axi_awaddr <= 'b0;
            axi_awready <= 1'b0;
            aw_en <= 1'b1;
        end 
        else begin
            if(aw_en && s_axi_awvalid && (~axi_awready) && (s_axi_wvalid))
            begin
                aw_en <= 1'b0;
                 axi_awaddr <= s_axi_awaddr;
                axi_awready <= 1'b1;    
            end
            else if(axi_bvalid && s_axi_bready)
            begin
                aw_en <= 1'b1;
            end
            else
            begin
                axi_awready <= 1'b0;
            end
        end
    end
```
写地址需要实现的逻辑是：地址准备好后回应ready=1，反之ready=0，其中地址准备好的条件是 **(aw_en && s_axi_awvalid && (~axi_awready) && (s_axi_wvalid))**。 这意味着本来ready是低且不在写回复周期的情况下，地址和数据均vail。
而aw_en在 **(axi_bvalid && s_axi_bready)** 条件下拉高，表示数据完成写入。

#### 2. 写数据ready逻辑
```verilog
//-------------------------write data logic------------------------------------//
    always @(posedge s_axi_aclk) begin : write_data_signal_proc_
        if(~s_axi_aresentn) begin
            axi_wready <= 1'b0;
        end 
        else begin
            if(aw_en && s_axi_awvalid && s_axi_wvalid && ~axi_wready)
            begin
                axi_wready <= 1'b1;
            end
            else
            begin
                axi_wready <= 1'b0;
            end
        end
    end
```
与写地址类似，但是aw_en逻辑不在这

#### 3. 写响应逻辑
```verilog
//------------------------write back response logic--------------------------//
    always @(posedge s_axi_aclk) begin : wr_back_logic_proc_
        if(~s_axi_aresentn) begin
            axi_bresp <= 'b0;
            axi_bvalid <= 1'b0;
        end 
        else begin
            if(s_axi_awvalid & axi_awready & s_axi_wvalid & axi_wready & (~axi_bvalid))
            begin
                axi_bresp <= 'b0;
                axi_bvalid <= 1'b1;
            end
            else
            begin
                axi_bresp <= 'b0;
                axi_bvalid <= 1'b0;
            end
        end
    end
```
写响应发生在一次数据写入后，而当一次数据传输完成时，s_axi_awvalid、axi_awready、s_axi_wvalid和axi_wready均为高（握手协议在ready和valid信号为高时立即完成传输），此时将axi_bvalid信号拉高一个时钟周期；
有点奇怪，bresp一直是低的

#### 4. 寄存器写入逻辑
```verilog
integer byte_index;
    integer reg_index;
    always @(posedge s_axi_aclk) begin : register_write_proc_
        if(~s_axi_aresentn) begin
            for(reg_index = 0;reg_index<C_AXI_SLV_REG_NUM;reg_index=reg_index+1)
            begin
                slv_reg[reg_index] <= 'b0;
            end
        end 
        else begin
            if(register_wr_en)
            begin
                for(reg_index = 0;reg_index<C_AXI_SLV_REG_NUM;reg_index=reg_index+1)
                begin
                    if(reg_index == (axi_awaddr >> ADDR_SHIFT))
                    begin
                        for(byte_index = 0;byte_index <= (C_AXI_DATA_WIDTH/8)-1;byte_index = byte_index + 1)
                            begin
                                if(s_axi_wstrb[byte_index] == 1'b1)
                                begin
                                    slv_reg[reg_index][(byte_index*8)+:8] <= s_axi_wdata[(byte_index*8)+:8];
                                end
                            end
                    end
                end
            end
        end
    end
/*
其中，ADDR_SHIFT的定义为：
localparam integer     ADDR_SHIFT = C_AXI_DATA_WIDTH/16;
其为地址转换为ID号所需要右移的位数；用数据位宽除以16即可；
如地址为0x08 右移两位为 0x02，为ID=2的寄存器；
第13行起，首先通过一个for循环找到需要赋值的寄存器；
然后再通过一个for循环，根据第一节中AXI_WSTRB指示的数据来对寄存器对应位数进行赋值，赋值逻辑为：

for(byte_index = 0;byte_index <= (C_AXI_DATA_WIDTH/8)-1;byte_index = byte_index + 1)
begin
     if(s_axi_wstrb[byte_index] == 1'b1)
        begin
            slv_reg[reg_index][(byte_index*8)+:8] <= s_axi_wdata[(byte_index*8)+:8];
         end
end

其中AXI_WSTRB的第0位对应是否对寄存器的低0-7位赋值；
AXI_WSTRB的第1位对应是否对寄存器的低8-15位赋值；
AXI_WSTRB的第2位对应是否对寄存器的低16-23位赋值；
AXI_WSTRB的第2位对应是否对寄存器的低23-31位赋值；
*/
```

#### 5.读地址逻辑
```verilog
//-----------------------read address logic---------------------------------//
    always @(posedge s_axi_aclk) begin : read_address_proc_
        if(~s_axi_aresentn) begin
            axi_araddr <= 'b0;
            axi_arready <= 1'b0;
        end else begin
            if(~axi_arready & s_axi_arvalid)begin
                axi_araddr <= s_axi_araddr;
                axi_arready <= 1'b1;
            end
            else
            begin
                axi_arready <= 1'b0;
            end
        end
    end
```
比写更简单，不需要判断数据是否有效

#### 6.读数据逻辑
```verilog
//------------------------read data logic--------------------------------//
    always @(posedge s_axi_aclk) begin : read_data_proc_
        if(~s_axi_aresentn) begin
            axi_rdata <= 'b0;
            axi_rvalid <= 1'b0;
        end else begin
            if(axi_arready & s_axi_arvalid & ~axi_rvalid)
            begin
                axi_rvalid <= 1'b1;
                axi_rdata <= reg_data_out;
            end
            else
            begin
                axi_rvalid <= 1'b0;
            end
        end
    end
```
也是类似的逻辑

#### 7.读寄存器逻辑
```verilog
//------------------------read register logic-------------------------------//
    always @(*) begin : register_read_proc_
        if(~s_axi_aresentn) begin
            reg_data_out <= 'b0;
        end 
        else begin
            case(axi_araddr >> ADDR_SHIFT)
                'd0: reg_data_out <= slv_reg[0];
                'd1: reg_data_out <= slv_reg[1];
                'd2: reg_data_out <= slv_reg[2];
                'd3: reg_data_out <= slv_reg[3];
                'd4: reg_data_out <= slv_reg[4];
                'd5: reg_data_out <= slv_reg[5];
                'd6: reg_data_out <= slv_reg[6];
                'd7: reg_data_out <= slv_reg[7];
            endcase
        end
    end
```
读寄存器逻辑采用组合逻辑，将地址映射的寄存器中内容读出

## 特征总结
该代码采自CSDN博主PPRAM，看完RTL后能够察觉到代码和之前的AHB、APB有显著区别。

- 首先AXI-lite的slave代码没有状态机，那么五条通路的状态是靠当前的ready信号直接决定的。而跳转逻辑直接依赖当前的ready+外部vail状态即可完成。
- 其次数据通路的状态跳转依赖地址通路，地址通路状态不依赖地址通路，可以直接靠ready+master的vail跳转，而数据通路还要依赖地址的ready 。
- 最后写数据的逻辑要更复杂，一方面读数据是不需要考虑数据总线是否完成准备的，因为此时slave才是数据发送方。另一方面读数据不需要考虑响应逻辑，写数据需要。