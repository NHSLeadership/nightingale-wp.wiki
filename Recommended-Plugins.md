## For styling emails:

[WP HTML Mail](https://wordpress.org/plugins/wp-html-mail/)

## For creating forms:

[Gravity Forms](http://www.gravityforms.com/) (GF) is pretty-much the defacto forms application for WordPress, and with good reason. The Nightingale-WP theme is compatible with GF, and all your forms will be correctly styled if you use it.

## To display retina images:

[WP Retina 2x](https://wordpress.org/plugins/wp-retina-2x/)

This plugin detects if a retina display is being used and, if so, uses the appropriate images. All you have to do, apart from installing and activating it, is make sure you have retina-ready images (i.e. double resolution) with @2x in their file names (e.g. logo@2x.png) and make sure they are in the same folder as the standard images, which should have the same name as the retina images minus the @2x part (e.g. logo.png).

## To control which widgets are shown on which posts/pages:

[Widget Context](https://wordpress.org/plugins/widget-context/)

Using the `Target by URL` option, I was able to have category and tag widgets displayed where I wanted with the following logic:
```
/category/*
/tag/*
/evaluation-reports
```

## To add standard blocks to the WordPress post/page editor:

[Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro)

Allows fields to be set up such as _header_, _leading-paragraph_, _image_, etc. and then grouped into pre-defined sets so that posts/pages contain all the necessary elements, properly styled.
