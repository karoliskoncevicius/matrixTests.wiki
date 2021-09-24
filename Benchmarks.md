Running times for the implemented tests.

## Settings ##

- Benchmarks were computed using matrices with varying numbers of rows and columns.
- All benchmarks were produced using `row_` function variants.
- `rnorm()` was used to generate input matrices.
- Inputs didn't have any special cases (no `NA`, no `Inf`, no missing groups, etc).
- For tests that had a group parameter all columns were divided into 5 equal groups.
- For `base` functions tests were performed on each row of a matrix using a for loop.
- Running times were calculated using `system.time()` function.
- Each test was ran 5 times and the median time was used as a run time estimate.

## Notes ##

1. Since all the benchmarks were done on "normal" matrices with no missing values - running times may change if missing values are present. For now such cases are not included in the benchmark. Additional benchmarks will be considered if big running time discrepancies are noted in case of NA values, ties, or other special scenarios.

2. `base` version tests do not do any post-processing, like arranging the results in a data.frame or extracting of p-values. In such cases the running times for `base` tests might increase a bit further.

## Code ##

In order to run the benchmarks or inspect the code do the following:

```r
# path for the benchmark code files
path <- system.file("benchmarks", package = "matrixTests")
# all implemented benchmarks
files <- list.files(path, pattern="\\.R$", full.names=TRUE)
# run the test file (NOTE: this will print times and generate a png file)
source(files[1], chdir=TRUE)
```

Alternatively - inspect the source files. Parameters that can be adjusted:
- number of rows
- number of columns
- number of times each test will be executed

## Results ##

### row_bartlett ###

![row_bartlett](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_bartlett.png)

### row_brownforsythe ###

![row_brownforsythe](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_brownforsythe.png)

### row_cor_pearson ###

![row_cor_pearson](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_cor_pearson.png)

### row_f_var ###

![row_f_var](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_f_var.png)

### row_flignerkilleen ###

![row_flignerkilleen](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_flignerkilleen.png)

### row_jarquebera ###

![row_jarquebera](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_jarquebera.png)

### row_kruskalwallis ###

![row_kruskalwallis](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_kruskalwallis.png)

### row_oneway_equalvar ###

![row_oneway_equalvar](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_oneway_equalvar.png)

### row_oneway_welch ###

![row_oneway_welch](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_oneway_welch.png)

### row_t_equalvar ###

![row_t_equalvar](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_t_equalvar.png)

### row_t_onesample ###

![row_t_onesample](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_t_onesample.png)

### row_t_paired ###

![row_t_paired](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_t_paired.png)

### row_t_welch ###

![row_t_welch](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_t_welch.png)

### row_waerden ###

![row_waerden](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_waerden.png)

### row_wilcoxon_onesample ###

![row_wilcoxon_onesample](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_wilcoxon_onesample.png)

### row_wilcoxon_paired ###

![row_wilcoxon_paired](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_wilcoxon_paired.png)

### row_wilcoxon_twosample ###

![row_wilcoxon_twosample](http://karolis.koncevicius.lt/data/matrixtests/benchmarks/row_wilcoxon_twosample.png)