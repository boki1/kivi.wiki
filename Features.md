Features
===========

**NB:** Currently only the first two stages of compiling are implemented (lexing and parsing). Therefore "supporting" a feature means that it is implemented in the forementioned stages.  

### Language
The **current** key functionalities supported are:
* mathematical expressions
* variable definitions
* control flow
     - `if` statements
     - `while` statements
* function definitions

***

### Additional tools
* Parsing tree visualization
This is a layout of the parsing. The pictures below show how the parser has interpreted the function called `foo` - we see that the variables are interpreted as such. This feature is used with the `PARSING_VISUALIZATION_ENABLED` flag. It creates a file called `dot_file.gv` and opens it in a gtk window while the program is running. You can simply then convert it to pdf using `dot -Tps dot_file.gv -o [the pdf filename].pdf` Example:

```c
foo a, b:
{
    auto c = 10;
    return a + b + c;
}
```
[![Example visualization](https://i.postimg.cc/6qy5p302/dot-file.png)](https://i.postimg.cc/6qy5p302/dot-file.png) 