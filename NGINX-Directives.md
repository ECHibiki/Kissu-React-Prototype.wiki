Kissu uses NGINX to determine resource locations.

As of current, pages are to be found on:

```
server {
	listen 80 default_server;
	listen [::]:80 default_server;

        root /home/ecverniy/Desktop/Kissu/Kissu-Vi;

	server_name localhost;

	location / {
		try_files $uri $uri/ @extensionless;
	}
	location ~* /[a-zA-Z0-9]+/(src|thumb)/ {
		try_files $uri $uri/ @extensionless;
	}
	location ~* /[a-zA-Z0-9]+/([a-zA-Z0-9]+)(\.json) {
		try_files $uri $uri/ @extensionless;
	}
	location ~* /[a-zA-Z\-]+/(.*?)\.(css|js) {
		proxy_pass http://localhost:4000;
	}
	location ~* /[a-zA-Z0-9]+/([0-9]+|index|catalog|archive)(|\.html) {
		rewrite ^(.*?)\.html $1;
		proxy_pass http://localhost:4000;
	}

    location @extensionless {
        rewrite ^(.*).html$ $1.php$is_args$args last;
        try_files $uri $uri/ $uri.html $uri.php$is_args$args;
    }

	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	}

}
```