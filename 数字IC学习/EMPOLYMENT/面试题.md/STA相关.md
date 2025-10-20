# 面试题篇之STA相关
> 静态时序分析是非常重要的部分，也是面试中最常问的地方之一

1.如果芯片tape out了，测试怀疑有setup violation，怎么确认？（降低时钟频率，clock_period 就变大了，setup check 的不等式就更容易满足了，如果降低了时钟频率结果电路从不能工作变到稳定工作了，那就很可能是setup violation了，如果PLL做死了，不能调时钟频率，那还可以调ck_to_q（用不同的工艺库，PVT），和logic_delay）

2.如果芯片tape out了，测试怀疑有hold violation，怎么确认（和setup 检测一样，如果hold violation了，那就是不等式不成立，那我们就想办法让不等式成立，同样的可以改PVT，也可以增加 logic delay，）？

3.什么是setup time 什么是hold time

4.写出setup check和hold check的判断公式

5.如果出现setup violation了怎么处理？

6.如果出现hold violation了怎么处理？（根据不等式调参数，比如换PVT，修改logic_delay）

7.clock jitter 和clock skew有什么区别？

8.同步时钟，异步时钟的区别

9.不希望两个异步时钟之间做STA怎么办？怎么下约束？

10.如果从寄存器A到寄存器B之间有多条组合逻辑路径，setup和hold分析的时候怎么分析？

11.设置output_delay的时候，delay可以是负数吗？为什么？

12.如果给你电路图，让你分析setup和hold时序是否满足要求，你能分析吗？如果让你判断该电路能跑的最高时钟频率为多少，能计算吗？
