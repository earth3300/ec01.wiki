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