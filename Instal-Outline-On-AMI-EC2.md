安装Outline到AMI官方EC2的步骤：
1. 启动AMI EC2创建实例，其中安全组添加自定义TCP和UDP端口范围1024-65535，（登录修改root密码，切换到root账户？后续改良，不要这步骤）
2. 安装docker：yum install docker -y
3. 启动docker守护进程：service docker start
4. 执行安装脚本：wget -qO- https://raw.githubusercontent.com/Jigsaw-Code/outline-server/master/src/server_manager/install_scripts/install_server.sh | bash
5. 复制黏贴Key的信息到Outline-Manager，生成新的Key给用户使用，发送邮件分享。
6. client上获取Key的信息，登录服务器。


-------------------------

后续考虑一键式脚本，直接使用userdata生成，发送Key的信息直接到邮箱。