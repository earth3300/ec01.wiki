```
  /**
   * Basic Rewrite (WordPress Standard)
   *
   * @return string
   */
  private function getRewriteBasic()
  {
    // Initialize.
    $str = PHP_EOL;

    $str .= '# BEGIN WordPress' . PHP_EOL;
    $str .= '<IfModule mod_rewrite.c>' . PHP_EOL;
    $str .= '  RewriteEngine On' . PHP_EOL;
    $str .= '  RewriteBase /' . PHP_EOL;
    $str .= '  RewriteRule ^index\.php$ - [L]' . PHP_EOL;
    $str .= '  RewriteCond %{REQUEST_FILENAME} !-f' . PHP_EOL;
    // $str .= '  RewriteCond %{REQUEST_FILENAME} !-d' . PHP_EOL;
    $str .= '  RewriteRule . /index.php [L]' . PHP_EOL;
    $str .= '</IfModule>' . PHP_EOL;
    $str .= PHP_EOL;
    $str .= '# END WordPress' . PHP_EOL;

    return $str;
  }
```

The above script has one line commented out; the line that gives a browser access to a directory. Normally, if a directory is present, the script will allow the browser to attempt to view that directory. This can lead to a security risk if that directory should not be viewed. This can happen if a common blogging platform called WordPress is installed in the root of the site. When this happens, `wp-includes` or a directory within `wp-admin` could potentially be viewed by merely directing the browser to `domain.com/wp-includes/`, for example. If that happens, the browser will do as instructed and attempt to view that directory, unless that option is turned off by `Options -Indexes`.

But if the `.htaccess` file at the root of the site directory does not provide an exception for viewing directories, then the request will _always_ be routed through `/index.php` (at the root of the site) _unless_ the browser is accessing a file. The first file the server looks for by default is `/index.html`. Thus, if this file is present, the server will return that. If it is not, the server will be routed through `/index.php`.

This then results in the script:

```
# BEGIN WordPress
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.php$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteRule . /index.php [L]
</IfModule>

# END WordPress
```
which is one line shorter than the original.