There is a cost to change, and there is a cost to doing nothing. The cost to the change may have to do with the transition and not the end result. For example, if the change results in an improvement, the improvement should not be faulted by the transition _to_ the improvement. It is possible that a transition causes the system to break. Therefore the change should be implemented only if it can be determined that any breakage is acceptable, and that the end result will be worth the effort. Finally, in some cases, it is possible to build the new system alongside the old, test the new system first and then make the switch in a single move, so that the time involved is minimal (less than a day) and the effects of the transition are barely noticeable; apart from the improvement.

This discussion is taking place in the context of introducing a small change to the way WordPress typically saves content. Although it is a relatively minor change on the surface, it incorporates a shift in assumptions, below the surface. On the surface a URL created by WordPress typically looks like this: `https://www.example.com/the-post-title-here/`. While fairly innocuous looking, it hides a number of layers of complexity below the surface. One of these layers of complexity is what happens when that page is cached.

<h2>What is a Cached Page?</h2>

A cached page is a static HTML file that is typically saved as `index.html`. Although there are some variants of this that have to do with minification and compression, for the purposes of this discussion, we will stick with `index.html`. This file is saved to a storage medium, which used to be a spinning hard disk with a needle (HDD), but now is increasingly becoming a solid state drive (SSD), which are more robust, can be faster and have no moving parts. Whichever media type is used (HDD or SSD), the end result is a static file stored as ones and zeros that can be accessed by the browser when it requests a page. This is distinct from a page that is assembled when it is requested. Assembling a page takes time and it is unnecessary if that page does not change from request to request.

<h2>Where Should the Cached Page Be Stored?</h2>

As was mentioned, WordPress typically stores cached pages at {wp-content}/cache/{cache-plugin-name}/{domain-name.com}/{the-post-title-here}. Each post or page gets its own directory, and in that directory is stored the file described above; a file called `index.html` containing the page in its entirety, exactly as it will be delivered to the browser when requested by the server, so that it can be viewed by the end user. It can be seen by examining the path to this page that there are a lot of parts to it. The domain name is redundant on a single site installation, but is likely placed there because WordPress is also built to handle multisite installations. However, since this discussion is concerned only with single site installations, this information is redundant. 

Second, the "cache-plugin-name" is in place because different caching plugins can be added. Each has their own unique characteristics. So, rather than to cause a conflict between caching plugins, the caching plugin name is added to the path. This is additional information which is not necessary if there is full control over the site and only one caching plugin will be added at a time. Therefore two layers of complexity can be removed.

Third, the word "cache" is in the path because the `cache` directory is contained by default in the `wp-content` directory. This is the directory where ALL user files are placed by default. It also includes directories for themes and plugins as well as uploads. Plugins or themes can add directories here as they wish, so this directory can become quite cluttered. Since having a cached file which needs to be accessed by the browser in a directory like this serves no purpose other than as a "catch all" bin for anything that might be added to the site by the user, the word `/wp-content` can be removed from the path.

This leaves the word `/cache` in the root of the directory. Now this directory is starting to see the light of day. If, for instance, this word was changed to `/html`, we would be done. All HTML that the site generates can be placed here. This is in fact what ietf.org for its Internet Standards drafts. See, for example: [https://tools.ietf.org/html/rfc8089](https://tools.ietf.org/html/rfc8089). This article is in a subdomain, which can be see on the left, and the word `/html` can be seen on the right, balancing the structure out.

<h2>Placing the Front Page at the Root of the Domain</h2>

It is very easy to place the entirety of the content WordPress generates into a subdomain. All that needs to be done is to set `WP_HOME` to that subdomain. This would look like this: `define( 'WP_HOME', 'https://domain-name.com/html` );` If `WP_HOME` was set like this, all pages and posts created would automatically appear in the `/html` directory, including the front page. But what if we do not want to make such a drastic change. People are used to seeing the front page of a web site as "https://domain-name.com" and it would be disconcerting, even if mildly so, to have "https://domain-name.com" to always forward to: "https://domain-name.com/html/". After all, if we are the HTML wizards we pretend to be and technology is so advanced, surely it would not be so difficult to keep the front page as the bare root of the domain, and then put all subsequent pages as `/html`, would it?

Apparently it is not that straightforward. 

When `WP_HOME` is set in the configuration file of WordPress `wp-config.php`, it is accessed every time a reference is needed to the URL of the site. This includes when a page is being created by the WordPress core files and functions. Externally, all that needs to be done is to set `WP_HOME` to the bare domain when only the bare domain is requested, and then to add the `/html` part when it is not. However, internally, when a page is created, this distinction is not available. This means that the process needs to be captured on a post save and that distinction made. This can be done, but it is not as easy as one might imagine at first glance.

<h2>Adjusting the URL on Page Creation</h2>

The code would look something like this:

```
/** On save post, cache post */
add_action( 'save_post', 'wp_bundle_cache_content' );

/**
 * Cache the content. Overwrite is assumed.
 * 1. Get the post object.
 * 2. Need any directories.
 * 3. Make sure the directory in which to write exists
 * 4. Wrap the contents in proper HTML and add heading (title) and time stamp.
 * 5. Print the file to disk.
 * @param int $post_id
 * @return --
 */
function wp_bundle_cache_content( $post_id )
{
  if ( ! wp_is_post_revision( $post_id ) && ! wp_is_post_autosave( $post_id ) ) {
    //and not trash
    $post = get_post( $post_id );
    $slug = get_post_field( 'post_name', $post_id );
    if ( $path = wp_bundle_get_cache_path( $post_id, $post -> post_type, $slug ) ) {
      $file = $path . SITE_ARTICLE_FILE;
      $article = wp_bundle_content_wrap( $post );
      if ( $result = wp_bundle_cache_path_check( $path , $file ) ){
        $result = file_put_contents( $file, $article );
      }
    }
  }
}

```
The difference is that there would be a check for whether or not the page was the front page. In addition, a check needs to be performed for the `/html` index page, which is being used as an actual "index" page. Thus, it will provide a list of all the pages (and posts) on a site exactly as a site map would do. This means that this indexing page _already has_ its name in the URL, but it requires a name in the URL to exist. So, we have to make some modifications internally to make this happen, so that this name does not appear twice in the URL.