# FPGA篇之serdes基础
> 建议看下面这篇
https://blog.csdn.net/weixin_46423500/article/details/128204834

 *  [Serdes的作用][Serdes]

Serdes系列是本人对自己知识的一些总结，有些基本的概念可能不会提及或者一笔带过，因此如果是新手童鞋可能事先需要有一些基本的概念才能够帮助到大家，当然如果有什么疑问欢迎留言和交流

serdes比较详细的说明可参考这个文章  
[SerDes知识详解][SerDes]

## Serdes的作用 

1、 耳熟能详的可以实现并转串的高速传输数据，例如  
JESD  
PCIE  
SATA等  
很多都是基于serdes实现的，实现了高吞吐量的数据传输。这点想必大家都能理解。

2、系统同源

通过光纤连接的光口也是serdes协议，除了能进行数据的传输外，还可以实现光纤拉远系统的时钟同步源参考同步。使所有通过光纤连接起来的单元都能与主单元（该单元发送serdes数据）的时钟源同步，构成了一个远距离的时钟同源系统  
Serdes数据首先经过了PMA模块，那里有一个CDR，能够从数据的翻转恢复出时钟，因此对于传输数据也有了要求，必须有足够多的翻转，否则一个长时间不翻转的数据难以进行恢复时钟。因此有扰码、K码等平衡翻转率的应用

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b5212fc4bfae22b4af0d995bfa705e11.png)

如图所示的系统，三块板卡的时钟均同源于板卡1的外部晶振所产生的时钟。


[Serdes]: #Serdes_13
[SerDes]: https://blog.csdn.net/eagle217/article/details/81737430?spm=1001.2014.3001.5501