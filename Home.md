
fluxKit is a code designed to easily help post-process blacklight and AthenaMC images of RMHD simulations.

fluxKit is primarily designed to be used as an imported python package within larger python and jupyter notebook files. It has a number of helpful functions, some of which are listed below. 

- plot_spectrum: plots the spectrum of a blacklight file and optionally includes the ability to fit a blackbody to it and can also display MC spectra for comparison 
- plot_manyIncs_spectra: runs blacklight on one RMHD simulation for various inclinations and plots the resulting spectra. 
- fit_blackbody: fits a black-body spectra to a given blacklight or MC spectra in order to estimate its temperature

... and many more

fluxKit is made of 3 different post-processing codes,
- blacklight, a C++ general relativistic ray-tracing code developed by C. White
- blacklightAthenaProcessing (bap), the primary Python package aimed at post-processing blacklight results developed by T.A. Thomas using materials from both C. White and S.W. Davis
and
- montecarlo, a secondary Python package aimed at post-processing AthenaMC results developed by S.W. Davis