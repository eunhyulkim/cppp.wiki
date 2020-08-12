# 1.1.2
**[2020-08-13]**  
* The **constructor** and the **copy constructor** have become smarter. In the process of creating an initialization list of the constructors, the parameters used to call the constructor of the base class were modified to avoid initialization.  
* **<< Operator overload code** has been changed. Previously, the -s, -start command provided a basic level of templates. But now it provides a specific template using the -g, -getter commands.

# 1.1.1
**[2020-08-12]**  
* -i, -inherit command updated. The **virtual function of the base class** was reflected only in the header of the delivery class, but it has now been **updated in the source file.**

# 1.1.0
**[2020-08-12]**  
* The major change in 1.1.0 is in the Strong_getter option (-g, -getter). **Underbar style** are no longer supported as member variables of the class. Instead, it supports the **m_ prefix style.** It also supports the snake case, not the camel case, for the getter function. This is because using the m_ prefix for the member variable or getter function and using the snake case is the code guideline of c++. You may feel awkward at first, but you will find it more useful as a result.