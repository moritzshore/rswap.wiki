# A list of planned features for rswap

* Make various functions such as `load_swap_output()` vectorized, ie. you can load the results of a whole scenario run with one command. should be rather 
simple. 
* Linux support 🔄 (*in progress*)
* ~Parallel model runs~ ✔️
* ~custom swap_exe path support~ ❌ Nope, see [problem](https://github.com/moritzshore/rswap/wiki/SWAP-errors#cut-off-paths)
* Store SWAP.exe path in an environmental and then copy in the SWAP exe wherever the project is? More flexible, but slower.
* perfect run_swap / run_swap_parallel interaction (swap.swp file par behavior)
* Parameter scenario analysis (in parallel)
* Vignettes (Sensitivity analysis)
* Climate scenario vignette / infrastructure
* further SWAPtools integration (plotting)
* Autocalibration / PEST integration
* Parsing support for all SWAP files, not just the main file.
* Add support for multiple variables at differing depths for autoset_output
* Add support for reading saved runs with differing output.
* Add "exact variable matching" and stop removing "RAIN" in io.R melt_all_runs()
* Renovate rswap_plot_multi() to accept any variable using the new system.
* Load data into package environment, to prevent the need for constant re-loading. add force=T option to reload 🔄 (*in progress*)
* Add a safety check to the parallel runs to make sure each directory is actually a SWAP setup.
* Add runnable examples to all functions  🔄 (*in progress*)
* Add an error message for an incorrect observed variable name:
```
Error in `dplyr::left_join()` at rswap/R/stat.R:113:7:
! Join columns in `x` must be present in the data.
✖ Problem with `DATE`.
```
* Replace the readme with an Rmarkdown generated HTML file for things like interactive plots??
* testing infrastructure with `testthat`

#### Sensitvivity Analysis:
* Sensitivity to an output parameter 
* Multiparameter sensitivity ([Equifiniality](https://en.wikipedia.org/wiki/Equifinality))
* [GLUE](https://hess.copernicus.org/articles/22/5021/2018/)?
