# When Do Incomplete Observations Change the Rate of Conditional Independence Testing?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/incomplete-conditional-independence.html) | [DOI](https://doi.org/10.5281/zenodo.25765482)

When do records missing one or both responses help test conditional independence?

Consider two binary responses and an always observed discrete context. Among T records, suppose a contain the first response, b contain the second and n contain both, with measurement patterns independent of the data. The paper gives matching minimax testing bounds when ab ≤ nT, including nested measurement designs, and bounds within a squared logarithmic factor for other fixed patterns. A permutation test uses incomplete records to estimate context frequencies and conditional margins. In some regimes those observations make consistent testing possible even when complete cases alone cannot detect a fixed separation. A separate optimization characterizes the testing radius when context frequencies are known.

Standard problem: conditional independence testing for discrete distributions with missing data or unlabeled samples (semi-supervised testing), with minimax sample complexity.

Keywords: conditional independence, discrete distributions, missing data, permutation tests, sample complexity
