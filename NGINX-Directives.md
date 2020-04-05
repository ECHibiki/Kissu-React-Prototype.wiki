Kissu uses NGINX to determine resource locations.

As of current, react pages are to be found on:

```
	location ~* /[a-zA-Z0-9]+/([0-9]+|index|catalog|archive)(|\.html) {
		proxy_pass http://localhost:4000;
	}
```