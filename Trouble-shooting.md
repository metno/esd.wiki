First thing if you have a problem, try to run the function with `verbose` set to `TRUE`, if there is a `verbose` argument. E.g.

```r2
normal.period <- subset(Oslo,it=c(1961,1990),verbose=TRUE)
```

The messages produced may give you a clue about the problem.