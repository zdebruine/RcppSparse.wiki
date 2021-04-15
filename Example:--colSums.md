Example demonstration of using the `const_iterator` class to compute colSums in C++ for a dgCMatrix.

**test.cpp**
```{Cpp}
#include <RcppSparse.h>

//[[Rcpp::export]]
Rcpp::NumericMatrix Rcpp_colSums(Rcpp::dgCMatrix& mat){
     Rcpp::NumericMatrix colsums(mat.cols(), 0.0);
     for(int col = 0; col < mat.cols(); col++){
         for(Rcpp::dgCMatrix::const_iterator it = mat.begin_col(col); it != mat.end_col(col); it++){
              colsums(col) += *it;
         }
     }
     return colsums;
}
```

**test.R**
```{R}
library(Matrix)
mat <- rsparsematrix(1000, 100, 0.1) # 90% sparse dgCMatrix
column_sums <- Rcpp_colSums(mat)

# check if this result is equal to the Matrix colSums function
all.equal(Matrix::colSums(mat), column_sums)
# [1] TRUE
```

### Spoiler
Note that `.colSums()` is a method for `Rcpp::dgCMatrix`, effectively using the above implementation.

**test.cpp**
```{Cpp}
#include <RcppSparse.h>

//[[Rcpp::export]]
Rcpp::NumericMatrix Rcpp_colSums(Rcpp::dgCMatrix& mat){
     return mat.colsums();
}
```