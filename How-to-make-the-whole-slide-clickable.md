# Overview
In the original [Slideshow widget](http://yootheme.com/demo/widgetkit/joomla/index.php/home/slideshow) you can add a link only to an item (that can be a text or a button) that is displayed in the overlay, e.g. the default _Read more_ button:

![Read more button](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/read-more.jpeg)

If you click anywhere else, nothing happens. However, you may want to make the whole slide to be clickable. This can be achieved using the following option:

![SlideshowEx settings](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/slideshowex-settings.jpeg)

**Notice:** this feature automatically strips all links (`<a>` tags) from your overlay (if overlay is enabled) - it's a required action to avoid a possible collision of `<a>` tags that may happen.

# Example
[Click here](https://alpari-charity.ru) to see the example of using this SlideshowEx widget with the whole slide clickable on a real website. The slideshow is displayed on the top left portion of the web page:

![SlideshowEx example](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/example.jpeg)