1. 系统环境：

        ubuntu14.04 amd64 desktop

2. 步骤：

2.1 安装 dpkg-dev、nginx

[plain] view plain copy

    $ sudo apt-get update  
    $ sudo apt-get install dpkg-dev nginx -y  

2.2 创建存储目录

[plain] view plain copy

    $ mkdir -p ~/data/soft  

注意，如果创建在根目录，如/data/soft可能会出现权限问题，不建议。

2.3 生成仓库

[plain] view plain copy

    $ cp /var/cache/apt/archives/*.deb ~/data/soft/  
    $ cd ~/data  
    $ dpkg-scanpackages soft/ | gzip > soft/Packages.gz  

2.4 配置nginx

[plain] view plain copy

    $ cd /etc/nginx/conf.d  

手动创建一个配置文件，如default.conf，添加如下内容后保存（注意root路径改成自己的）：

[plain] view plain copy

    server {  
        client_max_body_size 4G;  
        listen  8088;   
        server_name    www.magic.com;  
        root /home/shida/data;  
        location / {  
            autoindex on; ##显示索引  
            autoindex_exact_size on; ##显示大小  
            autoindex_localtime on;   ##显示时间  
        }  
    }  

2.5 重启nginx

[plain] view plain copy

    $ sudo /etc/init.d/nginx restart  

3 测试

3.1 修改apt-get源

[plain] view plain copy

    $ cp /etc/apt/sources.list /etc/apt/sources.list.bak  

编辑 /etc/apt/sources.list，删除所有内容，替换为：

[plain] view plain copy

    deb http://127.0.0.1:8088  soft/  

3.2 执行测试

执行sudo apt-get update，看到如下类似内容即为成功
