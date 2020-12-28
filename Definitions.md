## CNF - Conjunction Normal Form

The CNF Satisiability Problem (CNF-SAT) is a version of the Satisiability Problem, where the Boolean formula are specified in CNF, that means that it is a conjunction of clauses, where a clause is a disjunction of literals, and a literal is a variable or its negation. For example:
```
(x1 V x2) Λ (¬x2 V x3 V x4) Λ (¬x1 V x4)
```

Here x1, x2, x3, x4 are Boolean variables to be assigned, `¬` means negation (logical not), `V` means disjunction (logical or), and `Λ` means conjunction (logical and). One may note that the formula is satisiable, because on `x1 = true`, `x2 = false`, `x3 = false`, and `x4 = true` it takes on the value `true`. If a formula is not satisiable, it is called unsatisiable, that means that it takes on the value false on any combination of values of its variables.

**Any propositional formula can be transformed to CNF in a polynomial time**