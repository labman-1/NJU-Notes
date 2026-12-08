# 第五章作业
## 习题 3

**题目**：假设一个 C 程序有两个源文件 main.c 和 test.c，其内容如图 5.30 所示。对于编译生成的可重定位文件 test.o，填写表 5.1 中各符号的情况，说明每个符号是否出现在 test.o 的符号表（.symtab 节）中，如果是的话，则确定定义该符号的模块是 main.o 还是 test.o，该符号的类型是全局、外部还是本地符号，该符号出现在 test.o 中的哪个节（.text 节、.data 节或 .bss 节）。

main.c（图 5.30）：

```c
 1  /* main.c */
 2  int sum();
 3
 4  int a[4]={1, 2, 3, 4};
 5  extern int val;
 6  int main() {
 7      val=sum();
 8      return val;
 9  }
```

test.c（图 5.30）：

```c
 1  /* test.c */
 2  extern int a[];
 3  int val=0;
 4  int sum(){
 5      int i;
 6      for (i=0; i<4; i++)
 7          val += a[i];
 8      return val;
 9  }
```

**解答**

| 符号  | 是否在 test.o 的符号表中 | 定义模块   | 符号类型 | 节                   |
| --- | ---------------- | ------ | ---- | ------------------- |
| a   | 在                | main.o | 外部符号 | —（出现在main.o的.data节） |
| val | 在                | test.o | 全局符号 | .bss                |
| sum | 在                | test.o | 全局符号 | .text               |
| i   | 不在               | ——     | ——   | ——                  |

## 习题 4

**题目**：假设一个 C 程序有两个源文件 main.c 和 swap.c，其中 main.c 中的内容如图 5.9a 所示，swap.c 中的内容如下：

main.c（图 5.9a）：

```c
 1  void swap (void);
 2
 3  int buf[2] = {1, 2};
 4
 5  int main() {
 6
 7      swap () ;
 8      return 0;
 9  }
```

swap.c：

```c
 1  extern int buf[];
 2  int *bufp0 = &buf[0];
 3  static int *bufp1;
 4
 5  static void incr() {
 6      static int count=0;
 7      count++;
 8  }
 9  void swap() {
10      int temp;
11      incr();
12      bufp1=&bufp[1];
13      temp=*bufp0;
14      *bufp0=*bufp1;
15      *bufp1=temp;
16  }
```

（第 12 行原书印的是 `&bufp[1]`，按上下文应为 `&buf[1]`，上面照原书录入。）

填表要求（接上）：对于编译生成的可重定位文件 swap.o，填写表 5.2 中各符号的情况，说明每个符号是否在 swap.o 的符号表（.symtab 节）中，如果是的话，则写出定义该符号的模块是 main.o 还是 swap.o，该符号的类型是全局、外部还是本地符号，以及该符号出现在 swap.o 中的哪个节（.text 节、.data 节或 .bss 节）。

**解答**

| 符号    | 是否在 swap.o 的符号表中 | 定义模块   | 符号类型 | 节                 |
| ----- | ---------------- | ------ | ---- | ----------------- |
| buf   | 在                | main.o | 外部   | ——（main.o的.data节） |
| bufp0 | 在                | swap.o | 全局   | .data             |
| bufp1 | 在                | swap.o | 本地   | .bss              |
| incr  | 在                | swap.o | 本地   | .text             |
| count | 在                | swap.o | 本地   | .bss              |
| swap  | 在                | swap.o | 全局   | .text             |
| temp  | 不在               | -      | -    | -                 |


## 习题 5

**题目**：假设一个 C 语言程序有两个源文件 main.c 和 proc1.c，它们的内容如图 5.31 所示。回答下列问题。

main.c（图 5.31a）：

```c
 1  #include <stdio.h>
 2  unsigned x=257;
 3  short y, z=2;
 4  void proc1(void);
 5  int main() {
 6      proc1();
 7      printf("x=%u,z=%d\n", x, z);
 8      return 0;
 9  }
```

proc1.c（图 5.31b）：

```c
 1  double x;
 2
 3  void proc1() {
 4
 5      x=-1.5;
 6  }
```

（1）在上述两个文件中出现的符号哪些是强符号？哪些是 COMMON 符号？
（2）程序执行后打印的结果是什么？请分别画出执行第 6 行的 proc1() 函数调用前后，地址 &x 和 &z 中存放的内容。若第 3 行改为 “short y=1, z=2;”，打印结果是什么？
（3）修改文件 proc1.c，使 main.c 能输出正确的结果（即 x=257、z=2）。要求修改时不能改变任何变量的数据类型和名字。

**解答**

**(1)**
强符号：main.c中的x,z,函数main，proc1.c中的函数proc1
COMMON符号：main.c的y，proc1.c的x

**(2)**
两个文件对 x 的声明类型不一致（unsigned 和 double），按 C 语言标准属于未定义行为；但链接器解析符号时只按名字匹配、不检查类型，所以在 IA-32+Linux 平台上的结果是确定的，分析如下。

main.c 中的 x 是强符号，proc1.c 中的 x 是 COMMON 符号，按规则 2 以强符号为准，两个 x 被关联到同一块空间，即 .data 节中从 &x 开始的 4 个字节；z 在 .data 节中紧跟在 x 后面占 2 个字节，z 后面还有 2 个空闲字节。proc1() 执行 `x=-1.5` 时按 double 型处理：-1.5 的机器数是 `BFF8 0000 0000 0000H`，共 8 个字节，按小端方式（IA-32 为小端）从 &x 开始连续存放，低 4 个字节覆盖 x，接下来 2 个字节覆盖 z，最高的 2 个字节 F8BFH 落在空闲字节上。

调用 proc1() 前：

```
&x        01 01 00 00    x = 257
&x+4 (&z) 02 00           z = 2
&x+6      00 00           空闲
```

调用 proc1() 后：

```
&x        00 00 00 00    x = 0
&x+4 (&z) 00 00           z = 0
&x+6      F8 BF           空闲
```

打印结果：`x=0,z=0`。

若第 3 行改为 “short y=1, z=2;”，y 有了初值，也变成强符号，x、y、z 三个变量在 .data 节中依次相邻存放：x 占 4 个字节，y 占 2 个，z 占 2 个。proc1() 写入的 8 个字节中，低 4 个字节覆盖 x，中间 2 个字节覆盖 y，最高的 2 个字节 F8BFH 落在 z 上，z 的内容变为 BFF8H，最高位为 1，按带符号的 short（补码）解释是 -16392（`0x10000 - 0xBFF8 = 0x4008 = 16392`）。

```
调用前                     调用后
&x         01 01 00 00     &x         00 00 00 00
&x+4 (&y)  01 00           &x+4 (&y)  00 00
&x+6 (&z)  02 00           &x+6 (&z)  F8 BF
```

打印结果：`x=0,z=-16392`。

**(3)**
把 proc1.c 第 1 行改成带 static 属性的定义：

```c
static double x;
```

这样 proc1.c 中的 x 成为本地符号，链接器不再把它和 main.c 中的全局符号 x 关联到同一个地址，两个 x 各自有独立的空间。proc1() 只写自己的 x，main.c 中的 x 和 z 保持不变，程序输出 `x=257,z=2`。变量的名字和数据类型都没有改变。

## 习题 6（3）

**题目**：以下每一小题给出了两个源程序文件，它们被分别编译生成可重定位目标模块 m1.o 和 m2.o。在模块 mj 中对符号 x 的任意引用与模块 mi 中定义的符号 x 关联记为 REF(mj.x) → DEF(mi.x)。请在下列空格处填写模块名和符号名，以说明给出的引用符号所关联的定义符号，若发生链接错误则说明其原因，若从多个定义符号中任选则给出全部可能的定义符号，若是局部变量则说明不存在关联。

m1.c：

```c
int p1(void);
int p1;
int main()
{
    int x=p1();
    return x;
}
```

m2.c：

```c
int x=10;
int main;
int p1()
{
    main=1;
    return x;
}
```

**解答**

```
① REF(m1.main) → DEF()m1中不存在对main的引用
② REF(m2.main) → DEF(m1.main)
③ REF(m1.p1)   → DEF(m2.p1)
④ REF(m1.x)    → DEF()x是局部变量，不存在关联
⑤ REF(m2.x)    → DEF(m2.x)
```

## 习题 8

**题目**：图 5.32 中给出了用 OBJDUMP 显示的某个可执行文件的程序头表的部分信息，其中，可读写数据段（Read/write data segment）的信息表明，该数据段对应虚拟存储空间中起始地址为 0x8049448、长度为 0x104 个字节的存储区，其数据来自可执行文件中从偏移地址 0x448 开始的 0xe8 个字节。这里，可执行文件中的数据长度和虚拟地址空间中的存储区大小之间相差了 28 字节。请解释可能的原因。

图 5.32（某可执行文件程序头表的部分内容）：

```
Read-only code segment
LOAD off    0x00000000 vaddr 0x08048000 paddr 0x08048000 align 2**12
     filesz 0x00000448 memsz 0x00000448 flags r-x

Read/write data segment
LOAD off    0x00000448 vaddr 0x08049448 paddr 0x08049448 align 2**12
     filesz 0x000000e8 memsz 0x00000104 flags rw-
```

**解答**

可读写数据段由各目标模块的 .data 节和 .bss 节合并而成，但两者在可执行文件中的处理方式不同。.data 节中是已初始化且初值不为 0 的全局变量和静态变量，初值必须保存在文件中，对应程序头表中的 filesz=0xe8；.bss 节中是未初始化或初始化为 0 的全局变量和静态变量，它们需要的初值全是 0，因此不必在文件中保存任何内容，只在节头表中记录该节的大小，加载时由加载器在存储器中分配空间并清 0。

filesz 是该段在文件中所占的字节数，memsz 是该段在存储器中所占的字节数，两者之差就是 .bss 节的大小：`0x104 - 0xe8 = 0x1c = 28`。即程序中有 28 字节的未初始化（或初始化为 0）变量，它们占用存储器空间但不占用文件空间，位于存储器中该段的末尾，起始地址为 `0x8049448 + 0xe8 = 0x8049530`。

对照同图中的只读代码段：它包含的各节在文件中都有实际内容，没有 .bss 这种只在存储器中出现的部分，所以 filesz 与 memsz 相等（均为 0x448）。可见 filesz 与 memsz 之差只能来自 .bss。

## 习题 9

**题目**：假设 a 和 b 是可重定位文件或静态库文件，a → b 表示 b 中定义了一个被 a 引用的符号。对于以下每一小题出现的情况，给出一个最短命令行（含有最少数量的可重定位文件或静态库文件参数），使链接器能够解析所有的符号引用。

（1）`p.o → libx.a → liby.a`
（2）`p.o → libx.a → liby.a` 同时 `liby.a → libx.a`
（3）`p.o → libx.a → liby.a → libz.a` 同时 `liby.a → libx.a → libz.a`

**解答**

**(1)**

`gcc -static -o p p.o libx.a liby.a`

**(2)**

`gcc -static -o p p.o libx.a liby.a libx.a`

**(3)**

`gcc -static -o p p.o libx.a liby.a libx.a libz.a`

## 习题 11

**题目**：图 5.20 给出了图 5.9b 中 swap.c 对应的 swap.o 中 .text 节和 .rel.text 节的内容，图中显示 .text 节中共有 6 处需重定位。假定链接后生成的可执行文件中 buf 和 bufp0 的存储地址分别是 0x80495c8 和 0x80495d0，bufp1 的存储地址位于 .bss 节的开始，为 0x8049620。根据对图 5.20 的分析，仿照例子填写表 5.3，指出各个重定位的符号名、相对于 .text 节起始位置的位移、指令所在行号、重定位类型、重定位前的内容、重定位后的内容。

图 5.20（swap.o 中的 .text 节和 .rel.text 节的内容。原书里要重定位的 4 个字节是加粗的，这里没法加粗，位置看紧跟在指令后面的重定位表项；行末括号里是原书右侧大括号标出的对应语句，其中原书印成 bufp() 的应是 bufp0）：

```
 1  Disassembly of section .text:
 2  00000000 <swap>:
 3     0: 55                    push   %ebp
 4     1: 89 e5                 mov    %esp,%ebp
 5     3: 83 ec 10              sub    $0x10,%esp
 6     6: c7 05 00 00 00 00 04  movl   $0x4,0x0
 7     d: 00 00 00
 8              8: R_386_32  .bss
 9              c: R_386_32  buf                 （第 6～9 行：bufp1=&buf[1]）
10    10: a1 00 00 00 00        mov    0x0,%eax
11             11: R_386_32  bufp0
12    15: 8b 00                 mov    (%eax),%eax
13    17: 89 45 fc              mov    %eax,-0x4(%ebp)  （第 10～13 行：temp=*bufp0）
14    1a: a1 00 00 00 00        mov    0x0,%eax
15             1b: R_386_32  bufp0
16    1f: 8b 15 00 00 00 00     mov    0x0,%edx
17             21: R_386_32  .bss
18    25: 8b 12                 mov    (%edx),%edx
19    27: 89 10                 mov    %edx,(%eax)      （第 14～19 行：*bufp0=*bufp1）
20    29: a1 00 00 00 00        mov    0x0,%eax
21             2a: R_386_32  .bss
22    2e: 8b 55 fc              mov    -0x4(%ebp),%edx
23    31: 89 10                 mov    %edx,(%eax)      （第 20～23 行：*bufp1=temp）
24    33: c9                   leave
25    34: c3                   ret
```

**解答**

表 5.3（第 1 行是教材给出的例子）：

| 序号  | 符号名          | 位移   | 指令所在行号 | 重定位类型    | 重定位前的内容    | 重定位后的内容   |
| --- | ------------ | ---- | ------ | -------- | ---------- | --------- |
| 1   | bufp1 (.bss) | 0x8  | 6～7    | R_386_32 | 0x00000000 | 0x8049620 |
| 2   | buf          | 0xc  | 6~7    | R_386_32 | $0x4       |           |
| 3   | bufp0        | 0x11 |        | R_386_32 |            |           |
| 4   | bufp0        | 0x1b |        | R_386_32 |            |           |
| 5   | bufp1(.bss)  | 0x21 |        | R_386_32 |            |           |
| 6   | bufp1(.bss)  | 0x2a |        | R_386_32 |            |           |

*（表格下面写出每处的计算过程，以及重定位后对应的指令）*
