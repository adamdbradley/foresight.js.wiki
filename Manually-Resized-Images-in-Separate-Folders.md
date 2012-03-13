If server resizing images isn't your foreseeable future that's fine, because you could still manually resize multiple version of the same image. While this is a more time consuming method, it still can do the trick, and depending on your requirements may be the best option for you.

Lets say that your standard image size is always 250x250 on all your product pages. With that standard size you could place all of your those images in a /250x250/ directory, something like:

`<img src="http://www.example.com/images/250x250/product1.jpg" />`

Now if you wanted to target higher resolution displays and take advantage of the hi-rez plugin, you would also make a /500x500/ directory for all the same images, but resized to be larger, such as:

`<img src="http://www.example.com/images/500x500/product1.jpg" />`

**NOTE:** If you're resizing images you should never start small and scale up. Taking a 250x250 image and resizing it to be 500x500 doesn't improve its quality, it only magnifies a lower quality iamge. When resizing images make sure you're always starting from a quality image which is larger than your desired size and scaling down.