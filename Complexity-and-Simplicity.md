It is difficult to provide the right blend of complexity and simplicity. WordPress is complex, in some cases, unnecessarily so. However, providing an overly simplistic solution as a counterpoint doesn't do justice to the incredible amount of functionality created by the WordPress core along with a full set of plugins, working together with a well designed theme.

Before we go looking at that however, it has been noted that certain key elements could be better implemented "off the block" and thus provide a measure of simplicity, even before simplification occurs. One of these is the `post_id`. The first post by default is called "Hello World". The post_id for this occupies the first position in the lineup. Being the first in the lineup, it also coincides with the letter chosen for the HTML cache directory. This has been set to `/a`. We want to use this directory in a special way. Well, rather, we want to use it in a very simple fashion. Thus, by making a change in the function of the first record in the posts database, we can be off to a better start.

What was done was to change the "Hello World" post to a page (it was a post). Then, the title was changed to "Contents" and the post name was changed to "a" (from "Hello World!"). With these three changes made, we can then more reliably call this page from the database with the id. If this is not done, then we have to find out what that id is. As it could be anything at all, this turns out to be a poor use of resources. In other words, by deciding in advance what the structure of the website is going to be, we can move from waffling around to a solid assumption. The "Contents" page will be the first record in the database. It will have an ID of `1` and the name of this page will coincide to the directory named `/a`. Thus, we have moved from a few lines of code to determine what this is, to a few grains of code. Much better.

<h2>Providing a Border</h2>

The main idea behind putting both the WordPress core and the pages it generates in their own top-level subdirectories is something that is seen in everyday life. When we enter a house, we go through the front door. To get onto the freeway, we enter via the on-ramp. Etc. There is almost always a physical dividing line between the parts of a structure. If these were absent the entire structure would seem odd. 

To take a "run" at this idea, we need to start with what happens when a URL is accessed. There is a discussion as to whether or not the letters "www" should be added to a domain. Arguments in favour of it point out that--internally--the routing of a request to deliver a webpage is distinct from ftp and mail; both of which precede the domain at the server level. Thus, there is a "mail.example.ca" and an "ftp.example.ca". Since the service that is required for these is distinct from that required to deliver a web page, it makes sense to add the "www" before the domain, to make it clear to the server (and the outside world), exactly what it is that is being accessed.

Arguments in favour of going without the "www" may point out that the URL is shorter, and that "www" then doesn't need to be typed before the domain to access it. It may look cleaner and then people don't feel that they need to say the three "w"s when pronouncing the domain name. 

So, there are technical reasons for including the "www" and usability reasons for leaving it out.

<h2>Site Map</h2>

The site map is typically left as an afterthought, in the experience of the author. This is strange, especially when considering that it is vital to finding out what the site contains. After all, if all this effort is being put into making the information public, wouldn't it make sense to allow people to find that information, by providing a structured method for doing so. This isn't something that is new, by any stretch of the imagination. Tables of contents and indexes have been around as long as published books have. They should be an integral part of a website, but aren't. In fact the "index" page of a website likely took its cue from the index of a book. But the hint hasn't been taken, and people generally use the front page like a book cover, not as a listing of what is on the site.

However, once a book cover is opened, one of the first pages to find is the index, or Table of Contents. With this as a backdrop, it makes sense to use the first page of the static cached pages as the Table of Contents or index of those pages. This is easy enough to do. There are site map plugins that can perform this task. All they need to do is to point the page they create to this page. Done!

<h2>Proposed Pages and IDs</h2>

* Home (1)
* Content (2)
* News (3)