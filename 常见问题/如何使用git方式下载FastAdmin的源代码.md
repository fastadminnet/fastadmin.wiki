问题：如何使用git方式下载FastAdmin的源代码

解决：
**#### 第一步：安装git**

Windows 安装：
~~~
https://github.com/git-for-windows/git/releases/download/v2.12.2.windows.2/Git-2.12.2.2-64-bit.exe 
~~~
（温馨提示：下载国外资源的时候，可以将下载地址粘贴到迅雷里面，使用迅雷下载，这样会快很多）

Linux 安装 ：
~~~
Centos：yum install -y git 
Ubuntu：apt-get install git
~~~
（温馨提示：注意权限问题，如果非root用户，在前面加上`sudo `）

**#### 第二步：配置git （生成SSH key）(fastadmin 是开源项目，所以这个步骤跳过)**

Git 安装完一般需要设置用户，邮箱，生成私钥，公钥，如果是开源项目就不需要了，直接用 git clone 就可以克隆项目，但是涉及到私有项目，就得在私有项目中增加公钥，才能克隆项目。
1. 设置git 用户，邮箱
~~~
git config --global user.name "amor"
git config --global user.email "amor@amor.com"(温馨提示：这个地方随便设置，但是要满足邮件基本格式)
~~~
设置这两个起一个标识作用，毕竟如果大家都用默认的用户，邮箱去开发，岂不是很乱。
2. 生成 SSH key
~~~
ssh-keygen -t rsa -C "amor@amor.com"(按3个回车，不用设置密码)
Windows:ssh key 所在目录：C:\Users\amor\.ssh（这是我的路径）
Linux:ssh key 所在目录：/home/amor/.ssh（这是我的路径）
~~~

**#### 第三步：克隆项目(fastadmin)**

温馨提示：克隆前请先进入到你想要放置项目的目录
执行命令：
~~~
git clone https://git.oschina.net/karson/fastadmin.git
~~~

第四步：更新项目
进入到fastadmin 目录中，执行
~~~
git pull
~~~

大功告成！！以后FastAdmin有发布更新也可以使用git pull拉取最新的代码合并到你本地！

特别感谢群成员：@private 提供GIT使用方法
