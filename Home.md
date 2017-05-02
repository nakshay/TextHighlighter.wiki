# # Welcome to the TextHighlighter wiki!

**Current logic:**

Currently library is working based on tokens, The Java StringTokenizer is used to break the string into individual words/tokens, then these tokens are highlighted using HTML tags.

**The Issue:**

However the library is working perfectly fine if source text is provided with space between the words, but the motive behind publishing the library is for highlighting the source code, where most of programmers tend to write code without spaces.
 
Issue in current logic is each word needs to be separate in source string, refer below examples

* case 1:  public static -> correct, and will be highlighted properly 
* case 2:  publicstatic  -> incorrect, will not be highlighted

since library takes the color input for each word, if library is not able to detect word separately like in case 2,the text/code will not be highlighted and default color will be used to highlight the text.

**Resolution:**

Currently I am thinking about ways to detect the words(to be highlighted) from the given string, so that library can cover even second case as well.
  
I am open for suggestions and Pull request will be appreciated. 