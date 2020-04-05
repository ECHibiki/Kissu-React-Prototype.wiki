Kissu uses NGINX to determine resource locations.

As of current, react pages are to be found on:

```
	location ~* /[a-zA-Z0-9]+/([0-9]+|index|catalog|archive)(|\.html) {
	    proxy_pass http://localhost:4000;
	}
```

Other files such as JSON, certain HTML and PHP are handled by 
```
	location / {
	    try_files $uri $uri/ @extensionless;
	}
        location @extensionless {
            rewrite ^(.*).html$ $1.php$is_args$args last;
            try_files $uri $uri/ $uri.html $uri.php$is_args$args;
        }

	location ~ \.php$ {
	    include snippets/fastcgi-php.conf;
	    fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	}
```