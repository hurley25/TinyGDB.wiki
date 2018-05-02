### ELF文件格式

ELF(Executable and Linkable Format, 可执行链接文件格式)是Linux平台下的一种可执行文件格式，也是事实上的标准格式。

![ELF格式](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-1.jpg)

如上图所示，这是一个ELF格式的简单示意图。左边是链接器的视角，ELF文件由若干个节(section)组成。右边是加载器的视角，这些节被习惯性称之为段(segment)。其实很多资料里节和段有时候也混用，这里理解说的是什么东西就行。

上个章节介绍了虚拟地址空间的低端地址是应用程序使用的，ELF被加载后，代码段、数据段以及堆栈便在这个空间里分配，如下图所示：

![ELF内存布局](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-2.jpg)

再细节一点就是下面这个图：

![ELF内存布局细节](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-3.jpg)
