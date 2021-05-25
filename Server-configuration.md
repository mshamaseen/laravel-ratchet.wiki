If you want to connect the WebSocket to an HTTPS website, You should use `wss` instead of `ws` when making an instance from the Shama class, you can add a path for the URL but you need to add these lines to Nginx host configuration (suppose your URL path is /wss2):
```
map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

location /wss2 {
 
         # prevents 502 bad gateway error
         proxy_buffers 8 32k;
         proxy_buffer_size 64k;
 
         # redirect all HTTP traffic to localhost:9090;
         proxy_pass http://0.0.0.0:9090;
         proxy_set_header X-Real-IP $remote_addr;
         proxy_set_header Host $http_host;
         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 
         # enables WS support
         proxy_http_version 1.1;
         proxy_set_header Upgrade $http_upgrade;
         proxy_set_header Connection $connection_upgrade;
 
        proxy_read_timeout 999999999;
 
 }
```
