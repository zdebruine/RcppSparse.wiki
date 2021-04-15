Just like a `Rcpp::NumericVector` references an R vector, and an `Rcpp::NumericMatrix` references an R matrix, the `Rcpp::dgCMatrix` references an R object of class `Matrix::dgCMatrix` in memory.

Note this is a "reference" and not a "copy". RcppArmadillo or RcppEigen require a **deep copy** to convert the R double-type scalars to C++ type.

### Object structure

The dgCMatrix class is simply three vectors:

i: row pointers for nonzeros (Rcpp::IntegerVector)
p: column pointers for row pointers (Rcpp::IntegerVector)
x: nonzeros (Rcpp::NumericVector) And a handy const_iterator class complete with methods for element access or subviews.

It is most convenient to use the `const_iterator` class or subviews, although these vectors are public and may be referenced directly.