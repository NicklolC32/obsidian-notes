date: 18-12-2026
time: 17:30
topic: Functions and Recursion
tags: #functions #recursion #typechecking #evaluation 

# Named Functions
![[Pasted image 20261218173358.png]]
- define a function f that takes in the argument x with type T, whose result is an Expr e1
- make f available for use in e2
- -> scope of x is f, the scope of f is e2

#### Tyechecking Named Functions
![[Pasted image 20261218173639.png]]
- should always typecheck body then the let fun
#### Evaluating Named Functions
- delta can be used as an environment, mapping function names to their definitions
- ![[Pasted image 20261218180159.png]]
- with an application, evaluate the body with argument value substituted for the argument
- ![[Pasted image 20261218180247.png]]
Example:
![[Pasted image 20261218180722.png]]

#### Type Soundness
(1)
![[Pasted image 20261218182720.png]]
- with **static scope**, when f is defined, x=1 binding is used so 1+3=4
- with **dynamic scope**, when f is used, x=10 is used so 10+3=13

(2) soundness is broken
![[Pasted image 20261218182902.png]]
- **dynamic scope** gives runtime error because type boolean is trying to be used in a function that takes in integer types

# Lambda
- is a First-class/higher order function, meaning Scala supports passing in functions into other functions as arguments
- lambda functions ***do not have names***

#### Typechecking Lambda
![[Pasted image 20261218184101.png]]
**For intuitiveness**: e1 is the function (because of T1 -> T2), and e2 is the argument that you are passing into e1

#### Evaluating Lambda
![[Pasted image 20261218184444.png]]

Can combine let fun with lambda:
![[Pasted image 20261218184519.png]]

Composition Function
![[Pasted image 20261219150644.png]]

# Recursive Functions
- can't be defined by Lambda
- ![[Pasted image 20261219151202.png]] 
- ^ not allowed because fact is not in scope inside the function body

![[Pasted image 20261219151258.png]]
- let rec can be defined using Y-combinator

#### Notation for Anonymous Recursive Functions
![[Pasted image 20261219161745.png]]
- type of function is provided

![[Pasted image 20261219161909.png]]
- can also be written like this
- e1 is the body of the function

#### Typechecking for Anonymous Recursive Functions
#typechecking 
![[Pasted image 20261219164011.png]]
- e is the function body's return type
- we now can use the function's type as part of the context as well as x's type to check the type of e
#### Evaluation for Anonymous Recursive Functions
#evaluation 
![[Pasted image 20261219164217.png]]
- remember e2 is the argument we are passing into e1, so we are replacing x for e2's evaluated value
- then we replace f with the whole rec expression

### Mutual Recursion
#mutualrecursion
![[Pasted image 20261219165218.png]]
- mutual recursive functions are functions that keep calling each other until a base case is reached to end the call

To convert this into a *let rec* function use this:
![[Pasted image 20261219165306.png]]