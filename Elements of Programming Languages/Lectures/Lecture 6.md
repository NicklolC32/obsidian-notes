date: 19-12-2026
time: 16:55
topic: Data Structures
tags: #pairs

# Pairs
![[Pasted image 20261219165550.png]]

**Pattern Matching**
![[Pasted image 20261219165602.png]]
#### Named Record Syntax#
![[Pasted image 20261219170608.png]]

#### Unit Type: 0-tuples
![[Pasted image 20261219170915.png]]
- this is basically void in Java and C, in Haskell and Scala it's called ()

# Variants and Case Analysis
*some* and *none* can be used as Optionals but in Scala

Type:
```
option[T]
```

#### Syntax and Type for option\[T]
![[Pasted image 20261219181615.png]]

#### Syntax and Type for okOrError\[Tok, Terr] (custom)
![[Pasted image 20261219182401.png]]
- Expr e consists of either ok(e) or err(e), which are types T1 and T2 respectively
- type consists of okOrErr\[T1,T2] - T1 corresponds to ok(e), T2 corresponds to err(e)
- this type works similar to option\[T], it just also provides more context because option just gives null pointer

#### Case Analysis of okOrError
```
case e of {
	ok(x) => eok;  // eok is equivalent to e1 in the match case below
	err(y) => eerr
}
```
so if case is ok, then evaluate the value which is ok.
this is similar to match cases. 
```
e match {
	case Ok(x) => e1  // eok is equivalent to this
	case Err(x) => e2
}
```

#### General Variant Types
![[Pasted image 20261219184155.png]]
- left() and right() show one of two possible types or values
- ![[Pasted image 20261219185256.png]]
- e.g. Left(42). if case is left() then evaluate e1, aka T1 which is int

#### Typechecking for Variant Types
#typechecking 
![[Pasted image 20261219190027.png]]

#### Evaluation for Variant Types
#evaluation 
![[Pasted image 20261219190154.png]]

#### Boolean Type using Variants
![[Pasted image 20261219191000.png]]

#### Conditional Type using Variants
![[Pasted image 20261219191018.png]]

#### Option Type using Variants
![[Pasted image 20261219191034.png]]

#### 0-ary Variant Type
- Scala provided Nothing as a type, where there are no associated values or expressions
- it is the type with no values