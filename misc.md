apt-cache show ros-kinetic-desktop-full

ubuntu中使用apt-get install时如何指定安装版本


命令用法如下：
sudo apt-get install package=version
例如我要安装autoconf 2.50：
sudo apt-get install autoconf=2.50

sudo apt install ros-indigo-desktop-full=1.1.6-0trusty-20180510-083730-0800 -V
sudo apt install ros-indigo-desktop-full=1.1.5-0trusty-20180317-114736-0800 -V

apt-cache policy ros-indigo-desktop-full
ros-indigo-desktop-full:
  Installed: (none)
  Candidate: 1.1.6-0trusty-20180510-083730-0800
  Version table:
     1.1.6-0trusty-20180510-083730-0800 0
        500 http://10.13.55.114/ros/ubuntu/ trusty/main amd64 Packages


