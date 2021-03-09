The following is a link to an MS Word document on Google Drive with notes on the mathematics underlying the model calculations

[Notes on mathematics](https://drive.google.com/file/d/1pcLzQ9bPqAyc-TPiIAjkpWI9GTl8YxFU/view?usp=sharing)

Note that this is direct link to the working version of the document, so it is likely to change without notice. Also, the Google Drive web viewer does not render MS Word equations, so you will likely need to download the document to see the equations.

Example of using R devtools package to install the branch with the current test version. Note that this package requires that devtools have access to a C++ compiler (e.g. devtools on Windows needs access to an installation of RTools).

    devtools::install_github(
      repo = "robpayn/metabc",
      ref = "test_v0.1",
      subdir = "pkg",
      force = TRUE,
      build = TRUE
    )

