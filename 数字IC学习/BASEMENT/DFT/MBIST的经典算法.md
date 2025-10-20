# DFT篇之MBIST的经典算法
> 在DFT基础中提到了BIST主要分成LBIST和MBIST两种，前者验证逻辑是否正确实现，后者验证存储器是否能够正常工作，算法选择是MBIST验证过程比较重要的一环，本章节介绍一下DFT中涉及到的一些MBIST算法。

DFT中涉及到的一些MBIST算法，主要分为Classical Algorithms和March Algorithms，本章节主要讲一下经典算法。

## MSCAN
MSCAN算法的操作逻辑为：

1) Write 0 to every cell;
2) Read 0 from every cell;
3) Write 1 to every cell;
4) Read 1 from every cell.

可以看到，MSCAN的思路就是对每个单元依次读写0和读写1，以此来检测单元内是否有故障，因此它也被称为“0-1算法”。在MSCAN的操作过程中，每个cell都有被置0和被置1的过程，因此该算法可以检测到所有的SAF（Stuck-At Fault，指某个单元的值被固定，SA0固定为0，SA1固定为1）。同时，因为它只有从0变化到1的过程而没有从1变化到0的过程，所以它只能检测到<↑/0>TF(上转换故障，指某个单元无法从0变化为1)。

根据该算法的操作逻辑可以知道，每个cell均经历了4步操作（R/W），故该算法的时间复杂度为4N。

## Checkerboard
Checkerboard算法的操作逻辑为：

1) Write ckbd pattern to all cells;

2) Read ckbd pattern from all cells;

3) Write ckbd’ pattern to all cells;

4) Read ckbd’ pattern from all cells.

Tip:ckbd -> checkerboard

![Checkerboard](https://picx.zhimg.com/v2-459939c27615a6d6f21099bf7fe139c7_1440w.jpg)

假设黑色为逻辑1，白色为逻辑0，ckbd’即为ckbd取反

Checkerboard算法对所有cell写的pattern可以抽象为一个棋盘，故被称为“棋盘算法”。该算法同样可以检测到所有的SAF。因为该算法的pattern是“1-0-1”间隔排列，所以只能检测到一半的TF，具体哪个cell能检测出何种TF取决于该cell执行的操作是“1->0”还是“0->1”。

该算法对每个cell同样执行了4步操作，故该算法的时间复杂度为4N。

## GALPAT
GALPAT算法的操作逻辑为：

1) 将背景值全部改成0 

2) 从0 到 N-1依次遍历，将每一个cell设置为选中单元，将选中单元设置为1后，读取和它直接相连的cell（观测单元），如果也出现了1就是有错误发生，反之正常。

3) 完成一轮便利后，将背景值全部改成0

4) 重复 Step2.

![GALPAT](https://pic2.zhimg.com/v2-8bd350124e9fb82fbb7cdefa78a2fb57_1440w.jpg)

根据操作逻辑可以看出，GALPAT算法通过2个For循环嵌套，遍历了所有cell，每个cell被当做BC（选中单元）时，都会依次同所有其他OC（观测单元）完成1次独立的读/写操作，以此来检测它们在操作时是否会互相影响。抽象来看，可以想象为有一个乒乓球在BC与OC之间跳动，故该算法也被称为“乒乓算法”。
由于该算法遍历了所有cell并针对每2个cell之间的影响也做了测试，所以该算法可以检测到所有的SAF、TF、CF（Coupling Fault，耦合故障）和AF（Address decoder Fault，地址解码器故障）。它的时间复杂度为4N²，测试时间很长，测试开销巨大，所以一般很少采用。

## Butterfly

Butterfly算法的主要目的是​​检测地址解码器故障​​，特别是那些在访问特定地址组合时才会暴露的​​复杂故障​​。它的得名源于其访问地址的方式，像蝴蝶扇动翅膀一样，围绕一个“基点”对称地进行访问。

1) 选择基点和初始化​​

选择一个“基点”地址，例如 0110（十进制6）,向这个基点地址写入一个已知值，比如 1。

2) 测试不同的“互补”地址（蝴蝶翅膀）​​

算法的精髓在于测试一系列与基点地址“互补”的地址。这种“互补”由一位或多位地址位取反来定义。​单比特翻转（Single-Access Butterfly）​​：每次只取反一位地址位。例如，取反最高位A3：基点地址是 0110，互补地址就是 1110（0110 XOR 1000）。

然后进行以下操作：

a. ​​写入互补地址​​：向互补地址 1110写入 0。

b. ​​读取基点地址​​：​​立即回头​​读取基点地址 0110的值。

​​预期结果​​：读出的值应该仍然是 1。​如果失败​​：如果读出了 0，则表明存在​​地址解码器故障​​。最可能的原因是，当地址线变化到 1110时，由于解码器短路或断路，​​错误地同时选中了基点地址 0110​​，导致 0被覆盖性地写入了 0110。

3) ​重复​​：对地址总线上的每一位（A0, A1, A2, A3）都重复上述“单比特翻转”操作。这就测试了每根地址线与基点地址的独立性。

![Butterfly](https://pic1.zhimg.com/v2-9e352220449a1a5b8577d573007ef544_1440w.jpg)

通过Butterfly算法的操作逻辑可以知道，它首先选择1个cell作为BC，随后依次读BC上、右、下、左方向与BC距离为1的cell的值，再读BC的值，随后距离翻倍，按之前的顺序再次读取，直到距离超出允许的最大距离后跳出循环，将BC取反并给所有cell写1，重复上述操作。在该算法的执行过程中，每个cell都经历了“0 -> 1”和“1 -> 0”的过程，所以它可以检测到所有的SAF和TF，因为它没有检测BC与其斜角方向的cell的耦合关系和地址互联，所以它不能检测出所有的CF和AF。

该算法的时间复杂度为10NlogN。

## Classical Algorithm总结
![Classical Algorithm总览](https://pic2.zhimg.com/v2-f46b406fdcef3caa43b6f4acf800d65d_1440w.jpg)

从表中可以看到经典算法具有一定的局限性，GALPAT虽然故障覆盖率高，但它的开销太大，往往不能很好的应用，故针对读/写顺序有特定要求的March算法应运而生。