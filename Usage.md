To run the WebSocket, run the following command:

```bash
php artisan run:websocket
```
Note: The default listening port is 8080, If you want to listen on another port just add `WEBSOCKET_PORT={PORT_NUMBER}` to your `.env` file.

#### Routes
After publishing the package, you will find websocket file in routes path, here you can define routes for websocket.
i.e.
```php
WsRoute::make('initializeWebsocket', 'Shamaseen\Laravel\Ratchet\Controllers\InitializeController', 'index');
```

By default, the package will check for authentication in every request, if you don't want to check for authentication for a specific request you can set a false boolean value in the 4th parameter in `WsRoute::make` function.

#### Controllers
make whatever controller you wish, but extend it from `WebSocketController`.

You will find some properties in WebscoketController which you can use and it is self-explained by PHPDoc.

* request \
here you will find all the data which is sent by front-end  side.

* receiver \
One thing to note, any properties modification in WebsocketController will be only available for the current request, if you want to make a change in a specific property and then access it in any request and any user, you should use receiver property. \
i.e If you want to add a user to a room, you should add it in room property inside receiver property and not directly to rooms property in WebsocketController.

* conn \
Ratchet connection Interface

* error($request,ConnectionInterface $from, $error)
If you want to cut the request and stop the process just call error function.

* sendToUser($user_id,$data)
To send a message to a user

If you want to deal with rooms, you can use RoomUtility trait in your controller to have access to rooms manipulation pre-defined functions. 

#### Validation
Use `$this->validate()` the same way you use it with laravel !

# Close Connection callback
Some time you need to run a method when a user close his connection, i.e when the user close his browser, close the website tab, or even get out from the current page.
To do so you can assign an `OnClose` route to be called by calling `onClose` function from inside your you controller:

``
$this->getClient()->onClose('your route here');
``

then your route will be triggered whenever the user close the connection.