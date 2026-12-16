## 习题 3

**(1)** 是在 IA-32 系统中生成的。一是用到的寄存器全是 32 位（EAX、EBX、ECX、EDX、ESI、EDI、EBP），指令后缀都是 `l`；二是三个入口参数都从栈上取，地址依次是 `8(%ebp)`、`12(%ebp)`、`16(%ebp)`，相邻参数间隔 4 字节，说明指针占 4 字节、参数全部通过栈传递。x86-64 中指针占 8 字节，前三个指针参数会分别放在 RDI、RSI、RDX 里，不会这样取参数。

**(2)** 当前栈帧底部由 EBP 指示：`R[ebp]` 中是 EBP 的旧值，`R[ebp]+4` 中是返回地址，调用者压入的实参从 `R[ebp]+8` 开始依次存放。所以三个实参所在存储单元的地址是：

| 实参 | 存放地址 |

|------|----------|
| xptr | `R[ebp]+8` |
| yptr | `R[ebp]+12` |
| zptr | `R[ebp]+16` |

**(3)** 第 1～3 行把三个指针取到 EAX、EBX、ECX；第 4～6 行把 `*yptr`、`*zptr`、`*xptr` 三个值先全部读到 EDX、ESI、EDI 中；第 7～9 行再依次写回：`*yptr` 得到原来的 `*xptr`，`*zptr` 得到原来的 `*yptr`，`*xptr` 得到原来的 `*zptr`。

```c

void func(int *xptr, int *yptr, int *zptr) {

int tx = *xptr, ty = *yptr, tz = *zptr;

*yptr = tx;

*zptr = ty;

*xptr = tz;

}

```

函数的功能是让三个指针所指的整数循环交换一圈（x→y→z→x）。三个值必须先全部读出再写回，否则两个指针指向同一个变量时结果就不对了。

## 习题 4

**(1)** 参数位置：x 在 `8(%ebp)`，y 在 `12(%ebp)`，z 在 `16(%ebp)`，k 在 `20(%ebp)`。

```asm

1 movl 12(%ebp), %ecx ; ECX ← y

2 sall $8, %ecx ; ECX ← y << 8

3 movl 8(%ebp), %eax ; EAX ← x

4 movl 20(%ebp), %edx ; EDX ← k

5 imull %edx, %eax ; EAX ← x * k

6 movl 16(%ebp), %edx ; EDX ← z

7 andl $65520, %edx ; EDX ← z & 65520（65520 就是 0xFFF0，把 z 的低 4 位清零）

8 addl %ecx, %edx ; EDX ← (z & 65520) + (y << 8)

9 subl %edx, %eax ; EAX ← x*k − [(z & 65520) + (y << 8)]

```

最后一条指令是减法，被减数是 `x * k`，减数是 `(z & 65520)` 与 `y << 8` 之和，所以缺失的部分是：

```c

int v = x * k - ((z & 65520) + (y << 8));

```

**(2)** x86-64 下四个参数依次放在 EDI、ESI、EDX、ECX 中：

```asm

1 sall $8, %esi ; y << 8

2 movl %edi, %eax ; EAX ← x

3 imull %ecx, %eax ; EAX ← x * k

4 andl $65520, %edx ; z & 65520

5 addl %esi, %edx ; (z & 65520) + (y << 8)

6 subl %edx, %eax ; 相减，结果在 EAX 中

```

x86-64 版本的性能更好。IA-32 版本有 9 条指令，其中 4 条是到栈上取参数的 `movl`；x86-64 版本只有 6 条，参数本来就在寄存器里，执行过程中不访问存储器（`movl %edi, %eax` 是寄存器之间的传送）。另外 IA-32 的调用者在调用前还要执行 4 条 `pushl`，x86-64 不需要。所以 x86-64 版本指令更少、代码更短、执行更快，两者的计算结果相同。

## 习题 8

**(1)**

```asm

1 movw 8(%ebp), %bx ; BX ← x

2 movw 12(%ebp), %si ; SI ← y

3 movw 16(%ebp), %cx ; CX ← k

4 .L1: ; 循环开始

5 movw %si, %dx ; DX ← y

6 movw %dx, %ax ; AX ← y，作为被除数的低 16 位

7 sarw $15, %dx ; DX ← y 的符号扩展（y ≥ 0 为 0x0000，y < 0 为 0xFFFF）

8 idiv %cx ; AX ← y / k 的商，DX ← y % k 的余数

9 imulw %dx, %bx ; BX ← x * (y % k)，即新的 x

10 decw %cx ; CX ← k − 1，即新的 k

11 testw %cx, %cx ; CX 不变；按 k − 1 的值设置标志

12 jle .L2 ; k − 1 ≤ 0 则跳出循环

13 cmpw %cx, %si ; SI 不变；按 y − (k − 1) 的结果设置标志

14 jg .L1 ; y > k − 1 则回到循环开头

15 .L2:

16 movswl %bx, %eax ; EAX ← x 符号扩展成 int，作为返回值

```

**(2)** 过程体用到 EBX、ESI、ECX、EDX 和 EAX。其中 EBX、ESI 是被调用者保存寄存器，EAX、ECX、EDX 是调用者保存寄存器。过程体改写了 EBX 和 ESI，而调用者并不认为这两个寄存器会被破坏，所以准备阶段必须把 EBX、ESI 压栈保存，返回前再恢复；EBP 作为帧指针也要在准备阶段用 `pushl %ebp` 保存。EAX、ECX、EDX 不需要保存。

**(3)** `idiv %cx` 是 16 位除法，被除数规定放在 DX 和 AX 两个寄存器中，DX 是高 16 位。y 是带符号的 short，只放在 AX 里，高 16 位 DX 需要补成 y 的符号扩展。算术右移 15 位后，DX 里剩下的正好是 15 个符号位：y ≥ 0 时为 0x0000，y < 0 时为 0xFFFF，这样 DX:AX 合起来就是 32 位的 y。如果换成逻辑右移，负数会被当成一个很大的正数去做除法，商和余数都不对，商超出 16 位可表示的范围时还会产生除法异常。

**(4)** x86-64 下 x 在 DI、y 在 SI、k 在 DX。y 和 x 可以留在原处，只要把 k 挪到 CX（DX 要留给除法指令用）：

```asm

1 movw %dx, %cx ; CX ← k

2 .L1:

3 movw %si, %dx ; DX ← y

4 movw %dx, %ax ; AX ← y

5 sarw $15, %dx ; DX ← y 的符号扩展

6 idiv %cx ; AX ← y / k，DX ← y % k

7 imulw %dx, %di ; DI ← x * (y % k)

8 decw %cx ; k ← k − 1

9 testw %cx, %cx

10 jle .L2

11 cmpw %cx, %si

12 jg .L1

13 .L2:

14 movswl %di, %eax ; 返回 (int)x

```

这个版本没有用到被调用者保存寄存器，不需要保存和恢复寄存器。

## 习题 10

```asm

1 movl 8(%ebp), %eax ; EAX ← x

2 addl $3, %eax ; EAX ← x + 3

3 cmpl $7, %eax ; 将 x + 3 与 7 比较

4 ja .L7 ; 若 x + 3 > 7（无符号比较）则转 .L7（default 部分）

5 jmp *.L8(, %eax, 4) ; 否则按跳转表的第 x + 3 项跳转

```

**(1)** 执行第 2 行后 EAX 中是 `x + 3`，它就是跳转表的下标。合法下标是 0～7，跳转表 `.L8` 也正好有 8 项，所以 x 的取值范围是 −3～4，标号最小取 −3，最大取 4。把表项和 x 对应起来：

| x | −3 | −2 | −1 | 0 | 1 | 2 | 3 | 4 |

|---|---|---|---|---|---|---|---|---|

| 表项 | .L7 | .L2 | .L2 | .L3 | .L4 | .L5 | .L7 | .L6 |

其中 x = −2 和 x = −1 跳到同一处 .L2，x = 0、1、2、4 各跳到一段代码，x = −3 和 x = 3 的表项都是 .L7，也就是 default 的代码。

**(2)** 执行 default 分支有两种情况。一种是 x 超出 −3～4 的范围（x < −3 或 x > 4），由第 4 行的 `ja` 跳到 .L7；另一种是 x 等于 −3 或 3，它们的表项本身就是 .L7。执行同一个 case 分支的标号是 −2 和 −1，两者共用 .L2 这段代码。

## 习题 11

**(1)** 四条线索：

- `movl 20(%ebp), %edx` 取出的是 p，它是第 4 个参数，所以参数顺序是 a、b、c、p。p 用 4 字节取出，是指针。

- `movsbw 8(%ebp), %ax`：从 a 取 1 字节并做符号扩展，所以 a 是带符号的 char。

- `movw %ax, (%edx)`：向 p 所指单元写入 2 字节，所以 p 是 `short *`。

- `movzwl 12(%ebp), %eax` 和 `movzwl 16(%ebp), %ecx`：b、c 各取 2 字节并做零扩展，所以都是 unsigned short。

b、c 相乘时先被提升为 int，结果也是 int，从 EAX 返回，所以返回类型是 int。原型为：

```c

int test(char a, unsigned short b, unsigned short c, short *p);

```

**(2)** x86-64 下 a 在 DIL，b 在 SI，c 在 DX，p 在 RCX：

```asm

1 movsbw %dil, %ax ; AX ← (short)a

2 movw %ax, (%rcx) ; *p = a

3 movzwl %si, %eax ; EAX ← b

4 movzwl %dx, %edx ; EDX ← c

5 mull %edx ; EDX:EAX ← b * c，结果在 EAX 中

```

## 习题 12

进入 funct 时 `R[esp] = 0xbc000020`，`R[ebp] = 0xbc000030`。

**(1) EBP 的内容**

| 时刻 | EBP | 原因 |

|------|-----|------|

| 执行第 3 行后 | `0xbc00 001c` | 第 2 行 pushl 后 `R[esp] = 0xbc00001c`，第 3 行把它赋给 EBP |

| 执行第 10 行后 | `0xbc00 001c` | call 指令不改 EBP |

| 执行第 13 行后 | `0xbc00 0030` | leave 中的 popl 把旧值弹回 EBP |

**(2) ESP 的内容**

| 时刻 | ESP | 原因 |

|------|-----|------|

| 执行第 3 行后 | `0xbc00 001c` | 与 EBP 相同 |

| 执行第 10 行后 | `0xbc00 fff0` | 第 4 行 `subl $40` 后为 `0xbc00001c − 0x28 = 0xbc00fff4`，call 再压入 4 字节返回地址 |

| 执行第 13 行后 | `0xbc00 0020` | leave 先令 `R[esp] = R[ebp] = 0xbc00001c`，popl 后再加 4 |

**(3)** 第 5～8 行是把 scanf 的两个指针参数放到栈上：`leal -4(%ebp)` 的结果放在 `4(%esp)`，是 scanf 的第 2 个参数，对应第一个 `%d`，即 x；`leal -8(%ebp)` 的结果放在 `8(%esp)`，是第 3 个参数，对应 y。所以 x 的地址是 `R[ebp] − 4 = 0xbc000018`，y 的地址是 `R[ebp] − 8 = 0xbc000014`。

**(4)** 执行第 10 行指令后的栈帧如下（低地址在上）：

```

地址（低地址在上） 内容 含义

0xbc00 fff0 第 11 行指令的地址 返回 scanf 的地址（call 压入） ← ESP

0xbc00 fff4 0x804 c000 scanf 的参数 1：格式串 "%d %d" 的地址

0xbc00 fff8 0xbc00 0018 scanf 的参数 2：&x

0xbc00 fffc 0xbc00 0014 scanf 的参数 3：&y

0xbc00 0000 ~ 0010 （未使用） 局部变量区中空着的 20 字节（5 个双字）

0xbc00 0014 20（scanf 执行后） 局部变量 y

0xbc00 0018 15（scanf 执行后） 局部变量 x

0xbc00 001c 0xbc00 0030 EBP 的旧值 ← EBP

0xbc00 0020 返回地址 返回调用者

```

## 习题 17

**L、M、N 的值**：数组按行优先存放，元素地址的计算公式是 `&a[i][j][k] = a + 4 * (i * M * N + j * N + k)`。汇编代码里下标的计算过程：

| 行 | 计算 | 结果 |

|----|------|------|

| 3 | `9 * j` | `9j` |

| 4～6 | `64 * i − i` | `63i` |

| 7～8 | 再加 j 项和 k | `63i + 9j + k` |

第 9 行按 `a + 4 * (63i + 9j + k)` 取数，与公式对照可得 `N = 9`，`M * N = 63`，所以 `M = 7`。第 12 行返回 4536，它就是 `sizeof(a) = 4 * L * M * N = 4 * 63 * L`，所以 `L = 18`。

**x86-64 汇编代码**：i 在 EDI，j 在 ESI，k 在 EDX，dst 在 RCX。EDX 要用作临时寄存器，所以先把 k 挪到 R8D：

```asm

1 movl %edx, %r8d ; R8D ← k

2 leal (%rsi,%rsi,8), %edx ; EDX ← 9j

3 movl %edi, %eax ; EAX ← i

4 sall $6, %eax ; EAX ← 64i

5 subl %edi, %eax ; EAX ← 63i

6 addl %eax, %edx ; EDX ← 63i + 9j

7 addl %r8d, %edx ; EDX ← 63i + 9j + k

8 movl a(,%rdx,4), %eax ; EAX ← a[i][j][k]

9 movl %eax, (%rcx) ; *dst ← EAX

10 movl $4536, %eax ; 返回 sizeof(a)

```

## 习题 20

联合体的各个成员都从偏移 0 开始，所以各分量的偏移量是：s1.x 为 0，s1.y 为 4，s1.z 为 6；s2.a 为 0，s2.b 为 4，s2.p 为 8。

| 表达式 EXPR | TYPE 类型 | 汇编指令序列 |

|-------------|-----------|--------------|

| uptr->s1.y | short | `movw 4(%eax), %ax`<br>`movw %ax, (%edx)` |

| &uptr->s1.z | short * | `leal 6(%eax), %eax`<br>`movl %eax, (%edx)` |

| uptr->s2.a | short * | `movl %eax, (%edx)` |

| uptr->s2.a[uptr->s2.b] | short | `movl 4(%eax), %ecx`<br>`movw (%eax,%ecx,2), %ax`<br>`movw %ax, (%edx)` |

| *uptr->s2.p | char | `movl 8(%eax), %eax`<br>`movsbl (%eax), %eax`<br>`movb %al, (%edx)` |

说明：`uptr->s2.a` 是数组名，在表达式里就是首元素地址，等于 uptr 本身，直接把 EAX 存过去即可。最后一行 TYPE 是 char，所以向 dst 写回时用 `movb` 写 1 个字节。

## 习题 21

| 结构体 | 平台 | 各成员偏移量 | 总大小/B | 对齐要求/B |

|--------|------|--------------|----------|------------|

| S1 | IA-32、x86-64 | s: 0，c: 2，i: 4，d: 8 | 12 | 4 |

| S2 | IA-32、x86-64 | i: 0，s: 4，c: 6，d: 7 | 8 | 4 |

| S3 | IA-32、x86-64 | c: 0，s: 2，i: 4，d: 8 | 12 | 4 |

| S4 | IA-32、x86-64 | s: 0，c: 6 | 8 | 2 |

| S5 | IA-32 | c: 0，s: 4，i: 8，d: 12，e: 16 | 24 | 4 |

| S5 | x86-64 | c: 0，s: 8，i: 16，d: 20，e: 24 | 32 | 8 |

| S6 | IA-32 | c: 0，s: 36，d: 40 | 44 | 4 |

| S6 | x86-64 | c: 0，s: 40，d: 48 | 56 | 8 |

S1～S4 里只有 short、char、int，两种平台上大小和对齐都一样，所以结果相同。S5、S6 含指针，IA-32 下指针 4 字节、double 只要求 4 字节对齐；x86-64 下指针 8 字节、按 8 字节对齐，double 也按 8 字节对齐，所以结果不同。S6 中 S1 的大小是 12 字节，`c[3]` 占 36 字节：IA-32 下 s 紧跟在 36 处，x86-64 下要补 4 字节凑到 40，最后总大小再补到 8 的倍数 56。

## 习题 24

- 参数顺序：c 在 EDI，是第 1 个参数；a 在 RSI，是第 2 个；b 在 RDX，是第 3 个。即顺序为 (c, a, b)。

- c：第 2 行直接用 `addl` 把它当作 32 位数相加，没有扩展指令，所以是 32 位，带符号、无符号都有可能。

- b：`addl (%rdx), %edi` 和 `movl %edi, (%rdx)` 说明 `*b` 是 32 位。第 4 行 `movslq` 把新的 `*b` 符号扩展到 64 位后再加到 `*a` 上，说明 `*b` 是带符号数，所以 b 只能是 `int *`。

- a：第 5 行 `addq` 对 8 字节做加法，`*a` 是 64 位整数，a 可以是 `long *` 或 `unsigned long *`。

- 过程没有设置返回值，返回类型是 void。

4 种合理的原型：

```c

void abc(int c, long *a, int *b);

void abc(unsigned c, long *a, int *b);

void abc(int c, unsigned long *a, int *b);

void abc(unsigned c, unsigned long *a, int *b);

```

## 习题 26

**LEN 的值**：`mov 0xc8(%ecx), %eax` 取的是 `sptr->r_data`，所以 r_data 的偏移量是 `0xc8 = 200`。它等于 l_data 的 4 字节加上 x 数组的大小 `28 * LEN`（28 的来源见下），`200 − 4 = 196 = 28 * 7`，所以 `LEN = 7`。

**line_struct 的声明**：

```c

typedef struct {

unsigned idx; /* 偏移 0，4 字节 */

unsigned a[6]; /* 偏移 4，每个元素 4 字节，共 24 字节 */

} line_struct; /* 总大小 28 字节 */

```

推断过程：

- `imul $0x1c, %eax, %ebx` 计算的是 `28 * i`，这是 `sptr->x[i]` 相对 x 首地址的距离，所以每个 line_struct 是 `0x1c = 28` 字节。

- `add 0x4(%ecx,%ebx,1), %edx`：地址 `sptr + 28i + 4` 就是 `&sptr->x[i]`（l_data 占前 4 字节），从它的偏移 0 处取 4 字节作下标，说明 idx 在偏移 0、占 4 字节。

- 最后一条 `mov %eax, 0x8(%ecx,%edx,4)`：前面已算出 `R[edx] = 7i + idx`，所以目标地址是 `sptr + 8 + 28i + 4*idx`，即 `&x[i] + 4 + 4*idx`，说明 a 从偏移 4 开始、每个元素 4 字节。数组占 `28 − 4 = 24` 字节，共 6 个元素。

idx 和 a 的元素只能确定是 4 字节的整数类型，带符号还是无符号从汇编上看不出来，写成 `int` 也可以。