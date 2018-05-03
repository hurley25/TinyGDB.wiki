## 摘要

TinyGDB是一个运行在x86_64架构上的简单调试器，而本文档阐述逐渐构建起这个简单的调试器的全过程。

## 目录

- [1 调试器原理概述](https://github.com/hurley25/TinyGDB/wiki/1-调试器原理概述)
- [2 Linux下的进程抽象](https://github.com/hurley25/TinyGDB/wiki/2-Linux下的进程抽象)
- [3 ELF文件与DWARF调试格式](https://github.com/hurley25/TinyGDB/wiki/3-ELF文件与DWARF调试格式)
- [4 Linux内核与CPU调试支持](https://github.com/hurley25/TinyGDB/wiki/4-Linux内核与CPU调试支持)
- [5 调试器雏形的实现]
- [6 调试断点的实现]
- [7 高级调试器功能]
- [*8 调试器的GUI界面]
- [9 总结与回顾]

## 参考文献

- [ELF 格式](http://refspecs.linuxbase.org/elf/elf.pdf)
- [dwarf 格式](http://www.dwarfstd.org/)
- [英特尔® 64 位和 IA-32 架构开发人员手册](https://www.intel.cn/content/www/cn/zh/architecture-and-technology/64-ia-32-architectures-software-developer-manual-325462.html)

### 项目成员和贡献者

- `hurley25 <liuhuan1992@gmail.com>`
- `H00ly666 <745047421@qq.com>`