---
tags:
  - 2026/9/10
  - ASM
---
Intel和AT&T汇编语法的差别[[asm汇编(x86)#Intel汇编语法 与 AT&T汇编语法]]

- [[#add]]
- [[#cmp]]
- [[#]]
- [[#imul]]
- [[#jmp]]
- [[#je]]
- [[#jne]]
- [[#jg]]
- [[#leave]]
- [[#mov]]
- [[#ret]]
- [[#test]]

### 汇编指令


###### add
| 操作类型    | Intel 语法                   | AT&T 语法                         |     |
| ------- | -------------------------- | ------------------------------- | --- |
| 寄存器加立即数 | add eax, 10 （EAX=EAX+10）   | add $10, %eax （EAX=EAX+10）      |     |
| 寄存器加寄存器 | add eax, ebx （EAX=EAX+EBX） | add %ebx, %eax （EAX=EAX+EBX）    |     |
| 内存加立即数  | add dword ptr [count], 1   | addl $1, (%eax) （EAX指向的内存值+1）   |     |
| 寄存器加内存  | add eax, dword ptr [ebx]   | addl (%ebx), %eax （EAX=EAX+内存值） | ‌‌  |
Intel和AT&T汇编语法的差别[[asm汇编(x86)#Intel汇编语法 与 AT&T汇编语法]]
- 两个操作数不能都是内存地址‌
- **操作数大小必须匹配**‌（如不能把 8 位立即数加到 32 位寄存器上）
- 段寄存器不能参与加法运算
- **影响标志位**‌：`add` 会更新 `CF（进位）、OF（溢出）、ZF（零）、SF（符号）、PF（奇偶）和 AF（辅助进位）` 这些标志寄存器
###### cmp
`cmp eax ebx  ; Intel`
标志位寄存器就是储存标志位。`cmp`比较两个寄存器或者内存中的值，如果两个值相等，那么 ZF（零标志位）就会被置为 1，如果两个值不相等，那么 ZF 就会被置为 0（实际上，‌cmp用第一个操作数减去第二个操作数，只影响标志位，不保存结果）（来源：[hello-ctf.com](https://hello-ctf.com/hc-pwn/Asm_x86/)）

实际上，cmp可以影响几乎所有算术类标志位

| 标志位      | 含义          | cmp何时置1                        |
| -------- | ----------- | ------------------------------ |
| ZF 零标志位  | 减结果为0       | 当 `a == b` 时为`1`（相等，a-b=0）     |
| CF 进位/借位 | 无符号借位       | 无符号数 `a < b` （此时 a-b < 0，需要借位） |
| SF 符号标志  | 计算结果最高位为`1` | 有符号数最高位为`1`时，此数为负数，SF置`1`      |
| OF 溢出标志  | 有符号溢出       | 有符号减法发生溢出                      |
| AF 辅助进位  |             |                                |
| PF 奇偶标志  |             |                                |

###### div
无符号除法，如`div %rcx ;  AT&T语法`。被除数为`RDX:RAX`组成的128位数（`RDX`和`RAX`各有64位，合起来看作一个128位数），除以`RCX`（上面语句中的`%rcx`）。结果商存入`RAX`，余数存入`RDX`
###### imul
有符号乘法，如`imul $0x10,%rax,%rax    ; AT&T语法`相当于`RAX = RAX × 16`
###### jmp
‌无条件跳转指令，让程序直接跳到指定地址继续执行
###### je
`je 0x12345678  ; Intel`
`JUMP IF EQUAL`，即相等就跳转，其等价于 `JUMP IF ZF = 1`。如`je 0x12345678`，如果 ZF（零标志位） 标志位为 1，就跳转到 0x12345678 这个地址（来源：[hello-ctf.com](https://hello-ctf.com/hc-pwn/Asm_x86/)）

在`je`前使用[[#cmp]]比较，修改零标志位ZF的值（当两数相等，cmp将ZF置为1）。然后使用`je`，使两数相等时跳转
###### jne
与[[#je]]相反，不相等就跳转。
###### jl
`Jump if Less` 有符号数小于时跳转，即左操作数小于右操作数，判断  `SF ≠ OF（符号标志和溢出标志不同）`
###### jg
`Jump if Greater`，大于时跳转，用于有符号数。无符号数用 `ja（Jump if Above）`。
`jg` 比较 `ZF=0` 且 `SF=OF`（请查看[[#cmp]]处的标志位表），即**前一次比较的左操作数大于右操作数**，一般跟在 [[#cmp]]（执行减法并更新标志位） 或 [[#test]] 之后

如`test eax, eax; jg` :   [[switch-case#test-jg]]
###### jng
`Jump if Not Greater` 有符号数‌不大于时跳转，即左操作数小于等于右操作数(left <= right)，与[[#jg]]相反。
判断 `ZF = 1 或 SF ≠ OF` 时跳转
###### leave
相当于`mov rsp, rbp; pop rbp`
###### mov
把数据从源位置复制到目标位置，源位置的值不变。如`mov rsp rbp` (Intel)将rbp中的值复制到rsp中，`movl %eax, %ebx` (AT&T)将eax 的值复制到 ebx（`l`意味移动4字节）
###### ret
相当于`pop rip`
###### test
test 对两个操作数做按位与运算（AND），丢弃结果，更新标志位（按位与结果为0则使零标志位`ZF=1`，否则`ZF=0`；符号标志位`SF`为结果的最高位；清零`CF` 和 `OF`）。
常用于：
- **检查是否为零**‌：如 `test eax, eax`，仅当 eax 为 0 时结果为0（使 ZF = 1），配合 `JZ/JNZ` 实现条件跳转。
- ‌**测试特定位**‌：如 `test al, 01h` 检查最低位是否为 1