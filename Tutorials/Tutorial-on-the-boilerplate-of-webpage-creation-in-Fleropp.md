# Tutorial on the boilerplate of webpage creation in Fleropp
Hello, and welcome to the tutorial on the boilerplate needed for webpage creation in Fleropp! This tutorial will cover the basic header and source files needed to create a webpage using the Fleropp FPM. This tutorial, however, will not explain the inner workings of the boilerplate. With that out of the way, let us begin with the tutorial.

## Header file
The header file only needs to declare a constructor/destructor and a function that is needed for your webpage to function correctly. Here is the boilerplate for you to copy and paste; please remove any mentions of "Example page view" or any variation.
```c++
#ifndef EXAMPLE_PAGE_VIEW_HPP
#define EXAMPLE_PAGE_VIEW_HPP

#include <fleropp/IView.hpp>

class ExamplePageView : public IView {
  public:
    ExamplePageView() = default; // Page constructor
    ~ExamplePageView() = default; // Page destructor
    void generate() override; // The function necessary to generate a page.
};

#endif /* EXAMPLE_PAGE_VIEW_HPP */

```
## Source file
The source file is also fairly bare-bones when you are creating a basic web page in Fleropp. Although, with that being said, the source file will grow slightly once you include the various libraries that we have created in Fleropp for webpage creation (HTML Stream and Literals). Here is the bare-bones boilerplate you will need to get started on a webpage; please remove any mentions of "Example page view" or any variation.
```c++
#include "FleroppIO.hpp"
#include "ExamplePageView.hpp"

INIT_VIEW(ExamplePageView)

void ExamplePageView::get(const fleropp::io::RequestData& request) {
   // This is where your webpage generation code will go.
   fleropp::io::fppout << "Hello World!" << "\n";
}
```
**NOTE:** The INIT_VIEW(Name) function is a C++ macro that generates the following two functions: Allocator and Deleter. These two functions are C functions that are necessary for loading and unloading shared objects from memory. 
```c++
extern "C" {
    ExamplePageView *allocator() {
        return new ExamplePageView();
    }

    void deleter(ExamplePageView *ptr) {
        delete ptr;
    }

}
```

## Creating an endpoint for your webpage on the Fleropp FPM.
Now that we have the header and source file set up, the next step is creating an endpoint for your webpage. Basically, you are notifying Fleropp FPM that your webpage exists and that a given URL link should lead to that page. You will need to access the Configuration File JSON for the FPM and add a new entry into the endpoint's array. Here is the boilerplate for a new entry:
```json
{
    "uri": "/ExamplePage.elf",
    "dependencies": [{
                "sharedObject": "obj/ExamplePageView.so",
                "source": [
                    "your_folder/ExamplePageView.cpp"
                ]
    }]
}
```
So to access this page, the absolute path would be: www.yourWebsiteName.com/ExamplePage.elf
## The End
And that's it! This is all you need for a simple web page in Fleropp. As mentioned above, you will need a few more things added to your webpage's source file if you want to use the various HTML generation libraries that are included in Fleropp. 
