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

When WordPress creates a new page, it assumes it begins at the root, unless told otherwise. If we want to place all pages within a subdirectory, we need to tell it that. To do that, we need to set the parent automatically on post save, which we can do.

```
/wp-config.php:51

if( '/' == $_SERVER['REQUEST_URI'] ){
  // No `/a` at the end.
  define( 'WP_HOME', 'http://example.ca/' );
}
else {
  // Note the `/a` at the end.
  define( 'WP_HOME', 'http://example.ca/a' );
}
```

<h2>Problems Encountered</h2>

When working from a new site install to moving directories around, a `403-Forbidden` error is encountered when attempting to access the static cached directory (called `/a` in this case). For some reason--even though the server is instructed to use `/index.php`, which is in the root of the set of files being used, it does not find this index file, but instead is stuck on the file that isn't there. The directive states that if what is being accessed is neither a file nor a directory, that it is to use `/index.php`, but it does not do this. It is not sure why this is.
