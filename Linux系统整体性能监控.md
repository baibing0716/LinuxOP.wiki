> 对系统整体状态监测的命令-------缺点：以下的命令无法对某个具体进程进行深入的分析

# 1. 查看系统CPU负载  uptime
```
形式一： uptime

 09:51:31 up 255 days,        19:40,     3 users,    load average: 0.00, 0.00, 0.00

 当前时间 up 系统运行了多少天, 小时:分钟, 当前用户数,  过去1min, 5min, 15min系统负载情况

形式二： uptime -p

up 36 weeks, 3 days, 19 hours, 42 minutes          # 系统已经运行了多长时间

形式三： uptime -sp

2023-01-30 14:11:11                                # 系统初始运行的开始时间
```

# 2. 查看virtual memory负载 vmstat
## 2.1 物理内存、虚拟内存区别
```
物理内存：读写数据速度直接从物理内存相较硬盘会快的多，由于物理内存有限，希望所有数据的读写都在物理内存完成；（引出了虚拟内存）

虚拟内存：磁盘空间--->逻辑映射--->虚拟内存空间（Swap Space交换空间）【虚拟内存为了满足物理内存不足而提出的策略】

物理内存和虚拟内存交换数据：分段、分页式、段页式的策略
```
## 2.2 vmstat
```
vmstat 5 6                                     # 表示5s内进行6此采样，得到一个数据汇总
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 0  0      0 3029876 199616 690980    0    0     0     2    3    2  0  0 100  0  0
 0  0      0 3029752 199616 690980    0    0     0    41 1009   39  0  0 100  0  0
 0  0      0 3029752 199616 690980    0    0     0     3 1004   36  0  0 100  0  0
 0  0      0 3029752 199616 690980    0    0     0     4 1004   36  0  0 100  0  0
 0  0      0 3029752 199616 690980    0    0     0     6 1003   33  0  0 100  0  0
-------------------------
procs: 进程块 
r：运行队列中进程数量                                                                # r > 4 系统负载比较大
b：等待IO的进程数量
-------------------------
Memory: 内存块
swpd: 使用虚拟内存大小
free: 可用内存大小
buff: 用作缓冲的内存大小
cache: 用作缓存的内存大小
-------------------------
Swap: 交换分区
si: 每秒从交换区写到内存的大小
so: 每秒写入交换区的内存大小
IO：（现在的Linux版本块的大小为1024bytes）
bi: 每秒读取的块数                                                                # bi、bo != 0 且 b > 3 表示系统IO性能不好
bo: 每秒写入的块数
-------------------------
CPU: 系统
in: 每秒中断数，包括时钟中断。
cs: 每秒上下文切换数。
CPU（以百分比表示）：
us: 用户进程执行时间(user time)
sy: 系统进程执行时间(system time)
id: 空闲时间(包括IO等待时间),中央处理器的空闲时间, 以百分比表示。                    # < 40 系统负载比较大
wa: 等待IO时间
-------------------------
```
## 2.3 vmstat常用命令
```
(1) 查看内存相关
    
    vmstat -a 2 5               # 显示活跃和非活跃内存

    vmstat -s                   # 信息分别来自于 /proc/meminfo, /proc/stat, /proc/vmstat

(2) 查看系统已经fork了多少次     本质是/proc/stat中的processes字段

    vmstat -f 

(3) 查看磁盘读写相关

    vmstat -d                   # 信息来自于/proc/diskstats

    vmstat -p /dev/sda1         # 查看磁盘sda1的读写次数

(4) 查看系统slab信息

    vmstat -m                   # 信息来自于 /proc/slabinfo
```
# 3. 查看系统整体IO的状态 iostat
## 3.1 iostat统计对象
```
（1） 汇报Disk IO的统计情况---------磁盘 IO

（2） 汇报CPU  IO的统计情况---------CPU  IO

 (3)  汇报网卡 IO的统计情况---------网卡 IO

（4） 汇报其余对象         ---------tty设备、CD-ROM等设备IO负载
```
## 3.2 iostat命令行参数
```
显示单位的大小： -k KB -m MB
-d     显示磁盘使用情况

-C     显示CPU使用情况

-N     显示磁盘阵列(LVM) 信息

-n     显示NFS 使用情况

-p    [磁盘] 显示磁盘和分区的情况

-t    显示终端和CPU的信息

-x    显示详细信息
```
## 3.3 详解iostat命令
```
[root@CT1186 ~]# iostat
Linux 2.6.18-128.el5 (CT1186)   2012年12月28日

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           8.30    0.02    5.07    0.17    0.00   86.44

Device:            tps   Blk_read/s   Blk_wrtn/s   Blk_read   Blk_wrtn
sda              22.73        43.70       487.42  674035705 7517941952
sda1              0.00         0.00         0.00       2658        536
sda2              0.11         3.74         3.51   57721595   54202216
sda3              0.98         0.61        17.51    9454172  270023368
sda4              0.00         0.00         0.00          6          0
sda5              6.95         0.12       108.73    1924834 1677123536
sda6              2.20         0.18        31.22    2837260  481488056
sda7             12.48        39.04       326.45  602094508 5035104240
```
### 3.3.1 CPU属性说明
```
%user：CPU处在用户模式下的时间百分比。

%nice：CPU处在带NICE值的用户模式下的时间百分比。

%system：CPU处在系统模式下的时间百分比。

%iowait：CPU等待输入输出完成时间的百分比。                            # 【如果%iowait的值过高，表示硬盘存在I/O瓶颈】

%steal：管理程序维护另一个虚拟处理器时，虚拟CPU的无意识等待时间百分比。

%idle：CPU空闲时间百分比。                                           # 【%idle值高，表示CPU较空闲】 参考值 70
                                                                             
                                                                    # 【如果%idle值高但系统响应慢时，有可能是CPU等待分配内存，此时应加大内存容量】
                                                                               
                                                                    # %idle值如果持续低于10，那么系统的CPU处理能力相对较低，表明系统中最需要解决的资源是CPU。

```
### 3.3.2 Disk属性说明
```
rrqm/s:  每秒进行 merge 的读操作数目。即 rmerge/s

wrqm/s:  每秒进行 merge 的写操作数目。即 wmerge/s

r/s:     每秒完成的读 I/O 设备次数。即 rio/s

w/s:     每秒完成的写 I/O 设备次数。即 wio/s

rsec/s:  每秒读扇区数。即 rsect/s

wsec/s:  每秒写扇区数。即 wsect/s

rkB/s:   每秒读K字节数。是 rsect/s 的一半，因为每扇区大小为512字节。

wkB/s:   每秒写K字节数。是 wsect/s 的一半。

avgrq-sz:  平均每次设备I/O操作的数据大小 (扇区)。

avgqu-sz:  平均I/O队列长度。                                         # 【如果avgqu-sz比较大，也表示有当量io在等待。】

await:   平均每次设备I/O操作的等待时间 (毫秒)。                       # 【如果 await 远大于 svctm，说明I/O 队列太长，io响应太慢，则需要进行必要优化。】

svctm:   平均每次设备I/O操作的服务时间 (毫秒)。                       # 【如果 svctm 比较接近 await，说明 I/O 几乎没有等待时间；】

%util:   一秒中有百分之多少的时间用于 I/O 操作，即被io消耗的cpu百分比。# 【如果 %util 接近 100%，说明产生的I/O请求太多，I/O系统已经满负荷，该磁盘可能存在瓶颈】
```
### 3.3.3 iostat的磁盘统计的header解释
```
tps：该设备每秒的传输次数（transfers per second）。

     “一次传输”意思是“一次I/O请求”。多个逻辑请求可能会被合并为“一次I/O请求”。“一次传输”请求的大小是未知的。

kB_read/s：每秒从设备（drive expressed）读取的数据量；

kB_wrtn/s：每秒向设备（drive expressed）写入的数据量；

kB_read：设备读取的总数据量；

kB_wrtn：设备写入的总数据量；
```
## 3.4 常用iostat命令
```
(1) 定时刷新显示，指定显示次数

    iostat 2 3                         # 每隔2s刷新显示 显示3次

(2) 显示指定磁盘IO信息

    iostat -d sda1 -m                  # 显示磁盘sda1的信息 以M的形式显示

(3) 查看磁盘的吞吐量

    iostat -d sda1 -m  1  1            # 每隔1s刷新显示 显示1次

(4) 查看设备的使用率、响应时间

    iostat -d -x -k  1 1

(5) 查看tty和CPU的信息

    iostat -t
```
# 4. [查看系统整体network的状态 netstat](https://github.com/baibing0716/LinuxOP/wiki/Linux%E7%AB%AF%E5%8F%A3%E6%9F%A5%E7%9C%8B)


