Welcome to the apt-work-principal wiki!

1.
nuctech@ubuntu14:/etc/apt$ sudo cp -av sources.list sources.list.bak

deb http://debian.ustc.edu.cn/ubuntu/ trusty main multiverse restricted universe
deb http://debian.ustc.edu.cn/ubuntu/ trusty-backports main multiverse restricted universe
deb http://debian.ustc.edu.cn/ubuntu/ trusty-proposed main multiverse restricted universe
deb http://debian.ustc.edu.cn/ubuntu/ trusty-security main multiverse restricted universe
deb http://debian.ustc.edu.cn/ubuntu/ trusty-updates main multiverse restricted universe

deb-src http://debian.ustc.edu.cn/ubuntu/ trusty main multiverse restricted universe
deb-src http://debian.ustc.edu.cn/ubuntu/ trusty-backports main multiverse restricted universe
deb-src http://debian.ustc.edu.cn/ubuntu/ trusty-proposed main multiverse restricted universe
deb-src http://debian.ustc.edu.cn/ubuntu/ trusty-security main multiverse restricted universe
deb-src http://debian.ustc.edu.cn/ubuntu/ trusty-updates main multiverse restricted universe

2.
sudo apt-get update

3.
sudo apt-get install apt-mirror apache2

4.sudo cp /etc/apt/mirror.list /etc/apt/mirror.list.bak

5.sudo vim /etc/apt/mirror.list
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ xenial main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ xenial-security main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ xenial-updates main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ xenial-proposed main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ xenial-backports main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ xenial main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ xenial-security main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ xenial-updates main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ xenial-proposed main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ xenial-backports main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ xenial main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ xenial-security main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ xenial-updates main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ xenial-proposed main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ xenial-backports main restricted universe multiverse


        deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ precise main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ precise-security main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ precise main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ precise-security main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-security main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-backports main restricted universe multiverse


deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ trusty main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ trusty-security main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ trusty-updates main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ trusty-proposed main restricted universe multiverse
deb-i386 http://mirrors.ustc.edu.cn/ubuntu/ trusty-backports main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ trusty main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ trusty-security main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ trusty-updates main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ trusty-proposed main restricted universe multiverse
deb-amd64 http://mirrors.ustc.edu.cn/ubuntu/ trusty-backports main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ trusty main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ trusty-security main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ trusty-updates main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ trusty-proposed main restricted universe multiverse
deb-src http://mirrors.ustc.edu.cn/ubuntu/ trusty-backports main restricted universe multiverse


sudo apt-mirror
    下载的实际文件位置:  /var/spool/apt-mirror/mirror


7:crontab -e 

       0 8 * * * /usr/bin/apt-mirror > /var/log/apt-mirror.log  (添加定时任务,每天早上8点更新与教育镜像服务器同步更新)


8:客户端为ubuntu 16.04 的sources.list 文件配置
      sudo cp /etc/apt/sources.list /etc/apt/sources.list
      sudo vim /etc/apt/sources.list


deb http://192.168.1.10/ubuntu/ xenial main restricted universe multiverse
deb http://192.168.1.10/ubuntu/ xenial-security main restricted universe multiverse
deb http://192.168.1.10/ubuntu/ xenial-updates main restricted universe multiverse
deb http://192.168.1.10/ubuntu/ xenial-proposed main restricted universe multiverse
deb http://192.168.1.10/ubuntu/ xenial-backports main restricted universe multiverse
deb-src http://192.168.1.10/ubuntu/ xenial main restricted universe multiverse
deb-src http://192.168.1.10/ubuntu/ xenial-security main restricted universe multiverse
deb-src http://192.168.1.10/ubuntu/ xenial-updates main restricted universe multiverse
deb-src http://192.168.1.10/ubuntu/ xenial-proposed main restricted universe multiverse
deb-src http://192.168.1.10/ubuntu/ xenial-backports main restricted universe multiverse
:wq


9:sudo apt-get update 


apache2 server:
sudo ln -s /mirror_data/ros_indigo/mirror/mirrors.ustc.edu.cn/ros /var/www/html/ros
sudo apache2 start

client:
cat /etc/apt/sources.list.d/ros-latest.list 
#deb http://mirrors.ustc.edu.cn/ros/ubuntu/ trusty main
deb http://10.13.55.114/ros/ubuntu/ trusty main

sudo apt-get update
sudo apt install ros-indigo-desktop-full



