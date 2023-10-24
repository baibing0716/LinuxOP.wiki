> 端口扫描 nc   (netcat 读写TCP、UDP、ICMP、Unix等协议的网络连接)<br/>
> 端口工具 netstat (检测TCP、UDP、ICMP、Unix等协议的网络连接状态)

一、nc工具
```
(1) 查看某个端口是否开启
nc -v 10.121.28.251 80          # 查看某个IP 端口是否能够连接成功 验证端口是否开启

(2) 将端口号的数据重定向到文件中
nc -l 端口号 > filename.out     # 把本地监听的端口号所收到的数据 重定向到文件filename.out

(3) 一次检测多个端口是否开启
nc -zv 10.121.28.251 80 20 22   # 监听端口号 80 20 22

nc -zv 10.121.28.251 20-30      # 监听端口号 [20, 30]这个区间内的所有端口号

(4) 创建一个基于某个协议的连接
nc -p 31337 -w 5 www.baidu.com 42       # （默认TCP连接）用本地的31337端口去接收 百度42端口发过来的TCP连接的数据 超时时间设置为5s

-p 指本地的端口号

-w 超时时间

nc -u www.baidu.com  53                 # -u 指定创建协议为UDP协议连接 端口号53的百度的UDP连接

nc -lU /var/tmp/dsocket                 # -l 创建监听套接字 -U Unix-domain的流式套接字 

nc -s 10.1.2.3 www.baidu.com 42         # 使用10.1.2.3作为连接本端的IP 打开到host.example.com端口42的TCP连接(给自己的IP伪装一下)

nc -x 10.2.3.4:8080 -X connect www.baidu.com 42 # 使用10.2.3.4:8080作为本地的proxy去访问www.baidu.com端口42的TCP连接
```

# 二、netstat工具
## 2.1 netstat输出结果集
```
[root@localhost ~]# netstat
------------------------------------------------------------------------------------------------------------
Active Internet connections (w/o servers)
Proto   Recv-Q   Send-Q      Local Address               Foreign Address             State      
tcp        0      268       192.168.120.204:ssh         10.2.0.68:62420             ESTABLISHED 
udp        0       0        192.168.120.204:4371        10.58.119.119:domain        ESTABLISHED 
------------------------------------------------------------------------------------------------------------
Active UNIX domain sockets (w/o servers)
Proto RefCnt Flags       Type       State         I-Node Path
unix  2      [ ]         DGRAM                    1491   @/org/kernel/udev/udevd
unix  4      [ ]         DGRAM                    7337   /dev/log
unix  2      [ ]         DGRAM                    708823 
unix  2      [ ]         DGRAM                    7539   
unix  3      [ ]         STREAM     CONNECTED     7287   
unix  3      [ ]         STREAM     CONNECTED     7286
------------------------------------------------------------------------------------------------------------
netstat 输出结果分为两个部分： （1）Active Internet connections 有源的TCP连接   （2）Active UNIX domain sockets，有源Unix域套接字连接------只能用于本机通信
```
## 2.2 netstat的第一个部分介绍
```
Proto         显示连接使用的协议

Recv-Q        接收队列                         # 通常为0，如果不为0，表示软件包正在接收队列中堆积

Send-Q        发送队列                         # 通常为0，如果不为0，表示软件包正在发送队列中堆积

Address       本地地址

Foreign Address 连接地址

State         当前套接字状态                   # 套接字状态 
```
## 2.3 socket套接字State详解
```
LISTEN：         监听状态                  （侦听来自远方的TCP端口的连接请求）

SYN-SENT：       三次握手之第一次           再发送连接请求后等待匹配的连接请求（如果有大量这样的状态包，检查是否中招了）

SYN-RECEIVED：   三次握手之第二次           再收到和发送一个连接请求后等待对方对连接请求的确认（如有大量此状态，估计被flood攻击了）

ESTABLISHED：    建立连接                  （代表一个打开的连接）

FIN-WAIT-1：     四次挥手之第一个FIN        等待远程TCP连接中断请求，或先前的连接中断请求的确认

FIN-WAIT-2：     四次挥手之第二个FIN        从远程TCP等待连接中断请求

CLOSE-WAIT：     四次挥手的中间态           等待从本地用户发来的连接中断请求

CLOSING：        四次挥手的中间态            等待远程TCP对连接中断的确认

LAST-ACK：       等待原来的发向远程TCP的连接中断请求的确认（不是什么好东西，此项出现，检查是否被攻击）

TIME-WAIT：      等待足够的时间以确保远程TCP接收到连接中断请求的确认

CLOSED：         没有任何连接状态
```
## 2.4 socket套接字协议类型
```
-a     所有网络类型

-u     所有UDP网络类型

-t     所有TCP网络类型

-x     所有Unix域网络类型

-raw   RAW类型

-ipx   IPX类型
```
## 2.5 常用netstat命令
```
(1) 显示TCP的连接信息  
    netstat -aplt                # 显示当前连接为TCP协议的链接、状态为Listen，只显示程序名
    netstat -st                  # 显示TCP协议的链接详情
    netstat -at                  # 显示所有TCP协议所占用的Port
    netstat -an                  # 查看哪些IP连接本机

-a 所有网络类型
-t TCP网络类型
-l 网络状态为LISTEN态
-p 显示列 程序名这一列
-s   显示【某个类型】网络连接的统计信息

(2) 显示当前UDP连接情况
netstat -apu                     # 显示当前UDP的链接情况

(3) 显示路由信息
netstat -r                       # 形成网络连接链路的跳转表
netstat -rt                      # 形成TCP网络连接链路的跳转表

(4) 显示网卡列表
netstat -i                       # 显示网卡列表
netstat -g                       # 显示组播关系                      

(5) 显示网络统计信息
netstat -s     

(6) 统计该主机网络连接各个状态的个数
netstat -a | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'              # 统计网络连接各个状态的个数
netstat -nat |awk '{print $6}'|sort|uniq -c                                       # 对网络连接各个状态的个数进行排序
--------------------------------------------------------------------
************************
（a）查看某个服务所占用的端口        netstat -ap | grep ssh

（b）查看某个端口对应的服务          netstat -apnt | grep 22                       # netstat -apnt | grep -i "22" |wc -l

 (c) 查看某个IP:Port对应Server该服务连接最多IP地址---------防止黑客攻击某个服务

netstat -nat | grep "192.168.120.20:16067" |awk '{print $5}'|awk -F: '{print $4}'|sort|uniq -c|sort -nr|head -20

（d) 统计httpd协议连接数            ps -ef|grep httpd |wc -l

 (e) 查看Apache服务当前并发数       netstat -anp | grep ESTABLISHED | wc -l                                 
************************
```
