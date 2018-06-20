#ENV{ID_FS_TYPE}=="", GOTO="media_by_label_auto_mount_end"
#ENV{ID_FS_LABEL}!="", ENV{dir_name}="%E{ID_FS_LABEL}"
#ENV{ID_FS_LABEL}=="", ENV{dir_name}="usbhd-%k"
#ENV{dir_name}="robot-%k"
#ACTION=="add", ENV{mount_options}="relatime,sync"

#ACTION=="add", ENV{ID_FS_TYPE}=="vfat", ENV{mount_options}="iocharset=utf8,umask=000"
#ACTION=="add", ENV{ID_FS_TYPE}=="ntfs", ENV{mount_options}="iocharset=utf8,umask=000"

#ACTION=="add", ENV{ID_FS_TYPE}=="vfat|ntfs", ENV{mount_options}="$env{mount_options},utf8,gid=100,umask=002"
#ACTION=="add", RUN+="/home/nucrobot/libusb/up /mnt/%E{dir_name}"
#ACTION=="add", RUN+="/bin/mkdir -p /mnt/%E{dir_name}", RUN+="/bin/mount -o $env{mount_options} /dev/%k /mnt/%E{dir_name}",RUN+="/home/nucrobot/libusb/up /mnt/%E{dir_name}"
 
#ACTION=="remove", ENV{dir_name}!="", RUN+="sync",RUN+="/bin/umount -l /mnt/%E{dir_name}", RUN+="/bin/rmdir /mnt/%E{dir_name}"
#LABEL="media_by_label_auto_mount_end"

#sudo service udev reload ;sudo service udev restart;
#sudo udevadm control --reload-rules;
#sudo /etc/init.d/udev restart
#udevadm info --attribute-walk --name /dev/sdb1