# Overview
In the original [Slideshow widget](http://yootheme.com/demo/widgetkit/joomla/index.php/home/slideshow) you can add a link only to an item (that can be a text or a button) that is displayed in the overlay, e.g. the default _Read more_ button:

![Read more button](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/read-more.jpeg)

If you click anywhere else, nothing happens. However, you may want to make the whole overlay or the whole image (slide) to be clickable. This can be achieved using the following options:

![SlideshowEx settings](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/slideshowex-settings.jpeg)

The last option _Add link to overlay_ is used only if the overlay is used, i.e. the _Overlay_ option is set to anything other than _None_. More information:

* **Add link to image** - if checked, then the whole image will be clickable. This option is available only if the 'Show media' option is checked. If you use an overlay, probably you will want to activate 'Add link to overlay' option (see below) to make the whole area of the slide clickable.
* **Add link to overlay** - if checked, then the widget makes the whole overlay clickable. This option is available only if the 'Overlay' option is set to anything other than 'None'. Probably you will want to activate this feature both with 'Add link to image' option (see above) to make the whole area of the slide clickable. **Notice:** this feature automatically strips all links (`<a>` tags) from your overlay - it's a required action to avoid a possible collision of `<a>` tags that may happen.

# Example
[Click here](https://alpari-charity.ru) to see the example of using this SlideshowEx widget with the whole slide clickable on a real website. The slideshow is displayed on the top left portion of the web page:

![SlideshowEx example](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-slideshow-ex/images/example.jpeg)