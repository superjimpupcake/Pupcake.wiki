#### Pupcake allows custom event triggering. Each event in Pupcake has only one handler at any given time, so they will be "swappable".

The example below shows how to define node edit form fields using custom event triggering and event handler.

```php
<?php
//Assuming this is public/index.php and the composer vendor directory is ../vendor

require_once __DIR__.'/../vendor/autoload.php';

$app = new Pupcake\Pupcake();

$app->on("node.edit.form.fields", function(){
    $fields = array();

    $fields[] = array('type' => 'textfield', 'id' => 'title');
    $fields[] = array('type' => 'textbox', 'id' => 'body');
    $fields[] = array('type' => 'textbox', 'id' => 'summary');
    $fields[] = array('type' => 'image_upload', 'id' => 'logo', 'maxsize' => '2MB');
    $fields[] = array('type' => 'embed_video', 'id' => 'youtube-video', 'provider' => 'youtube');

    return $fields;
});

$app->get("node/:id/edit", function($req, $res) use ($app) {
    $fields = $app->trigger("node.edit.form.fields"); //the node edit form creation
    $res->send(print_r($fields,true));
});

$app->run();
```