## 达梦数据库主从部署文档
本次基于CentOS7.9环境部署

### 一、准备工作
1、查看CPU型号
lscpu
![image](https://github.com/user-attachments/assets/74795c36-6aca-47e2-af9a-5bb5574f0183)

2、查看操作系统
cat /etc/*release*
![image](https://github.com/user-attachments/assets/d8bddc97-f1b9-4562-b2ec-ec6a523c1217)
### 二、主库部署
1、下载安装包
进入达梦官网，根据CPU和操作系统选择所需部署版本包
![image](https://github.com/user-attachments/assets/9ec3f02f-b711-42e4-b090-eaac92243b49)
2、安装
1）文件上传
将达梦dm8_20220927_x86_rh6_64_ent_8.1.2.138_pack3.iso文件上传到服务器/opt目录
2）创建用户组、用户
groupadd dinstall
useradd -g dinstall -m -d /home/dmdba -s /bin/bash dmdba
3）修改文件最大线程数
vim /etc/security/limits.conf

添加以下配置：

dmdbasoft nofile 65536

dmdbahard nofile 65536

dmdba soft nproc 65536

dmdba hard nproc 65536

dmdba soft stack 16384

dmdba hard stack 32768

修改完后查看配置是否生效

su - dmdba
ulimit -a
![image](https://github.com/user-attachments/assets/eebabfca-5096-4b43-98da-33cd88725751)

4）挂载镜像
挂载目录根据实际情况填写

mount -o loop /opt/dm8_20220927_x86_rh6_64_ent_8.1.2.138_pack3.iso/mnt/dm8/monutdev
![image](https://github.com/user-attachments/assets/742bfb85-6afc-4fba-ae0f-b8e038359b1f)

5）安装
切换dmdba用户

cd /mnt/dm8/monutdev

执行

./DMInstall.bin -i

根据实际需求选择安装语言、路径、时区、类型、目录等，直到出现安装结束。
![image](https://github.com/user-attachments/assets/e4084c3e-2176-438a-ab6c-24b767a072f2)

3、创建 DmAPService
cd /home/dmdba/dmdbms/script/root

/home/dmdba/dmdbms/script/root/root_installer.sh
![image](https://github.com/user-attachments/assets/abf392c1-dc6a-417b-b876-92e33a38d717)

4、配置实例
在dmdba目录下创建一个data文件，并在bin目录执行

./dminit path=/home/dmdba/dmdbms/data
![image](https://github.com/user-attachments/assets/d0fe5cfc-eeae-4782-b638-27efc4a01a9b)

5、注册服务
cd /home/dmdba/dmdbms/script/root

./dm_service_installer.sh -t dmserver -dm_ini /home/dmdba/dmdbms/data/DAMENG/dm.ini -p DMSERVER
![image](https://github.com/user-attachments/assets/2b2ba871-e703-4eab-ba30-361078f00c21)

6、启动服务
systemctl start DmServiceDMSERVER.service  – 启动数据库

systemctl status DmServiceDMSERVER.service – 查看数据库状态

systemctl stop DmServiceDMSERVER.service  – 停止数据库

systemctl restart DmServiceDMSERVER.service – 重启数据库

7、登录验证
在/home/dmdba/dmdbms/bin目录下执行 ./disql初始化的用户名以及密码均为SYSDBA
![image](https://github.com/user-attachments/assets/31c75575-8f66-49e0-aff0-d29b872a1a4e)

### 三、从库部署
参考主库部署

### 四、主从拉起
1、脱机备份主数据库   主库操作
su - dmdba

./dm rmanuse_ap=2

backup database '/home/dmdba/dmdbms/data/DAMENG/dm.ini' backupset'/home/dmdba/dbbak/dmbak/bakfull';

exit
![image](https://github.com/user-attachments/assets/710a9dd8-3f05-46ff-986d-0fd56d326e1a)

2、拷贝备份到从库   主库操作
scp -r /home/dmdba/dbbak/ dmdba@172.29.228.182:/home/dmdba/
![image](https://github.com/user-attachments/assets/86713188-5044-4d6b-8b1c-2ff8a5b5e070)

3、主数据备份脱机还原至从数据库   从库操作
su - dmdba

./dm rmanuse_ap=2

restore database '/home/dmdba/dmdbms/data/DAMENG/dm.ini' from backupset'/home/dmdba/dbbak/dmbak/bakfull';
![image](https://github.com/user-attachments/assets/b731f495-8a96-40f3-ad57-1f151ca720a0)

recover database '/home/dmdba/dmdbms/data/DAMENG/dm.ini' from backupset'/home/dmdba/dbbak/dmbak/bakfull';

![image](https://github.com/user-attachments/assets/dde8d60e-fe23-4172-967f-7f9a0bc6f68b)

recover database '/home/dmdba/dmdbms/data/DAMENG/dm.ini' update db_magic;

![image](https://github.com/user-attachments/assets/202b38f9-1fa6-40c9-89ce-a53487889ad8)

4、检查数据一致性   主库&从库操作
cd /home/dmdba/dmdbms/bin

./dmserver /home/dmdba/dmdbms/data/DAMENG/dm.ini mount

./disql

select file_LSN, cur_LSN from v$rlog;

quit;
![image](https://github.com/user-attachments/assets/22a2c4d0-3db1-468d-8fe4-1316be2b4ad0)
5、修改配置参数
1）修改dm.ini
① 修改主库
vim /home/dmdba/dmdbms/data/DAMENG/dm.ini

INSTANCE_NAME= DMSERVER01 #注意该配置

MAL_INI= 1

ARCH_INI= 1

ALTER_MODE_STATUS= 0

ENABLE_OFFLINE_TS= 2

② 修改从库
vim /home/dmdba/dmdbms/data/DAMENG/dm.ini

INSTANCE_NAME= DMSERVER02 #注意该配置

MAL_INI= 1

ARCH_INI= 1

ALTER_MODE_STATUS= 0

ENABLE_OFFLINE_TS= 2

2）配置dmarch.ini
① 修改主库
vim /home/dmdba/dmdbms/data/DAMENG/dmarch.ini

[ARCHIVE_REALTIME1]

ARCH_TYPE= REALTIME

ARCH_DEST= DMSERVER02

[ARCHIVE_LOCAL1]

ARCH_TYPE= LOCAL

ARCH_DEST= /home/dmdba/dbarch/dmarch

ARCH_FILE_SIZE= 512

ARCH_SPACE_LIMIT= 10240
![image](https://github.com/user-attachments/assets/5a3df9a3-a7b3-4589-9fbe-c6902b12cb88)

② 修改从库
vim /home/dmdba/dmdbms/data/DAMENG/dmarch.ini

[ARCHIVE_REALTIME1]

ARCH_TYPE= REALTIME

ARCH_DEST= DMSERVER01

[ARCHIVE_LOCAL1]

ARCH_TYPE= LOCAL

ARCH_DEST= /home/dmdba/dbarch/dmarch

ARCH_FILE_SIZE= 512

ARCH_SPACE_LIMIT= 10240
![image](https://github.com/user-attachments/assets/187439fd-fb7d-4e4c-9f38-dc14d539b30b)

3）配置dmmal.ini
① 修改主&从库
vim /home/dmdba/dmdbms/data/DAMENG/dmmal.ini

MAL_CHECK_INTERVAL= 5

MAL_CONN_FAIL_INTERVAL= 5

[MAL_INST1]#配置主库

MAL_INST_NAME= DMSERVER01

MAL_HOST= 172.29.228.165

MAL_PORT= 55101

MAL_INST_HOST= 172.29.228.165

MAL_INST_PORT= 5236

MAL_DW_PORT= 65101

MAL_INST_DW_PORT= 45101

[MAL_INST2]#配置从库

MAL_INST_NAME= DMSERVER02

MAL_HOST= 172.29.228.182

MAL_PORT= 55121

MAL_INST_HOST= 172.29.228.182

MAL_INST_PORT= 5236

MAL_DW_PORT= 65121

MAL_INST_DW_PORT= 45121
![image](https://github.com/user-attachments/assets/85a94e99-db39-409b-9f03-27e43a8609fd)

4）配置dmwatcher.ini
① 修改主&从库
vim /home/dmdba/dmdbms/data/DAMENG/dmwatcher.ini

[GRP1]

DW_TYPE= GLOBAL

DW_MODE= MANUAL

DW_ERROR_TIME= 10

INST_RECOVER_TIME= 60

INST_ERROR_TIME= 10

INST_OGUID= 453331

INST_INI= /home/dmdba/dmdbms/data/DAMENG/dm.ini

INST_AUTO_RESTART= 1

INST_STARTUP_CMD= /home/dmdba/dmdbms/bin/DmServiceDMSERVER start

RLOG_SEND_THRESHOLD= 0

RLOG_APPLY_THRESHOLD= 0
![image](https://github.com/user-attachments/assets/c6cb9577-53fb-4341-987d-bf84777861ec)

6、以mount方式启动数据库实例
① 主库
cd /home/dmdba/dmdbms/bin

./dmserver /home/dmdba/dmdbms/data/DAMENG/dm.ini mount

./disql

SP_SET_PARA_VALUE(1,'ALTER_MODE_STATUS', 1);

SP_SET_OGUID(453331); #配置相同的OGUID值

alterdatabase primary;

SP_SET_PARA_VALUE(1,'ALTER_MODE_STATUS', 0);
![image](https://github.com/user-attachments/assets/5828f113-7d8b-433c-be1a-9281ac41a488)

② 从库
cd /home/dmdba/dmdbms/bin

./dmserver /home/dmdba/dmdbms/data/DAMENG/dm.ini mount

./disql

SP_SET_PARA_VALUE(1,'ALTER_MODE_STATUS', 1);

sp_set_oguid(453331); #配置相同的OGUID值

alterdatabase standby;

SP_SET_PARA_VALUE(1,'ALTER_MODE_STATUS', 0);
![image](https://github.com/user-attachments/assets/0114ed74-8d0c-435d-ab59-993a7e722186)

7、启动守护进程
主&从库

cd /home/dmdba/dmdbms/bin

nohup ./dmwatcher /home/dmdba/dmdbms/data/DAMENG/dmwatcher.ini &

8、启动监视
1）主&从配置dmmonitor.ini
vim /home/dmdba/dmdbms/data/DAMENG/dmmonitor.ini

MON_DW_CONFIRM= 9

MON_LOG_PATH= /home/dmdba/dmdbms/log

MON_LOG_INTERVAL= 60

MON_LOG_FILE_SIZE= 32

MON_LOG_SPACE_LIMIT= 0

[GRP1]

MON_INST_OGUID= 453331

MON_DW_IP= 172.29.228.165:65101 #主心跳

MON_DW_IP= 172.29.228.182:65121 #从心跳
![image](https://github.com/user-attachments/assets/94015db5-7380-46f0-b718-f53f5a1fcb68)

2）主&从启动监视
cd /home/dmdba/dmdbms/bin

nohup ./dmmonitor /home/dmdba/dmdbms/data/DAMENG/dmmonitor.ini &

查看监视详情

./dmmonitor /home/dmdba/dmdbms/data/DAMENG/dmmonitor.ini

show
![image](https://github.com/user-attachments/assets/545c692d-d29e-4def-965d-8afb1d17c399)
五、主从验证
在主库创建数据库表且插入数据，在从库查询是否同步生成该表和数据

1、主库
./disql

create table test_02 (a int, b int);

insert into test_02 values (1,1);

insert into test_02 values (2,2);
![image](https://github.com/user-attachments/assets/9f7a2df3-dd4e-4d16-b884-572695295473)
2、从库
./disql

select * from test_02;
![image](https://github.com/user-attachments/assets/49f89c7b-0b85-428f-be75-1ba5816288f0)

FAQ：

1、如果主从数据不一致，会导致部署失败，在数据拷贝时注意要保障数据一致性
2、以mount 方式启动数据库实例，报错数据库已经在运行，需要先停库再执行
3、如果执行./disql没有生效，检查系统环境变量是否配置
4、启动集群的顺序：主库服务->备库服务->主库守护->备库守护->监视器
5、关闭集群的顺序：监视器->备库守护->主库守护->主库服务->备库服务





