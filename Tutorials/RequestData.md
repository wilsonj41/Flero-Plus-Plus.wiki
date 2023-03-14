# Tutorial on the usage and functions of the Request Data Object
Hello, and welcome to the Request Data Object tutorial. To give a broad overview of the Request Data object. It is the object that you, as the web page developer, will have access to in order to obtain user input (Examples being form data, file uploads, and the query string). This object will always be passed into your `get(const fleropp::io::RequestData& request)`,`post(const fleropp::io::RequestData& request)`,`put(const fleropp::io::RequestData& request)`, and `del(const fleropp::io::RequestData& request)` "main method(s)" in your source file.

## The Request Data class

### The Request Data class itself
The object itself represents a generic HTTP request, with other objects included as member variables to represent the parsed contents of more specific HTTP requests (Query String, Form text entry, and Form File Upload). In the Request Data object itself, you can access things that are commonly found throughout HTTP requests. Things like: header information and method type. Let us show an example with an ExamplePageView and a given generic HTTP request.
```
GET /ExamplePageView.elf HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.yourwebsite.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```
**NOTE:** take note of the method type and User-Agent.
```
void ExamplePageView::post(const fleropp::io::RequestData& request) {
   std::string user_agent = request.get_header("user-agent");
  // This would return the string Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
  // Also, note that header parameters can be case-insensitive.

   std::string http_type = request.method();
  // This would return the string GET.
}
```
### The other member variables of the Request Data class
As mentioned above, the Request Data object also holds other member variables that have the various ways of user input already parsed out and ready for usage by the web page developer. These can be accessed using the various getter methods that have been provided in the class. ![Untitled_Diagram.drawio__2_](uploads/6b26a4bd3b064de1cd33ec9ee91fdc96/Untitled_Diagram.drawio__2_.png)

## The Query String and Post Text class
### Query String Class
As the name implies, the query string class stores the query string that is contained in an HTTP request (Usually, a `GET` request). The query string is represented as a `key=value` pair (`?example=1&example2=dog`). Thus, using this format in the Query String object you can find your specified query string by just using the get(string key) method providing the method with the key. Let us show an example using the same ExamplePageView example from earlier.
```
GET /ExamplePageView.elf?name=fleropp&school=miami/ HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.yourwebsite.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```
**NOTE:** The first line contains the query string.
```
void ExamplePageView::get(const fleropp::io::RequestData& request) {
  // First, storing the query string as a variable for easier access.
  QueryString query = request.get_query_string();
  
 // We will try to get the value stored in the name field.
 std::string name_field = query.get("name");
 // This would return fleropp.

 // Now, using a different method, we can retrieve the school field.
 std::string school_field = query["school"];
 // This would return miami.
}
```

### Post Text class
Post Text works in the same way as the Query String class. Although, under the hood it is working slightly differently. Rather than parsing and storing the first line that contains the query string, it will parse the body of the HTTP request where the Post Text will be stored in the same `key=value` pairing as a query string. Let us show an example of this.
```
POST /ExamplePageView.elf HTTP/1.1
Host: www.yourwebsite.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

field1=value1&field2=value2
```
**NOTE:** the body is the very last line of the HTTP request in this example.
```
void ExamplePageView::post(const fleropp::io::RequestData& request) {
  // First, storing the Post Text object as a variable for easier access
  PostText post_data = request.get_post_text();
  
 // We will try to get the value stored in field1.
 std::string field1 = post_data.get(field1);
 // This would return value1.

 // Now, using a different method, we can retrieve field2.
 std::string field2 = post_data["field2"];
 // This would return value2.
}
```

## The Post File(s) class
This class is a bit different in that it is represented as a vector of Post File(s) in the Request Data class. In other words, the `get_post_files()` method in the Request Data object does not return an object but rather a vector of Post File objects. Each Post File object represents one file or entry that was uploaded via the HTTP request. 

### What is stored in one Post File class?
Each Post File object has data (the contents of the file represented in a vector of bytes), a name (a string that indicates the form element that the file was attached to in the HTML form), a content type (a string that indicates the content type of the Post File request), and a file name (a string that is the file name). In the next section we will learn how to access these fields.


![PostFileRep.drawio](uploads/463f5fc88da5ea2a71af6e9469d4ef9d/PostFileRep.drawio.png)

### How to use the Post File(s) class
It also follows the conventions of the other classes/objects in how they can be accessed in the Request Data class and used via the getter methods. Let us show an example.
```
POST /ExamplePageView.elf HTTP/1.1
Host: www.yourwebsite.com
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Accept: */*
Content-Length: 313
Expect: 100-continue
Content-Type: multipart/form-data; boundary=--------------------------d74496d66958873e

--------------------------d74496d66958873e
Content-Disposition: form-data; name="user"

Spongebob
--------------------------d74496d66958873e
Content-Disposition: form-data; name="file_upload"; filename="loveletter.txt"
Content-Type: text/plain

I love you Squidward.
--------------------------d74496d66958873e--

```
**NOTE:** the MIME boundary that is used to delineate the two objects being POSTed to the HTTP server. First one is just a form entry and the second is a file being uploaded on the form.

```c++
void ExamplePageView::post(const fleropp::io::RequestData& request) {
  // First, storing the vector that is returned by Request Data as a variable for easier access. 
  std::vector<PostFile> files = request.get_post_files();

  /* ------ This block represents the first item in the multipart-form that was sent in. ------*/
  PostFile user = files[0];
  std::string html_form_element_name_user = user.get_name(); // contains the name "User".
  std::vector<byte> user_data = user.get_data(); // a byte representation of "Spongebob"

  // iterate through and build the string stored in user_data. Now, should contain the string "Spongebob".
  std::string user_data_string(user_data.begin(), user_data.end());

  /* ------ This block represents the second item in the multipart-form that was sent in. ------*/
  PostFile love_letter = files[1];
  std::string html_form_element_name_file_upload = love_letter.get_name(); // contains the name "file_upload"
  std::string love_letter_file_name = love_letter.get_file_name(); // contains file name "loveletter.txt"
  std::vector<byte> love_letter_data = love_letter.get_data(); // a byte representation of "I love you Squidward."

   // iterate through and build the string stored in love_letter_data. Now, should contain the string "I love you Squidward."
   std::string love_letter_data_string(love_letter.begin(),love_letter.end());
  
}
``` 



