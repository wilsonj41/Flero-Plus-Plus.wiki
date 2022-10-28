# Raymond's Summary of Best Practices

## 6.2 STR51-CPP. Do not attempt to create a std::string from a null pointer.
The basics of this standard are fairly self-explanatory. A developer of c++ code should not try to create a string object with a null pointer (i.e., something along the lines of std::string s1 = null). This will lead to many methods of the string class to "fail" (have undefined behavior). One example they note in the standard is the length() method. An example they include in the standard is the use of std::getenv() which is supposed to get an environment variable from the environment list. However, if the variable does not exist, it will return a null pointer.
```
#include <cstdlib>
#include <string>
void f() {
 std::string tmp(std::getenv("TMP"));
 if (!tmp.empty()) {
 // ...
 }
}
```
This will lead to undefined behavior; thus, we need to check if getenv will return a null pointer and, if so, replace it with the empty string to be compliant.
```
#include <cstdlib>
#include <string>
void f() {
 const char *tmpPtrVal = std::getenv("TMP");
 std::string tmp(tmpPtrVal ? tmpPtrVal : "");
 if (!tmp.empty()) {
 // ...
 }
}
```

## 3.4 EXP53-CPP. Do not read uninitialized memory
A basic summary of this standard is to not read from memory that has not been initialized since it could lead to undefined behavior in the program. In other words, until you have initialized a variable or a pointer with a value or address, you should not try to read or use any data from it.

## 12.2.2.3.1 If no operand of an operator in an expression has a type that is a class or an enumeration, the operator is assumed to be a built-in operator and interpreted according to [expr.compound].
Unless the operands have a class or enum type, the operator used to compute them will be assumed to be built-in. Here is an example from the standard:
```
struct String {
  String (const String&);
  String (const char*);
  operator const char* ();
};
String operator + (const String&, const String&);

void f() {
  const char* p= "one" + "two"; // error: cannot add two pointers; overloaded operator+ not considered
                                // because neither operand has class or enumeration type
  int I = 1 + 1;                // always evaluates to 2 even if class or enumeration types exist
                                // that would perform the operation.
}
```