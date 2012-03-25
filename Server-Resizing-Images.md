Server resizing images refers to altering the physical dimensions of an image on the server and responding to the client with the different sized image. This is usually done by including the desired dimensions of an image directly inside the request URL of the image. Once the server receives the request for the image, its able to resize the image according to the provided dimension in the URL. More info at [Image server from Wikipedia](http://en.wikipedia.org/wiki/Image_server).

There is no standard format to do this or any standard code that works across all servers. However, resizing images on the server is nothing new, most (if not all) server-side languages have the ability to take an image and dynamically resize it. Depending on which platform used, such as php, java, .net, python, ruby, etc., each one has their own way to complete the task, but the overall concept is the same. 

_**Below is just a small sample of available tutorials for the respective server-side languages. Please feel free to contribute useful resources:**_

* **Java**
    * [Java image resizer servlet](http://greatwebguy.com/programming/java/java-image-resizer-servlet/)

* **.Net**
    * [Resizing an Image On-The-Fly using .NET](http://www.codeproject.com/Articles/191424/Resizing-an-Image-On-The-Fly-using-NET)

* **PHP**
    * [TimThumb PHP Script](http://www.darrenhoyt.com/2008/04/02/timthumb-php-script-released/)

* **Python**
    * [Image resizing tips general and for python](http://united-coders.com/christian-harms/image-resizing-tips-general-and-for-python)

* **Ruby**
    * [Ruby+ImageMagick](http://www.imagemagick.org/RMagick/doc/)


_**Content Management System Image Resizing:**_

Some of the common content management systems have some sort of plugin or control of some sort already available for use. Below isn't by any means the all encompassing guide to CMS image resizing, but offers a few links for well known systems. If you have any additional resources please feel free to add them.

* **Drupal**
    * [Image Resize Filter](http://drupal.org/project/image_resize_filter)

* **Joomla**
    * [Image Resize](http://extensions.joomla.org/extensions/photos-a-images/images/articles-images/5694)

* **Sitecore**
    * [Querystring Image Resizing](http://briancaos.wordpress.com/2011/02/28/sitecore-image-parameters/)

* **Wordpress**
    * [WPThumb](http://wordpress.org/extend/plugins/wp-thumb/)
    * [IMAGE EXTRACTOR](http://wordpress.org/extend/plugins/image-extractor/)


_**Image Server Resources:**_

* [Open Source Image Servers (Wikipedia)](http://en.wikipedia.org/wiki/Imaging_server#Open_Source_imaging_server) 
* [Commercial Image Server (Wikipedia)](http://en.wikipedia.org/wiki/Imaging_server#Commercial_Image_Server)