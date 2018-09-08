1. A directory SHOULD NOT be created unless it is expected to be used.
2. A directory MAY be empty, if it is expected to be used on a regular basis, such as for upgrades, but MAY NOT be left empty indefinitely. 
3. A directory name should be short, terse, yet descriptive.
4. Directory names with single characters SHOULD be reserved for top level directories.
5. A directory name MAY be split up into two directories (one below the other in terms of hierarchy) rather than using a hyphen.
6. The singular is preferred in most cases so that the complete URL when viewed by the end user refers to the single resource at the end of the URL. This completes the definition of the URL ([Uniform Resource Locater](https://tools.ietf.org/html/rfc1738)). It locates the resource, uniformly.
7. Place an empty index.html file in a directory to prevent the listing of that directory if `Options -Indexes` is not turned on in the server configuration.
8. If the listing of a directory IS required (such as for a directory containing images that are allowed to be viewed in their raw state), then DO NOT place an index.html file in that directory. Place `Options +Indexes` in an `.htaccess` file in that directory to allow viewing FOR THAT DIRECTORY ONLY, IF the server allows for `.htaccess` overrides. If the server configuration DOES NOT allow for overrides, then any `.htaccess` files will be ignored.

## Implications

WordPress should be prevented from creating new directories in the uploads folder by default when a new month begins as it is not known whether or not that folder will be used. The blog may have no uploads for years on end, yet creating month based folders by default will mean that there will be many empty folders. To determine whether or not anything is there, they have to be inspected manually. Therefore, a new month based folder should be created ONLY when the first upload for that month requires it.