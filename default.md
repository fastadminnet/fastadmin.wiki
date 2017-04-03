安装提示
* * * * *
1. 会员说明
2. 会员地板砖
~~~
/**
* 系统模块控制器
* @package app\admin\controller
*/
class System extends Admin
{
    // 新增
    public function add()
    {
        // 使用ZBuilder构建表单页面，并将页面标题设置为“添加”
        return ZBuilder::make('form')->setPageTitle('添加')->fetch();
    }
}
~~~