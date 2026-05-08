blacklight is a general-relativistic ray-tracing code written by C.J. White. It accepts a number of MHD simulations formats, including both Athena++ and AthenaK which motivates its continued use to post-process simulations from both codes. The general algorithm and specifics of blacklight's capabilities are detailed in C.J. White (2022), "Blacklight: A General-relativistic Ray-Tracing and Analysis Tool". 


While bap is the primary focus of this repository, understanding blacklight is of the upmost importance as its features directly influence our post-processing methods and focuses. bap also directly interacts with blacklight as it includes scripts to automatically perform commonly repeated simulations.

In order to best-accomodate such a set-up, blacklight has been modified to allow for a hybrid user interface. Input files hold most of the required parameters to perform our simulations, but command-line arguments may also be used. This approach allows for easy parallelization as multiple instances of the code may run with slightly different parameters without needing to write to the input file. These changes can be seen in the ASTR5470Final branch. 

Additionally, blacklight was altered to automatically include distance within the metadata of each image in order to allow for easier post-processing.