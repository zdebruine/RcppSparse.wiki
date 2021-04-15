`Rcpp::dgCMatrix` has several dedicated member functions.  The `const_iterator` class is discussed separately.

### nrow() rows()
Returns the number of rows

### ncol() cols()
Returns the number of columns

### 


      int n_nonzero() { return x.size(); };
        NumericVector& nonzeros() { return x; };
        double sum() { return Rcpp::sum(x); };



`Rcpp::dgCMatrix` consists of three slots, `i`, `p`, and `x` which are `Rcpp::IntegerVector`, `Rcpp::IntegerVector`, and `Rcpp::NumericVector`, respectively. Thus, these vectors may be manipulated just as any other Rcpp vector.

