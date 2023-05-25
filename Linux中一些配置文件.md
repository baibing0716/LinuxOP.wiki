# 一 Linux系统的配置文件介绍
## 1.1 etc目录下的配置文件
```
/etc/目录文件                                               文件含义                        补充说明

/etc/hostname                                           主机名的配置文件

/etc/sysconfig/network-scripts/ifcfg-ens33或ifcfg-eth0  网卡配置文件

/etc/resolv.conf                                        DNS配置文件之一，网卡里面也可以配置DNS

/etc/hosts                                              解析主机名（域名和IP地址对应关系）     搭测试环境、一个IP可以对应对个域名

/etc/fstab                                              Linux开机自动挂载列表（磁盘）

/etc/rc.local                                           Linux开机自启动的配置文件（内容会在开机时自动运行）

/etc/mtod                                               用户登录【后】系统的提示信息

/etc/issue                                              用户登录前的系统的提示信息

/etc/issue.net                                          用户登录前的系统的提示信息

/etc/profile                                            存放、配置系统的环境变量; 存放cmd的别名

/etc/vim/文件                                           对vim编辑器配置                       （1）增加某一类的文件模板 增加.c文件模板 vim c.c 
                                                                                             （2）vim vimrc对vim编辑器进行自己的配置
/etc/group                                              Linux组文件配置

/etc/passwd                                             Linux密码配置文件
```
## 1.2 var目录下文件
```
/var/log/目录                                         存放各类的日志

/var/log/messages                                     记录系统的各种日常服务log

/var/log/secure                                       用户登录的信息（who when login 是否成功）
```
## 1.3 proc目录下虚拟文件----------进程的信息文件
```
/proc/cpuinfo                                         CPU信息

/proc/meminfo                                         内存信息文件

/pro/loadavg                                          负载信息文件（间接反馈CPU、磁盘信息）
```
