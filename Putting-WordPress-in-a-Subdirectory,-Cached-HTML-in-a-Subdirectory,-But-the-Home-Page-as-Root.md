Some of the time, the simplest thing is the most difficult, if it hasn't been done that way by habit over time. What happens is that the assumption is made that this thing is done in a certain way. If that assumption changes, things break. This appears to be what is happening when the WordPress core is placed in a subdirectory, the cached HTML is placed in a subdirectory, but the home page needs to stay at the root.

The reasons for this are stated elsewhere, this deals with the mechanics of achieving that goal.

```
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On

# If the request is the root, stay there.
RewriteCond %{THE_REQUEST} \/
RewriteBase /

# Otherwise the base is /a
RewriteBase /a

RewriteRule ^index\.php$ - [L]

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

# if it is the root, stay there
RewriteCond %{THE_REQUEST} \/
RewriteRule . /index.php [L]

# for all other pages, redirect to /a/...
# RewriteCond %{THE_REQUEST} . [NC]
# RewriteRule . /a/index.php [L]
</IfModule>

# END WordPress
```



