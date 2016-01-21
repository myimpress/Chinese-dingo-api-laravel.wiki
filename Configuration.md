大部分的包经过预先配置，这样你就可以开始尽快构建的API。您可以使用`.ENV`文件来配置大多数的包，但包的一些更精细的调整将要求您要么发布配置文件（Laravel）或配置它在`bootstrap/ app.php`（Lumen）。您还可以使用`boot `你的方法`AppServiceProvider`。

**重要提示：**如果您使用Laravel 5，你必须使用一个发布的配置文件或服务提供商。不要使用`bootstrap/app.php`文件。

如果你使用Laravel可以发布使用以下命令工匠配置文件：

`PHP artisan vendor：publish--provider =“Dingo\Api\Provider\ LaravelServiceProvider”`

###标准树

有三种不同的树：`x`，`prs` 和 `vnd`。你使用哪个标准的树将取决于你正在开发该项目。

未注册树（`x`）主要指用于局部或私人环境中。
个人树（`prs`）主要用于那些不是分布式商业上用到的项目。
供应商树（`vnd`）主要用于那些在公开提供和分发项目。

使用个人或供应商的树木亚型技术上意味着在IANA注册。

您可以在配置此`.env`文件。

`API_STANDARDS_TREE = vnd`

###子类别

您的子类别通常是你的应用程序或项目的名称，全部小写。

您可以在配置此`.env`文件。

`API_SUBTYPE = myapp`

###前缀和子域

如果你曾经使用过一个API，你就会知道，大多数是从任何一个子域或下一个前缀服务。前缀或子域是必需的，但只有一个。避免将版本号作为前缀或子域版本通过处理接受头。

您可以在配置此`.env`文件。

`API_PREFIX = API`

或者您可以使用域(本人:其实我还是不能试出来这个怎么用,如果有人试出来怎么用请告知,默认null即可)。

`API_DOMAIN = api.myapp.com`

###版本

这个版本是你的API的默认版本，并用作每当版本没有提供几种情况回退。这个版本也被用来作为一个默认版本生成API文档时的。

你也可以在你的配置此`.env`文件。

`API_VERSION = v1`

###名称

您的API的名字，当你使用API​​蓝图命令生成文档时使用。此名称用作默认以避免当你生成文档手动定义的名称。

你也可以在你的配置此`.env`文件。

`API_NAME =My API`

###有条件的请求

默认情况下有条件的请求被启用，因为它会利用缓存功能，客户在可能的情况缓存API请求。

您可以在配置此`.env`文件。

`API_CONDITIONAL_REQUEST = FALSE`

###严格模式

严格模式将要求客户端发送的`Accept`，而不是默认的配置文件中指定的版本头。这意味着您将无法通过Web浏览器来浏览API。

如果启用了严格模式和无效的`Accept`头部所使用的API将抛出一个未处理的`Symfony \Component\ HttpKernel \异常\ BadRequestHttpException`这应该是你应该妥善处理。

您可以在配置此`.env`文件。

`API_STRICT = FALSE`

###认证供应商

默认情况下只有`basic`的验证功能。验证进行了更详细的在后面的章节。

对于更复杂的配置，您将需要一个服务供应商或引导文件。

`$app['Dingo\Api\Auth\Auth']->extend('oauth', function ($app) {
   return new Dingo\Api\Auth\Provider\JWT($app['Tymon\JWTAuth\JWTAuth']);
});`

###节流/速率限制(本人:没弄懂)


默认速率限制为禁用。你可以用速度限制注册您的自定义节流，或使用现有的认证和未油门。

对于更复杂的配置，您将需要一个服务供应商或引导文件。

`$app['Dingo\Api\Http\RateLimit\Handler']->extend(function ($app) {
    return new Dingo\Api\Http\RateLimit\Throttle\Authenticated;
});`

###响应变压器

分形是默认响应变压器。

您可以在配置此`.env`。文件，但是，对于更复杂的配置，您将需要一个服务供应商或引导文件。

`$app['Dingo\Api\Transformer\Factory']->setAdapter(function ($app) {
    $fractal = new League\Fractal\Manager;

    $fractal->setSerializer(new League\Fractal\Serializer\JsonApiSerializer);

    return new Dingo\Api\Transformer\Adapter\Fractal($fractal);
});`

###响应格式

默认响应格式是JSON和JSON响应格式默认情况下注册。

你可以配置你的默认响应格式`.env`文件。进一步响应格式的配置需要发生在已发布的配置文件，服务提供商，或者在你的引导文件。

`API_DEFAULT_FORMAT = JSON`

`Dingo\Api\Http\Response::addFormatter('json', new Dingo\Api\Http\Response\Format\Jsonp);`

当包时遇到错误，它会尝试生成一个通用的错误响应，而不是倾销的异常给用户。它使用了错误的格式可以配置自己的喜好。

您必须在已发布的配置文件或引导文件进行配置。

`$app [ ' Dingo\Api\Exception\Handler ' ] -> setErrorFormat([ 
    ' error '  => [ 
        ' message '  =>  ' :message ' , 
        ' errors '  =>  ' :errors ' , 
        ' code '  =>  ' :code ' , 
        ' status_code '  =>  ' :status_code ' , 
        ' debug '  =>  ' :debug '
     ] 
]);`

###调试模式

由包处理的一般性错误包括调试，将与堆栈跟踪信息来填充它被激活密钥。

您可以在配置此`.env`文件。

`API_DEBUG = true`