A **constraint** in GOS can be:
- Propositional Formula
- Cardinality Constraint
- `forall` structure
- `if` structure

## Propositional Formula

Although the GOS compiler can recognize syntactically any propositional formula, the BUP language only permits those formulas with trivial translation to [CNF](https://github.com/roger21gm/GOS/wiki/Definitions#cnf---conjunction-normal-form), more precisely, formulas that can be translated to a linear number of clauses without adding auxiliary variables. 

We have taken this decision for the first version of BUP, but since GOS's parser already supports any kind of propositional formula, it would be easy to support any propositional formula in future versions if desired.

> This decision was taken mainly for the sake of a clear correspondence with the BUP file and the generated SAT formulas. Also, good reformulations of more complex formulas involve challenges such as detection of common sub-expressions, which are out of the scope of this first stage of the project.

<details> <summary> Example of <b>allowed</b> propositional formulas </summary>
<p>

For instance, given the following propositional formula:
```
a & b & c | d & e
```
A translation to CNF without intro ducing auxiliary variables would be:
```
(a | d) & (a | e) & (b | d) & (b | e) & (c | d) & (c | e)
```
It generates a quadratic number of new clauses. **This propositional formula is not semantically allowed by GOS**. 
Given this other formula:
```
a & b & c | d
```
The translation to CNF would be
```
(a | d) & (b | d) & (c | d)
```
It generates a linear number of clauses. **This propositional formula is allowed by GOS**.

</p>
</details>

Therefore, the GOS compiler does a semantic checks to ensure that the formulas contained in a BUP file fulil certain properties. The semantic rules that GOS applies over Boolean operations are described in the following subsections.
