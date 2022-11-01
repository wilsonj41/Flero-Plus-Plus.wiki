# Summary of Best Practices

## 8.2 FIO51-CPP. Close files when they are no longer needed
When developing in C++ using references to libraries that have been manually opened, it is crucial to prevent memory leaks. This standard states that all opened file objects must be matched with a corresponding call to the appropriate close() method.

In the following example, a reference to a file object is opened, but it is not closed before the termination of the program. This results in the file object being leaked.
```c++
void foo(const std::string &fileName) {
 std::fstream file(fileName);
 if (!file.is_open()) {
   return;
 }
}
```
Alternatively, in the following example, the file is closed and any errors are handled before the program completes. As per the standard, this would be proper memory management, because all objects would be closed after they are no longer needed.
```c++
void foo(const std::string &fileName) {
 std::fstream file(fileName);
 if (!file.is_open()) {
   return;
 }
 file.close();
 if (file.fail()) {
   // Handle error
 }
}
```

## 7.2 MEM51-CPP. Properly deallocate dynamically allocated resources
When manually managing object lifetimes, it is important to remember to both explicitly construct and destruct objects. C++ provides multiple options for deallocating dynamically allocated memory including the operators delete and delete[](), and deallocation functions on allocator objects. 

The following is a classic example of attempted access to a heap-allocated uninitialized object through a pointer:

An example of failure to properly handle deallocation of dynamically allocated memory is shown below. Note that the issue here is that the scalar `delete` operator was used, instead of the array `delete[]` operator.
```c++
void f() {
 int *array = new int[10];
 // ...
 delete array;
}
```

When the shared pointer in the following example is deleted, the default deleter uses the `delete` operator, which results in undefined behavior.
```c++
struct S {};
void f() {
 std::shared_ptr<S> s{new S[10]};
}
```

One solution to properly manage dynamically allocated memory when dealing with shared pointers is to specify a custom deleter for the shared pointer type, which ensures that the underlying data is properly deleted.
```c++
struct S {};
void f() {
 std::shared_ptr<S> s{
 new S[10], [](const S *ptr) { delete [] ptr; }
 };
}
```

## 2.9 DCL59-CPP. Do not modify the standard namespaces
Namespaces provide declarative regions for declarations. Namespaces help in providing convenient names for data types, and in avoiding conflicting identifiers.

An example of compliant code:
```c++
namespace MyNamespace {
  int i;
}
namespace MyNamespace {
  int i;
}
void f() {
 MyNamespace::i = MyNamespace::i = 12;
}
```

When using namespaces, it is important to not modify the std namespace, as this will result in undefined behavior. Example:
```c++
namespace std {
  int x;
}
```