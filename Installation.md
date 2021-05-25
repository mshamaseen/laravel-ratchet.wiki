
1. You need to install and enable `zmq` for PHP
```bash
sudo apt install php-zmq
```

2. Run the following command in the application path:
```bash
composer require shamaseen/laravel-ratchet
```

3. Publish websocket routes and configuration. \
run vendor publish command:
```bash
php artisan vendor:publish --tag=laravel-ratchet
```

4. In `config/app.php` and add the following to the `aliases` array:

```php
'WsRoute' => \Shamaseen\Laravel\Ratchet\Facades\WsRoute::class,
```