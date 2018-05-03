### ELF文件格式

ELF(Executable and Linkable Format, 可执行链接文件格式)是Linux平台下的一种可执行文件格式，也是事实上的标准格式。可执行文件格式是操作系统ABI(Application Binary Interface, 应用程序二进制接口)的一部分，[GNU Binutils(GNU Binary Utilities)](https://www.gnu.org/software/binutils/binutils.html)软件包里包含了一系列生成、解析和处理ELF文件的命令行工具。这里并不打算详细的介绍这个工具包以及完整的ELF文件格式的定义，请善用搜索引擎。

![ELF格式](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-1.png)

如上图所示，这是一个ELF格式的简单示意图。左边是链接器的视角，ELF文件由若干个节(section)组成。右边是加载器的视角，这些节被习惯性称之为段(segment)。其实很多资料里节和段有时候也混用，这里理解说的是什么东西就行。

上个章节介绍了虚拟地址空间的低端地址区间是应用程序使用的，一个ELF文件被加载后，代码段、数据段以及堆栈便在这个空间里分配，如下图所示：

![ELF内存布局](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-2.png)

再细节一点就是下面这个图：

![ELF内存布局细节](https://raw.githubusercontent.com/hurley25/TinyGDB/master/docs/imgs/3-3.png)

实际上一个小程序载入后，自身的地址区间也只有很少的部分被真实的映射到物理地址了，而大多数都是“空洞”。下面看一个例子：

```shell
root@082caa3dfb1d ~ $ cat /proc/self/maps | sort -n
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0  [vsyscall]
7f00cfa59000-7f00d65f2000 r--p 00000000 00:62 97         /usr/lib/locale/locale-archive
7f00d65f2000-7f00d67af000 r-xp 00000000 00:62 34         /usr/lib64/libc-2.24.so
7f00d67af000-7f00d69ae000 ---p 001bd000 00:62 34         /usr/lib64/libc-2.24.so
7f00d69ae000-7f00d69b2000 r--p 001bc000 00:62 34         /usr/lib64/libc-2.24.so
7f00d69b2000-7f00d69b4000 rw-p 001c0000 00:62 34         /usr/lib64/libc-2.24.so
7f00d69b4000-7f00d69b8000 rw-p 00000000 00:00 0
7f00d69b8000-7f00d69dd000 r-xp 00000000 00:62 27         /usr/lib64/ld-2.24.so
7f00d6bb2000-7f00d6bd6000 rw-p 00000000 00:00 0
7f00d6bdb000-7f00d6bdd000 rw-p 00000000 00:00 0
7f00d6bdd000-7f00d6bde000 r--p 00025000 00:62 27         /usr/lib64/ld-2.24.so
7f00d6bde000-7f00d6bdf000 rw-p 00026000 00:62 27         /usr/lib64/ld-2.24.so
7f00d6bdf000-7f00d6be0000 rw-p 00000000 00:00 0
7ffe532de000-7ffe532ff000 rw-p 00000000 00:00 0          [stack]
7ffe53314000-7ffe53316000 r--p 00000000 00:00 0          [vvar]
7ffe53316000-7ffe53318000 r-xp 00000000 00:00 0          [vdso]
55de8dc89000-55de8dc95000 r-xp 00000000 00:62 143        /usr/bin/cat
55de8de94000-55de8de95000 r--p 0000b000 00:62 143        /usr/bin/cat
55de8de95000-55de8de96000 rw-p 0000c000 00:62 143        /usr/bin/cat
55de8ed24000-55de8ed45000 rw-p 00000000 00:00 0          [heap]
```

因为默认输出的地址是从低到高的，而我个人习惯了从高到低的排列，所以命令行后面加了`sort -n`排序。

动态库的映射也不是本系列文档的重点，[vsyscall]和[vdso]也是比较有意思的东西，深挖一下也能写点东西，但是这里都不是主要矛盾，有兴趣的话有两本书还不错。一本是《Linker && Loader》，一本是国产的《程序员的自我修养——链接、装载与库》。

使用`readelf`和`objdump`等工具可以很方便的分析和输出ELF文件的信息，这里详细描述ELF文件的组成也没多大意义（一堆结构体定义）。ELF文件格式的解析和说明很容易在搜索引擎里检索到，参考文献里也给出了ELF的标准定义文档以供参考。

接下来说说DWARF调试格式。如果你了解一些编译原理的话，你就知道编译器把一个源程序从人类可读的形式编译到一个处理器执行的二进制形式的过程是相当复杂的。从源代码转换到可执行程序的每一步中，都会丢弃掉一些信息，直到最后产生包含简单操作、寄存器、内存地址及处理器真正理解的二进制值的操作序列（处理器仅能理解在有限寄存器及包含二进制值的内存位置上的，进行非常简单的操作）。所以在编译器最终生成的目标文件乃至可执行文件中，几乎找不到和源程序一丁点的痕迹。

我们看一个例子：

```c
#include <stdio.h>

int main()
{
    int i, a, b, c;
    
    for (i = 100; i < 1000; i++) {
        a = i / 100;
        b = (i / 10) % 10;
        c = i % 10;
        if ((a * a * a + b * b * b + c * c * c) == i) {
            printf("%d\n", i);
        }
    }

    return 0;
}
```

这是一段C语言打印所谓水仙花数的代码。使用`gcc -S code.c`生成的汇编是这样：

```asm
	.file	"code.c"
	.section	.rodata
.LC0:
	.string	"%d\n"
	.text
	.globl	main
	.type	main, @function
main:
.LFB0:
	.cfi_startproc
	pushq	%rbp
	.cfi_def_cfa_offset 16
	.cfi_offset 6, -16
	movq	%rsp, %rbp
	.cfi_def_cfa_register 6
	subq	$16, %rsp
	movl	$100, -4(%rbp)
	jmp	.L2
.L4:
	movl	-4(%rbp), %ecx
	movl	$1374389535, %edx
	movl	%ecx, %eax
	imull	%edx
	sarl	$5, %edx
	movl	%ecx, %eax
	sarl	$31, %eax
	subl	%eax, %edx
	movl	%edx, %eax
	movl	%eax, -8(%rbp)
	movl	-4(%rbp), %ecx
	movl	$1717986919, %edx
	movl	%ecx, %eax
	imull	%edx
	sarl	$2, %edx
	movl	%ecx, %eax
	sarl	$31, %eax
	movl	%edx, %ecx
	subl	%eax, %ecx
	movl	$1717986919, %edx
	movl	%ecx, %eax
	imull	%edx
	sarl	$2, %edx
	movl	%ecx, %eax
	sarl	$31, %eax
	subl	%eax, %edx
	movl	%edx, %eax
	movl	%eax, -12(%rbp)
	movl	-12(%rbp), %edx
	movl	%edx, %eax
	sall	$2, %eax
	addl	%edx, %eax
	addl	%eax, %eax
	subl	%eax, %ecx
	movl	%ecx, %eax
	movl	%eax, -12(%rbp)
	movl	-4(%rbp), %ecx
	movl	$1717986919, %edx
	movl	%ecx, %eax
	imull	%edx
	sarl	$2, %edx
	movl	%ecx, %eax
	sarl	$31, %eax
	subl	%eax, %edx
	movl	%edx, %eax
	sall	$2, %eax
	addl	%edx, %eax
	addl	%eax, %eax
	subl	%eax, %ecx
	movl	%ecx, %eax
	movl	%eax, -16(%rbp)
	movl	-8(%rbp), %eax
	imull	-8(%rbp), %eax
	imull	-8(%rbp), %eax
	movl	%eax, %edx
	movl	-12(%rbp), %eax
	imull	-12(%rbp), %eax
	imull	-12(%rbp), %eax
	addl	%eax, %edx
	movl	-16(%rbp), %eax
	imull	-16(%rbp), %eax
	imull	-16(%rbp), %eax
	addl	%edx, %eax
	cmpl	-4(%rbp), %eax
	jne	.L3
	movl	-4(%rbp), %eax
	movl	%eax, %esi
	movl	$.LC0, %edi
	movl	$0, %eax
	call	printf
.L3:
	addl	$1, -4(%rbp)
.L2:
	cmpl	$999, -4(%rbp)
	jle	.L4
	movl	$0, %eax
	leave
	.cfi_def_cfa 7, 8
	ret
	.cfi_endproc
.LFE0:
	.size	main, .-main
	.ident	"GCC: (GNU) 6.4.1 20170727 (Red Hat 6.4.1-1)"
	.section	.note.GNU-stack,"",@progbits
```

汇编进一步生成的可执行文件中，早已没有了这个`code.c`的源代码，没有了代码中定义的这些`i, a, b, c`等变量。

但是在代码调试中，调试器是需要知道这些信息的，需要对应的源代码文件以及内存地址和变量名的映射关系（不然只能进行汇编级的调试）。我们知道`gcc`在编译的命令行加入`-g`就会添加调试信息到生成的可执行文件中。而这个调试信息最终是被调试器，例如`gdb`解析和使用的。所以这个跨越了不同工具的调试信息也必然有一个规范的格式或者标准之类的东西。这就是我们要介绍的DWARF调试格式。

DWARF(Debugging With Attributed Record Formats)是面向ELF文件的一种较新的调试信息格式，其弥补了STAB格式（另一种调试信息格式）中的一些缺陷。调试信息存储在对象文件的各个部分中，是可执行程序与源代码之间关系的简单表示。DWARF的详细说明可以参阅参考文献中的相关资料。

使用`gcc -c code.c && readelf -a code.o`看到的部分信息是这样(不直接编译出可执行文件是避免链接进去的CRT代码干扰)：

```shell
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0

...

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .text             PROGBITS         0000000000000000  00000040
       00000000000000f0  0000000000000000  AX       0     0     1
  [ 2] .rela.text        RELA             0000000000000000  000002c0
       0000000000000030  0000000000000018   I      11     1     8
  [ 3] .data             PROGBITS         0000000000000000  00000130
       0000000000000000  0000000000000000  WA       0     0     1
  [ 4] .bss              NOBITS           0000000000000000  00000130
       0000000000000000  0000000000000000  WA       0     0     1
  [ 5] .rodata           PROGBITS         0000000000000000  00000130
       0000000000000004  0000000000000000   A       0     0     1
  [ 6] .comment          PROGBITS         0000000000000000  00000134
       000000000000002d  0000000000000001  MS       0     0     1
  [ 7] .note.GNU-stack   PROGBITS         0000000000000000  00000161
       0000000000000000  0000000000000000           0     0     1
  [ 8] .eh_frame         PROGBITS         0000000000000000  00000168
       0000000000000038  0000000000000000   A       0     0     8
  [ 9] .rela.eh_frame    RELA             0000000000000000  000002f0
       0000000000000018  0000000000000018   I      11     8     8
  [10] .shstrtab         STRTAB           0000000000000000  00000308
       0000000000000061  0000000000000000           0     0     1
  [11] .symtab           SYMTAB           0000000000000000  000001a0
       0000000000000108  0000000000000018          12     9     8
  [12] .strtab           STRTAB           0000000000000000  000002a8
       0000000000000014  0000000000000000           0     0     1

Symbol table '.symtab' contains 11 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS code.c
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    1
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    3
     4: 0000000000000000     0 SECTION LOCAL  DEFAULT    4
     5: 0000000000000000     0 SECTION LOCAL  DEFAULT    5
     6: 0000000000000000     0 SECTION LOCAL  DEFAULT    7
     7: 0000000000000000     0 SECTION LOCAL  DEFAULT    8
     8: 0000000000000000     0 SECTION LOCAL  DEFAULT    6
     9: 0000000000000000   240 FUNC    GLOBAL DEFAULT    1 main
    10: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND printf
```

对比下`gcc -g -c code.c && readelf -a code.o`的结果可以看到，目标文件多了8个节(section)：

```shell
.debug_info
.rela.debug_info
.debug_abbrev
.debug_aranges
.rela.debug_arang
.debug_line
.rela.debug_line
.debug_str
```

这些多出来的节便是和源代码相关的调试信息了。注释掉头文件的引用和`printf`那行（避免CRT代码里的调试信息干扰），使用`objdump -g code.o`可以查看调试信息的细节(篇幅太多不贴了)。这里也不进行具体的格式分析，毕竟一堆结构体贴出来实在无趣。如果你想更进一步探索这些细节的话，请自行检索相关资料。