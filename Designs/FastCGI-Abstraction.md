Abstraction of the verbose boilerplate that is needed for a FastCGI process is important to one of the objectives of the project. These are the different methods the team has come up with to abstract that boilerplate.

- Using Preprocessor Directives
  - (e.g. #pragma fleropp loop)
  - this should insert all the boilerplate at compile time.
- Wrapper function that is passed a callback
  - ![image](uploads/bcb4b9d612696e65ead0613e479d4b3d/image.png)
- Derived class of base class with unimplemented virtual body function
  - ![image](uploads/21fba0504e358e23d0d6e7e703ca2c92/image.png)

