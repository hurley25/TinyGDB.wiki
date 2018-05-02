### ELF文件格式

ELF(Executable and Linkable Format, 可执行链接文件格式)是Linux平台下的一种可执行文件格式。

![ELF格式](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-1.png)

如上图所示，这是一个ELF格式的简单示意图。左边是链接器的视角，ELF文件由若干个节(section)组成。右边是加载器的视角，这些节被习惯性称之为段(segment)。其实很多资料里节和段有时候也混用，这里理解说的是什么东西就行。
