## Slides

- [Dynamic Webpages - Introduction](../blob/master/Servlets/slides/Dynamic%20Webpages%20-%20Introduction.pdf)
- [Dynamic Webpages - Servlets](../blob/master/Servlets/slides/Dynamic%20Webpages%20-%20Servlets.pdf)

## Code

- [Servlets](../tree/master/Servlets)

## Videos

<table><tr><td><em>
:+1: Sophie's videos are from the 2017 course, but are a great source for review.
</em></td></tr></table>

- [Dynamic Webpages - Setup](https://youtu.be/X5gr591JsLQ)
- [Dynamic Webpages - Context Server](https://youtu.be/kJDmEom17-Q)

## Resources

The following API documentation may be useful:

- [javax.sevlet](http://docs.oracle.com/javaee/6/api/)
- [org.eclipse.jetty](http://download.eclipse.org/jetty/stable-9/apidocs/)

## Setup

To add [Jetty](http://www.eclipse.org/jetty/) as a user library in Eclipse, you will need the aggregate `jar` files located at the following links:

- [`jetty-all-9.x.x.jar`](http://central.maven.org/maven2/org/eclipse/jetty/aggregate/jetty-all/)
- [`javax.servlet-3.x.x.jar`](http://central.maven.org/maven2/javax/servlet/javax.servlet-api/)

Replace each `x` with the latest stable version numbers. For help with embedded Jetty, see:

- [Jetty Development Guide - Embedding](http://www.eclipse.org/jetty/documentation/current/advanced-embedding.html)

I also recommend you consider the [Apache Commons Lang](https://commons.apache.org/proper/commons-lang/) library, which has several useful utilities. 

- [`commons-lang3-v.v.jar`](http://commons.apache.org/lang/download_lang.cgi)

You must have the `jetty` and `commons` user libraries setup in Eclipse for this project to compile properly. Otherwise, you will need to configure the build path.
