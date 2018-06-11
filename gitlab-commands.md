GitLab常用命令

sudo gitlab-ctl start    # 启动所有 gitlab 组件；

sudo gitlab-ctl stop        # 停止所有 gitlab 组件；

sudo gitlab-ctl restart        # 重启所有 gitlab 组件；

sudo gitlab-ctl status        # 查看服务状态；

sudo gitlab-ctl reconfigure        # 启动服务；

sudo vim /etc/gitlab/gitlab.rb        # 修改默认的配置文件；

gitlab-rake gitlab:check SANITIZE=true --trace    # 检查gitlab；

sudo gitlab-ctl tail        # 查看日志；

 Command line instructions
Git global setup

git config --global user.name "Administrator"
git config --global user.email "admin@example.com"

Create a new repository

git clone http://10.15.4.103/root/env_manual.git
cd env_manual
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master

Existing folder

cd existing_folder
git init
git remote add origin http://10.15.4.103/root/env_manual.git
git add .
git commit -m "Initial commit"
git push -u origin master

Existing Git repository

cd existing_repo
git remote rename origin old-origin
git remote add origin http://10.15.4.103/root/env_manual.git
git push -u origin --all
git push -u origin --tags


The form contains the following errors:

    Path can contain only letters, digits, '_', '-' and '.'. Cannot start with '-', end in '.git' or end in '.atom'
    Unable to save project. Error: Path can contain only letters, digits, '_', '-' and '.'. Cannot start with '-', end in '.git' or end in '.atom'



