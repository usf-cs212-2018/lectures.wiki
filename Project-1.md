# Inverted Index

For this project, you will write a Java program that processes all HTML files in a directory and its subdirectories, cleans and parses the HTML into words, and builds an inverted index to store the mapping from words to the documents and position within those documents where those words were found.

For example, suppose we have the following mapping stored in our inverted index:

```
{
	"capybara": {
		"input/mammals.html": [
			11
		]
	},
	"platypus": {
		"input/mammals.html": [
			3,
			8
		],
		"input/dangerous/venomous.html": [
			2
		]
	}
}
```

This indicates that after cleaning the HTML tags from the files, the word `capybara` is found in the file `input/mammals.html` in position 11. The word `platypus` is found in two files, `input/mammals.html` and `input/dangerous/venomous.html`. In the file `input/mammals.html`, the word `platypus` appears twice in positions `3` and `8`. In file `input/dangerous/venomous.html`, the word `platypus` is in position `2` in the file.

## Functionality

The core functionality of your project must satisfy the following requirements:

  - Process command-line arguments to determine the input to process and output to produce. See the [Input](#input) and [Output](#output) sections below for specifics.

  - Create a custom **inverted index** data structure that stores a mapping from a word to the HTML file(s) the word was found, and the position(s) in that file the word is located. The positions should start at 1. *This will require nesting multiple built-in data structures.*

  - If provided a directory as input, must find all files within that directory and all subdirectories and parse each HTML file found.  If provided a single HTML file as input, only parse that individual file. 

  - Any files that end in the `.html` or `.htm` extension (case insensitive) should be considered an HTML file.

  - Use the `UTF-8` character encoding for all file processing, including reading and writing.

  - For each HTML file, parse the file as follows:

    - In the raw HTML, replace any HTML comments, `head`, `style`, or `script` sections, remaining HTML tags, and HTML entities with a single space character. 

    - In the remaining text, replace any non-alphabetic character (such as punctuation like `?` or digits like `41`) with a single space. 

      :bulb: *The regular expression `(?U)[^\p{Alpha}\p{Space}]+` may be useful for the replace operation.*

    - In the remaining text, convert all remaining characters to lowercase, split the text into individual words by spaces, and store each word in an inverted index along with the normalized relative path to the original HTML file.

    :memo: *You may read in the entire HTML file into memory for this replace/parse operation. It is possible to read and process line-by-line, but significantly more complicated!*

  -  If the appropriate command-line arguments are provided, output the inverted index in pretty JSON format. See the [Output](#output) section below for specifics.

The functionality of your project will be evaluated with the `Project1Test.java` suite of JUnit tests. Please see the [[Projects]] page for more details.

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following command-line arguments:

  - `-path path` where the flag `-path` indicates the next argument is a path to either a single HTML file or a directory of HTML files that must be processed and added to the inverted index

  - `-index path` where the flag `-index` is an *optional* flag that indicates the next argument is the path to use for the inverted index output file. If the `path` argument is not provided, use `index.json` as the default output path. If the `-index` flag is not provided, <strong>do not produce an output file</strong>.

The command-line flag/value pairs may be provided in any order.

## Output

The output of your program should be a file that contains the contents of your inverted index in alphabetically sorted order as a nested JSON object using a "pretty" format with tab characters for indentation. For example:

```
{
	"capybara": {
		"input/mammals.html": [
			11
		]
	},
	"platypus": {
		"input/mammals.html": [
			3,
			8
		],
		"input/dangerous/venomous.html": [
			2
		]
	}
}
```

According to the [JSON standard](http://json.org/), numbers like integers should never be quoted. Any string or object key, however, should always be surrounded by `"` quotes. Objects (similar to maps) should use curly braces `{` and `}` and arrays should use square brackets `[` and `]`.

Each path should be a normalized relative path. Make sure there are no trailing commas after the last element. See the JSON files in the project tests `expected` directory for more examples.

<table><tr><td>
:bulb: <em>The project tests account for different path separators (forward slash <code>/</code> for Linux/Mac systems, and backward slash <code>\</code> for Windows systems). Your code does <strong>not</strong> have to convert between the two!</em>
</td></tr></table>

## Examples

The following are a few examples (non-comprehensive) to illustrate the usage of the command-line arguments. Consider the following example:

```
java Driver -path input/html/simple/hello.html
            -index index-path-hello.json
```

The above arguments indicate that `Driver` should build an inverted index from the single `hello.html` file in the `input/html/simple` subdirectory of the current working directory, and output the inverted index as JSON to the `index-path-hello.json` file in the current working directory.

```
java Driver -path input/html/simple -index
```

The above arguments indicate that `Driver` should build an inverted index from all of the HTML files found in the `input/html/simple` subdirectory of the current working directory, and output the inverted index as JSON to the default path `index.json` in the current working directory.

```
java Driver -path input/html/simple
```

The above arguments indicate that `Driver` should build an inverted index from all of the HTML files found in the `input/html/simple` subdirectory of the current working directory, but it should **NOT** produce an output file. It must still build the inverted index however! (This will be useful in the future projects when we add the ability to search.) 

## Hints

It is important to develop the project iteratively. In fact, you may already have certain components complete thanks to the homework assignments. One possible breakdown of tasks are:

  - Create code that handles parsing command-line arguments into flag/value pairs, and supports default values if a flag is missing a value.

  - Create code that is able to traverse a directory and return a list of all the HTML files found within that directory. The [File I/O (Featuring NIO.2)](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html) tutorials might be useful for this.

  - Create code that is able to parse text (not HTML) into words, including converting that text to lowercase, replacing special characters and digits with a space, and finally splitting that text by spaces. 

  - Create code that is able to clean all of the HTML tags from text, and then parse that text into words. 

  - Create code that handles storing a word, file path, and location into an inverted index data structure.

  - Create code that is capable of writing a nested data structure (matching your inverted index data structure) to a file in JSON format.

Test each part of your code. Keep in mind the tests provided only test the final output of your Java program. **You are responsible for testing the individual components of your code.**

Once you have the above components working, then you can work on integrating your code together. This part must still be done iteratively! Do not try to combine all of the code at once. First, work on being able to traverse a directory based on command-line parameters. Then, clean the HTML files found and output the cleaned words to the console. Finally, add those words to the index and write that index as JSON.

<table><tr><td>
:bulb: <em>These hints may or may not be useful depending on your approach. Do not be overly concerned if you do not find these hints helpful for your approach for this project.</em>
</td></tr></table>