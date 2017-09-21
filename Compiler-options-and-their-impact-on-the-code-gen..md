# Intro
The ARC GCC compiler has a number of back-end specific options which we can categorize as:
* Active: these options are having an impact on code generation;
* Dummy: these options are just defining an macro;
* Deprecated/Legacy: these options are deprecated or still in for legacy purposes.

For more about ARC GCC specific option please check the gnu manual which comes with your current tools distribution.

# Discussion
## mlock versus matomic
The mlock option is a _legacy_ ARC700 target specific option, and it just defines the \_\_Xlock preprocessor macro. The matomic option enables the compiler support for conditional loads and store instructions. It also defines the \_\_ARC\_ATOMIC\_\_ preprocessor macro. The latter option can be also used for ARC700 architecture to generate atomic primitive support base on the _EX_ (exchange) operation. The matomic is an active option.