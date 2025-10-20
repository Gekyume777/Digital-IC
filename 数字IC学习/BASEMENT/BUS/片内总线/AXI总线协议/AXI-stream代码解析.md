# BUS篇之AXI-stream代码解析
> 没怎么找到好的帖子学，直接搞了份源码自己扒一下吧

## RTL
### AXI-sream slave
```verilog
module axi_stream_slave #(
    parameter DATA_WIDTH = 32      // AXI-Stream 数据位宽
) (
    // 时钟和复位
    input wire clk,
    input wire resetn,             // 低有效复位
    
    // AXI-Stream 接口
    input wire [DATA_WIDTH-1:0]  s_axis_tdata,   // 数据总线
    input wire                   s_axis_tvalid,  // 数据有效标志
    output reg                   s_axis_tready,  // 准备好接收数据
    input wire                   s_axis_tlast,   // 数据包结束标志
    input wire [DATA_WIDTH/8-1:0] s_axis_tstrb,   // 字节有效标记(可选)
    input wire                   s_axis_tuser    // 用户自定义信号(可选)
);

    // ========================================
    // 状态机定义
    // ========================================
    localparam IDLE   = 2'b00;  // 空闲状态
    localparam ACTIVE = 2'b01;  // 传输状态
    localparam PAUSE  = 2'b10;  // 暂停状态(背压)
    
    reg [1:0] state;            // 当前状态
    reg [1:0] next_state;       // 下一状态
    
    // 接收数据计数
    reg [31:0] data_counter;
    
    // FIFO接口示例
    reg fifo_wr_en;              // FIFO写使能
    wire fifo_full;              // FIFO满信号

    // ========================================
    // 状态转移逻辑
    // ========================================
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            state <= IDLE;
        end else begin
            state <= next_state;
        end
    end
    
    always @(*) begin
        case (state)
            IDLE: begin
                // 当有有效数据且可以接收时进入传输状态
                next_state = (s_axis_tvalid && !fifo_full) ? ACTIVE : IDLE;
            end
            
            ACTIVE: begin
                // 如果FIFO满了进入暂停状态，否则保持传输
                if (fifo_full) begin
                    next_state = PAUSE;
                end 
                // 如果传输结束返回空闲
                else if (s_axis_tvalid && s_axis_tlast) begin
                    next_state = IDLE;
                end else begin
                    next_state = ACTIVE;
                end
            end
            
            PAUSE: begin
                // FIFO有空间后回到传输状态
                next_state = fifo_full ? PAUSE : ACTIVE;
            end
            
            default: next_state = IDLE;
        endcase
    end
    
    // ========================================
    // 输出控制逻辑
    // ========================================
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            s_axis_tready <= 1'b0;
            data_counter <= 32'b0;
            fifo_wr_en <= 1'b0;
        end else begin
            case (state)
                IDLE: begin
                    s_axis_tready <= 1'b1;  // 空闲时可以接收数据
                    fifo_wr_en <= 1'b0;    // 没有数据写入
                end
                
                ACTIVE: begin
                    if (s_axis_tvalid) begin
                        // 当tvalid和tready都为高时数据传输发生
                        data_counter <= data_counter + 1;
                        fifo_wr_en <= 1'b1;  // 写入FIFO
                        
                        // 如果收到包结束标志
                        if (s_axis_tlast) begin
                            $display("Received packet with %d words", data_counter + 1);
                            data_counter <= 32'b0;
                        end
                    end else begin
                        fifo_wr_en <= 1'b0;
                    end
                    
                    // 根据FIFO状态更新ready信号
                    s_axis_tready <= !fifo_full;
                end
                
                PAUSE: begin
                    s_axis_tready <= 1'b0;  // 暂停接收
                    fifo_wr_en <= 1'b0;
                end
                
                default: begin
                    s_axis_tready <= 1'b0;
                    fifo_wr_en <= 1'b0;
                end
            endcase
        end
    end
    
    // ========================================
    // 数据处理逻辑示例（连接到FIFO）
    // ========================================
    // 注意：这里需要根据实际情况实现FIFO
    // 伪代码：
    // fifo my_fifo (
    //     .clk(clk),
    //     .resetn(resetn),
    //     .wr_en(fifo_wr_en),
    //     .din(s_axis_tdata),      // 写入接收数据
    //     .full(fifo_full),
    //     // ... 其他FIFO接口
    // );
    
    // ========================================
    // 数据验证逻辑示例
    // ========================================
    always @(posedge clk) begin
        if (s_axis_tvalid && s_axis_tready) begin
            // 检查字节有效标识（如果使用）
            if (s_axis_tstrb != {(DATA_WIDTH/8){1'b1}}) begin
                $display("Warning: Partial word transfer at %t", $time);
            end
            
            // 示例：数据内容检查
            if (s_axis_tuser) begin
                $display("Error flag detected in data stream");
            end
        end
    end

endmodule
```

代码很简单，主要就四部分，一个状态机，然后状态机控制输出，连接FIFO，最后加了点验证内容。没什么好说的，其中关键控制逻辑是下面这两条：
```verilog
// Ready信号生成逻辑（背压控制）
s_axis_tready <= (state == ACTIVE) && !fifo_full;

// 有效传输条件
if (s_axis_tvalid && s_axis_tready) begin
    // 此时数据有效且被接收
end
```

### AXI-stream master
```verilog
module axi_stream_master #(
    parameter DATA_WIDTH = 32,     // 数据位宽
    parameter MAX_PKT_SIZE = 1024  // 最大包长度
) (
    // 时钟和复位
    input wire clk,
    input wire resetn,             // 低有效复位
    
    // AXI-Stream Master接口
    output reg [DATA_WIDTH-1:0]  m_axis_tdata,   // 数据总线
    output reg                   m_axis_tvalid,  // 数据有效标志
    input wire                   m_axis_tready,  // 从设备准备好
    output reg                   m_axis_tlast,   // 数据包结束标志
    output reg [DATA_WIDTH/8-1:0] m_axis_tstrb,   // 字节有效标记
    output reg                   m_axis_tuser,    // 用户自定义信号
    
    // 控制接口
    input wire                   start,          // 开始传输
    input wire [31:0]            pkt_length,     // 包长度(单位:传输次数)
    input wire [31:0]            pkt_data,       // 包数据(初始值)
    output reg                   busy,           // 忙标志
    output reg                   done            // 传输完成
);

    // ========================================
    // 状态机定义
    // ========================================
    localparam IDLE   = 2'b00;  // 空闲状态
    localparam SEND   = 2'b01;  // 数据传输状态
    localparam WAIT   = 2'b10;  // 等待从设备准备好
    
    reg [1:0] state;            // 当前状态
    reg [1:0] next_state;       // 下一状态
    
    // 数据包计数器
    reg [31:0] data_counter;
    reg [31:0] bytes_sent;
    
    // 数据生成
    reg [DATA_WIDTH-1:0] data_gen;
    reg increment_en;
    
    // ========================================
    // 状态转移逻辑
    // ========================================
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            state <= IDLE;
        end else begin
            state <= next_state;
        end
    end
    
    always @(*) begin
        next_state = state;
        case (state)
            IDLE: begin
                if (start && pkt_length > 0) begin
                    next_state = SEND;
                end
            end
            
            SEND: begin
                // 如果从设备未准备好，进入等待状态
                if (!m_axis_tready) begin
                    next_state = WAIT;
                end 
                // 如果发送完成最后一个数据
                else if (data_counter >= pkt_length - 1) begin
                    next_state = IDLE;
                end
            end
            
            WAIT: begin
                // 当从设备准备好时返回发送状态
                if (m_axis_tready) begin
                    next_state = SEND;
                end
            end
            
            default: next_state = IDLE;
        endcase
    end
    
    // ========================================
    // 输出控制逻辑
    // ========================================
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            m_axis_tvalid <= 1'b0;
            m_axis_tdata  <= 0;
            m_axis_tlast  <= 1'b0;
            m_axis_tstrb  <= {(DATA_WIDTH/8){1'b1}}; // 默认所有字节有效
            m_axis_tuser  <= 1'b0;
            data_counter  <= 0;
            busy          <= 1'b0;
            done          <= 1'b0;
            data_gen      <= pkt_data;
            bytes_sent    <= 0;
        end else begin
            // 默认值
            done <= 1'b0;
            increment_en <= 1'b0;
            
            case (state)
                IDLE: begin
                    m_axis_tvalid <= 1'b0;
                    m_axis_tlast  <= 1'b0;
                    busy <= 1'b0;
                    
                    // 初始化数据
                    if (start && pkt_length > 0) begin
                        busy <= 1'b1;
                        data_counter <= 0;
                        bytes_sent <= 0;
                        data_gen <= pkt_data;
                    end
                end
                
                SEND: begin
                    // 当从设备准备好时发送数据
                    if (m_axis_tready) begin
                        m_axis_tvalid <= 1'b1;
                        m_axis_tdata <= data_gen;
                        
                        // 判断是否是最后一个数据
                        if (data_counter == pkt_length - 1) begin
                            m_axis_tlast <= 1'b1;
                        end
                        
                        // 更新数据计数器
                        data_counter <= data_counter + 1;
                        bytes_sent <= bytes_sent + (DATA_WIDTH/8);
                        
                        // 更新数据生成逻辑
                        data_gen <= data_gen + 1; // 简单递增
                        
                        // 如果完成传输
                        if (data_counter >= pkt_length - 1) begin
                            m_axis_tvalid <= 1'b0; // 取消有效信号
                            m_axis_tlast <= 1'b0;
                            busy <= 1'b0;
                            done <= 1'b1;
                        end
                        
                        increment_en <= 1'b1;
                    end
                end
                
                WAIT: begin
                    // 保持当前信号不变，等待tready变高
                    // 可添加超时逻辑
                end
                
                default: begin
                    m_axis_tvalid <= 1'b0;
                    m_axis_tlast  <= 1'b0;
                end
            endcase
        end
    end
    
    // ========================================
    // 高级数据控制(可选)
    // ========================================
    // 字节有效控制(可根据数据内容调整)
    always @(*) begin
        if (state == SEND) begin
            // 示例：当发送最后部分数据时，可能不是完整传输
            if ((bytes_sent + (DATA_WIDTH/8)) > (pkt_length * (DATA_WIDTH/8))) begin
                // 计算需要有效的字节数
                integer bytes_to_send = (pkt_length * (DATA_WIDTH/8)) - bytes_sent;
                m_axis_tstrb = (1 << bytes_to_send) - 1;
            end else begin
                m_axis_tstrb = {(DATA_WIDTH/8){1'b1}};
            end
        end else begin
            m_axis_tstrb = {(DATA_WIDTH/8){1'b1}};
        end
    end
    
    // 用户信号控制(示例：发送错误标志)
    always @(*) begin
        // 在特定条件下设置错误标志
        m_axis_tuser = (data_counter == 16) ? 1'b1 : 1'b0; 
    end
    
    // ========================================
    // 性能监控逻辑
    // ========================================
    reg [31:0] total_packets_sent;
    reg [31:0] total_bytes_sent;
    reg [31:0] stall_cycles;
    
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            total_packets_sent <= 0;
            total_bytes_sent <= 0;
            stall_cycles <= 0;
        end else begin
            // 包完成统计
            if (done) begin
                total_packets_sent <= total_packets_sent + 1;
                total_bytes_sent <= total_bytes_sent + bytes_sent;
            end
            
            // 背压统计
            if (m_axis_tvalid && !m_axis_tready) begin
                stall_cycles <= stall_cycles + 1;
            end
        end
    end
    
    // ========================================
    // 安全机制
    // ========================================
    // 1. 包长度检查
    always @(posedge clk) begin
        if (start && pkt_length > MAX_PKT_SIZE) begin
            $display("Error: Packet length %d exceeds maximum size %d", 
                     pkt_length, MAX_PKT_SIZE);
            // 处理错误状态...
        end
    end
    
    // 2. tready下降沿检测(防止冲突)
    reg m_axis_tready_d;
    always @(posedge clk) begin
        m_axis_tready_d <= m_axis_tready;
    end
    
    wire tready_falling = m_axis_tready_d && !m_axis_tready;
    
    always @(posedge clk) begin
        if (tready_falling && m_axis_tvalid) begin
            $display("Warning: tready dropped during valid transfer at cycle %t", $time);
            // 可能需要缓存数据...
        end
    end
    
    // 3. 超时机制
    reg [31:0] timeout_counter;
    always @(posedge clk or negedge resetn) begin
        if (!resetn) begin
            timeout_counter <= 0;
        end else if (state == WAIT) begin
            timeout_counter <= timeout_counter + 1;
            if (timeout_counter > 1000) begin // 1000周期超时
                $display("Error: Slave timeout at cycle %t", $time);
                // 重置状态
                next_state = IDLE;
                busy <= 0;
                done <= 1;
            end
        end else begin
            timeout_counter <= 0;
        end
    end

endmodule
```
主要逻辑也是状态机+输出控制，master就不需要FIFO，后面给了些可选操作的示例。

### 实例化
```verilog
// 实例化AXI-Stream Master
axi_stream_master #(
    .DATA_WIDTH(64),
    .MAX_PKT_SIZE(2048)
) master_inst (
    .clk(clk),
    .resetn(resetn),
    
    // AXI-Stream接口
    .m_axis_tdata(tdata),
    .m_axis_tvalid(tvalid),
    .m_axis_tready(tready),
    .m_axis_tlast(tlast),
    .m_axis_tstrb(tstrb),
    .m_axis_tuser(tuser),
    
    // 控制接口
    .start(start_signal),
    .pkt_length(packet_length),
    .pkt_data(32'h1234_5678),
    .busy(busy_indicator),
    .done(transfer_done)
);
```
这部分无需理会，只是摆在这~