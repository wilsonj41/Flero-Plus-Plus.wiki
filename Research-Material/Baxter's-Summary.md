# Summary of Best Practices

## 2.11 DCL60-CPP. Obey the one-definition rule
In order to avoid *undefined behavior* (UB), the C++ standard restricts most objects to a single definition throughout the program. Specifically, the *one-definition rule* (ODR) requires that every non-`inline` variable or function be singly-defined across all translation units.

Consider the following example:
```c++
// foo.hpp
extern int a;

// foo.cpp
#include "foo.hpp"
int a = 42;

// bar.cpp
#include "foo.hpp"
int a = 0; // violates ODR
```
We have a header with variable `a` that has external linkage&mdash;that is, we are telling the compiler "don't worry, this will be defined somewhere else and handled by the linker". We include the header in two source files that compose two different translation units. Both of the source files define `a`, meaning that `a` is multiple-defined and thus violates the ODR, generating an error. The solution to this, of course, would be to only define `a` in one of the two source files. Alternatively, if your compiler supports `>= c++17`, you can declare *and* define `a` as inline in a header file:
```c++
// foo.hpp
inline int foo = 42;
```
and simply include it in both source files.

## 3.5 EXP54-CPP. Do not access an object outside of its lifetime

## 10.4 OOP53-CPP. Write constructor member initializers in the canonical order