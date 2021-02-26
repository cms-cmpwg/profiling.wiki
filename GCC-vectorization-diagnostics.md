* GCC has several flags for producing diagnostic information about auto-vectorization.
*  Used `-fopt-info-vec` and `-fopt-info-vec-missed`
  * These diagnostic flags are unknown to clang which produces an error whenever clang is invoked
  * The diagnostics can be written to a log file using `-fopt-info-vec-all=logfile`
* When used with a full build of CMSSW gigabytes of diagnostic messages are produced.
  * Better to use this on a per module basis
