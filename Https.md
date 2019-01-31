# How to use nginx + uwsgi + https

/etc/nginx/sites-available/default

```
server {
    listen  80;
    server_name www.example.com;

    rewrite ^(.*)$  https://$host$1 permanent;
}

server {
    listen       443;
    server_name  www.example.com;

    ssl          on;
    ssl_certificate www.example.com.crt;
    ssl_certificate_key www.example.com.key;
    ssl_session_timeout 5m;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
    ssl_prefer_server_ciphers on;

    location / {
        include uwsgi_params;
        uwsgi_connect_timeout 30;
        uwsgi_pass unix:/home/ubuntu/lab-item-tracking/uwsgi.sock;
        index index.html index.htm;
        client_max_body_size 75M;
    }
}
```

uwsgi.ini
```
[uwsgi]
chdir = /home/ubuntu/lab-item-tracking/
module = lab_item_tracking.wsgi
socket=/home/ubuntu/lab-item-tracking/uwsgi.sock
master = true
processes = 1
threads = 4
enable-threads = True
daemonize = /var/log/uwsgi.log

stats=%(chdir)/uwsgi.status
pidfile=%(chdir)/uwsgi.pid

buffer-size = 21573
vacuum = true
uid=root
gid=root
static-map=/static=/home/ubuntu/lab-item-tracking/static
```