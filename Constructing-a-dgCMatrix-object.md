`Rcpp::dgCMatrix` can be constructed in several ways.

### Using Rcpp::as

Most commonly, an Rcpp function will simply receive a dgCMatrix from R as an argument.

```{Cpp}
// [[Rcpp::export]]
void func(Rcpp::dgCMatrix& mat){
     // do something
}
```

In the above case, `Rcpp::as` handles the conversion from an S4 object to a C++ class. Note that the R side of the function must be a valid S4 `Matrix::dgCMatrix` object.

### Using a constructor in C++

It is also possible to construct an `Rcpp::dgCMatrix` from within C++.  You must specify `i`, `p`, and `x`, and the number of rows, values which correspond to the respective slots in an R `Matrix::dgCMatrix`.

**C++**
```{Cpp}
//[[Rcpp::export]]
Rcpp::dgCMatrix constructor(){
  Rcpp::IntegerVector i = {0, 2, 0, 1, 1};
  Rcpp::IntegerVector p = {0, 0, 1, 2, 4, 5};
  Rcpp::NumericVector x = {0.41, 0.35, 0.84, 0.37, 0.26};
  int nrow = 5;
  // Rcpp::dgCMatrix mat(i, p, x, nrow);
  
  // dimnames may also be specified as a list of two character vectors
  Rcpp::CharacterVector rownames = {"r1", "r2", "r3", "r4", "r5"};
  Rcpp::CharacterVector colnames = {"c1", "c2", "c3", "c4", "c5"};
  Rcpp::List dimnames = Rcpp::List::create(rownames, colnames);
  Rcpp::dgCMatrix mat(i, p, x, nrow, dimnames);

  return mat;  
}
```

**R**
```{R}
> constructor()
5 x 5 sparse Matrix of class "dgCMatrix"
   c1   c2   c3   c4   c5
r1  . 0.41 .    0.84 .   
r2  . .    .    0.37 0.26
r3  . .    0.35 .    .   
r4  . .    .    .    .   
r5  . .    .    .    .   
```
Note that there are no methods for modifying values in `Rcpp::dgCMatrix`. Once it is constructed, you will have to either write your own methods to modify it or modify it in R.