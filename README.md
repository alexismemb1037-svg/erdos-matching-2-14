# The Erdős Matching Problem for 2 ≤ s ≤ 14

**Jiasheng Yang**

The [computer-assisted proof](proof.pdf) determines the maximum size of an r-uniform family on n points with matching number at most s for all n ≥ r ≥ 1 and 2 ≤ s ≤ 14. It also classifies all families attaining the maximum.

## Reproducing the finite calculations

Use Python 3.10 or later and a C++17 compiler with support for unsigned 128-bit integers. Allow 14 GB of available memory for the full run.

If you downloaded the files from Zenodo, extract `certificates.zip` alongside `proof.pdf`. From the directory containing this README, run

```sh
python3 certificates/verify.py
```

The script checks the finite calculations used in the proof. The mathematical arguments are given in the PDF.
