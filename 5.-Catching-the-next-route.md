#### Pupcake allows using the $next function to catch the next matching route

In the example below, if a request is node/[id], it is not in the map, we hand it to the next matching route.

```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->on("node.view", function($event){
    return "viewing node id ".$event->props('id');
});

$app->get("*path", function($req, $res, $next){
    $map = array(
        "stock-exchange" => 1,
        "world/market/preview" => 2,
        "wine/list" => 3,
        "best/world/of/science" => 4,
    );
    $path = $req->params("path");
    if(isset($map[$path])){
        $res->send($res->toRoute("get", "node/:id", array('id' => $map[$path]))); //we forward the request to node
    }
    else if($req->arg(0) == 'node'){
        $next();
    }
});

$app->get("node/:id", function($req, $res) use ($app) {
    /**
     * We trigger the node.view event when we have node/1, node/2... in the request path
     * The second parameter in the trigger method is empty string since we don't have 
     * a default event handler callback for the node.view event
     */
    $output = $app->trigger("node.view", "", array('id' => $req->params('id')));
    $res->send($output);
});

$app->run();
```