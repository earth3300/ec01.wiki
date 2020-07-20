```
# Rewrite all requests to /foo
<IfModule mod_rewrite.c>
  RewriteEngine on
  RewriteCond %{REQUEST_URI} !^/foo/
  RewriteRule ^(.*)$ /foo/$1 [L]
</IfModule>
```