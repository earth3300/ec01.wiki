1. `/0` points to static files, CDN ready (i.e. images, pdfs, mp4s, etc.)
2. `/1` points to all HTML content (not PHP files).
3. `/e` points to the logic, server based files that serve content.
4. All URLs other than the front page get routed internally to `/1`.
5. This prevents direct URL access to the server based files. It protects them.
6. If the `/1/index.php` file is a peer to `/e/index.php`, then it may have to use `/../` to go up one directory and then back.

If ALL HTML files are in a single directory AND we want to divide them out by type, then we need a second top level directory structure to handle this. Another rule states that the expected top level category does not require a name, but that subsequent categories in the same "range" do. Prior, we had divided the _types_ of directories out according to the part they played in a sentence. Thus, the who and where in directory #1. The what and how were in directory #2 and the why (the motivation, such as ethics, philosophy and religion) were in directory #3. If we have placed ALL HTML files in a single directory AND we want to continue with the numbering schema, then we may want to consider bumping the second and third level directories back one, so that what and how become #1 and the why becomes #2.

The reason we don't want to keep `/2` and `/3` as top level directories is because the internal rewriting adds a level of complexity. Another rule states that we want the HTML files to fall "naturally" where they are expected according to the URL, to keep rewriting to a minimum. The reason we allowed ourselves to do a single rewrite is for security purposes and for simplicity. We can now copy and back up ALL the HTML directories, and keep them separate from ALL the engine type, server accessible files. This makes sense from that standpoint.

Placing `/2` and `/3` in `/1` means that all PHP files that were in `/2` or `/3` are now in `/1`. This requires some careful thought as to the mapping of these server based files to the HTML directory structure.