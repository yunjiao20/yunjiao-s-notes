---
tags:
  - 2026/12/20
---
```
git clone https://github.com/matrix1001/glibc-all-in-one.git
```
克隆下来后，里面的 `README.md` 中有详细的安装和使用教程，为了避免污染系统 python 环境，建议使用 py 虚拟环境装



因为我正在尝试做 `ciscn_2019_es_1`，这里下载 `glibc 2.29`
```Shell
┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ glibc-aio mirror update
[+] Saved 40 + 48 old packages to "list"

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ glibc-aio search 2.29  
2.29-0ubuntu2_amd64
2.29-0ubuntu2_i386
[*] 2 result(s)

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ glibc-aio download 2.29-0ubuntu2_amd64
[-] './lib64/ld-linux-x86-64.so.2' is a link to an absolute path
```
我这里因为链接问题报错了，查看当前的目录，发现目录 `deb` 中已经有 `libc6_2.29-0ubuntu2_amd64.deb` 包被下下来了。使用 `dpkg-deb -x` 解压并手动修复符号链接
```Shell
┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ ls    
debs  glibc_aio  glibc_aio.egg-info  legacy  libs  LICENSE  list  pyproject.toml  README_EN.md  README.md  tests  yunjiao_maked_python_env

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ ls -a debs libs
debs:
.  ..  libc6_2.29-0ubuntu2_amd64.deb

libs:
.  ..

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ mkdir -p ./libs/2.29-0ubuntu2_amd64_manual

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ dpkg-deb -x ./debs/libc6_2.29-0ubuntu2_amd64.deb ./libs/2.29-0ubuntu2_amd64_manual/  # 解压到 ./libs/2.29-0ubuntu2_amd64_manual/

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ ls libs     
2.29-0ubuntu2_amd64_manual

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/Desktop/Git/glibc-all-in-one]
└─$ cd ./libs/2.29-0ubuntu2_amd64_manual/lib/x86_64-linux-gnu

┌──(glibc_aio)─(unknown㉿Kali-ThinkPad)-[~/…/libs/2.29-0ubuntu2_amd64_manual/lib/x86_64-linux-gnu]
└─$ ./ld-linux-x86-64.so.2 ./libc-2.29.so    # 用配套的加载器来运行
GNU C Library (Ubuntu GLIBC 2.29-0ubuntu2) stable release version 2.29.
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.
Compiled by GNU CC version 8.3.0.
libc ABIs: UNIQUE IFUNC ABSOLUTE
For bug reporting instructions, please see:
<https://bugs.launchpad.net/ubuntu/+source/glibc/+bugs>.
```
下载成功

如果我们需要让目标程序使用我们当前这个加载器和libc
```
patchelf --set-interpreter /path/to/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 \
         --set-rpath /path/to/lib/x86_64-linux-gnu/ \
         /path/to/ciscn_2019_es_1
```
- `--set-interpreter`：把程序的动态链接器改写为我们的 `ld-linux-x86-64.so.2`。这样程序启动时，内核会优先执行我们指定的 loader，避免版本不匹配。
- `--set-rpath .`：让 loader 在我们指定的 libc 目录查找 `libc`。这里 `ld-linux-x86-64.so.2` 和对应的 `libc.so.6` 在同一目录下，指定此目录即可
