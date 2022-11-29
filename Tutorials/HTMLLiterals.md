# Creating a Webpage with HTML Literals
## Motivation
This tutorial will guide you through the process of creating a simple static webpage using the "HTML Literals" facilities in Flero++. HTML Literals are designed to be a minimal wrapper around the Flero++ `std::ostream`, `fleropp_io::fppout`, allowing the programmer to write "C++ within HTML" without requiring an extra preprocessing step. If you are unfamiliar with the concept/motivation of User Defined Literals (UDLs)/`operator""` in C++, we recommend that you read [the C++ documentation](https://en.cppreference.com/w/cpp/language/user_literal) before continuing with this tutorial.

## Setting Up the View
As described in [the Basic Webpage Creation tutorial](Tutorials/basicWebPage), we always begin with the header(s) and corresponding source file(s) for the page. In this case, we are creating a simple, static webpage, so only a view is necessary. Let's create the view header:

```c++
// File: TableExampleWithBorderView.hpp
#ifndef TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP
#define TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP

#include <fleropp/IView.hpp>

class TableExampleWithBorderView : public IView {
  public:
    TableExampleWithBorderView() = default;
    ~TableExampleWithBorderView() = default;
    void generate() override;
};

#endif /* TABLE_EXAMPLE_WITH_BORDER_VIEW_HPP */
``` 
and the source file:
```c++
// File: TableExampleWithBorderView.cpp
#include <fleropp/HTMLStream.hpp>
#include <fleropp/HTMLLiterals.hpp>

#include "TableExampleWithBorderView.hpp"

extern "C" {
    TableExampleWithBorderView *allocator() {
        return new TableExampleWithBorderView();
    }

    void deleter(TableExampleWithBorderView *ptr) {
        delete ptr;
    }
}

void TableExampleWithBorderView::generate() { /* ... */ }
```

Note that we include the `fleropp/HTMLLiterals.hpp` header, which defines all of the HTML Literals facilities within the `fleropp_literals` namespace. As always, all code related to rendering the view to the client must exist inside/be called from within the overridden `IView::generate` member function.

## A Note on HTML Literal Expressions
An HTML Literal expression is composed of a [string literal](https://en.cppreference.com/w/cpp/language/string_literal) with a suffix `_h` or `_f` appended to it:
#### Syntax
| Expression | # |
| ------ | ------ |
| "*string*"_h | 1 |
| "*format-string*"_f(*format-args*) | 2 |

`fleropp_literals::operator"" _h` **(1)** simply writes the contents of *string* to `fleropp_io::fppout`. `fleropp_literals::operator"" _f` **(2)** accepts a [`std::format` string](https://en.cppreference.com/w/cpp/utility/format/format) and inserts *format-args* into *format-string* in the order they are provided before writing to `fleropp_io::fppout`. A summary of the differences between the two is provided in this comparison chart:

|  | `fleropp_literals::operator"" _h` | `fleropp_literals::operator"" _f` |
| ------ | :------: | :------: |
| Writes to `fleropp_io::fppout` | ✔️ | ✔️ |
| Handles format strings. | ❌ | ✔️ |
| Supports all types of string literal. | ✔️ | ✔️ |
| Writes LF character (`\n`). | ✔️ | ✔️ | 