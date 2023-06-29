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

二、netstat工具
```
网络类型 
      -a     所有网络类型

      -u     所有UDP网络类型

      -t     所有TCP网络类型

      -x     所有Unix域网络类型

(1) 查看所有TCP的连接信息
netstat -atlp

-a 所有网络类型
-t TCP网络类型
-l 网络状态为LISTEN态
-p 显示列 程序名这一列

(2) 显示每个协议的统计信息
netstat -st 

-s   显示【某个类型】网络连接的统计信息
-t   TCP网络类型

(3) 显示路由信息
netstat -r                 # 形成网络连接链路的跳转表
netstat -rt                # 形成TCP网络连接链路的跳转表
```