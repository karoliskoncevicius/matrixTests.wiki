Development of this package has led to a few upstream bug-fix proposals to base R. Below is a list of detected issues with links to the relevant r-devel discussions.

Fixed:

- [Result with a significant p-value for a special constant variance case in Fligner-Killeen test](https://r.789695.n4.nabble.com/Suggested-patch-to-fligner-test-constant-values-can-produce-significant-results-td4757715.html)
- [Inconsistent and unnecessary removal of infinite values in the paired version Wilcoxon test](https://r.789695.n4.nabble.com/Inconsistencies-in-wilcox-test-td4760525.html)
- [Tolerance issues for detecting ties in Wilcoxon tests](https://r.789695.n4.nabble.com/Inconsistencies-in-wilcox-test-td4760525.html)
- [Missing information about the use of `exact=FALSE` argument in Wilcoxon tests](https://r.789695.n4.nabble.com/Inconsistencies-in-wilcox-test-td4760525.html)

Pending:

- [In certain cases Fligner-Killeen test can return a NaN statistic with a NA p-value](https://r.789695.n4.nabble.com/Silent-failure-with-NA-results-in-fligner-test-td4767085.html)