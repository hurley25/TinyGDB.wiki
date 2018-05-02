### ELF文件格式

ELF(Executable and Linkable Format, 可执行链接文件格式)是Linux平台下的一种可执行文件格式，也是事实上的标准格式。可执行文件格式是操作系统ABI(Application Binary Interface, 应用程序二进制接口)的一部分，[GNU Binutils(GNU Binary Utilities)](https://www.gnu.org/software/binutils/binutils.html)软件包里包含了一系列生成、解析和处理ELF文件的命令行工具。这里并不打算详细的介绍这个工具包以及完整的ELF文件格式的定义。ELF文件格式的解析和说明很容易在搜索引擎里检索到，参考文献里也给出了ELF的标准定义文档以供参考。

![ELF格式](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-1.png)

如上图所示，这是一个ELF格式的简单示意图。左边是链接器的视角，ELF文件由若干个节(section)组成。右边是加载器的视角，这些节被习惯性称之为段(segment)。其实很多资料里节和段有时候也混用，这里理解说的是什么东西就行。

上个章节介绍了虚拟地址空间的低端地址区间是应用程序使用的，一个ELF文件被加载后，代码段、数据段以及堆栈便在这个空间里分配，如下图所示：

![ELF内存布局](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-2.png)

再细节一点就是下面这个图：

![ELF内存布局细节](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-3.png)

实际上一个小程序载入后，自身的地址区间也只有很少的部分被真实的映射到物理地址了，而大多数都是“空洞”。下面看一个例子：

```shell
root@082caa3dfb1d ~ $ cat /proc/self/maps | sort -n
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]
7f00cfa59000-7f00d65f2000 r--p 00000000 00:62 97                         /usr/lib/locale/locale-archive
7f00d65f2000-7f00d67af000 r-xp 00000000 00:62 34                         /usr/lib64/libc-2.24.so
7f00d67af000-7f00d69ae000 ---p 001bd000 00:62 34                         /usr/lib64/libc-2.24.so
7f00d69ae000-7f00d69b2000 r--p 001bc000 00:62 34                         /usr/lib64/libc-2.24.so
7f00d69b2000-7f00d69b4000 rw-p 001c0000 00:62 34                         /usr/lib64/libc-2.24.so
7f00d69b4000-7f00d69b8000 rw-p 00000000 00:00 0
7f00d69b8000-7f00d69dd000 r-xp 00000000 00:62 27                         /usr/lib64/ld-2.24.so
7f00d6bb2000-7f00d6bd6000 rw-p 00000000 00:00 0
7f00d6bdb000-7f00d6bdd000 rw-p 00000000 00:00 0
7f00d6bdd000-7f00d6bde000 r--p 00025000 00:62 27                         /usr/lib64/ld-2.24.so
7f00d6bde000-7f00d6bdf000 rw-p 00026000 00:62 27                         /usr/lib64/ld-2.24.so
7f00d6bdf000-7f00d6be0000 rw-p 00000000 00:00 0
7ffe532de000-7ffe532ff000 rw-p 00000000 00:00 0                          [stack]
7ffe53314000-7ffe53316000 r--p 00000000 00:00 0                          [vvar]
7ffe53316000-7ffe53318000 r-xp 00000000 00:00 0                          [vdso]
55de8dc89000-55de8dc95000 r-xp 00000000 00:62 143                        /usr/bin/cat
55de8de94000-55de8de95000 r--p 0000b000 00:62 143                        /usr/bin/cat
55de8de95000-55de8de96000 rw-p 0000c000 00:62 143                        /usr/bin/cat
55de8ed24000-55de8ed45000 rw-p 00000000 00:00 0                          [heap]
```
因为默认输出的地址是从低到高的，而我个人习惯了从高到低的排列，所以命令行后面加了`sort -n`排序。