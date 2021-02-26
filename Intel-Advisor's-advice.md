* After collecting profiling data on the RECO step using high pileup simulation but only 10 events, I was finally able to load the report in the Advisor GUI and see what advice the Vectorization report provided.
* It found the following issues and recommendations
  * Misaligned loop code present
  * Unoptimized floating point operation processing possible
  * Indirect function call(s) in the loop body are preventing the compiler from vectorizing the loop.
    * Force vectorization of the loop body using SIMD instructions and/or create a SIMD version of the function(s) using directive #pragma omp simd
  * Scalar math function call(s) present
    * Use the Intel short vector math library for vector intrinsics
    * Use a Glibc library with vectorized SVML functions
  * Data type conversions present
    * Use the smallest data type that gives the needed precision to use the entire vector register width