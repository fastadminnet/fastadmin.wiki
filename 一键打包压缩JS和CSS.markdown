## **一键打包压缩JS和CSS**

FastAdmin采用的是基于RequireJS的r.js进行JS和CSS文件的压缩打包，在进行下面的步骤之前，请先确保你的环境已经安装好Node环境。

1. 首先确认你application/config.php中app_debug的值，当为true的时候是采用的无压缩的JS和CSS，当为false时采用的是压缩版的JS和CSS。
2. 打开控制台进入到FastAdmin根目录，也就是think文件所在的目录
3. 执行`php think min -m all -r all`即可生成Test控制器的权限节点
4. -m all表示前后模块均压缩 -r all表示CSS和JS均压缩，均可按需要压缩，例如`php think min -m backend -r css`表示仅压缩后台的CSS文件

JS和CSS文件压缩前和压缩后浏览器请求对比(请右键查看大图)：
![JS和CSS文件压缩前和压缩后浏览器请求对比](https://box.kancloud.cn/282f04748bfe7e4c70d323be9e1047b9_1800x1313.jpg)
更多一键生成JS和CSS的参数请使用`php think min --help`查看
~~~
php think min --help
Usage:
  min [options]

Options:
  -m, --module=MODULE      module name(frontend or backend),use 'all' when build all modules
  -r, --resource=RESOURCE  resource name(js or css),use 'all' when build all resources
  -h, --help               Display this help message
  -V, --version            Display this console version
  -q, --quiet              Do not output any message
      --ansi               Force ANSI output
      --no-ansi            Disable ANSI output
  -n, --no-interaction     Do not ask any interactive question
~~~