`Rcpp::dgCMatrix` has several dedicated member functions.  The `const_iterator` class is discussed separately.

Member functions:
* Functions that return `Rcpp::NumericMatrix`: colSums(), rowSums(), colMeans(), rowMeans(), nonzeros()
* Functions that return `int`: nrow(), rows(), ncol(), cols(), n_nonzero()
* Functions that return `double`: sum()

## Rcpp as and wrap
`Rcpp::as` and `Rcpp::wrap` methods for `Rcpp::dgCMatrix` ensure conversion of any _dgCMatrix_ passed as an argument from R to an Rcpp function or from an Rcpp function to R. The `Matrix` R library must be loaded.

## Copy
`.copy()`: Any operation on an `Rcpp::dgCMatrix` affects the R object it points to, if it has been passed to C++ via `Rcpp::as`. This method returns a deep copy of the object (as is done in `Rcpp::as` for RcppArmadillo and RcppEigen sparse matrix classes) so that it no longer points to the original R object.

**Note**: Rcpp objects such as _NumericVector_ are references to R objects. _dgCMatrix_ is built from these Rcpp object classes.

## Iterators
Forward iterators traverse over non-zero elements within the specified range with either read-only (copy) or read/write (reference) access.

### Iterator classes:
* `::iterator` forward iterator traversing all non-zero elements, passes reference to each element for read/write access
* `::const_iterator` passes copy of value of each element for read-only access.
* `::col_iterator` read/write access to all non-zero elements of a given column
* `::const_col_iterator` read-only
* `::row_iterator` read/write access to all non-zero elements of a given row (not as efficient as col_iterator)
* `::const_row_iterator` read-only

### Iterator constructors:
* `.begin()`, `.end()`: returns read/write iterators at the first and last non-zero indices
* `.const_begin()`, `.const_end()` returns const iterators at the first and last non-zero indices
* `.begin_col(int)`, `.end_col(int)` returns read/write iterators at the first and last non-zero indices in a given column
* `.const_begin_col(int)`, `.const_end_col(int)` returns const iterators at the first and last non-zero indices in a given column
* `.begin_row(int)`, `.end_row(int)` returns read/write iterators at the first and last non-zero indices in a given row
* `.const_begin_row(int)`, `.const_end_row(int)` returns const iterators at the first and last non-zero indices in a given row

### Member functions:
* `.value()` or `*`: non-zero value at index
* `.row()`: row at index (fast)
* `.col()`: col at index (slow if not using a column iterator)
(applies to all iterator classes)

### Operators:
* `!=`, `<` logical comparison of two iterators of the same class
* `++` post-increment

### Notes:
* There is no support for mixing-and-matching constant and non-constant iterators
* Setting values to zero will not alter indexing. The matrix pointers are not adjusted.
* Indices with zero values cannot be accessed as in RcppArmadillo or RcppEigen sparse matrix classes.
* Generally avoid row iterators if possible, although this implementation is not inferior to RcppArmadillo or RcppEigen.


## Element Access
### Matrix Subviews
`(i, j)` where `i` and `j` may be any combination of _int_ or _IntegerVector_ giving valid indices within the sparse matrix.

The above returns value copies of non-contiguous subviews copied to a _double_, _NumericVector_, or _NumericMatrix_, including zeros.

### Dense Marginal Views
`.col()`, `.row()`, `.cols()`, `.rows()`
Returns a _NumericVector_ or _NumericMatrix_ corresponding to the marginal values, including zeros.

If you need write access to non-zero values in subviews, use sparse iterators. If this does not meet your needs, consider RcppArmadillo and RcppEigen.

### Direct Access
Elements may be directly accessed (and modified) by manipulating the underlying vectors:
*`i` or `.innerIndexPtr()` is a referenced _IntegerVector_ giving pointers to row indices
*`p` or `.outerIndexPtr()` is a referenced _IntegerVector_ giving pointers in `i` corresponding to the first non-zero element in each column.
*`x` or `.nonzeros()` is a referenced _NumericVector_ giving non-zero values corresponding to rows in `i` and columns delineated by `p`.

Note that the above organization scheme is identical to the `Matrix::dgCMatrix` class in R.

## Coefficient-wise operations
`.abs()`, `.ceil()`, `.floor()`, `.round()`, `.sqrt()`, `.square()`, `.trunc()`

## Marginal totals
`.colSums()`, `.colMeans()`, `.rowSums()`, `.rowMeans()`

These member functions use iterators to sum marginal values and return _NumericVector_.

## Cross-product
`.crossprod()` 

Returns the cross-product of the matrix as _NumericMatrix_ (matrix of column-wise dot products). If OpenMP is defined, column-wise parallelization is employed.