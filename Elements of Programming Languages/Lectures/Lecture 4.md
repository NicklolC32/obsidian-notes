date: 18-12-2026
time: 14:21
topic: Variables, Substitution and Scope
tags: #variables #scope #substitution #typechecking #evaluation 

# Variables
- a symbol that can 'stand for' a value, written usually as x,y,z
![[Pasted image 20261218142228.png]]
- Var is the set of **expression variables**
- language = Lvar

# Operators
- binary operators include, one in brackets is called unary
![[Pasted image 20261218142523.png]]
- we can represent such operations using **schematic syntax**: e1 ⊕ e2 and rules:
![[Pasted image 20261218142639.png]]

# Substitution
![[Pasted image 20261218142820.png]]
"replace x with v"

![[Pasted image 20261218143144.png]]
1. v0 means any expression without variables, so boolean exprs, numerical exprs, etc. so substituting variable v will not change v0, so it stays the same
2. "in x, substitute v for x"

# Scope: Let-binding
![[Pasted image 20261218153943.png]]
*same thing means the same reference, not necessarily the same value*

For understanding: 
![[Pasted image 20261218154306.png]]
- left hand side, x and y are *bindings*
- then on right hand side, they are *bound*

**Example:**
![[Pasted image 20261218154746.png]]
*x of type e1 is bound in e2*

![[Pasted image 20261218154754.png]]
let-binding lets us use x as an abbreviation as a part of another expression

#### Consistent Renaming
- can rename variables with a completely unknown, new variable to retain *binding structure*
- renaming variable with an already known variable will cause name collision or confusion
![[Pasted image 20261218155502.png]]

### Free Variables
- variable in an expression that are not within the scope of a binder
![[Pasted image 20261218155843.png]]
 1. Free variables of a value n will have no variables at all so empty set
 2. Free variables of x will contain the set of x
 3. FV of e1 ⊕ e2 .... etc.
 y = 5
 int x = 7
 x = x + 7
 Examples: 
 ![[Pasted image 20261218160338.png]]
for the middle one, according to the statement on the right, free variables for the middle statement will contain set of x,y,z. so x is also in it because it itself is being used as a free variable in the let statement. x is bound but is also free

### Renaming
- rename variables in ALL of its occurrences
![[Pasted image 20261218160823.png]]
1. whenever we see a z, change it to y, then whenever we see a y, change it to z
2. v represents a value, not variable

### Alpha-conversion
![[Pasted image 20261218161803.png]]
- two expressions are *alpha equivalent* if we can convert one statement to the other using alpha-conversions
**Example of valid alpha-conversion:**
![[Pasted image 20261218162030.png]]

# Evaluations and Types
- we must make sure when introducing variables to retain well-formed typechecking because the issue of different occurrences of the same variable having different types can arise
![[Pasted image 20261218162908.png]]
^ use built in ListMap\[Variable,Type]
![[Pasted image 20261218163131.png]]
- "gamma, x:T" just means we are adding to the context that gamma provides

#### Formal Definitions
![[Pasted image 20261218163346.png]]
![[Pasted image 20261218163427.png]]

![[Pasted image 20261218163723.png]]