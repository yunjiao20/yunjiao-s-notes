---
tags:
  - 2026/12/20
---
当看到此样 C 伪代码是应注意到可能可以简化为 `switch-case` 语句 [[#ghidra C伪代码]]


以前因为好奇 gcc 上 switch-case 语句的实现原理而进行逆向，因为跟现在正在搞得 [[ciscn_2019_es_1]] 有关，这里小记一下

编写简单的 C 程序 `switch_case_test.c` 进行测试
```C
# include <stdio.h>

int main () {

    int num;
    printf("Give me a num: ");
    scanf("%d", &num);

    switch (num) {
        case 1:
        case 2:
            printf("num is 1 or 2\n");
            break;
        case 3:
            printf("num is 3\n");
            break;
        case 4:
            printf("num is 4\n");
            break;
        default:
            printf("not in 1 to 4");
    }

    return 0;
}
```
我设想中 `switch-case` 处生成的汇编应该是这样的：
```ASM(intel)
; 我设想的 switch case

... ... 省略 scanf 之前的汇编 ... ...
            call scanf    ; scanf("%d", &num);

            mov  eax, dword [rbp - 4]    ; num，将 num 放在 eax 方便 cmp 比较
            cmp  eax, 1
            je   case_1
            cmp  eax, 2
            je   case_2
            cmp  eax, 3
            je   case_3
            cmp  eax, 4
            je   case_4
            jne  default
case_1:     nop
case_2:     lea  rdi, str.num_is_1_or_2
            call puts    ; printf("num is 1 or 2\n")
            jmp  end     ; break
case_3:     lea  rdi, str.num_is_3
            call puts    ; printf("num is 3")
            jmp  end     ; break
case_4:     lea  rdi, str.num_is_4
            call puts    ; printf("num is 3")
            jmp  end     ; break
default:    lea  rdi, str.not_in_1_to_4
            call puts    ; printf("num is 3")
case_end:   leave
            ret
```
而实际上，gcc 默认的优化会把汇编优化为这样（radare2 反汇编）
```
; main
        ; ... ... 省略 ... ...
        call sym.imp.__isoc23_scanf ;[1]    ; scanf("%d", &num)
        mov eax, dword [rbp - 4]            ; num
        cmp eax, 4
        je p4            ; if num == 4
        cmp eax, 4
        jg pn            ; if num > 4
        cmp eax, 2
        jg cmp3          ; if num > 2
        test eax, eax
        jg p1_2          ; if num > 0
        jmp pn           ; else
cmp3:   cmp eax, 3
        je p3            ; if num == 3
        jmp pn           ; else
p1_2:   lea rax, str.num_is_1_or_2    ; 0x2017 ; "num is 1 or 2"
        mov rdi, rax
        call sym.imp.puts           ;[2]
        jmp end          ; break
p3:     lea rax, str.num_is_3       ; 0x2025 ; "num is 3"
        mov rdi, rax
        call sym.imp.puts           ;[2]
        jmp end          ; break
p4:     lea rax, str.num_is_4       ; 0x202e ; "num is 4"
        mov rdi, rax
        call sym.imp.puts           ;[2]
        jmp end          ; break
pn:     lea rax, str.not_in_1_to_4    ; 0x2037 ; "not in 1 to 4"
        mov rdi, rax
        mov eax, 0
        call sym.imp.printf         ;[3]
end:    mov eax, 0
        leave
        ret                        
```
###### ghidra C伪代码
所以在使用 `ghidra` 反汇编成 C 伪代码时变成了这样，`switch-case`变为一堆可读性很低的`if`导致失真。**==🔴下次看到类似C伪代码时应注意到这应该可以简化为 `switch-case`==
```C
undefined8 main(void)

{
  int local_c;
  
  printf("Give me a num: ");
  __isoc23_scanf(&DAT_00102014,&local_c);
  if (local_c == 4) {
    puts("num is 4");
    return 0;
  }
  if (local_c < 5) {
    if (local_c < 3) {
      if (0 < local_c) {
        puts("num is 1 or 2");
        return 0;
      }
    }
    else if (local_c == 3) {
      puts("num is 3");
      return 0;
    }
  }
  printf("not in 1 to 4");
  return 0;
}
```