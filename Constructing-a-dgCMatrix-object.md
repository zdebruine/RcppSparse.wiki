`Rcpp::dgCMatrix` can be constructed in several ways.

### Using Rcpp::as

Most commonly, an Rcpp function will simply receive a dgCMatrix from R

```{Cpp}
int func(Rcpp::dgCMatrix& mat){
     mat.cols();
}
```

In the above case, `Rcpp::as` handles the conversion from an S4 object to a C++ class. Note that the R side of the function must be a valid S4 `Matrix::dgCMatrix` object.

### Using a constructor in C++

It is also possible to construct an `Rcpp::dgCMatrix` from within C++.  You must specify `i`, `p`, and `x`, and the number of rows, values which correspond to the respective slots in an R `Matrix::dgCMatrix`.

```{Cpp}
    // these vectors should contain values
    Rcpp::IntegerVector i;
    Rcpp::IntegerVector p;
    Rcpp::NumericVector x;
    int nrow;
    Rcpp::dgCMatrix mat(i, p, x, nrow);

    // dimnames may also be specified as a list of two character vectors
    Rcpp::CharacterVector rownames;
    Rcpp::CharacterVector colnames;
    Rcpp::List dimnames = Rcpp::List::create(rownames, colnames);
    Rcpp::dgCMatrix mat(i, p, x, nrow, dimnames);
```

Note that `Rcpp::dgCMatrix` is read-only. Once it is constructed, modification is not possible.