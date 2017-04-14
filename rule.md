## **一键生成权限节点**

FastAdmin可通过控制台快速的一键生成后台的权限节点，同时后台的管理菜单也会同步改变，操作非常简单，首先确保已经将FastAdmin配置好，数据库连接正确。

1. 首先确保已经通过上一步的一键生成CRUD已经生成了test的CRUD
2. 

更多CRUD一键生成可使用的参数请使用`php think crud --help`查看
~~~
php think crud --help
Usage:
  crud [options]

Options:
  -t, --table=TABLE              table name without prefix
  -c, --controller[=CONTROLLER]  controller name
  -m, --model[=MODEL]            model name
  -f, --force[=FORCE]            force override
  -l, --local[=LOCAL]            local model [default: 1]
  -h, --help                     Display this help message
  -V, --version                  Display this console version
  -q, --quiet                    Do not output any message
      --ansi                     Force ANSI output
      --no-ansi                  Disable ANSI output
  -n, --no-interaction           Do not ask any interactive question
~~~