### Sending data to a user 
If you want to send data to a user from outside of Websocket controller (i.e from Laravel controller or laravel Job), just use Websocket static functions, like this:
```php
\Shamaseen\Laravel\Ratchet\Externals\WebSocket::sendToUser($user_id,array $data))
```

Easy as it is.

### Check if a user is online
```php
\Shamaseen\Laravel\Ratchet\Externals\WebSocket::isOnline($user_id)
```

You can also use these static methods in ``WebSocket`` class from anywhere!
 
How easy :)

Note: The default listening port for ZMQ is 5555, If you want to listen on another port just add `ZMQ_PORT={PORT_NUMBER}` to your `.env` file.


### Run custom function from the WebSocket
To make the WebSocket run a custom function, call `call` method in Laravel, like the following:

```php
WebSocket::call($classNamespace,$method,... $arg);
```

Make sure that the user is authenticated before calling this method, as it will return an error if the current user is not authenticated.