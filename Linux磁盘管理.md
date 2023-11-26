# 一、 磁盘基础命令
## 1. 查看某个目录或文件size----du命令 
```
格式： du [选项]  目录或文件

    选项	    含义
    -a	        递归显示指定目录中各文件和子目录中文件占用的数据块 【递归方式显示各个子目录、文件大小】

    -s	        显示指定文件或目录占用的数据块【block】

    -b	        以字节为单位显示磁盘占用情况  【bytes】

    -h      	以K，M，G为单位，提高信息的可读性
```
## 2. 查看按filesystem分类的磁盘空间used available情况
```
    选项      	含义
    -a	        显示所有文件系统的磁盘使用情况
    
    -m	        以1024字节为单位显示
    
    -h	        以K，M，G为单位，提高信息的可读性
```
# 二、新的磁盘操作整个流程
## 2.1 磁盘框架
```
使用       |--------磁盘使用---------|         df fack tune2fs dump2fs
挂载       |--------磁盘挂载---------|         mount、unmount
格式化     |--------文件系统---------|         mkfs
分区       |--------磁盘分区---------|         fdisk parted
Raid       |--------Raid阵列---------|        raid 0 1 5 10 LVM逻辑卷管理
硬件       |--------硬件结构---------|        /dev/sda /dev/hda等 
```
## 2.2 磁盘硬件
```
机械磁盘：IDE SATA SCSI SAS 

固态磁盘：NVME、M.2 PCIE等

磁盘在Linux系统命名格式 IDE  /dev/hda
                           /dev/hdb

                      SATA /dev/sda
                           /dev/sdb
```
## 2.3 磁盘分区的方式MBR、GPT两种
```
磁盘分区： 按什么样的格式划分磁盘

MBR: Master Bootloader Record(磁盘的主引导记录) 位于磁盘的最前面

     特征： （1）单块磁盘的最大容量限制 < 2TB， 通常分配4个分区

           （2）单块磁盘划分超过4个分区的话，需要abort主分区，改为扩展分区和逻辑分区

GPT： GUID Partition Table（全局唯一标识分区表）

    特征：  （1）对于划分单块磁盘的容量没有限制，

            （2）可划分的分区128个
```
# 三、磁盘分区
## 3.1 fdisk进行磁盘分区
```
（1）lsblk 查看磁盘块的结构，确定那块磁盘被分区

 (2) fdisk -l /dev/sdb  查看当前/dev/sdb的特性

 (3) fdisk /dev/sdb   ----------------进入fdsik的会话模式进行磁盘分区

     （a） n    --------- 创建一个分区
     
     （b） p    ----------选择默认创建的分区为主分区

Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p

     （c） 1   ------------选择分区的编号 （默认从1开始）

Partition number (1-4, default 1): 1
     
     （d） 直接回车 --------表示分区从哪开始划分

First sector (2048-10485759, default 2048):

     （e） +数字G  ---------表示先划分N个G作为第一块磁盘的大小

     （f） 可以继续 n 创建新的分区   若有100G 第一个用了50G 则想要划分为2个盘直接一路回车就可以
          
           查看所创建的分区   p

           删除之前划分的分区  d 1  

     （g） 划分好了之后直接w即可

（4） partprobe /dev/sdb   ----------------刷新刚刚划分的磁盘                                     
```
