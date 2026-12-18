date: 16-12-2026
time: 18:00
topic: Evaluation
tags: #evaluation

# Evaluation Judgement

> [!NOTE] Definition
> Given expression *e* and value *v*, v is the value of e if evaluating e results in v. We write e arrow v to indicate this.
> E.g 1 + 2 arrow 3

#### Evaluation of Addition
![[Pasted image 20261216181123.png]]
- write '+N' to distinguish between mathematical addition and abstract syntax tree 'v1 + v2'
- anything above the line are preconditions

#### Expression Evaluation: Summary
![[Pasted image 20261216182851.png]]
- 1 + 2 + 3 is **associative**
- 1 * 2 + 3 is **communitative**

> [!NOTE] Associative vs Communitative
> A: about changing how you group values
> C: about changing how the order

#### Derivation Trees
- shows how you can derive conclusion from *axioms* (starting statement you can accept without proof)

#### Totality and Structural Induction
![[Pasted image 20261216184254.png]]

**Properties of Evaluation**
![[Pasted image 20261216184710.png]]

**Example for Uniqueness for Addition**
![[Pasted image 20261216190032.png]]
