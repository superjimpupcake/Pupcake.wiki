###Using constraint in route and using $next function to find the next route like Express framework
```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->usePlugin("Pupcake\Plugin\RouteConstraint"); 

$app->any("api/12", function($req, $res, $next){
    $next();
});

$app->any("api/:number", function($req, $res, $next){
    $next();
})->constraint(array(
    'number' => function($value){
        $result = true;
        if($value < 15){
            $result = false;
        }
        return $result;
    }
));

$app->get("api/12", function($req, $res, $next){
    $next();
});

$app->get("api/:number", function($req, $res, $next){
    $res->send("this is finally number ".$req->params('number'));
});


$app->run();
```

