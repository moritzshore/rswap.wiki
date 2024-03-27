# A list of planned features for rswap

* Make various functions such as `load_swap_output()` vectorized, ie. you can load the results of a whole scenario run with one command. should be rather 
simple. 
* Linux support
* ~custom swap_exe path support~ Nope, see [problem](https://github.com/moritzshore/rswap/wiki/SWAP-errors#cut-off-paths)
* Store SWAP.exe path in an environmental and then copy in the SWAP exe wherever the project is? More flexible, but slower.
* perfect run_swap / run_swap_parallel interaction (swap.swp file par behavior)

...