date: 16-12-2026
time: 19:12
topic: Boolean Expressions, Conditionals, and Types
tags: #typechecking 

# Types
#### Conversion Rules
- if integer is needed and Boolean provided, convert Boolean **False = 0 and True = 1**
- if Boolean is needed and integer provided, convert integer **0 = False and anything else = True**
- LISP languages: if Boolean is needed, **nil = False and anything else = True**
^ instead of this as it can be unpredictable, we should just use *type system* to define well-formed programs

> [!NOTE] Well-formed Definition
> Arguments to **arithmetic** and **equality** operations should be **numeric** values.
> Arguments to **conditional** operations should be **Boolean** values.

#### Typing Definition
![[Pasted image 20261217152230.png]]

#### Arithmetic Operations
![[Pasted image 20261217152355.png]]
For example, for e1 + e2 to be an integer, it must be provided that e1 is an integer and e2 is an integer.

#### Conditional Operations
![[Pasted image 20261217152503.png]]

#### Example
![[Pasted image 20261217152807.png]]
- type checking from bottom to the top

### Type Soundness

> [!NOTE] Definition
> If a type is well-typed, then it **evaluates** correctly - this property is **soundness**.

![[Pasted image 20261217153711.png]]
- this says if an expression has a type, then e must evaluate to a value and the value must have the right type

**Static typing**: not all expressions are well-formed; some sensible programs are not allowed. Types can be used to catch errors, improve performance

**Dynamic typing**: all expressions are well-formed; any program can be run. Type errors arise dynamically; higher overhead for tagging and checking
E.g. Python, you can run the program without including types, Python will just throw run-time errors if there are issues with types