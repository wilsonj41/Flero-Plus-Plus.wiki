# Jose's Best Practices

## *2.1 DCL50-CPP. Do not define a C-style variadic function*
C-style variadic functions do not have a mechanism to check the type or have a way to check if the arguments matches the semantics of the function. Due to not having these mechanisms undefined behavior can arise when inappropriate arguments are given to the function.

### *Noncompliant code example*

A quick example would be the function below. This function adds up a series of numbers and returns the sum. For this function to work a 0 needs to be passed as the last argument. Since, there are no way to check if the last argument is 0 or nullptr, it is possible to get undefined behavior.


```c++
#include <cstdarg>
int add(int first, int second, ...) {
    int r = first + second;
    va_list va;
    va_start(va, second);
    while (int v = va_arg(va, int)) {
        r += v;
    }
    va_end(va);
    return r;
}
```

### *Compliant code example (Recursive Pack Expansion)* 
In this example, the variadic function has the help of some template features and a recursive helper function. The template function `std::enable_if` ensures that any nonintegral argument (number like argument) results in a ill-formed program or compile error.

``` c++
#include <type_traits>
template <typename Arg, typename
std::enable_if<std::is_integral<Arg>::value>::type * = nullptr>
int add(Arg f, Arg s) { return f + s; }
template <typename Arg, typename... Ts, typename
std::enable_if<std::is_integral<Arg>::value>::type * = nullptr>
int add(Arg f, Ts... rest) {
   return f + add(rest...);
}
```
### *Compliant code example (Braced Initializer List Expansion)* 
An alternative solution is using a initializing the arguments into a list.

``` c++
#include <type_traits>
template <typename Arg, typename... Ts, typename
std::enable_if<std::is_integral<Arg>::value>::type * = nullptr>
int add(Arg i, Arg j, Ts... all) {
   int values[] = { j, all... };
   int r = i;
   for (auto v : values) {
      r += v;
   }
   return r;
}
```

### *Exceptions*
#### *DCL50-CPP-EX1*
It is okay to define these C-style variadic functions if they have extern C lang linkage from another library API.
#### *DCL50-CPP-EX2*
It also okay to use C-Style variadic functions as long as they have been only declared and not defined.

## 10.5 OOP54-CPP. Gracefully handle self-copy assignment

When an object is assigned to itself, the variable(s) should remain unchanged.
``` c++
#include <utility>
struct S { /* ... */ }
void f() {
   S s;
   s = s; // Self-copy assignment
}
```
### *Noncompliant Code Example*
In this piece of code the pointer S turns to invalidated memory when there is a self-copy assignment due to the pointer being deleted and reassigned to an invalid pointer.
``` c++
#include <new>
struct S { /* ... */ }; // Has nonthrowing copy constructor
class T {
int n;
S *s1;
public:
   T(const T &rhs) : n(rhs.n), s1(rhs.s1 ? new 
   S(*rhs.s1) : nullptr)
   {}
   ~T() { delete s1; }
   // ...
   T& operator=(const T &rhs) {
     n = rhs.n;
     delete s1;
     s1 = new S(*rhs.s1);
     return *this;
   }
};
```
### *Compliant Solution (Copy and Swap)*
In this solution the self copy make sure the copy provides exception guarantee, meaning that the object would not be copied or modified if there is any exceptions thrown.
```c++
#include <new>
#include <utility>
struct S { /* ... */ }; // Has nonthrowing copy constructor
class T {
  int n;
  S *s1;
public:
  T(const T &rhs) : n(rhs.n), s1(rhs.s1 ? new S 
 (*rhs.s1) : nullptr)
{}
  ~T() { delete s1; }
  // ...
  void swap(T &rhs) noexcept {
    using std::swap;
    swap(n, rhs.n);
    swap(s1, rhs.s1);
  }
  T& operator=(const T &rhs) noexcept {
    T(rhs).swap(*this);
    return *this;
  }
};
```
### *2.10 DCL59-CPP. Do not define an unnamed namespace in a header file*
Using unnamed namespace each translation unit has its instance of what is in the namespace that result in unexpected results.

#### *2.10.1 Noncompliant Code Example*
Here the variable v is declared in the the a.h header file and is used in two different source files.
``` c++
// a.h
#ifndef A_HEADER_FILE
#define A_HEADER_FILE
namespace{
int v;
}
#endif // A_HEADER_FILE
// a.cpp
#include "a.h"
#include <iostream>
void f() {
  std::cout << "f(): " << v << std::endl;
  v = 42;
// ...
}
// b.cpp
#include "a.h"
#include <iostream>
void g() {
  std::cout << "g(): " << v << std::endl;
  v = 100;
}
int main() {
extern void f();
  f(); // Prints v, sets it to 42
  g(); // Prints v, sets it to 100
  f();
  g();
}
```
This outputs 

```
f(): 0
g(): 0
f(): 42
g(): 100
```
#### *2.10.2 Compliant Solution*
In this one the variable `v` is declared as a global variable.
``` c++
// a.h
#ifndef A_HEADER_FILE
#define A_HEADER_FILE
extern int v;
#endif // A_HEADER_FILE
// a.cpp
#include <iostream>
#include "a.h"
int v; // Definition of global variable v
void f() {
  std::cout << "f(): " << v << std::endl;
  v = 42;
  // ...
}
// b.cpp
#include "a.h"
#include <iostream>
void g() {
  std::cout << "g(): " << v << std::endl;
  v = 100;
}
int main() {
extern void f();
  f(); // Prints v, sets it to 42
  g(); // Prints v, sets it to 100
  f(); // Prints v, sets it back to 42
  g(); // Prints v, sets it back to 100
}
```
Outputting 
```
f(): 0
g(): 42
f(): 100
g(): 42
```