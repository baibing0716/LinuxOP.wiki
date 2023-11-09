# 一 Linux系统的配置文件介绍
## 1.1 etc目录下的配置文件
```
/etc/目录文件                                               文件含义                        补充说明

/etc/hostname                                           主机名的配置文件

/etc/sysconfig/network-scripts/ifcfg-ens33或ifcfg-eth0  网卡配置文件

/etc/resolv.conf                                        DNS配置文件之一，网卡里面也可以配置DNS

/etc/hosts                                              解析主机名（域名和IP地址对应关系）     搭测试环境、一个IP可以对应对个域名

/etc/hosts.allow 或/etc/hosts.deny                      允许、禁止使用xinetd服务器的机器

/etc/fstab                                              Linux开机自动挂载列表（磁盘）

/etc/rc.local                                           Linux开机自启动的配置文件（内容会在开机时自动运行）

/etc/mtod                                               用户登录【后】系统的提示信息

/etc/issue                                              用户登录前的系统的提示信息

/etc/issue.net                                          用户登录前的系统的提示信息

/etc/profile                                            存放、配置系统的环境变量; 存放cmd的别名

/etc/vim/文件                                           对vim编辑器配置                       （1）增加某一类的文件模板 增加.c文件模板 vim c.c 
                                                                                             （2）vim vimrc对vim编辑器进行自己的配置 
                                                                                              autocmd BufNewFile *.cpp 0r /usr/share/vim/vimfiles/cpp.cpp
/etc/group                                              Linux组文件配置

/etc/passwd                                             Linux密码配置文件

/etc/xinetd.conf(旧/etc/inetd.conf)                     Internet的超级服务器（每一个文件就是一项服务） 相关的程序 usr/sbin/inetd

/etc/pam.d/login                                        root可登录的tty tty[1-8]主控设备 ttyp[n]远程登陆设备

/etc/mtab                                               系统在启动时创建的信息文件，内容为已经mount的文件系统，此文件内容是动态更新的，可参考/proc/mounts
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
## 1.4 mnt目录 和dev目录的关系
```
该目录默认是空的，size == 0; 目的：用于设备的临时挂载点

dev目录下当前系统检测出来的硬件

（1）临时挂载 ----用户临时访问该硬件的内容
mount /dev/sdf5  /mnt                  # 将/dev/sdf5这个设备临时挂载到 /mnt目录下 ---------临时挂载

（2）永久挂载
    (a)  blkid                         # 先查看需挂载设备的UUID

    (b)  vim /etc/fstab                # 修改系统磁盘挂载的配置文件 增加要挂载设备的记录项

（3）让其生效
 mount -a                              # 自动挂载所有支持自动挂载的设备

（4）删除挂载
umount 设备名  |挂载点                  # 删除挂载

umount /dev/sfd5 |mnt 

（5）查看磁盘的挂载情况
lsblk

# 挂载的规则
（a）一个挂载点只能挂载一个设备; (如果一个挂载点同时挂载了多个设备，只能看到最后一个设备的数据，其它设备数据将被隐藏)

（b）一个设备可以同时挂载到多个挂载点，挂载点一般是已存在的空目录
  
```