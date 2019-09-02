Positive constraints can be defined by calling `self.add_positive_constraint()`. This method takes in the following arguments:

**Regression tasks:**
- `domain`: _Float Tuple._ Defines the domain of the constraint in input space. This is a tuple `(x1_lower, x1_upper, x2_lower, x2_upper, ...)` representing the lower and upper bounds of each input dimension (hypercube). If constraints don't exist for that dimension, use `-np.inf` and `np.inf` for the bounds. Hence the length of the tuple should be `self.Xdim * 2`. 
- `function`: _`lambda` function._ This function should map points lying in the input domain to their constrained values. In other words, this is a lambda function `f: (n_samples, self.Xdim) tensor --> (n_samples, self.Ydim) tensor`, computing the constrained output for `n_samples` points lying in the domain. `f` does not have to be well-defined for points outside the constrained input domain.

**Classification tasks:**
- `domain`: _Float Tuple._ Defines the domain of the constraint in input space. This is a tuple `(x1_lower, x1_upper, x2_lower, x2_upper, ...)` representing the lower and upper bounds of each input dimension (hypercube). If constraints don't exist for that dimension, use `-np.inf` and `np.inf` for the bounds. Hence the length of the tuple should be `self.Xdim * 2`.
- `forbidden_classes`: _Integer List._ A **list** `[y_k1, y_k2, ...]` of **forbidden** classes for all points in the input domain of the constraint. 


***

Negative constraints can be defined by calling `self.add_negative_constraint()`. This method takes in the following arguments:

**Regression tasks:** 
- `domain`: _Float Tuple._ Defines the domain of the constraint in input space. This is a tuple `(x1_lower, x1_upper, x2_lower, x2_upper, ...)` representing the lower and upper bounds of each input dimension (hypercube). If constraints don't exist for that dimension, use `-np.inf` and `np.inf` for the bounds. Hence the length of the tuple should be `self.Xdim * 2`.
- `constraint_funcs`: _List of functions._ A list of functions `[f1, f2, ...]`, whereby each `f` is defined as `def f(x, y): return expr`, and `expr` is an expression of `(x,y)` such that `expr` evaluates to a negative number for some point `(x,y)` **if and only if** `(x,y)` is in the negative constraint (i.e. it is a forbidden point). 