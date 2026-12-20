date: 19-12-2026
time: 19:12
topic: Records, Variants, Sub-typing
tags:

# Records
Records are basically n-tuples with named fields
![[Pasted image 20261219230308.png]]

To access record values:
![[Pasted image 20261219230635.png]]

# Type Abbreviations
![[Pasted image 20261219234756.png]]
![[Pasted image 20261219234933.png]]
- these are examples of type abbreviations - they are like variables

# Type Definitions
Example:
![[Pasted image 20261219235508.png]]

- define a new type that can also be recursive

# Structural Subtyping
![[Pasted image 20261219235817.png]]
- T1 is a subtype of T2 
- every type is its own subtype

### Records Subtyping
**Width**: record subtypes of their supertypes have additional fields
**Depth**: records have the same fields, but their field types can be subtypes of the corresponding type
![[Pasted image 20261220000338.png]]

Example:
![[Pasted image 20261220000720.png]]

### Pairs and Binary Variants Subtyping
![[Pasted image 20261220000943.png]]

![[Pasted image 20261220001002.png]]

- subtyping for both are checked by each component

### Covariant vs Contravariant
Covariant: order is important
Contravariant: the direction of subtyping function arguments flips

### any and empty
- any is the SUPERTYPE of all types
- empty is the SUBTYPES of all types
![[Pasted image 20261220002412.png]]

![[Pasted image 20261220002512.png]]

# Nominal vs Structural Subtyping
- Structural = _Does it have the right structure?_
- Nominal = _Was it declared to be a subtype?_
