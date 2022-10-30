# Summary of Best Practices

## 2.11 DCL60-CPP. Obey the one-definition rule
In order to avoid *undefined behavior* (UB), the C++ Standard restricts most objects to a single definition throughout the program. Specifically, the *one-definition rule* (ODR) requires that every non-`inline` variable or function be singly-defined across all translation units.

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
Respecting object lifetime is another fundamental aspect of writing safe C++ that avoids UB. Attempting to use an object outside of its lifetime may result in UB. The following basic anti-patterns are implicated:
- Attempting to interact with or manipulate an object before storage has been allocated and initialization has been completed.
- Attempting to interact with or manipulate an object after its destructor has been called and its associated storage has been deallocated.

The following is a classic example of attempted access to a heap-allocated uninitialized object through a pointer:
```c++
struct Foo {
    void bar();
};

void main() {
    Foo *foo;
    foo->bar(); // don't do this!
}
```

In order to properly begin the pointer's lifetime, a call to `operator new` is necessary (or placement `operator new` if the memory has been pre-allocated), alongside a corresponding call to  `operator delete`.
```c++
struct Foo {
    void bar();
};

void main() {
    Foo *foo = new Foo;
    foo->bar();
    delete foo;
}
```

Or, even better, use a `std::unique_ptr` smart pointer:
```c++
#include <memory>

struct Foo {
    void bar();
};

void main() {
    auto foo = std::make_unique<Foo>();
    foo->bar();
}
```



## 10.4 OOP53-CPP. Write constructor member initializers in the canonical order
The C++ Standard specifies that the order of member initialization is independent of the ordering of the member initializer list. The following order is always used:
1. For the constructor of the most-derived class, `virtual` base classes are initialized according to a depth-first traversal of the DAG of base classes in the base-specifier list.
2. Then, direct (i.e., non-`virtual`) base classes are initialized according to a depth-first traversal of the DAG of base classes in the base-specifier list.
3. Then, non-`static` data members are initialized *in the order of declaration in the class definition*.
4. Finally, the body of the constructor is executed.

Consider the following example:

```c++
struct B {
    int n;
    B(int x) : n{x} {}
};
 
struct X : virtual B { X() : B{1} {} };
struct Y : virtual B { Y() : B{2} {} };
struct AA : X, Y {
    int m;
    AA() : B{3}, X{}, Y{}, m{42} {
        std::cout << "AA c-tor called\n"; 
    } 
};
```
When initializing an object of type `AA`:
```c++
AA a;
```
1. `B::B(int)` is called once for `AA` (the most-derived class).
2. `X::X()` and `Y::Y()` are called, in that order.
3. `AA::m` is initialized with a value of `42`.
4. The body of `AA:AA()` is executed.

For the purposes of writing C++ code free of UB, the key takeaway here is that the order of your initializer list should respect the canonical order of initialization as defined by the C++ Standard. If you do not follow the canonical order and have member initializers dependent on other members, you may encounter a situation wherein a dependency only *appears* to have already been initialized:

```c++
class C {
    int dependsOnSomeVal;
    int someVal;
  public:
    // someVal is not initialized before initializing dependsOnSomeVal
    C(int val) : someVal{val}, dependsOnSomeVal{someVal + 1} {} 
};
```