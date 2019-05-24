**func_get_args()**
说明：返回一个包含函数参数列表的数组

```
function test_get_args()
{
    $args = func_get_args();
    print_r($args);
    array('0'=> 1, '1' => 2);//返回的结果
}
test_get_args(1,2);
```

***
extension_loaded — 检查一个扩展是否已经加载
```
if (!extension_loaded('gd')) {

    if (!dl('gd.so')) {

        exit;

    }

}
```