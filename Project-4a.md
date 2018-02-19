# Web Crawler

For this project, you will extend your [[previous project|Project 3]] to support building your index from the web instead of a directory of text files. Your web crawler should be multithreaded using a work queue and should process URLs in a breadth-first manner. You should not need to change your inverted index data structure or searching code for this project.

The output requirements of this project are identical to the [[previous project|Project 3]], except everywhere you had file paths you will have absolute URLs.

## Functionality

For this project, your code must pass all of the [[previous project requirements|Project 3]] and support the following additional functionality:

- Add support to build the inverted index from a seed URL instead of a directory using a web crawler.

- The web crawler must be multithreaded using a work queue such that each URL that must be crawled is handled by a single worker thread.

- To avoid a infinite crawl, the web crawler should parse up to a fixed limit of unique URLs as specified by a command-line argument. If the argument is missing, the crawler should parse up to a maximum of 50 links by default (including the seed URL). 

- The web crawler must use [sockets](https://docs.oracle.com/javase/8/docs/api/java/net/Socket.html) to download webpages over HTTP when crawling. It is acceptable to read the entire web page into memory at once.

  <em>You may NOT use the [`URL`](https://docs.oracle.com/javase/8/docs/api/java/net/URL.html) class to download the HTML, but you may use this class to parse and clean URLs (see the **Relative URLs** and **Unique URLs** sections below).</em>

- Convert all processed URLs to a consistent absolute form (remove fragments, convert relative URLs to absolute URLs, etc.) and do not process the same URL more than once. For example, if you already processed <http://cs.usfca.edu/~cs212/gutenberg/1228.htm> and encounter <http://cs.usfca.edu/~cs212/gutenberg/1228.htm#link2H_4_0006>, you should *not* re-process this URL and it should not count towards the total. 

  <em>The Link Parser homework assignments may be useful for this!</em>

- Use a **breadth-first** approach to crawling URLs. For example, suppose the seed URL has 49 or more URLs on the page. The first 49 URLs on the seed page (plus the seed URL itself) should be a part of the crawl. 

  *If you use the work queue correctly, then crawling will automatically be breadth-first.*

- For each cleaned, unique URL that must be crawled:

  - Each worker thread should be responsible for parsing a single link.

  - Parse all of the URLs on the page, and add to the queue of URLs to process as appropriate. (You must do this before you remove the HTML tags.)

  - Remove any `style` and `script` segments and remove all of the HTML tags and entities.

  - Clean and parse the resulting text to populate the inverted index.

Your program should still support building your index from a directory if provided. The exact and partial search functionality should remain unchanged. You should not need to modify any of your previous classes except for `Driver` for this part of the project!

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following additional command-line arguments:

- `-url seed` where `-url` indicates the next argument `seed` is the seed URL your web crawler should initially crawl to build the inverted index.

- `-limit total` where `-limit` indicates the next argument `total` is the total number of URLs to crawl (including the seed URL) when building the index. Use `50` as the default value if this flag is not properly provided.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 3]] as well.**

## Output

The output of your inverted index should be the same from the [[previous project|Project 3]]. However, you should only generate output files if the necessary flags are provided.