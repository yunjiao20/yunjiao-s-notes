---
tags:
  - 2026/11/22
  - SQL注入
  - sqli-labs
---
靶场`sqli-labs`的 MySQL 注入学习

这个靶场是老师让做的，要我们写完后把题解发到网上去当作业

靶场搭建：
```shell
sudo docker pull acgpiano/sqli-labs
sudo docker run --name sqli-labs -it -p 80:80 acgpiano/sqli-labs
```