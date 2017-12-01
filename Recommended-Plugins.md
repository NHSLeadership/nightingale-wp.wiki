## For creating forms:

[Gravity Forms](http://www.gravityforms.com/) (GF) is pretty-much the defacto forms application for WordPress, and with good reason. The Nightingale-WP theme is compatible with GF, and all your forms will be correctly styled if you use it.

## To display retina images:

[WP Retina 2x](https://wordpress.org/plugins/wp-retina-2x/)

This plugin detects if a retina display is being used and, if so, uses the appropriate images. All you have to do, apart from installing and activating it, is make sure you have retina-ready images (i.e. double resolution) with @2x in their file names (e.g. logo@2x.png) and make sure they are in the same folder as the standard images, which should have the same name as the retina images minus the @2x part (e.g. logo.png).

## To control which widgets are shown on which posts/pages:

### Jetpack's [Widget Visibility](https://jetpack.com/support/widget-visibility/) feature.
This is probably the most user-friendly option, but Jetpack is quite a heavyweight plugin and not everyone wants to connect to wordpress.com.

### The [Widget Logic](https://en-gb.wordpress.org/plugins/widget-logic/) plugin.
In theory, this is the most flexible option, but I couldn't get it to work on any theme! If it works for you, then look no further (as long as you don't mind writing some basic PHP code).

### The [Widget Context](https://wordpress.org/plugins/widget-context/) plugin.
This is a good compromise between the above two options - and it definitely works!
Using the `Target by URL` option, I was able to have category and tag widgets displayed where I wanted with the following logic:
```
/category/*
/tag/*
/evaluation-reports
```