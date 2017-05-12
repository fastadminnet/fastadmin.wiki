## **一键生成权限节点**

FastAdmin可通过命令控制台快速的一键生成后台的权限节点，同时后台的管理菜单也会同步改变，操作非常简单。首先确保已经将FastAdmin配置好，数据库连接正确。

1. 首先确保已经通过上一步的一键生成CRUD已经生成了test的CRUD
2. 打开控制台进入到FastAdmin根目录，也就是think文件所在的目录
3. 执行`php think menu -c test`即可生成Test控制器的权限节点
4. 如果想一键重置全部权限节点，可调用`php think menu -c all-controller`即可根据控制器一键重新生成后台的全部权限节点

>[danger]如果你的控制器还有层级关系，比如你的test控制器位于mydir之下，则在生成菜单时使用`php think menu -c mydir/test`来生成

使用范例：
![示例](image/menu-optimize.gif)
更多CRUD一键生成可使用的参数请使用`php think menu --help`查看
~~~
php think menu --help
Usage:
  menu [options]

Options:
  -c, --controller=CONTROLLER  controller name,use 'all-controller' when build all menu
  -h, --help                   Display this help message
  -V, --version                Display this console version
  -q, --quiet                  Do not output any message
      --ansi                   Force ANSI output
      --no-ansi                Disable ANSI output
  -n, --no-interaction         Do not ask any interactive question
~~~