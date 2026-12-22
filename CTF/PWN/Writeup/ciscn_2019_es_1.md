---
tags:
  - 2026/12/19
  - pwn
  - heap
---
# ciscn_2019_es_1



# 下载编译glibc-2.29
---
在 [ctf2](https://ctf2.dasctf.com) 下载了题目 `ciscn_2019_es_1`，我放在当前的 `附件` 目录下（`./附件/ciscn_2019_es_1`）。运行题目 `ciscn_2019_es_1`
```shell
┌──(unknown㉿Kali-ThinkPad)-[~/Desktop/pwn]
└─$ ./ciscn_2019_es_1 
I hate 2.29 , can you understand me?
maybe you know the new libc
======================
How are you ~~~~
By the way,i don't want 996 !
1.Add a 996 info
2.Show info
3.Call that 996 compary!
4.I hate 996!
choice:
```
其中的 `I hate 2.29 , can you understand me?` 提示我们使用 `glibc 2.29`，我们需要下载并使用它
```Shell
# 根据 
# https://sourceware.org/glibc/manual/2.27/html_node/Tools-for-Compilation.html#1
# 中对于编译 GNU C lib 应有的工具，补全我的 Kali 可能没有的工具
~/Desktop/glibc/glibc-2.29 $ sudo apt update
~/Desktop/glibc/glibc-2.29 $ sudo apt install -y build-essential gawk bison texinfo

# 下载 glibc-2.29.tar.gz
~/Desktop/glibc/glibc-2.29 $ mkdir src && cd src   # 用来存放解压出来的 glibc 源码
~/Desktop/glibc/glibc-2.29/src $ wget https://ftp.gnu.org/gnu/glibc/glibc-2.29.tar.gz    # 下载 glibc-2.29
# 上面使用的是GNU官方的FTP，如果速度太慢可以使用国内镜像，这里我使用
#     wget -c https://mirrors.aliyun.com/gnu/glibc/glibc-2.29.tar.gz
# 在阿里云镜像下载
~/Desktop/glibc/glibc-2.29/src $ ls    # 确定已经下载
glibc-2.29.tar.gz

# 解压 glibc-2.29.tar.gz
~/Desktop/glibc/glibc-2.29/src $ tar -xzvf glibc-2.29.tar.gz
~/Desktop/glibc/glibc-2.29/src $ ls
glibc-2.29/    glibc-2.29.tar.gz
# 此时源码位于 ~/Desktop/glibc/glibc-2.29/src/glibc-2.29/

# glibc 不允许在源码目录内直接编译，必须在源码目录之外创建一个独立的 build 目录
~/Desktop/glibc/glibc-2.29/src $ cd ..
~/Desktop/glibc/glibc-2.29 $ mkdir build && cd build    # 存放编译过程中的中间文件

# 我们当前所处的 build 目录是编译过程中中间文件的存放地；最终的 libc.so.6 会被安装到 --prefix 所指向目录下的 lib/ 子目录中
# 把 --prefix 指向一个独立的安装目录 install，编译时会创建这个目录，并将 libc.so.6 安装
# 到这里
~/Desktop/glibc/glibc-2.29/build $ ../src/glibc-2.29/configure --prefix=~/Desktop/glibc/glibc-2.29/install
# 如果没问题的话，会在当前所处的 build 目录下生成 make 文件
~/Desktop/glibc/glibc-2.29/build $ ls
bits  config.h  config.log  config.make  config.status  Makefile

# 编译
# glibc 的体量很大，命令 nproc 返回cpu核数，这里 make -j$(nproc) 用所有 CPU 核心
# 并行编译，加速过程。因为这里 `--prefix` 指向的是家目录下的路径，所以不用 sudo
~/Desktop/glibc/glibc-2.29/build $ make -j$(nproc)
... ... 报错 ... ...
make[2]: *** [../Makerules:271: /home/unknown/Desktop/glibc/glibc-2.29/build/rtld-offsets.h] Error 1
make[2]: Leaving directory '/home/unknown/Desktop/glibc/glibc-2.29/src/glibc-2.29/csu'
make[1]: *** [Makefile:258: csu/subdir_lib] Error 2
make[1]: Leaving directory '/home/unknown/Desktop/glibc/glibc-2.29/src/glibc-2.29'
make: *** [Makefile:9: all] Error 2
# 这里报错了，这可能是因为 gcc 版本 >= 10，从 GCC 10 开始，默认行为改为 `-fno-common`，
# 这会导致 glibc 2.29 及更早版本在链接时出现“multiple definition”错误，进而导致 
# `rtld-offsets.h` 等目标文件生成失败
# 这里我的 gcc --version 显示 gcc (Debian 16.2.0-5) 16.2.0
#
# 重新配置 build 目录，在 configure 时通过使用 CFLAGS 参数加上 -fcommon
~/Desktop/glibc/glibc-2.29/build $ rm -r *    # 清空 build 目录
~/Desktop/glibc/glibc-2.29/build $ unset LD_LIBRARY_PATH  # 清空此变量，防止可能的影响
# 重新 configure
~/Desktop/glibc/glibc-2.29/build $ ../src/glibc-2.29/configure --prefix=~/Desktop/glibc/glibc-2.29/install CFLAGS="-fcommon -O2"
# 再次 make -j$(nproc)
~/Desktop/glibc/glibc-2.29/build $ make -j$(nproc)
```


```Shell
# 在 Kali 上使用 gcc (Debian 16.2.0-5) 16.2.0 尝试一整个上午都失败了 QAQ TwT ，
# 搭建一个 debian:bookworm 容器，使用其中较旧的 gcc-9 编译 glibc
sudo docker run --name glibc_make -it debian:bookworm bash
root@955355ebbe81:/# apt update

# # 根据 
# https://sourceware.org/glibc/manual/2.27/html_node/Tools-for-Compilation.html#1
# 中对于编译 GNU C lib 应有的工具，补全容器中可能没有的工具
root@955355ebbe81:/# apt update
root@955355ebbe81:/# apt install -y build-essential gawk bison texinfo



bullseye 已经失去支持，apt 不再维护，下载 debian:bookworm 好一些
经搭建测试，debian:bookworm apt 中只有 gcc-11 和 gcc-12，可能要手动编译 gcc-9，这一过程可能花费数小时
```
累了，先逆向吧









# 逆向
### ghidra逆向
---
使用 `ghidra` 逆向，以下为`ghidra` 逆向出的 `main` 函数及其调用的主要函数
##### ghidra main
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void main(void)

{
  long in_FS_OFFSET;
  int local_14;
  undefined8 local_10;
  
  local_10 = *(undefined8 *)(in_FS_OFFSET + 0x28);
  setbuf(stdin,(char *)0x0);
  setbuf(stdout,(char *)0x0);
  setbuf(stderr,(char *)0x0);
  puts("I hate 2.29 , can you understand me?");
  puts("maybe you know the new libc");
  do {
    while( true ) {
      while( true ) {
        menu();
        __isoc99_scanf(&DAT_001020d0,&local_14);
        getchar();
        if (local_14 != 2) break;
        show();
      }
      if (2 < local_14) break;
      if (local_14 == 1) {
        add();
      }
      else {
LAB_0010169d:
        puts("Wrong");
      }
    }
    if (local_14 != 3) {
      if (local_14 == 4) {
        puts("Jack Ma doesn\'t like you~");
                    /* WARNING: Subroutine does not return */
        exit(0);
      }
      goto LAB_0010169d;
    }
    call();
  } while( true );
}
```
##### ghidra menu
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void menu(void)

{
  long lVar1;
  long in_FS_OFFSET;
  
  lVar1 = *(long *)(in_FS_OFFSET + 0x28);
  puts("======================");
  puts("How are you ~~~~\nBy the way,i don\'t want 996 !");
  puts("1.Add a 996 info");
  puts("2.Show info");
  puts("3.Call that 996 compary!");
  puts("4.I hate 996!");
  printf("choice:");
  if (lVar1 != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```
##### ghidra show
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void show(void)

{
  long in_FS_OFFSET;
  int local_14;
  long local_10;
  
  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  puts("Please input the index:");
  __isoc99_scanf(&DAT_001020d0,&local_14);
  getchar();
  if (*(long *)(heap_addr + (long)local_14 * 8) != 0) {
    puts("name:");
    puts((char *)**(undefined8 **)(heap_addr + (long)local_14 * 8));
    puts("phone:");
    puts((char *)(*(long *)(heap_addr + (long)local_14 * 8) + 0xc));
  }
  puts("Done!");
  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```
##### ghidra add
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void add(void)

{
  undefined8 *puVar1;
  int iVar2;
  void *pvVar3;
  long in_FS_OFFSET;
  uint local_38 [10];
  long local_10;
  
  iVar2 = heap_number;
  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  if (0xc < heap_number) {
    puts("Enough!");
                    /* WARNING: Subroutine does not return */
    exit(0);
  }
  pvVar3 = malloc(0x18);
  *(void **)(heap_addr + (long)iVar2 * 8) = pvVar3;
  puts("Please input the size of compary\'s name");
  __isoc99_scanf(&DAT_001020d0,local_38);
  *(uint *)(*(long *)(heap_addr + (long)heap_number * 8) + 8) = local_38[0];
  puVar1 = *(undefined8 **)(heap_addr + (long)heap_number * 8);
  pvVar3 = malloc((ulong)local_38[0]);
  *puVar1 = pvVar3;
  puts("please input name:");
  read(0,(void *)**(undefined8 **)(heap_addr + (long)heap_number * 8),(ulong)local_38[0]);
  puts("please input compary call:");
  read(0,(void *)(*(long *)(heap_addr + (long)heap_number * 8) + 0xc),0xc);
  *(undefined1 *)(*(long *)(heap_addr + (long)heap_number * 8) + 0x17) = 0;
  puts("Done!");
  heap_number = heap_number + 1;
  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```
##### ghidra call
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void call(void)

{
  long in_FS_OFFSET;
  int local_14;
  long local_10;
  
  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  puts("Please input the index:");
  __isoc99_scanf(&DAT_001020d0,&local_14);
  if ((local_14 < 0) && (0xc < local_14)) {
                    /* WARNING: Subroutine does not return */
    exit(0);
  }
  if (*(long *)(heap_addr + (long)local_14 * 8) != 0) {
    free((void *)**(undefined8 **)(heap_addr + (long)local_14 * 8));
  }
  puts("You try it!");
  puts("Done");
  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```



### 手动处理
---
`ghidra` 处理出的程序可读性都不是很高，这里我手动处理了一下，提高其可读性。
##### (手动处理后的) main
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void main(void)

{
  long in_FS_OFFSET;
  int choice;
  undefined8 stack_canary;
  
  // 这里和其他函数一样保存了一个 stack canary （这里对照着看 radare2 反汇编会更好
  // 看出来），但后面并没有被检查，是因为 main 是通过 exit(0) 退出的而非正常结束，
  // 绕过了 canary 检查
  stack_canary = *(undefined8 *)(in_FS_OFFSET + 0x28);
  
  setbuf(stdin, (char *)0x0);
  setbuf(stdout,(char *)0x0);
  setbuf(stderr,(char *)0x0);
  puts("I hate 2.29 , can you understand me?");
  puts("maybe you know the new libc");
  do {
    menu();
    // menu 中要求我们输入 "choice: "，这里改用 choice 而不是 local_14，
    // 可读性更高一点
    __isoc99_scanf("%d", &choice);    // radare2 反汇编确认为 "%d"
    getchar();    // 消耗换行符，予以保留

    switch ( choice ) {
      case 1:
        add();
        break;
      case 2:
        show();
        break;
      case 3:
        call();
        break;
      case 4:
        puts("Jack Ma doesn\'t like you~");
        /* WARNING: Subroutine does not return */
        exit(0);
      default :
        puts("Wrong");
    }
  } while( true );
}
```

##### (手动处理后的) menu
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void menu(void)

{
  long stack_canary;
  long in_FS_OFFSET;
  
  stack_canary = *(long *)(in_FS_OFFSET + 0x28);  // 保存 stack_canary
  
  puts("======================");
  puts("How are you ~~~~\nBy the way,i don\'t want 996 !");
  puts("1.Add a 996 info");
  puts("2.Show info");
  puts("3.Call that 996 compary!");
  puts("4.I hate 996!");
  printf("choice:");
  
  // 检查 stack canary
  if (stack_canary != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```

##### (手动处理后的) add
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void add(void)

{
  undefined8 *puVar1;
  int iVar2;
  void *pvVar3;
  long in_FS_OFFSET;
  uint name_size [10];
  long stack_canary;
  
  iVar2 = heap_number;
  
  // 保存 stack canary，函数结尾检查
  stack_canary = *(long *)(in_FS_OFFSET + 0x28);
  
  
  if (0xc < heap_number) {
    puts("Enough!");
                    /* WARNING: Subroutine does not return */
    exit(0);
  }
  pvVar3 = malloc(0x18);
  *(void **)(heap_addr + (long)iVar2 * 8) = pvVar3;
  
  // 获取 size of name
  puts("Please input the size of compary\'s name");
  __isoc99_scanf("%d", name_size);
  
  *(uint *)(*(long *)(heap_addr + (long)heap_number * 8) + 8) = name_size[0];
  puVar1 = *(undefined8 **)(heap_addr + (long)heap_number * 8);
  pvVar3 = malloc((ulong)name_size[0]);
  *puVar1 = pvVar3;
  
  // 获取 name
  puts("please input name:");
  read(0,(void *)**(undefined8 **)(heap_addr + (long)heap_number * 8),(ulong)name_size[0]);
  
  // 获取 compary call
  puts("please input compary call:");
  read(0,(void *)(*(long *)(heap_addr + (long)heap_number * 8) + 0xc),0xc);
  
  *(undefined1 *)(*(long *)(heap_addr + (long)heap_number * 8) + 0x17) = 0;
  puts("Done!");
  heap_number = heap_number + 1;
  
  // 检查 stack canary
  if (stack_canary != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```

##### (手动处理后的) show
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void show(void)

{
  long in_FS_OFFSET;
  int index;
  long stack_canary;
  
  stack_canary = *(long *)(in_FS_OFFSET + 0x28);
  
  // 获取 index
  puts("Please input the index:");
  __isoc99_scanf("%d", &index);
  getchar();    // 消耗换行
  
  // 输出对应的 name 和 phone
  if (*(long *)(heap_addr + (long)index * 8) != 0) {
    puts("name:");
    puts((char *)**(undefined8 **)(heap_addr + (long)index * 8));
    puts("phone:");
    puts((char *)(*(long *)(heap_addr + (long)index * 8) + 0xc));
  }
  puts("Done!");
  
  // 检查 stack canary
  if (stack_canary != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```

##### (手动处理后的) call
[[#ghidra main]]、[[#ghidra menu]]、[[#ghidra add]]、[[#ghidra show]]、[[#ghidra call]]
[[#(手动处理后的) main]]、[[#(手动处理后的) menu]]、[[#(手动处理后的) add]]、[[#(手动处理后的) show]]、[[#(手动处理后的) call]]
```C
void call(void)

{
  long in_FS_OFFSET;
  int index;
  long stack_canary;
  
  stack_canary = *(long *)(in_FS_OFFSET + 0x28);    // 保存 stack canary
  
  // 获取 index
  puts("Please input the index:");
  __isoc99_scanf("%d", &index);
  
  if ((index < 0) && (0xc < index)) {
                    /* WARNING: Subroutine does not return */
    exit(0);
  }
  
  if (*(long *)(heap_addr + (long)index * 8) != 0) {
    free((void *)**(undefined8 **)(heap_addr + (long)index * 8));
  }
  puts("You try it!");
  puts("Done");
  
  // 检查 stack canary
  if (stack_canary != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return;
}
```