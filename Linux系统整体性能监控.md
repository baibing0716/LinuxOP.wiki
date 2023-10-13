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
```
```
# 3. 查看系统整体IO的状态 iostat
```
```
# 4. 查看系统整体network的状态 netstat
```
```
