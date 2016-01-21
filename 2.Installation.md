安装这个包之前,你需要:

*  Laravel 5.1+ or Lumen 5.1
*  PHP 5.5.9+


然后，您必须按以下修改 `composer.json`  文件并运行 `composer update` 更新你的项目。
"require": {
    "dingo/api": "1.0.*@dev"
}

或者，您可以在终端运行 `composer require` 命令。
`composer require dingo/api:1.0.x@dev`


>此时的包仍处于发展阶段，因此没有一个稳定的版本。您可能需要设置minimum-stability开发。

### Laravel


打开config/ app.php和注册所需的服务提供者上面的应用软件供应商。


`` 'providers' => [
    Dingo\Api\Provider\LaravelServiceProvider::class
] ``


如果您想使配置文件中的配置更改，您可以用下面的命令Aritsan pubish

``php artisan vendor:publish --provider="Dingo\Api\Provider\LaravelServiceProvider"``

### Lumen

打开 bootstrap/app.php 注册所需要的服务提供商

``$app->register(Dingo\Api\Provider\LumenServiceProvider::class);``

### Facades

有两个门面附带的包。你可以添加他们中的任何一个。


### `Dingo\Api\Facade\API`


然而,这是一个门面的调度员,它还提供了其他方法的辅助方法。


#### `Dingo\Api\Facade\Route`

他是一个门面的API路由器,可以用来获取当前路线,请求,检查当前路线名称等