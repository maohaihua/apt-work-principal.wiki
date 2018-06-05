net use U:  \\nas.*.com\serverdata\10.15.4.106107\107Data pwd /use:user

mount -o username=flt,password=* iocharset=utf8 //192.168.2.90/产品部 /mnt/nas

sudo mount -t cifs -o username=,password=,credentials=/root/.smbcredentials,iocharset=utf-8,file_mode=0777,dir_mode=0777 //nas..com/serverdata/10.15.4.106107/common_data /share_data

sudo mount //nas..com/serverdata/10.15.4.106107/common_data /share_data -t cifs  -o credentials=/root/.smbcredentials, iocharset=utf8,file_mode=0777,dir_mode=0777

//nas..com/serverdata/10.15.4.106107/common_data /share_data  cifs  credentials=/root/.smbcredentials,iocharset=utf8,file_mode=0777,dir_mode=0777 0 0

/etc/apt/apt.conf 
Acquire::http::Proxy "http_proxy=http://192.168.:3128";

10.15.4.103 Ubuntu 16   git
10.15.4.104 Ubuntu 16  

10.15.4.106 Ubuntu 14    
10.15.4.107 windows 2012 R2 


rdesktop -u administrator -p  -g 1920*1200 10.15.4.107
rdesktop -u administrator -p   10.15.4.107


rdesktop -u administrator -p  -a 24 -f -r disk:share=/home//gitgerrit 10.15.4.107

-f参数默认全屏打开，使用Ctrl + Alt + Enter可以退出全屏模式。
-r clipboard:PRIMARYCLIPBOARD 允许在远程主机和本机之间共享剪切板，就是可以复制粘贴。

/home//gitgerrit


@-Precision-Tower-3620:~/gitgerrit$ ssh @10.15.4.106
@10.15.4.106's password: 
Welcome to Ubuntu 14.04.5 LTS (GNU/Linux 4.4.0-31-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Mon Jun  4 08:31:46 HKT 2018

  System load:  0.0                Processes:           151
  Usage of /:   0.4% of 483.88GB   Users logged in:     0
  Memory usage: 1%                 IP address for eth0: 10.15.4.106
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

30 packages can be updated.
23 updates are security updates.

Your Hardware Enablement Stack (HWE) is supported until April 2019.
Last login: Mon Jun  4 08:31:48 2018 from 10.13.55.114
nuctech@ubuntu14:~$ df
Filesystem                                              1K-blocks         Used     Available Use% Mounted on
udev                                                      8200260            4       8200256   1% /dev
tmpfs                                                     1642440         3088       1639352   1% /run
/dev/dm-0                                               507386896      2155956     483000788   1% /
none                                                            4            0             4   0% /sys/fs/cgroup
none                                                         5120            0          5120   0% /run/lock
none                                                      8212184            0       8212184   0% /run/shm
none                                                       102400            0        102400   0% /run/user
/dev/sda1                                                  240972        43727        184804  20% /boot
//nas..com/serverdata/10.15.4.106107/106Data 1230473556480 207989502792 1022484053688  17% /data