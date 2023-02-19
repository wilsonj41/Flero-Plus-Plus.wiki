# Creating a Webpage with HTML Literals
## Motivation
This tutorial will guide you through the process of creating a simple static webpage using the "HTML Literals" facilities in Flero++. HTML Literals are designed to be a minimal wrapper around the Flero++ `std::ostream`, `fleropp::io::fppout`, allowing the programmer to write "C++ within HTML" without requiring an extra preprocessing step. If you are unfamiliar with the concept/motivation of User Defined Literals (UDLs)/`operator""` in C++, we recommend that you read [the C++ documentation](https://en.cppreference.com/w/cpp/language/user_literal) before continuing with this tutorial.

## Setting Up the View
As described in [the Basic Webpage Creation tutorial](Tutorials/Tutorial on the boilerplate of webpage creation in Fleropp), we always begin with the header(s) and corresponding source file(s) for the page. In this case, we are creating a simple, static webpage, so only a view is necessary. Let's create the view header:

```c++
// File: TableExampleWithBorderView.hpp
#ifndef TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP
#define TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP

#include <fleropp/IView.hpp>

class TableExampleWithBorderView : public IView<TableExampleWithBorderView> {
  public:
    TableExampleWithBorderView() = default;
    ~TableExampleWithBorderView() = default;
    void get(const fleropp::io::RequestData& request) override;
};

#endif /* TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP */
``` 
and the source file:
```c++
// File: TableExampleWithBorderView.cpp
#include <fleropp/HTMLStream.hpp>
#include <fleropp/HTMLLiterals.hpp>

#include "TableExampleWithBorderView.hpp"

INIT_VIEW(TableExampleWithBorderView)

void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { /* ... */ }
```

Note that we include the `fleropp/HTMLLiterals.hpp` header, which defines all of the HTML Literals facilities within the `fleropp::literals` namespace. As always, all code related to rendering the view to the client must exist inside/be called from within the overridden `IView::generate` member function.

## A Note on HTML Literal Expressions
An HTML Literal expression is composed of a [string literal](https://en.cppreference.com/w/cpp/language/string_literal) with a suffix `_h` or `_f` appended to it:
#### Syntax
| Expression | # |
| ------ | ------ |
| "*string*"_h | 1 |
| "*format-string*"_f(*format-args*) | 2 |

`fleropp::literals::operator"" _h` **(1)** simply writes the contents of *string* to `fleropp::io::fppout`. `fleropp::literals::operator"" _f` **(2)** accepts a [`std::format` string](https://en.cppreference.com/w/cpp/utility/format/format) and inserts *format-args* into *format-string* in the order they are provided before writing to `fleropp::io::fppout`. 

#### Comparison Chart
|  | `fleropp::literals::operator"" _h` | `fleropp::literals::operator"" _f` |
| ------ | :------: | :------: |
| Writes to `fleropp::io::fppout` | ✔️ | ✔️ |
| Handles format strings. | ❌ | ✔️ |
| Supports all types of string literal. | ✔️ | ✔️ |
| Writes LF character (`\n`). | ✔️ | ✔️ | 

#### Example
The following source code using HTML Literals:
```c++
"<h1>Hello, World!</h1>"_h;
"<{}>I am a {} <code>div</code></{}>"_f("p", "paragraph", "p");
```
would generate the following response (including LF characters):
```
<h1>Hello, World!</h1>\n
<p>I am a paragraph <code>div</code></p>\n
```

## Writing the Webpage
Writing a webpage using HTML Literals should feel fairly natural if you have used other HTML template systems before. We should begin, as always, by including the minimum required elements of any webpage:

```c++
void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { 
    using namespace fleropp::literals;  // This is necessary to be able to use the HTML Literals.
    namespace htmls = fleropp::html_stream;  // For convenience, we recommend a namespace alias.
    
    htmls::gen_html_boiler_plate("text/html");  // Generate content type header and doctype.
    "<html>"_h;
        "<head>"_h;
            /* ... */
        "</head>"_h;
        "<body>"_h;
            /* ... */
        "</body>"_h;
    "</html>"_h;
}
```

We use the `fleropp::html_stream::gen_html_boiler_plate` function to conveniently generate the `Content-Type: text/html` header and the `<!DOCTYPE html>` declaration. We then include the basic outer `html`, `head`, and `body` tags that any HTML document worth its salt should have. Note that you are free to indent your HTML however you prefer&mdash;the C++ Standard does not care about whitespace in this scenario, after all.

We are going to be adding a `table` element, so let's add some CSS styling to it in the `head`:

```c++
void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { 
    using namespace fleropp::literals;  // This is necessary to be able to use the HTML Literals.
    namespace htmls = fleropp::html_stream;  // For convenience, we recommend a namespace alias.
    
    htmls::gen_html_boiler_plate("text/html");  // Generate content type header and doctype.
    "<html>"_h;
        "<head>"_h;
            R"(<style>
                table, th, td {
                    border: 1px solid black;
                    border-collapse: collapse;
                }
            </style>)"_h;
        "</head>"_h;
        "<body>"_h;
            /* ... */
        "</body>"_h;
    "</html>"_h;
}
```

#### `<aside>`

Note that we are using a *raw string literal* here. This is completely valid, as HTML Literals work with any type of string literal. Keep in mind that raw string literals will include any indentation (i.e., indentation/control characters *within* the raw string literal will **not** be stripped out as part of the compilation process). As previously discussed, indentation *outside* of any string literals will not be reflected in the output. Here is a brief example:

```c++
"<html>"_h;
    "<head>"_h;
        R"(<style>
            table, th, td {
                border: 1px solid black;
                border-collapse: collapse;
            }
        </style>)"_h;
    "</head>"_h;
    "<body>"_h;
        /* ... */
    "</body>"_h;
"</html>"_h;
```
would produce:
```
<html>\n
<head>\n
<style>\n
            table, th, td {\n
                border: 1px solid black;\n
                border-collapse: collapse;\n
            }\n
        </style>\n
</head>\n
<body>\n
</body>\n
</html>\n
```
If you are concerned about this causing an issue in a web browser (it generally won't), you can always take advantage of the fact that the C++ Standard requires adjacent string literals that belong to the same [statement](https://en.cppreference.com/w/cpp/language/statements) to be concatenated, inserting LF characters as desired:
```c++
"<html>"_h;
    "<head>"_h;
        "<style>"
            "table, th, td {"
                "border: 1px solid black;"
                "border-collapse: collapse;"
            "}"
        "</style>"_h;
    "</head>"_h;
    "<body>"_h;
        /* ... */
    "</body>"_h;
"</html>"_h;
```
#### `</aside>`

Let's now add some content to the body, including some data that will be used to programmatically populate a `table` element:

```c++
void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { 
    using namespace fleropp::literals;  // This is necessary to be able to use the HTML Literals.
    namespace htmls = fleropp::html_stream;  // For convenience, we recommend a namespace alias.
    
    htmls::gen_html_boiler_plate("text/html");  // Generate content type header and doctype.
    "<html>"_h;
        "<head>"_h;
            R"(<style>
                table, th, td {
                    border: 1px solid black;
                    border-collapse: collapse;
                }
            </style>)"_h;
        "</head>"_h;
        "<body>"_h;
            "<h2>Collapsed Borders</h2>"_h;
            "<p>If you want the borders to collapse into one border, "
                "add the CSS border-collapse property.</p>"_h;

            using entry = std::tuple<std::string_view, std::string_view, unsigned int>;
            static constexpr std::array<entry, 3> people = {entry{"Jill", "Smith", 50},
                                                            entry{"Eve", "Jackson", 94},
                                                            entry{"John", "Doe", 80}};
        "</body>"_h;
    "</html>"_h;
}
```

Because HTML Literals are part of any C++ statement, our declaration of a compile-time array easily intermingles with the HTML, but will not be visible in the generated page.

We also need a way to conveniently print each row in the table&mdash;regardless of the number of entries in the array. A lambda expression is perfect for this:

```c++
void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { 
    using namespace fleropp::literals;  // This is necessary to be able to use the HTML Literals.
    namespace htmls = fleropp::html_stream;  // For convenience, we recommend a namespace alias.
    
    htmls::gen_html_boiler_plate("text/html");  // Generate content type header and doctype.
    "<html>"_h;
        "<head>"_h;
            R"(<style>
                table, th, td {
                    border: 1px solid black;
                    border-collapse: collapse;
                }
            </style>)"_h;
        "</head>"_h;
        "<body>"_h;
            "<h2>Collapsed Borders</h2>"_h;
            "<p>If you want the borders to collapse into one border, "
                "add the CSS border-collapse property.</p>"_h;

            using entry = std::tuple<std::string_view, std::string_view, unsigned int>;
            static constexpr std::array<entry, 3> people = {entry{"Jill", "Smith", 50},
                                                            entry{"Eve", "Jackson", 94},
                                                            entry{"John", "Doe", 80}};

            // Apply HTML formatting to a 3-tuple of fields
            // Extra arguments will be ignored in this implementation
            auto print_row = []<typename... Args>(Args&& ...args) {
                R"(<tr>
                    <td>{}</td>
                    <td>{}</td>
                    <td>{}</td>
                </tr>)"_f(std::forward<Args>(args)...);
            };
        "</body>"_h;
    "</html>"_h;
}
```

#### `<aside>`
The functor template defined by this lambda expression will generate a specialization for any number of arguments of any type (we would call this a *variadic* functor template) that [*perfectly forwards*](https://en.cppreference.com/w/cpp/utility/forward) its arguments to `fleropp::literals::FormatProxy::operator()`. Also note that this mainly exists as an example of what you can accomplish with a lambda expression, as a 3-ary functor template would make more sense here given that our table is fixed at three columns:

```c++
// Replace with this if you prefer
auto print_row = []<typename T1, 
                    typename T2, 
                    typename T3>(T1&& first, T2&& second, T3&& third) {
                R"(<tr>
                    <td>{}</td>
                    <td>{}</td>
                    <td>{}</td>
                </tr>)"_f(std::forward<T1>(first),
                          std::forward<T2>(second),
                          std::forward<T3>(third));
};
```

We could even further simplify this with keyword `auto`:

```c++
// Replace with this if you prefer
auto print_row = [](auto first, auto second, auto third) {
                R"(<tr>
                    <td>{}</td>
                    <td>{}</td>
                    <td>{}</td>
                </tr>)"_f(first, second, third);
};
```
particularly if we know that `print row` will always be called with actual arguments that are inexpensive to copy (because the formal arguments are now pass-by-value). Pass-by-constant-reference (`const auto&`) would also be acceptable.

#### `</aside>`

At long last, let's put the lambda to use to generate our table and close out the HTML document:

```c++
void TableExampleWithBorderView::get(const fleropp::io::RequestData& request) { 
    using namespace fleropp::literals;  // This is necessary to be able to use the HTML Literals.
    namespace htmls = fleropp::html_stream;  // For convenience, we recommend a namespace alias.
    
    htmls::gen_html_boiler_plate("text/html");  // Generate content type header and doctype.
    "<html>"_h;
        "<head>"_h;
            R"(<style>
                table, th, td {
                    border: 1px solid black;
                    border-collapse: collapse;
                }
            </style>)"_h;
        "</head>"_h;
        "<body>"_h;
            "<h2>Collapsed Borders</h2>"_h;
            "<p>If you want the borders to collapse into one border, "
                "add the CSS border-collapse property.</p>"_h;

            using entry = std::tuple<std::string_view, std::string_view, unsigned int>;
            static constexpr std::array<entry, 3> people = {entry{"Jill", "Smith", 50},
                                                            entry{"Eve", "Jackson", 94},
                                                            entry{"John", "Doe", 80}};

            // Apply HTML formatting to a 3-tuple of fields
            auto print_row = []<typename... Args>(Args&& ...args) {
                R"(<tr>
                    <td>{}</td>
                    <td>{}</td>
                    <td>{}</td>
                </tr>)"_f(std::forward<Args>(args)...);
            };

            "<table style='width:100%'>"_h;
                R"(<tr>
                    <th>Firstname</th>
                    <th>Lastname</th>
                    <th>Age</th>
                </tr>)"_h;
                for (auto& row : people) {
                    std::apply(print_row, row);
                }
            "</table>"_h;
        "</body>"_h;
    "</html>"_h;
}
```

We generate the table headings, then iterate through the array and unpack each `std::tuple` as arguments to `print_row` using [`std::apply`](https://en.cppreference.com/w/cpp/utility/apply).

## Conclusion
If you reach this point, you should have a solid understanding of HTML Literals, including when and how they should be used. You can access the completed files for this tutorial (and several other examples) in `docker/httpd_container/public_html/html_literals_examples`.