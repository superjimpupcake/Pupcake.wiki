#### Pupcake supports request forwarding. An http request can be forward to another internal request in the same request lifecycle.

In the following example, all get requests api/:api requests are forwarded to get request node/1.

```php
<?php

//Assiming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->get("api/:api", function($req, $res){
    $output = $res->forward("get", "node/1");
    $res->send($output);
});

$app->get("node/:id", function($req, $res){
    $res->send("at node ".$req->params("id"));
});

$app->run();
```