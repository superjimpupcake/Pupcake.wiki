#### Pupcake event helpers are, in essence, a callback function to join the process of handling an event.

One usage of event helpers is to create form fields, see the example below:

```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->on("node.edit.form.create", function($event){
    $title = function(){
        return array('type' => 'textfield', 'id' => 'title');
    };
    $body = function(){
        return array('type' => 'textbox', 'id' => 'body');
    };
    $summary = function(){
        return array('type' => 'textbox', 'id' => 'summary');
    };
    $logo = function(){
        return array('type' => 'image_upload', 'id' => 'logo', 'maxsize' => '2MB');
    };

    return $event->register(
        $title, $summary, $logo, $body
    )->start();
});

$app->get("node/:id/edit", function($req, $res) use ($app) {
    $fields = $app->trigger("node.edit.form.create"); //the node edit form creation
    $res->send(json_encode($fields));
});

$app->run();
```