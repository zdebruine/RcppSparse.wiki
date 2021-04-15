`Rcpp::dgCMatrix` has several dedicated member functions.  The `const_iterator` class is discussed separately.

Member functions:
* Functions that return `Rcpp::NumericMatrix`: colSums(), rowSums(), colMeans(), rowMeans(), nonzeros()
* Functions that return `int`: nrow(), rows(), ncol(), cols(), n_nonzero()
* Functions that return `double`: sum()

## Element access
`(i, j)` or `.at(i, j)`

Looks up a row/column index and returns a _double_, no bounds check. `i` and/or `j` may be an _int_ or an _IntegerVector_. This chains the `(i, j)` operator and returns a non-contiguous subview copied to a _NumericVector_ or _NumericMatrix_. There is no special optimization for retrieving contiguous row/column subviews.

`.col()`, `.row()`

Returns a _NumericVector_ corresponding to the marginal values.

The above methods are copies of the values at the indicated indices. For write access and more complex manipulations/optimizations, see RcppArmadillo and RcppEigen.

Elements may be directly accessed (and modified) by manipulating the underlying `i`, `p`, and `x` members (`Rcpp::IntegerVector`, `Rcpp::IntegerVector`, and `Rcpp::NumericVector`, respectively).

## Marginal totals
`.colSums()`, `.colMeans()`, `.rowSums()`, `.rowMeans()`

##test