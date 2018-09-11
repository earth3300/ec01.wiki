After months of wading through complexity and batting down the bulrushes, the marsh of PHP and WordPress (yes, you) is starting to look more like a planned garden. The path to this pond lay in putting complexity in a bin, then shutting the door and dealing with the concept, not the complexity.

1. Create a directory structure that makes sense.
2. Separate media files from HTML. Keep them as peers.
3. Separate PHP files from both media files and HTML. Keep them as peers.
4. Mirror the directory structure created for the HTML in the media directory.
5. Create a simple plugin that pulls the media files in that match the HTML directory.
6. List the media files in valid HTML.

Thus:

```
/0 {media}
/1 {HTML}
/e {PHP}
```

For example, the article:

`example.ca/architecture/shelter/micro-cabin/` 

would have media for that in:

`/0/media/architecture/shelter/micro-cabin/`

To list the images for that article in page, all I need to do is:

`[media-list dir="/architecture/shelter/micro-cabin/"]`

To make this work better, all I need to do is to ensure a consistency to my images. That is when I crop, scale and upload them, keeping them to a viewable size, such as 600px or 800px wide, would mean they all would display neatly.

Since I have already enforced a rule whereby all images have only a three character extension (jpg instead of jpeg), I can use a very simple function in PHP (called `glob`) to pull in only files of those type. 

WordPress does not natively pull in files in the image directory. In order for it to recognize images, they have to be in the database. However, this creates a layer of complexity we may want to do without. This mean all our front end work (of battling through the bulrushes) results in a much simpler and more resilient system.

Not only that, but since we have also used a class which places all WordPress hooks outside of it, we could actually just place this function inside the image directory and have it generate the images in that directory, with very few modifications. Here is the [plugin](https://gist.github.com/earth3300/3f9ed7ae03ee715d4b1bfe1b12a16075) to use with WordPress and here is the plugin to place in the image directory as an `index.php` file and have it automatically generate valid HTML. 