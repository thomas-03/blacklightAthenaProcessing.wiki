blacklightAthenaProcessing (bap) the primary python module within fluxKit. 

It contains 3 primary classes of Objects
- Geodesics: data from binary geodesics output produced by blacklight
- Image: image data from blacklight
- MCSPec: MC spectrum data from AthenaMC


Outside of the primary classes there are also helper files which contain a number of functions. 


plotting_utils.py primarily contains functions related to plotting values for each of our main 3 classes. 

These plotting functions typically take an Axes object as well as various other parameters as input and then returns that Axes object back so that it may be used easily within subplots as is demonstrated in src/tests/Example.ipynb 

run_multiple_jobs.py primarily constains functions related to running blacklight through os in order to perform many simulations at once. 


Finally we also have the Units class which is used more similarly to a Struct in that it holds our constant unit values and is referenced, but it doesn't have any functions of its own. 
