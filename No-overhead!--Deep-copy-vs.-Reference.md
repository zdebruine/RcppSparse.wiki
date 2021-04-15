### **Why you should use a zero-copy sparse matrix class**
Simply, deep-copying consumes memory and time.

Let's look at the cost of copying a 10000 x 10000 random sparse matrix into the RcppEigen and RcppArmadillo class.

```{Cpp}
// [[Rcpp::depends(RcppArmadillo)]]
#include <RcppArmadillo.h>
// [[Rcpp::depends(RcppEigen)]]
#include <RcppEigen.h>
#include <RcppSparse.h>

//[[Rcpp::export]]
Eigen::SparseMatrix<double> Eigen_conv_to_from(Eigen::SparseMatrix<double>& mat){
  return mat;
}

//[[Rcpp::export]]
arma::SpMat<double> Armadillo_conv_to_from(arma::SpMat<double>& mat){
  return mat;  
}

//[[Rcpp::export]]
Rcpp::dgCMatrix rcppSparse_conv_to_from(Rcpp::dgCMatrix& mat){
  return mat;
}
```

```{R}
library(Matrix)
library(microbenchmark)
mat <- rsparsematrix(10000, 10000, 0.2)
microbenchmark(
   "eigen" = Eigen_conv_to_from(mat),
   "armadillo" = Armadillo_conv_to_from(mat),
   "rcppSparse" = rcppSparse_conv_to_from(mat),
   times = 10
)
```

Here are the results I get on my desktop machine:

```{R}
# Unit: microseconds
#                        expr     min      lq     mean  median      uq      max neval
#       Eigen_conv_to_from(A) 70361.3 74059.2 89142.77 81492.5 87029.3 176105.7    10
#   Armadillo_conv_to_from(A) 57647.4 61506.6 80136.39 79728.5 96738.0 105297.9    10
#  rcppSparse_conv_to_from(A)     5.0     6.4    23.66    28.9    34.7     52.8    10
```

The overhead of copying this matrix to C++ in RcppArmadillo and RcppEigen is ~80 milliseconds (there is actually no overhead copying back to R because these are doubles). In contrast, `Rcpp::dgcMatrix` is passed by reference, and therefore takes just a few microseconds.

This allows us to write more "glue" functions in R and do smaller chunks of "heavy lifting" in C++ without worrying about cross-language latency.