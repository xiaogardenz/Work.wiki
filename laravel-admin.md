##创建模型
```
php artisan make:model Brand -m　　//创建模型并生成迁移文件
php artisan migrate　　//运行迁移
php artisan admin:make BrandController --model=App\Brand　　//创建关联Brand模型的控制器
```
##模型自定义表
```
protected $table = "product";
```
##时间戳格式化
```
const CREATED_AT = 'create_time';
const UPDATED_AT = 'update_time';
```