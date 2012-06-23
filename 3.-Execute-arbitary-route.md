#### Pupcake can execute arbitrary route

In the example below, we build a URL Alias effect using arbitrary route execution.

```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->on("node.view", function($event){
    return "viewing node id ".$event->props('id');
});

$app->get("article/*path", function($req, $res){
    $map = array(
        "stock-exchange" => 1,
        "world/market/preview" => 2,
        "wine/list" => 3
    );
    $path = $req->params("path");
    if(isset($map[$path])){
        //we execute route node/:id with necessary parameters
        $res->send($res->toRoute("get", "node/:id", array('id' => $map[$path]))); 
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

The following example shows how to map different requests to node/:id 
```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->on("node.view", function($event){
    return "viewing node id ".$event->props('id');
});

$app->get("*path", function($req, $res){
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