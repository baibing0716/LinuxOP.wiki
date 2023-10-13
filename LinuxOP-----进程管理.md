> （1）查看进程

> （2）查找某个进程

> （3）管理进程：启动进程、杀死进程、设置进程运行在前台、后台

> （4）进程的调度：设置进程优先级、调度

https://www.cnblogs.com/peida/archive/2013/01/08/2850483.html

# 一、进程查看 ps 和 top 和 pstree
## 1.1 ps 进程状态查看器 
```
# 查看进程的状态

用户    PID    %CPU     %MEM  进程使用的swap内存分区    进程所占的内存量（RSS）      TTY      状态     启动时间    时间     进程路径

STAT：表示进程此时的状态

　　S:终端睡眠中，可以被唤醒 （DZRST为进程的五种状态）

　　R：该进程运行中

　　D：该进程不可中断睡眠

　　T:表示进程已停止

　　Z：该进程已经是僵尸进程了（父进程异常崩溃）

    s：该进程含有子进程

　　+：前台进程

　　N：低优先级进程

　　<：高优先级进程

　　L：该进程已经被锁定

实例：
  1）Ss  当前session的当前进程处于Sleep状态
  2）Ssl
  3) S
  4) I<
  5) Ss+ 

通常用法： （1） ps -aux | grep "进程名称"                          # 列出所有正在内存中运行的程序以BSD格式显示

          （2） ps -ef | grep "进程名称"                           # 列出所有正在内存中运行的程序以systemV格式显示

普遍用法：
           （1） ps -A                                            # 显示所有进程

           （2） ps -u baibing                                    # 显示指定用户信息

           （3） ps -aux | more                                   # 分页显示

           （4） ps -o pid, session,comm                          # 输出指定字段
          
           
```

## 1.2、top
```
top监视系统负载、CPU分布情况、内存使用、每个进程的资源使用率
-------------------------------------------系统信息--------------------------------------------------------------

top - 11:30:33 up 140 days, 21:19,  3 users,  load average: 0.08, 0.14, 0.20

当前时间 up 机器运行多长时间[140 days, 21:19,] 当前登录的用户数 系统负载【任务队列的平均长度】1min 5min 15min到现在的平均值     # load average一般不超过机器的总核数就基本没什么问题

Tasks: 191 total,   2 running, 129 sleeping,   0 stopped,   0 zombie

当前进程数， 正在运行的进程数，正在休眠的进程数， 停止的进程数， 僵死进程数

%Cpu(s):  1.0 us,  1.1 sy,  0.0 ni, 97.9 id,  0.0 wa,  0.0 hi,  0.1 si,  0.0 st

us: 用户空间占CPU百分比 sy: 内核空间占CPU百分比 ni：用户空间改变过的优先级 id：空闲的CPU占用率 wa：等待输入输出的CPU百分比 hi：硬中断占用百分比 si：软中断占用百分比 st: steal time

KiB Mem : 32939016 total,   352620 free,  1215412 used, 31370984 buff/cache

物理内存总量， 空闲内存总量， 使用的内存量， 用作内核缓存的内存量

KiB Swap:  0 total,        0 free,        0 used.  31266196 avail Mem

交互内存区总量，空闲交换区总量，使用的交换区总量， 缓存的交换区总量                                                          # 当swap分区内存不够就表示内存真的不够了

-------------------------------------------进程信息--------------------------------------------------------------
PID     USER(进程所有者)      PR(优先级)         NI(-高优先级+低优先级)   VIRT(进程使用虚拟内存总量 KB)   RES(进程使用的、未被换出的物理内存大小 KB)   SHR 共享内存大小(KB)   S(进程状态)   %CPU(CPU时间的占用百分比)    %MEM(进程使用物理内存百分比)  TIME+(进程占用CPU时间总计 单位 1/100s) 


解释：
us： 用户空间CPU占比指的是  shell程序、各种语言的编译器、各种应用、Web服务器、各种桌面应用都是运行在用户空间，程序若不处于idle，绝大多数都需占用CPU时间

sy:  内核空间CPU占比指的是  所有进程使用的系统资源都是kernel处理，对于OS而言，消耗在kernel的时间一个越少越好。 大量IO操作会使得该值变大

ni:  用户空间改变进程的优先级 调整过的nice值的进程消耗的CPU时间

id： 空闲CPU占用率

wa： 等待输入输出的CPU的百分比指的是CPU处理速度比磁盘IO的操作快很多，磁盘完成读写前CPU处于空闲状态; ****wa判断系统性能瓶颈是不是过多的IO操作造成的*****

hi: 硬中断占用CPU百分比指的是 硬盘、网卡等硬件设备发送给CPU的中断消息，CPU处理消息耗费的时间

si: 软中断占用CPU百分比指的是 程序发出的信号 CPU调用信号处理函数耗费的时间
```
<hr/>

top的高级用法
```
(1) 更改top显示内容

    step：  (a) f键进入top的编辑模式

            (b) 带*行表示当前显示的 上键 下键 进行选择 右键选择整列 回车确定 （调整top显示次序）

            (c) 空格键 表示显示或隐藏该列

            (d) s键 设置当前列为排序列

            (e) q键 退出

(2) top的常用参数格式及意义

       top -d 1                     每隔1s刷新                               #     top默认设置的刷屏的时间间隔为3s

       top -p PID1 -p PID2          每隔3s显示PID1、PID2两个进程资源占用情况

       top -d 2 -c -p PID3          每隔2s显示PID3的进程资源占用情况，并显示的显示进程的命令行参数  -d 间隔时间 -p 进程PID -c 显示进程的命令行参数


(3) top交互式命令

top命令 1（数字）  可以监控每个逻辑CPU的使用情况

top命令 u          查看相应用户的进程

top命令 E（大写）  显示内存以K为单位 再按E切换到MB为单位 再按E切换到GB为单位

top命令 h （帮助） top的帮助文档
```
# 二、查看进程status
```
ps -ef|grep "进程名称"

ps -aux|grep "进程名称"

top -p "进程PID"
```

# 三、进程管理
```
(1) 进程的启动方式 直接运行exe文件、脚本启动、systemctl 服务名称 start|status|restart|reload|stop、
                                            service [start|status|restart|reload|stop] 服务名称等

(2) 杀死进程的方式

    （I） Ctrl + C                 杀死正在运行的进程

    （II） kill -信号数值 进程PID   向进程发送杀死的信号

    （III）killall -9 "进程名称"    #################

作用     信号名称  信号数值   描述

暂停信号  SIGHUP     1       挂断信号，暂停指定进程，想重新启动的话，再发送该信号即可

杀死信号  SIGKILL    9       杀死进程，通过将进程资源发送到/dev/null使得进程停止

终止信号  SIGTERM   15       终止进程，是kill命令默认信号

中断信号  SIGINT     2       中断信号，微弱的kill信号，不一定会起作用

核心转储  SIGQUIT    3       核心转储，终止进程信号保存再内存，将其保存再core文件中  


（3）让进程在后台、前台工作的方式

     后台工作:  (1)  cmd  &         (2) bg 进程PID            【background】

     前台工作： fg 进程PID     【foreground】
```

# 四、 设置进程的优先级和调度
## 4.1 设置进程的优先级
```
renice -数字  PID                 # 这样设置的优先级会降低  如果提高优先级renice --数字  PID

解释：
（1） 用户只能对自己所有的进程使用命令。
（2） root用户可以在任何进程上使用命令。
（3） 只有root用户才能提高进程的优先权。
```
## 4.2 设置进程的调度
### 4.2.1 进程调度命令 
```
（1） at命令 仅仅针对调度一次的任务

（2）crontab 针对的是调度定时任务
```
### 4.2.2 进程调度一次命令
### 4.2.3 进程被循环调度的服务
```
crond属于系统服务，开机默认自启，crond命令处理周期任务

（1） /etc/crontab 文件 设定了运行时间周期粒度 

SHELL=/bin/sh                                                                        # crond服务用bashshell
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin                    # 系统执行命令的路径

# m h dom mon dow user  command
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )

（2） crond服务的黑白名单
/etc/cron.deny             此文件中user不允许使用crontab命令
/etc/cron.allow            此文件中user允许使用crontab命令
/var/spool/cron/           此目录下包含所有用户的执行计划 每个用户执行计划文件夹都以各自的用户名命名

(3) 在命令格式中，特殊字符的意义
所有可能的取值                  *
指定取值列表                    ,              1,2,5,7    {1,2,5,7}
指定取值范围                    -              1-7        {1,2,3,4,5,6,7} 
指定时间间隔频率                /              0-23/2      每两个星期执行一次

(4) crond服务-------其它服务也是一样
-----------------------------------------------------------
安装服务： yum install crontabs
----------------------------------------------------------- 
服务操作：（start stop restart reload）
         /sbin/service crond start
         /sbin/service crond stop 
         /sbin/service crond restart 
         /sbin/service crond reload
-----------------------------------------------------------
监测服务状态：service crond status         
----------------------------------------------------------- 
手动启动服务：service crond start
-----------------------------------------------------------
设置开机自启: (defaults、defaults-disabled、remove)
             update-rc.d crond defaults                      # 开机自启
             update-rc.d crond defaults-disabled             # 取消开机自启
             update-rc.d crond remove                        # 从开机自启的列表中移除
----------------------------------------------------------- 
```
![crontab命令格式](https://images0.cnblogs.com/blog/34483/201301/08090352-4e0aa3fe4f404b3491df384758229be1.png)