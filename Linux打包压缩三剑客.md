打包：（1）备份 （2）节省空间
# 1. tar------支持文件和目录
```
（1）创建压缩包-c
tar -zcvf 压缩包存放路径/压缩包名称  被压缩的目录                       # 被压缩的类型 1个（多个）目录 1个（多个）文件 

tar -zcvf /tmp/etc.tar.gz /etc/                                      # 打包压缩etc目录下的所有内容 到/tmp/目录下 压缩后的文件名为etc.tar.gz

简写 tar -zcf /tmp/etc.tar.gz /etc/

c create    打包 压缩                                                 # tar cvf  压缩   默认用的方式gzip方式 

x           解压                                                      # tar xvf 解压缩  （同上）

t           查看压缩包                                                # tar tvf  查看压缩包内容

v verbose   显示打包压缩过程      

f file      文件

z gzip      压缩采用的打包工具为gzip   

j bzip2     通过bzip2工具压缩etc.tar.bz2

（2）查看压缩包-t
tar -ztvf /tmp/etc.tar.gz

简写： tar -tf /tmp/etc.tar.gz

t list     列表

（3）解压压缩包-x
tar -zxvf /tmp/etc.tar.gz

简写：tar -xf /tmp/etc.tar.gz

拓展：
（a）解压到指定目录
   tar -zxvf /tmp/etc.tar.gz -C /opt/baibing/

（b）打包压缩的时候排除一些文件
   tar -zcvf /tmp/noservices.tar.gz /etc/ --exclude=/etc/services                   # 排除的是/etc/services/的所有文件

   tar -zcvf /tmp/norules.tar.gz /etc/ --exclude-from=名单.txt                      # 排除的路径被名单.txt所指定

名单.txt
/etc/hosts
/etc/services
/etc/sysconfig
```
# 2. zip（压缩）unzip(解压)----------跨平台，不需要指定扩展名，支持目录文件
```
zip格式Linux和windows都可以识别的压缩格式
(1) 压缩
zip -r /tmp/etc.zip /etc                    # 不加-r不能打包递归子目录

(2) 解压
unzip /tmp/etc.zip                          # 解压到当前目录

unzip /tmp/etc.zip -d  /opt/baibing         # 解压到指定目录 （-d可以指定解压目录）

(3) 查看压缩包
unzip -l /tmp/etc.zip                       # （-l可以查看压缩包内容）
```
# 3. gzip----不单独使用，使用tar -zxvf 或 tar -zcvf的方式
```
tar 与 gzip 命令结合使用实现文件打包、压缩：tar 只负责打包文件，但不压缩，用 gzip 压缩 tar 打包后的文件，其扩展名一般用 xxxx.tar.gz。 

（tar命令默认压缩、解压方式gzip）

gzip应用 （a）临时注释配置文件 （b）压缩管道中的数据

gzip 可以一次压缩多个文件，但不支持目录压缩，且压缩后不保留源文件

（1） 压缩
touch nginx-{01..10}.conf

gzip nginx-{01..9}.conf                          # 只保留nginx-10.conf文件让其生效

（2）解压
gzip -d  XXXX.gz                                 # 解压该gz压缩包 -d解压  -r 递归压缩所有子目录的文件
```

# 4. 查看文件夹的大小
```
du -sh 要查看的目录
```

