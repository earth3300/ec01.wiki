If the front page of a site is created as `index.html` then it will be picked up first by Apache servers by default. The second file looked for if the first one is not found is `index.php`. Therefore, placing an `index.html` at the root of the site that has all other content subsumed under the `/a` directory means WordPress can be set up with `WP_HOME` pointing to the `/a` directory, i.e. `https://www.domain-name.com/a/`. The drawback for this is that the `index.html` needs to be created manual or copied to the root directory after it is made as WordPress will then naturally place all content within the `/a` directory.

The option to this is to have an exception for the front page. The difficulty with this approach was that the "Content" page was created with the page stub `/a` meaning that the URL ended up being `/a/a`. In other words, it went too far in the other direction.  The goal is to use as minimal solution as possible, so that the site does not break if changes are made at the theme or plugin level. Working with `WP_HOME` is a good start, however, it then appears that another constant needs to be created, perhaps called `SITE_ROOT_PATH`. This is something already created elsewhere, for the EC01 model. The intent here is to make a version that stems off of that, but in a way that is more familiar to WordPress users.

Filtering the permalink using the following code did the trick.

```
function base_cache_adjust_sample_permalink( $permalink, $post_ID )
{
  if( 'home' == $permalink[1] ) {
    $arr[0] = str_replace( '/a/', '', $permalink[0] );
    $arr[1] = '';
  }
  return $arr;
}
add_filter( 'get_sample_permalink', base_cache_adjust_sample_permalink );
```
This can be found at this [gist](https://gist.github.com/earth3300/7577e49aa9d8160d1b8222f781b10394).

Also:

```
/**
 * Filters the permalink for a page.
 *
 * @since 1.5.0
 *
 * @example apply_filters(
 *   'page_link',
 *    string $link,
 *    int $post_id,
 *    bool $sample
 * );
 *
 * @param string $link    The page's permalink.
 * @param int    $post_id The ID of the page.
 * @param bool   $sample  Is it a sample permalink.
 */
function base_cache_filter_page_link( $permalink, $post_ID, $sample )
{
  if( strpos( $permalink, '/home' ) !== FALSE ) {
    $link = str_replace( '/a/home', '', $permalink );
  }
  return $link;
}
add_filter( 'page_link', 'base_cache_filter_page_link' );
```

Filters the page permalink, even the sample permalink (check).

