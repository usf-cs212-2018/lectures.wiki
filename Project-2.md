Partial Search
=================================================

For this project, you will extend your [[previous project|Project 1]] to support exact search and partial search. In addition to meeting the previous project requirements, your code must be able to parse a query file, generate a sorted list of search results from the inverted index, and support writing those results to a JSON file. 

For example, suppose we are performing partial search on an inverted index with the words: `after`, `apple`, `application`, and `happen`. If the query word is `app`, your code should return results for both <code><b>app</b>le</code> and <code><b>app</b>lication</code> but *not* <code>h<b>app</b>en</code>.

The queries should be converted to a consistent format and stored in an alphabetically sorted order. For example, queries <code>DOG!</code> and <code>bat +ANT</code> should be converted and stored as <code>ant bat</code> followed by <code>dog</code> when processing.

Your search results must be sorted such that the most relevant search result is listed first, and the least relevant search result is listed last. You will determine relevance based on both the frequency of the query word and its position.

## Functionality ##

<div><table><tr><td>
📆 The functionality checkpoints for Project 2 are as follows:
<ul>
<li>105% - March 13</li>
<li><b>100% - March 20</b></li>
<li>90% - March 27</li>
<li>80% - April 3</li>
<li>70% - April 10</li>
<li>0% (Cutoff) - After April 10</li>
</ul>
</td></tr></table></div>

For this project, your code must pass all of the [[previous project requirements|Project 1]] and support the following additional functionality:

- Process additional command-line parameters to determine the file to parse for queries. See the [Input](#input) and [Output](#output) sections below for specifics.

- Efficiently return **partial** search results from your inverted index, such that any word in your inverted index that *starts with* a query word is returned.

- Efficiently return **exact** search results from your inverted index, such that any word in your inverted index that *exactly matches* a query word is returned.

- Sort the search results using a simple metric for relevance (see details below).

- Support multiple word search queries, where search results from individual query words are combined together. For example, a file should only appear *once* in the search results even if it contains multiple words from a query.

- Clean and store the queries processed from the query file in a consistent format. Use the same process you use to clean words before adding to your index, and sort all of the words in a multi-word query alphabetically. For example, queries "A B! C" and "c A b" should be considered the same query "a b c" and result in only one entry in the output. 

More details are provided next for how to read and parse queries and sort the search results.

### Query File Parsing ###

Queries will be provided in a text file. The input query file will consist of one multi-word search query per line. The query file may contain symbols and mixed-case words. You will need to perform the necessary transformations to match the queries with your inverted index. A sample query file may look like:

```
two
hello+world
elephANT & ANTelope
```

There are three different search queries in this example. The first line `two` consists of only one query word. The second line `hello+world` should have the special character replaced with an space to form a two word query `hello world`. The last line `elephANT & ANTelope` should be made all lowercase and have the special characters removed, resulting in the two word query `elephant` and `antelope`, then sorted to result in `antelope elephant` instead.

### Result Sorting ###

To rank your search results, use the following criteria:

- **Frequency:** Locations where the query word(s) are more frequent should be ranked above others. For example, suppose `a.html` has 5 partial matches to the query and `b.html` has 10 partial matches. In that case, `b.html` should appear in the results before `a.html`.

- **Position:** For locations that have the same frequency of query word(s), locations where the words appear in earlier positions should be ranked above others. For example, suppose `a.html` and `b.html` both have the same number of partial matches. If `a.html` has the first partial match in position 10 and `b.html` has the first partial match in position 5, then `b.html` should appear in the results before `a.html`.

- **Location:** For locations that have the same frequency and position, the results should be sorted by path in case-insensitive order. For example, suppose `a.html` and `b.html` both have the same number of partial matches and positions. If `a.html` and `b.html` are in the same directory, then `a.html` should appear in the results before `b.html`.

~~You can use the [`String.compareTo`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html#compareTo-java.lang.String-) method for comparing paths and [`Integer.compare(int, int)`](http://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html#compare(int, int)) or [`Integer.compareTo(Integer)`](http://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html#compareTo(java.lang.Integer)) to compare frequencies and positions.

### Multiple Word Queries ###

For multiple-word queries, you should add the count for each word together and use the earliest position any of the query words appear. 

For example, suppose the query words are `apple banana`. Let `file1.html` have 15 results for `apple` and let `file2.html` have 5 results for `apple` and 5 results for `banana`. Then, `file1.html` will be ranked higher than `file2.html` since the total count of 15 for `file1.html` is greater than that of 10 for `file2.html` (even though `file2.html` has both of the search terms). If `apple` first appears in position 3 in `file2.html` and `banana` first appears in position 14, then 3 should be used as the position for sorting.

## Input ##

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following **additional** command-line arguments:

- `-query filepath` where `-query` indicates the next argument is a path to a text file of queries to be used for search. If this flag is not provided, then no search should be performed. In this case, your code should behave exactly the same as the previous project.

- `-exact` where `-exact` indicates all search operations performed should be **exact** search. If the flag is NOT present, any search operations should be **partial** search instead.

- `-results filepath` where `-results` is an *optional* flag that indicates the next argument is a file path, and `filepath` is the path to the file to use for the search results output file. This may include partial or exact search results! If the `filepath` argument is not provided, use `results.json` as the default output filename. If the `-results` flag is not provided, do not produce an output file of search results but still perform the search operation.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 1]] as well.**

### Examples ###

The following are a few examples (non-comprehensive) to illustrate the usage of the command-line arguments. Consider the following example:

```
java Driver -path input/index/simple
            -query input/query/simple.txt
            -index index-simple.json
            -results results-simple.json
```

In this case your program should build an inverted index from all of the HTML files in the `input/index/simple` directory. It should then build **partial** search results for all the queries located in the file `input/query/simple.txt`. The inverted index should be output to the file `index-simple.json` in the current working directory, and the search results should be output to a file `results-simple.json`.

Next, consider the following example:

```
java Driver -path input/index/simple
            -query input/query/simple.txt
            -exact -results 
```

Your program should execute the same as before, except that it will not output the inverted index to file and will output **exact** search results to the default file `results.json` instead. Note that in this case, you must still build the inverted index even though you do not output it to a file.

Next, consider the following example:

```
java Driver -path input/index/simple
            -query input/query/simple.txt
            -exact
```

In this case, your program still executes as before but produces no output files. In general, if the flags `-index` or `-results` are not provided, then your program should not produce any output files. **Your code must still, however, build the inverted index and perform the search operation!** This is useful later for testing the efficiency of your code.

## Output ##

The output of your inverted index should be the same from the previous project. The output of your search results should be sorted alphabetically by the cleaned query line and only have one entry for each unique cleaned query line. 

Use "pretty" JSON with tab characters for each indent level. Each unique cleaned query should result in a single JSON object with a `queries` key that has the cleaned query string as a value, and a `results` key with an array of search results as a value. Each search result should be considered an object with "where" (for the quoted path), "count", and "index" (for position) keys, and the array should be sorted by the metrics discussed in [Result Sorting](#result-sorting). Consider the following example:

```
{
	{
		"queries": "ant eight nine seven",
		"results": [
			{
				"where": "html/simple/position.html",
				"count": 3,
				"index": 7
			}
		]
	},
	{
		"queries": "cardinal",
		"results": [
		]
	},
	{
		"queries": "four",
		"results": [
			{
				"where": "html/simple/position.html",
				"count": 1,
				"index": 4
			},
			{
				"where": "html/simple/index.html",
				"count": 1,
				"index": 6
			}
		]
	}
}
```

The example above demonstrates the case where there is only 1 search result, 0 search results, and 2 search results (note where the commas are included).

## Hints ##

It is important to develop the project **iteratively**. One possible breakdown of tasks are:

- Create a class that stores a single search result and implements the [`Comparable`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) interface. You will need data members for each of the sort criteria (frequency, initial position, and path).

- Add an exact search method to your inverted index data structure that takes already parsed words from a single query, and returns a sorted list of search results.

- Add a partial search method to your inverted index data structure that takes already parsed words from a single query, and returns a sorted list of search results. 

- Use lists and [`Collections.sort(List)`](http://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#sort(java.util.List)) to sort search results, not a [`TreeSet`] data structure. *Custom mutable objects do not behave well when used in sets or as keys in maps.*

- Create a query helper class, that is able to parse the query file into lines and lines into either an array or list of sorted cleaned words. For each query parsed, use the appropriate search method for your inverted index to get the results and save them to be output to a file later.

- Do not worry about efficient partial search until *after* you are getting correct results.

The important part will be to **test your code as you go**. The JUnit tests provided only test the entire project as a whole, not the individual parts. You are responsible for testing the individual parts themselves.

