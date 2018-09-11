After months of wading through complexity and batting down the bulrushes, the marsh of PHP and WordPress (yes, you) is starting to look more like a planned garden. The path to this pond lay in putting complexity in a bin, then shutting the door and dealing with the concept, not the complexity.

1. Create a directory structure that makes sense.
2. Separate media files from HTML. Keep them as peers.
3. Separate PHP files from both media files and HTML. Keep them as peers.
4. Mirror the directory structure created for the HTML in the media directory.
5. Create a simple plugin that pulls the media files in that match the HTML directory.
6. List the media files in valid HTML.