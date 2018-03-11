## No C Code ##

All the tests are implemented in R.

So when running a test using only a single row/column there should be no increase in execution speed compared with the base R versions. In most cases a slight decrease is expected due to the more detailed output.

## Row/Column Operations ##

For now the column-wise versions of the tests simply transposes the input
matrix and calls the equivalent row-wise test.

## Parallel Computations ##

Further increase in speed would be possible with parallelization. However as of now no parallel computing is done.

