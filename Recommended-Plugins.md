## To control which widgets are shown on which posts/pages:

### Jetpack's [Widget Visibility](https://jetpack.com/support/widget-visibility/) feature.
This is probably the most user-friendly option, but Jetpack is quite a heavyweight plugin and not everyone wants to connect to wordpress.com.

### The [Widget Logic](https://en-gb.wordpress.org/plugins/widget-logic/) plugin.
In theory, this is the most flexible option, but I couldn't get it to work on any theme! If it works for you, then look no further.

### The [Widget Context](https://wordpress.org/plugins/widget-context/) plugin.
This is a good compromise between the above two options - and it definitely works!
Using the `Target by URL` option, I was able to have category and tag widgets displayed where I wanted with the following logic:
```
/category/*
/tag/*
/evaluation-reports
```