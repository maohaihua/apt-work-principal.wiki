GitLab配置webhook无法正常工作报500问题解决
96 薇文文
2018.05.09 23:31* 字数 249 阅读 523评论 1喜欢 0

本人GitLab 10.7.3
配置GitLab和Jenkins中遇到了webhook无法触发，GitLab测试报500的问题。
开始一直以为是Jenkins的问题，但是百度并没有找到好的答案。
后来对Jenkins接口做测试发现有回应，将GitLab的webHook指向写好的本地服务，发现GitLab并没有触发请求。
终于在GitLab社区中找到了相关的问题：https://gitlab.com/gitlab-org/gitlab-ce/issues/44480
大意似乎是为了防止SSRF漏洞，针对本地(内/专)网络请求做了限制，但是应用页面中并没有友好的提示出来，预计在10.8中优化。
文中有人提了一个方法，通过API修改隐藏设置

curl -X PUT --header "PRIVATE-TOKEN: XXXXX" 'http://*****/api/v4/application/settings?allow_local_requests_from_hooks_and_services=true'

请求完成会返回JSON格式的当前设置，检查allow_local_requests_from_hooks_and_services为true即可。
PRIVATE-TOKEN就是用户设置里的访问令牌，权限要给




https://gitlab.com/gitlab-org/omnibus-gitlab/issues/3307#note_64245578 这个是直接在gitab页面修改配置的方法，也是可以的







jenkins gitlab webhook 403 anonymous is missing the Job/Build permission

两步解决问题
1. 系统管理 -> 插件管理 -> 安装插件gitlab hook
这里写图片描述
2. 系统管理 -> 系统设置 -> 去掉 Enable authentication for ‘/project’ end-point
这里写图片描述

问题解决！

1  gitlab webhook 403问题，一般描述为Error 403 anonymous is missing the Job/Build permission

​解决方法： 
a_ 安装插件： gitlab  /   gitlab hook  /  Build Authorization Token Root Plugin
b_ 系统管理 -> configure global security -> 去掉 防止跨站点请求伪造  （可能）
c_ 系统管理 -> 系统设置 ->  去掉 Enable authentication for '/project' end-point
