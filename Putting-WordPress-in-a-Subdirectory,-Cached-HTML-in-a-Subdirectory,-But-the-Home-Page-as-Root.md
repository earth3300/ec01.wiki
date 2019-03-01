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
/wp-includes/functions.php:3257
/**
 * Retrieve the WordPress home page URL.
 *
 * If the constant named 'WP_HOME' exists, then it will be used and returned
 * by the function. This can be used to counter the redirection on your local
 * development environment.
 *
 * @since 2.2.0
 * @access private
 *
 * @see WP_HOME
 *
 * @param string $url URL for the home location.
 * @return string Homepage location.
 */
function _config_wp_home( $url = '' ) {
  if ( strpos( '/a', $url ) !== FALSE && defined( 'WP_HOME' ) ) {
      return untrailingslashit( WP_HOME );
  }
  else {
    return $url;
  }
}
```

