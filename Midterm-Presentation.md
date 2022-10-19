## Midterm Presentation
This page contains information for the midterm presentation.

### Scope

#### System Objective
The goal of this project is to create a web framework which simplifies the web page generation from C++ source code.

#### Hardware, Software, and Human Interfaces
Our FastCGI handler can be spun up multiple times simultaneously without issues.

#### Major Software Functions
 - First Semester Goal:
   - Auto-compiled sources with rapid compilation
   - HTML templating system

 - Second Semester Goal
   - Convenient specifications for routing HTTP requests
   - Streamlined interface to SQL-like database through virtual object-like classes
   - Benchmark the system against well-established frameworks to assess its effectiveness

#### Major Design Constraints
 - Our web framework must provide comparative speeds to other well-established frameworks.

### Design Description

#### Life Cycle of Request
 - The client will request an endpoint
 - Apache server will pass request to Flero++
 - Flero++ will recompile if source has been modified
 - Flero++ will generate the response and send back to the server
 - The Web server will return the response to the client

#### Interface Description
 - An efficient web framework that can rival well established frameworks
 - Having user-friendly Web framework in C++
 - Reusing C++ constructs that are widely used to make it as familiar as possible

#### Tech Stack
 - Docker
 - Make
 - C++
 - libfcgi/libfcgi++
 - libboost

### Design Details

#### Web Server's Responsibilities
Flero++ can interface with _any_ web server that supports the FastCGI protocol. We are testing with Apache.

#### The Many Minutiae of mtime
Auto_magic_ recompilation is a killer feature (this refers to automatic recompilation conditional on file modification time).

#### Dynamic Shared Objects
Shared objects affor recompilation _without_ reloading the main process.

### Technical Standards
[SEI CERT C++ Coding Standard (2016 Edition) (cmu.edu)](https://resources.sei.cmu.edu/downloads/secure-coding/assets/sei-cert-cpp-coding-standard-2016-v01.pdf)
[Draft C++ Standard](https://eel.is/c++draft/#temp)

