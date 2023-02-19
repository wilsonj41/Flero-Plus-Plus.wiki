# Tutorial on using the fleropp_html_stream namespace.
Hello, and welcome to the HTML stream tutorial. This tutorial will cover all the basics that you will need in order to use the HTML stream class effectively. **NOTE**: This tutorial assumes that you have already completed the [basic webpage creation tutorial](Tutorials/Tutorial on the boilerplate of webpage creation in Fleropp). This tutorial also assumes that you have some prior experience in creating web pages using HTML.

## The necessary includes for HTML Stream.
All that needs to be done is an include statement at the top of the source file for HTML Stream. The HTML Stream class is also compatible with the cgicc's HTMLClasses class. In order to use that, you will also need to include that library.
```c++
#include <fleropp/HTMLStream.hpp> // This is the include that is needed.
#include <cgicc/HTMLClasses.h>
#include "ExamplePageView.hpp"

INIT_VIEW(ExamplePageView)

void ExamplePageView::get(const fleropp::io::RequestData& request) {
   // This is where your webpage generation code will go.
}
```

## Simple overview of the class
So what does the class do exactly? Well, in a nutshell, the class allows for easy insertion between an HTML element's start and end tag. This class is designed for HTML elements that often contain quite a lot of information in their inner contents (Examples being: \<html\>, \<body\>, \<head\>, etc.). Although with that being said, it doesn't mean you cannot use this class on elements that usually contain less information, like \<p\> or \<h1\>. The class simplifies writing to these elements and allows you to write into these elements out of order (breaking the sequential pattern often needed for writing HTML).
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   // A quick example.

   // Generates the content type and doc-type boilerplate needed for HTML.
   std::string content_type("text/html");
   htmls::gen_html_boiler_plate(content_type);


   // Initiate the two HTML element streams body and html.
   fleropp::html_stream::HTMLStream<"<html>", "</html>", fleropp::html_stream::dump_on_end> html;
   fleropp::html_stream::HTMLStream<"<body>", "</body>"> body;
   
   // Add into the body stream a paragraph element and then close the body.
   body << cgicc::p("Hello world!") << fleropp::html_stream::gen_end_tag();

  // Add into the html stream the body stream and then close the html stream.
   html << body << fleropp::html_stream::gen_end_tag();
}
```
This was just showing off a simple overview of how to use the `HTMLStream` class. We will go into more detail on the many aspects of this class further in the tutorial. (I.e., you were not expected to understand much or any of the example shown above, we will go into further detail as we continue with the tutorial).

## Generating the boilerplate needed for HTML.
HTML needs a few lines of boilerplate in order to function properly. These include the content-type and the DOCTYPE tag. In HTMLStream, we have made it easy to generate this boilerplate using the following functions: `fleropp::html_stream::gen_content_type(const std::string &content_type)`, `fleropp::html_stream::gen_html_doctype()`, and `fleropp::html_stream::gen_html_boiler_plate(const std::string &content_type)`. The gen_html_boiler_plate function does the job of both the gen_html_doctype and gen_content_type functions.

```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   // Generates the content type and doc-type boilerplate needed for HTML.
   std::string content_type("text/html");
   htmls::gen_html_boiler_plate(content_type);
}
```
The following c++ code will generate the HTML source page:
```
content-type: text/html
<!DOCTYPE html>
...
```

## The parameters for an HTMLStream object.
The class can take in three template parameters (Although, most of the time, it only needs to be supplied with two parameters). The **first parameter** is the start tag of the HTML Element, and the **second parameter** is the HTML Element's end tag. The **third parameter** is optional. It acts as a flag for the end of an HTML web page and tells Fleropp to generate the web page after that stream is closed.

```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
/* Note: the third parameter tells Fleropp that after this "html" stream is closed it should generate the page. Usually, the third parameter is used only for any HTML stream deemed the <html> tag. */
   fleropp::html_stream::HTMLStream<"<html>", "</html>", fleropp::html_stream::dump_on_end> html;

/* Note: the third parameter is omitted from the body object since usually a web page isn't considered done until it is all wrapped in a <html> .... </html> tag. */
   fleropp::html_stream::HTMLStream<"<body>", "</body>"> body;
}
```

## Writing to an HTMLStream object and closing an HTMLStream object.
It is fairly simple to write to an HTMLStream object. As the name of the class implies, it is a stream; thus, it uses the \<\< operator to write to the stream. The class supports a few options of content that you can write to an HTMLStream object: a string, a cgicc HTMLClass, another HTMLStream object, and the end tag function.

### String
Here is an example of writing a string to an HTMLStream object.
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<p>", "</p>"> paragraph;
   paragraph << "Hello World!" << fleropp::html_stream::gen_end_tag();

  // For brevity's sake, I am omitting the code necessary to generate the full page.
}
```

### cgicc HTMLClass
Here is an example of inserting a cgicc HTMLClass object into an HTMLStream object.
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<body>", "</body>"> body;

   // You can set the attributes of cgicc HTML element classes using the set method.
   body << cgicc:p("Hello World!").set("id","demo") << fleropp::html_stream::gen_end_tag();

  // For brevity's sake, I am omitting the code necessary to generate the full page.
}
```
Cgicc has all the standard HTML elements defined (Examples being: \<p\>, \<h1\>, etc.). Here is a list of all the [defined classes](https://www.gnu.org/software/cgicc/doc/HTMLClasses_8h.html).

### another HTMLStream object
Here is an example of inserting an HTMLStream object into another HTMLStream object.
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<html>", "</html>", fleropp::html_stream::dump_on_end> html;
   fleropp::html_stream::HTMLStream<"<body>", "</body>"> body;
   fleropp::html_stream::HTMLStream<"<p>", "</p>"> paragraph;

   paragraph << "Hello World!" << fleropp::html_stream::gen_end_tag();
   body << paragraph << fleropp::html_stream::gen_end_tag();
   html << body << fleropp::html_stream::gen_end_tag();
}
```
### End tag function
You have probably already seen this being used in the many examples above. This function basically generates the end Html tag. So an example is \<\body\>.
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<p>", "</p>"> paragraph;

   // This one line of code represents <p> Hello World! </p>. The gen_end_tag() being replaced by </p>.
   paragraph << "Hello World!" << fleropp::html_stream::gen_end_tag();

   // For brevity's sake, I am omitting the code necessary to generate the full page.
}
```

## Taking advantage of c++.
Since we are writing HTML within a programming language, we can fully utilize the features that come with programming languages that HTML natively does not give us. These features being functions/methods, if-statements, for/while-loops, and more.

### Functions
Instead of writing your code within the generate function, you can define all your HTMLStream objects in different functions. Thus, reducing the size of the generate function and also achieving modularity. An example is:
```c++
namespace example_page_view_util {
    void defineStyle(htmls::HTMLStream<"<style>","</style>"> &style) {
        style << "table, th, td { border: 1px solid black; border-collapse: collapse; }" << 
        htmls::gen_end_tag();
    }
}

void ExamplePageView::get(const fleropp::io::RequestData& request) {
   using namespace example_page_view_util;
   // some code that uses the namespace...
}
```
**NOTE**: All free-floating functions in the source file (and header file) MUST be defined within a namespace.

### if-statements and for/while-loops
There are many things you can do with these two features of the language. I will provide a simple example to illustrate how to use these with HTMLStream objects.
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<p>", "</p>"> paragraph;

   bool isNight = true;

   if(isNight) {
     paragraph << "Goodnight World!" << fleropp::html_stream::gen_end_tag();
   } else {
     paragraph << "Hello World!" << fleropp::html_stream::gen_end_tag();
   }

   //The paragraph HTMLStream object should now contain <p> Goodnight World! </p>.

   // For brevity's sake, I am omitting the code necessary to generate the full page.
}
```
```c++
void ExamplePageView::get(const fleropp::io::RequestData& request) {
   fleropp::html_stream::HTMLStream<"<p>", "</p>"> paragraph;
   
   for (int i = 0; i < 5; i++) {
     paragraph << i << " ";
   }
   
   paragraph << fleropp::html_stream::gen_end_tag();

   //The paragraph HTMLStream object should now contain <p> 0 1 2 3 4  </p>.

   // For brevity's sake, I am omitting the code necessary to generate the full page.
}
```
## The End
That is the end of the tutorial! Hopefully, this helped in getting somewhat of an understanding as to how to use the HTMLStream effectively in webpage creation. If you want more examples to stare at to better understand how to use HTMLStream, please refer to the file listed as **html_streams_examples**. 

