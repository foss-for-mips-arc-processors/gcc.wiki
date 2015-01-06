There are cases when using solely the -Ox options will not bring the desired performance (either size or speed) for a compiled function/application. In these cases we need to understand where is the program's bottle neck and if it can be solved either by passing various options to the compiler or by code source modifications. In this section, we look into compiler's command-line options and how they can help us in achieving better results. 

# General considerations
## Architecture-Independent Optimizations

The first step in optimizing your code is by tempering with architecture-independent optimizations. Almost each GCC's pass (i.e., optimization) can be turned on or off or steer using parameters. These optimizations are denoted by the following notation -fxxxx, where _xxxx_ is the GCC pass that is turned on. To turn off a gcc pass, we need to pass -fno-_xxxx_ to the compiler. The same observation holds for other types of optimizations such as the architecture-dependent ones. For more information about GCC options, please check the [GCC manual.](https://gcc.gnu.org/onlinedocs/gcc-4.8.4/gcc/Option-Summary.html#Option-Summary). It this desired to understand and know how those options works to properly use them.

To avoid being drown by the amount of option available, I use for my day-to-day source code exploration the following tree related options (either on or off):

* _-ftree-loop-ivcanon_ Create a canonical counter for number of iterations in loops for which determining number of iterations requires complicated analysis. Later optimizations then may determine the number easily. Useful especially in connection with unrolling. 

* _-ftree-vectorize_ Perform loop vectorization on trees. This flag is enabled by default at -O3. This option is useful to use either if the ARC processor doesn't have the SIMD extensions as it performs extra code analysis and may improve the following optimizations.

* _-ftree-loop-if-convert_ Attempt to transform conditional jumps in the innermost loops to branch-less equivalents. The intent is to remove control-flow from the innermost loops in order to improve the ability of the vectorization pass to handle these loops. This is enabled by default if vectorization is enabled. 

* _-f(no-)tree-dominator-opts_ Perform a variety of simple scalar cleanups (constant/copy propagation, redundancy elimination, range propagation and expression simplification) based on a dominator tree traversal. This also performs jump threading (to reduce jumps to jumps). This flag is enabled by default at -O and higher.

* _-f(no-)ivopts_ Perform induction variable optimizations (strength reduction, induction variable merging and induction variable elimination) on trees. Disabling the _ivopts_ optimization may improve the number of hardware loops recognized by the compiler.

* _-fselective-scheduling_ Schedule instructions using selective scheduling algorithm. Selective scheduling runs instead of the first scheduler pass.

* _-fgcse_ Perform a global common subexpression elimination pass. This pass also performs global constant and copy propagation. It may be useful to disable this step specially when we want to have more SUB1/2/3, ADD1/2/3 type of operations generated.

* _-frename-registers_ Attempt to avoid false dependencies in scheduled code by making use of registers left over after register allocation. This optimization most benefits processors with lots of registers. Depending on the debug information format adopted by the target, however, it can make debugging impossible, since variables no longer stay in a “home register”. Enabled by default with _-funroll-loops_ and _-fpeel-loops_.

# Links
* [Tree SSA](http://www.linux.org.uk/~ajh/gcc/gccsummit-2003-proceedings.pdf)