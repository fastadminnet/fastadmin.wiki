问题：安装后只能访问首页，其它页均报no input file specified错误

原因：伪静态没有生效导致的。

解决：这种情况一般在Apache下伪静态不工作的情况下出现，建议将虚拟主机的DocumentRoot绑定至public目录

例如：
~~~
<VirtualHost *:80>
    DocumentRoot "/Users/Karson/Project/fastadmin/public"
    ServerName fa.com 
    ServerAlias fa.com *.fa.com
    <Directory "/Users/Karson/Project/fastadmin">
        AllowOverride All
        Options Indexes FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
~~~
请将`/Users/Karson/Project`改成你服务器对应所在的目录