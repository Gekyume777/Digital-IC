# UVM篇之SystemVerilog和Verilog
>  SystemVerilog 是一种硬件描述语言（HDL），广泛用于数字电路设计和验证。SV是V的超集，他支持V的一切语法，在V的基础上外加了验证功能，使开发更简易。本文完全基于V来写的，如果不会V的话先去学了再看本文。


## SystemVerilog 和 Verilog 的基本关系
### SystemVerilog 是 Verilog 的扩展：

SystemVerilog 是在 Verilog 的基础上发展而来的，兼容 Verilog 的语法和功能。

如果你已经熟悉 Verilog，学习 SystemVerilog 会相对容易，因为 SystemVerilog 包含了 Verilog 的所有特性，并在此基础上增加了许多新功能。

### 共同用途：

两者都用于数字电路的设计和验证，都可以用于描述硬件行为、结构和时序，且SV的语法兼容V。

## SystemVerilog 和 Verilog 的基本区别
SystemVerilog 在 Verilog 的基础上增加了许多高级特性，主要区别体现在以下几个方面：
### 设计功能增强
#### 数据类型
Verilog 只有简单的数据类型，如 reg 和 wire。 SystemVerilog 引入了更多数据类型：

- logic：可以替代 reg 和 wire，简化设计。

- bit：单比特数据类型。

- int、shortint、longint：整数类型。

- struct 和 union：结构体和联合体，支持复杂的数据结构。

- enum：枚举类型，提高代码可读性。
- 
#### 运算符：

SystemVerilog 增加了新的运算符，如：

++、--：自增和自减运算符。

+=、-=：复合赋值运算符。

#### 过程块：

SystemVerilog 引入了 always_comb、always_ff 和 always_latch，明确区分组合逻辑、时序逻辑和锁存逻辑，减少设计错误。

### 验证功能增强
#### 断言（Assertions）：

Verilog 不支持断言。

SystemVerilog 引入了断言（SVA，SystemVerilog Assertions），用于实时检查设计的行为是否符合预期。

例如：assert property ( @(posedge clk) a |-> b ); 表示在时钟上升沿时，如果 a 为真，则 b 也必须为真。

#### 随机化：

Verilog 不支持随机化。

SystemVerilog 提供了强大的随机化功能，用于验证复杂的场景。

例如：rand、randc 关键字用于定义随机变量，constraint 用于定义随机化约束。

#### 覆盖率（重要）：

Verilog 不支持覆盖率收集。

SystemVerilog 提供了覆盖率收集功能，帮助验证工程师评估测试的完整性。

例如：covergroup 用于定义覆盖率组，coverpoint 用于定义覆盖率点。

#### 面向对象编程（OOP）：

Verilog 不支持面向对象编程。

SystemVerilog 引入了面向对象编程的特性，如类（class）、继承（extends）、多态（virtual）等，方便构建复杂的验证环境。

### 其他增强
#### 接口（Interface）

Verilog 使用 module 之间的端口连接，代码冗长。

SystemVerilog 引入了 interface，可以将多个信号封装成一个接口，简化模块之间的连接。

例如：

systemverilog

复制

interface my_interface;
  logic clk;
  logic [7:0] data;
endinterface

#### 数组和队列

Verilog 只支持静态数组。

SystemVerilog 支持动态数组、关联数组和队列，方便处理复杂数据。

例如：

systemverilog

复制

int dynamic_array[]; // 动态数组
int associative_array[string]; // 关联数组
int queue[$]; // 队列

#### 多线程：

Verilog 不支持多线程。

SystemVerilog 引入了 fork-join、fork-join_any 和 fork-join_none，支持多线程操作。

## 总结
Verilog 适合简单的数字电路设计。而SystemVerilog，适合复杂的数字电路设计和验证。特别适合需要高级验证功能的项目，如随机测试、断言检查、覆盖率收集等。

| 特性 | Verilog | SystemVerilog |
| :--- | :--- | :--- |
| **数据类型** | 简单（reg、wire） | 丰富（logic、bit、enum等） |
| **断言** | 不支持 | 支持（SVA） |
| **随机化** | 不支持 | 支持（rand、constraint） |
| **覆盖率** | 不支持 | 支持（covergroup、coverpoint） |
| **面向对象编程** | 不支持 | 支持（class、inheritance等） |
| **接口** | 不支持 | 支持（interface） |
| **数组和队列** | 仅静态数组 | 支持动态数组、关联数组、队列 |
| **多线程** | 不支持 | 支持（fork-join） |
| **过程块** | 仅always | always_comb、always_ff等 |