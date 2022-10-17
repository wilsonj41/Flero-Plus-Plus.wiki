## User-Defined Literals (UDLs): A (Potentially) Creative Abuse of C++ Syntax

C++ (`>=c++11`) allows us to define custom literal types by defining a special operator function. For example, if we wanted a literal that converts degrees to radians, we could write the following function:

```c++
namespace my_literals {
    constexpr long double operator"" _in_rad(long double deg) {
        long double radians = deg * std::numbers::pi_v<long double> / 180;
        return radians;
    }
}
```

and use it:

```c++
{
    using namespace my_literals;
    static constexpr auto magic = 180.0_in_rad;
}
```

There are a couple of things to note in this example:
1. UDLs can be `constexpr`&mdash;that is, we can hint to the compiler that the result of `my_literals::operator"" _in_rad(180.0)` *may* be computable at compile time.
2. UDLs have a limited number of valid function signatures, `constexpr long double(long double)` being one of them. The `long double` parameter makes this an example of a *user-defined floating point literal*.
3. All *ud-suffix*es (`_in_rad` in this example) introduced within your program **must** contain a leading underscore. *ud-suffix*es without leading underscores are reserved for use in the STL implementation.
4. It is common practice to place UDLs within a namespace to avoid polluting the global namespace (see `std::literals::chrono_literals`). 

UDLs may also be function templates. As a function template, a user-defined numeric literal must have the following form:
```c++
template<char...>
long double operator"" _foo(); 
```
noting that it may not take *any* parameters.

### Feasibility of Use in an HTML Template System
Aside from a few special rules, UDLs are, after all, just like any other function. In theory, we could create a user-defined string literal that has a side-effect of writing to an output stream&mdash;our own brand of syntactic [Sweet'n Low](https://www.curly-brace.com/Aspartame.html).

An initial prototype could look like the following:

```c++
namespace my_literals {
    void operator"" _HTML(const char* s, std::size_t l) {
        std::cout << s << '\n';
    }
}

int main() {
    using namespace my_literals;
    "<!DOCTYPE html>"_HTML;
    "<html>"_HTML;
        "<body>"_HTML;
            "<h1>Hello, World!</h1>"_HTML;
        "</body>"_HTML;
    "</html>"_HTML;
}
```

This example would ultimately have to be extended, as it is missing a couple of key features:
1. It is insensitive to indentation in the source file. We would have to look into introspection techniques (which are not very robust in C++; maybe `std::source_location`?) to accomplish this.
2. It does not support format strings.
3. It does not support writing to an arbitrary output stream due to the aforementioned restrictions on the signatures of UDLs. Some potential resolutions for this issue include: passing by template parameter, using some sort of proxy function object paired with `std::bind`, or using `std::ios::rdbuf` to replace `std::cout`'s `streambuf`.  

In spite of these hurdles, this solution could be quite elegant, as it eschews any dependency on custom external preprocessing and thereby minimizes compile-time overhead. 

### Further Reading

- [cppreference: User-defined literals](https://en.cppreference.com/w/cpp/language/user_literal) 
- [TMI on UDLs: Mechanics, Uses, and Abuses of User-Defined Literals - Stephen Dewhurst - CppCon 2019](https://www.youtube.com/watch?v=gxMiiI19VnQ)
- [Embracing User Defined Literals Safely for Types that Behave as though Built-in - Pablo Halpern](https://www.youtube.com/watch?v=0p_RCdoxn5w)