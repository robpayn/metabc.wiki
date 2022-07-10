The following is a link to an MS Word document on Google Drive with notes on the mathematics underlying the model calculations

[Notes on mathematics](https://drive.google.com/file/d/1pcLzQ9bPqAyc-TPiIAjkpWI9GTl8YxFU/view?usp=sharing)

Note that this is direct link to the working version of the document, so it is likely to change without notice. Also, the Google Drive web viewer does not render MS Word equations, so you will likely need to download the document to see the equations.

If using the optimization and optimization workflow features of this package, you will need to install the inferno (https://github.com/robpayn/inferno/wiki) and disco (https://github.com/robpayn/disco/wiki) packages.

Use the R devtools package to install the branch with the current test version. Note that this package requires that devtools have access to a C++ compiler (e.g. devtools on Windows needs access to an installation of RTools).

```
devtools::install_github(
  repo = "robpayn/metabc",
  ref = "test_v0.1",
  subdir = "pkg",
  force = TRUE,
  build = TRUE
)
```

Use the R devtools package to install the branch with the last known stable version. Note that this package requires that devtools have access to a C++ compiler (e.g. devtools on Windows needs access to an installation of RTools).

```
devtools::install_github(
  repo = "robpayn/metabc",
  ref = "main",
  subdir = "pkg",
  force = TRUE,
  build = TRUE
)
```

This material is based upon work supported in part by the National Science Foundation EPSCoR Cooperative Agreement OIA-1757351.
Support for development of this software was also provided by a grant from the NSF DEB-LTREB program, award number 1655198.
