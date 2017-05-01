问题：执行php think install时报-bash: php: command not found

原因：在Linux环境下未找到php的脚本程序

解决：有两种解决办法，首先尝试使用which php找到php所在的位置。
1. 找到php脚本程序所在的目录，加入到PATH环境变量中去，使用export PATH=$PATH:php脚本程序所在目录
2. 找到php脚本程序文件，使用ln -s php脚本程序文件 /usr/bin/php