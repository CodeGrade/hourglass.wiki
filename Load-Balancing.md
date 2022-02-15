```nginx
upstream hg {
        server rocky1;
        server rocky2;
}

server {
        location / {
                proxy_pass http://hg;
                proxy_set_header Host $http_host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_redirect off;
                proxy_buffering off;
        }
}
```
- [ ] add special `location` block for `/cable` that points at redis, and configure rails to use redis: https://www.nginx.com/blog/websocket-nginx