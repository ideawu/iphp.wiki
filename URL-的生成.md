# URL 的生成

iphp 的 URL 路由机制是基于非常简单的 `Controller#action` 模式的, 对于一个 URL, 由于要找出由哪一个 Controller 类的子类的实例来负责处理, 接着要找到这个 Controller 的某一个公有的函数进行处理. 既然 URL 的路由机制是这样, 那么 URL 的生成也要依据这个机制.

## 基本 URL 函数 - _url()

生成 URL 的基础函数是 _url(), 其原型为:

	function _url($url='', $params=array());

参数 `$url` 可以是带有 `http://` 前缀的完整 URL, 或者是相对于当前项目根路径的相对 URL. 假设当前访问的网页 URL 是 `http://localhost/iphp/about`, 那么项目根路径是 `/iphp`.

下面是示例:

调用 | 结果
| -- | -- |
| _url('about/jobs') | http://localhost/iphp/about/jobs |
| _url('news') | http://localhost/iphp/news |
| _url('') | http://localhost/iphp/ |

## 常用 URL 函数 - 增删改查 URL 的生成

iphp 提供了一些方便的函数, 用于生成增删改查(CRUD)的 URL.

功能 | 函数 | 结果 | 说明
--- | --- | --- | ---
新建 | _new_url() | http://localhost/iphp/book/new | 显示表单
编辑 | _edit_url($m) | http://localhost/iphp/book/edit?id=1 | $m 是 Model 子类的实例
保存 | _save_url() | http://localhost/iphp/book/save | 表单提交处理
列表页 | _list_url() | http://localhost/iphp/book | 
详情页 | _view_url($m) | http://localhost/iphp/book/1 | $m 是 Model 子类的实例

## 快速 URL 函数 - _action()

我们知道, iphp 的路由机制是基于 `Controller#action` 模式的, 生成 URL 时要指定完整的相对路径, 有时相对路径也会比较长, 那么有没有简单的方式呢?

可以使用 `_action()` 函数.

	/**
	 * 用于生成指向 module#action 的 URL
	 * @param string action 动作的名字
	 * @param mixed m Model 对象的实例, 或者是参数数组
	 * @param string module 如果不指定, 则为当前的 controller
	 */
	function _action($action, $m=null, $module=null);

假设当前访问的网页是 `http://localhost/iphp/book/new`, 如果想生成一个链接跳转到 `http://localhost/iphp/book/search`, 最原始的办法是

	_url('book/search');
	
不过, 还有更简单的方法

	_action('search');

如果你的相对路径是 `a/b/c/d` 这样的, 使用 `_action()` 方法就非常方便了.
