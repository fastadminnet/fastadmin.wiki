## **一键生成CRUD**

FastAdmin可通过命令控制台快速的一键生成CRUD，操作非常简单，首先确保已经将FastAdmin配置好，数据库连接正确。

1. 在数据库中创建一个test数据表，编辑好表字段结构，并且一定写上`字段注释`和`表注释`，FastAdmin在生成CRUD时会根据字段属性、字段注释、表注释自动生成语言包和组件排版。
2. 打开控制台进入到FastAdmin根目录，也就是think文件所在的目录
3. 执行`php think crud -t test`即可一键生成test表的CRUD

>[danger]如果需要生成带目录层级的控制器则可以使用-c参数，例如`php think crud -t test -c my/test`，如此test控制器将在文件夹`mydir`目录下

常见问题：
1. 数据库中的表必须带有带前缀
2. 使用`php think crud -t test`时是不需要表前缀
3. 如果你的表带有下划级会自动生成带层级的控制器和视图，如果你不希望生成带层级的控制器和视图，请使用-c 参数，例如：`php think crud -t test_log -c testlog`将会生成testlog这个控制器，同理如果你的普通表想生成带层级的控制器则可以使用`php think crud -t test -c mydir/test`

使用范例：
![示例](image/ezgif.com-optimize.gif)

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