`Rcpp::dgCMatrix` has several dedicated member functions.  The `const_iterator` class is discussed separately.

Member functions:
* Functions that return `Rcpp::NumericMatrix`: colSums(), rowSums(), colMeans(), rowMeans(), nonzeros()
* Functions that return `int`: nrow(), rows(), ncol(), cols(), n_nonzero()
* Functions that return `double`: sum()

## Iterators
* ::iterator
`Rcpp::dgCMatrix::const_iterator`
The read-only const iterator traverses over non-zero elements within the specified range or column.

Member functions:
* `.begin()` iterator referring to first element
* `.end()` iterator referring to the past-the-end element
* `.begin_col(col_number)` iterator referring to the first element of the specified column
* `.end_col(col_number)` iterator referring to the past-the-end element of the specified column
* `.row()` the row of the current element
* `.col()` the column of the current element (not very efficient, preferably this is known)
* `*` or `.value()`, the value of the current index, i.e. (`*it`)


For efficient row iterators, see RcppArmadillo.

## Direct element access
`(i, j)` or `.at(i, j)`

Looks up a row/column index and returns a _double_, no bounds check. `i` and/or `j` may be an _int_ or an _IntegerVector_. This chains the `(i, j)` operator and returns a non-contiguous subview copied to a _NumericVector_ or _NumericMatrix_. There is no special optimization for retrieving contiguous row/column subviews.

`.col()`, `.row()`

Returns a _NumericVector_ corresponding to the marginal values.

The above methods are copies of the values at the indicated indices. For write access and more complex manipulations/optimizations, see RcppArmadillo and RcppEigen.

Elements may be directly accessed (and modified) by manipulating the underlying `i`, `p`, and `x` members (_IntegerVector_, _IntegerVector_, and _NumericVector_, respectively). For example, coefficient-wise operations on the entire matrix may be applied to `mat.x`, where `x` is a _NumericVector_.

## Marginal totals
`.colSums()`, `.colMeans()`, `.rowSums()`, `.rowMeans()`

These member functions use iterators to sum marginal values and return _NumericVector_.

## Cross-product
`.crossprod()` 

Returns the cross-product of the matrix as _NumericMatrix_ (matrix of column-wise dot products). If OpenMP is defined, column-wise parallelization is employed.