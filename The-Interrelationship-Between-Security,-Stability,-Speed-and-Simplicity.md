A reworking of the directory structure for a typical site has resulted in a number of improvements. They are interrelated. For example, by rewriting all URLs into a subdirectory, all HTML files can then be placed into this sub-directory, naturally separating them out from other functionality that is contained in the publically accessible HTML directory, normally called `public_html`. 

That is, there is no need to make server only accessible files publicly accessible, at all, yet through convention and for the sake of simplicity, they are bundled into a package that is then dropped as a whole into the `public_html` directory. Rather than taking the step of moving all of these server only accessible files one level above `public_html`, the next step is taken to move the viewable files one directory down. As a result, the HTML files become a peer of the server only accessible files which perform the logic and database calls behind the construction of a web page. 

In a second related move, all of the files deemed as “static”, such as images, PDFs, docs, and audio and video files, are also placed in a directory as a peer of the HTML files. This results in a three pronged directory structure; namely, static files, HTML files and server based files. This then makes each of these prongs much simpler as each requires special treatment.


 
