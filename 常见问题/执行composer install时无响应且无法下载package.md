问题：执行composer install时无响应且无法下载package

原因：composer默认配置是国外的源，如遇网络故障则会导致无法下载

解决：
1. 执行命令前先开启代理
2. 使用国内的镜像源，有以下两种启用方法

**#### 方法一： 修改 composer 的全局配置文件（推荐方式）**

打开命令行窗口并执行如下命令：
~~~
composer config -g repo.packagist composer https://packagist.phpcomposer.com
~~~
**#### 方法二： 修改当前项目的 composer.json 配置文件：**

打开命令行窗口，进入你的项目的根目录（也就是 composer.json 文件所在目录），执行如下命令：
~~~
composer config repo.packagist composer https://packagist.phpcomposer.com
~~~

感谢：https://pkg.phpcomposer.com/