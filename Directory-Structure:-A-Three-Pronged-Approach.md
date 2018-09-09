1. `/0` points to static files, CDN ready (i.e. images, pdfs, mp4s, etc.)
2. `/1` points to all HTML content (not PHP files).
3. `/e` points to the logic, server based files that serve content.
4. All URLs other than the front page get routed internally to `/1`.
5. This prevents direct URL access to the server based files. It protects them.
6. If the `/1/index.php` file is a peer to `/e/index.php`, then it may have to use `/../` to go up one directory and then back.
