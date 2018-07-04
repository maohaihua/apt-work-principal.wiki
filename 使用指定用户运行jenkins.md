使用指定用户运行jenkins
在使用jenkins的期间，自动部署需要执行shell命令；而目录权限有可能有问题。
所以可以使用指定用户来运行 jenkins.

以root用户运行jenkins中shell命令

/etc/default/jenkins

# defaults for Jenkins automation server

# pulled in from the init script; makes things easier.
NAME=jenkins

# arguments to pass to java

# Allow graphs etc. to work even when an X server is present
JAVA_ARGS="-Djava.awt.headless=true"

#JAVA_ARGS="-Xmx256m"

# make jenkins listen on IPv4 address
#JAVA_ARGS="-Djava.net.preferIPv4Stack=true"

PIDFILE=/var/run/$NAME/$NAME.pid

# user and group to be invoked as (default to jenkins)
JENKINS_USER=  #$NAME
JENKINS_GROUP=$NAME

# port for HTTP connector (default 8080; disable with -1)
HTTP_PORT=8080

 arguments to pass to jenkins.
# --javahome=$JAVA_HOME
# --httpListenAddress=$HTTP_HOST (default 0.0.0.0)
# --httpPort=$HTTP_PORT (default 8080; disable with -1)
# --httpsPort=$HTTP_PORT
# --argumentsRealm.passwd.$ADMIN_USER=[password]
# --argumentsRealm.roles.$ADMIN_USER=admin
# --webroot=~/.jenkins/war
# --prefix=$PREFIX

JENKINS_ARGS="--webroot=/var/cache/$NAME/war --httpPort=$HTTP_PORT"

以root用户运行jenkins中shell命令

以centOS系统为例，记录下修改Jenkins以root用户运行的方法。
修改Jenkins配置文件

    # 打开配置文件
    vim /etc/sysconfig/jenkins
    # 修改$JENKINS_USER，并去掉当前行注释
    $JENKINS_USER="root"

    1
    2
    3
    4

修改Jenkins相关文件夹用户权限

    sudo chown -R root:root /var/lib/jenkins
    sudo chown -R root:root /var/cache/jenkins
    sudo chown -R root:root /var/log/jenkins



重启Jenkins服务并检查运行Jenkins的用户是否已经切换为root

    # 重启Jenkins（若是其他方式安装的jenkins则重启方式略不同）
    service jenkins restart
    # 查看Jenkins进程所属用户
    ps -ef | grep jenkins
    # 若显示为root用户，则表示修改完成




参考资料：
http://blog.csdn.net/wzqnls/article/details/78506149

