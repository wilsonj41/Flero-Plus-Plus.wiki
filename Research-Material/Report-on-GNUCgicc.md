A link to the documentation on GNUCgicc: https://www.gnu.org/software/cgicc/

## Overview of GNUCgicc
The developers of the library have stated the following main functionalities of the library:
- Easy parsing of GET and POST requests
- Provides string, integers, floating-point, and single/multiple-choice retrieval methods for form data.
- Ability to save/restore CGI (and FastCGI) environments to help with debugging.
- Provides on-the-fly HTML generation capabilities with cookie support.
- Compatible with FastCGI
- Supports HTTP file upload

## Setting up the basics to use GNUCgicc in your (Fast)Cgi code.
In order to first start using cgicc you will need to initiate either one of these three objects:
```
cgicc:Cgicc // used for retrieving information on the submitted form elements
cgicc::CgiEnvironment // used to retrieve information on environment variables passed from HTTP server.
cgicc::FormEntry // extract various types of data from the submitted form elements.
```
In actuality, it seems that all you need to do is initiate the cgicc:Cgicc object since you can access the other two (CgiEnvironment and FormEntry) from that object.

## Features of GNUCgicc
The in-depth features of GNUCgicc make it very easy for people familiar with c++ to write CGI applications. CGI deals with many of the hassles of handling form data and HTML generation.
### Form handling
Form data is all stored into an object called cgicc::FormEntry (Except for uploaded files, that is handled by FormFile). You can obtain the FormEntry object via Cgicc using the **getElement** method.
```
Example code:
cgicc::form_iterator name = cgi.getElement("name"); // Note: this only gives you an iterator through the name element. It does not give you the actual value.
```
In order to get the actual value out of the name element you will need to use the operator-> and making a call to getValue().
```
Example code:
cout << "Your name is " << name->getValue() << endl; // You may also use **name to obtain the actual value
```
If you just want to get the string representation of the data stored at "name" element (I.e., you do not want to do any modification or validation to the data) you can do this:
```
std::string name = cgi("name"); // or whatever name you gave to the cgicc::Cgicc class you called.
```

### HTTP Response
HTTP headers are needed in order to inform the client on important pieces of metadata pertaining to the CGI application (or really any HTML document in general). This includes the size and type of data being received, among other things. CGI scripts need to supply the type of content they are returning to the HTTP server and client. `Example being: Content-Type: text/html\n\n`. cgicc handles that through the HTTPHtmlHeader() class.
```
cout << cgicc::HTTPHTMLHeader() << endl;
```
It will generate this:
```
Content-Type: text/html\n\n
```

### HTML Generation
cgicc helps in simplifying typing of HTML elements like: `<title> .... </title> `. It achieves this by using a various amount of classes, all defined in a c++ header file. 
Using the following example of the <title> element, the default method of generating this in a CGI application would be to do the following line.
``` cout << "<title> .... </title>" << endl; ```
This way is a little too verbose and gets fairly tedious quite quickly. However, using cgicc this line can be simplified even more.
``` cout << title("....") << endl; ```
In order to look at a more in-depth example of the usage of HTML generation, I refer you to look at the [source code](https://www.gnu.org/software/cgicc/manual/da/d67/fcgi-test_8cpp-source.html) that is used to test this library on FastCGI. **Line 57 to 80 is relevant to this topic.**

### HTML Generation Setting Attributes
the HTML element classes (Ex: title(), img(), etc) support a method called **set()** which allows you to set the attribute of HTML elements. Using the example of img, you can set the various attributes associated with the img element (src, width, height, alt, etc).
```
Example code:
cout << img().set("src","file.jpg");
```
You can also chain set() method calls like this:
```
cout << img().set("src","file.jpg").set("alt","description");
```

### Example of the Cgicc library working in flero++
**Note**: this is all within the generate function defined in HelloWorldView (which itself is a class implementing the Iview interface)

Originally, HTML would have to be written in this verbose way:

![image](uploads/adff3d2f9238995b3b3febce6a86d4fb/image.png)

With the Cgicc library this is simplified and streamlined more:

![image](uploads/f966edc06a3162e888e95863c77675b1/image.png)

Although, even with the library there can still be improvements made to it.


## Author's Opinions of GNUCgicc
I believe that this library is very much in line with our goal to build an HTML templating system for our web framework. It simplifies many of the tedious portions of HTML writing and form handling for CGI application developers. The team plans to make some improvements to this library. Currently, this library still requires CGI application developers to explicitly call the insertion operator to the output stream (Example: cout << .....). We would like to obfuscate that and make it more streamlined with the possible use of User-defined literals (another research topic we are looking into). In terms of actual support of this library to FastCGI protocols, we have also found that this library does support FastCGI. This is the [source code](https://www.gnu.org/software/cgicc/manual/da/d67/fcgi-test_8cpp-source.html) to test FastCGI compatibility.







