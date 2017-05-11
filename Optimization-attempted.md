### Remove turnbyturn and elembyelem if statements

Results:

### Using local memory for particle data

Results:

### Reducing attribute from particle structure

Results:

### One kernel invocation per turn

Results:

### Impact of adding beam-beam kernel or other large kernels

To do:

### Use of vector data type double2, double16, etc:

It looks like P100 cards and XEON CU shows peak FP64 performance only on double2 data types (as computed by  https://github.com/krrishnarraj/clpeak):


      Tesla P100-SXM2-16GB
      Compute units   : 56
      Clock frequency : 1480 MHz
      Double-precision compute (GFLOPS)
      double   : 3883.69
      double2  : 5323.60
      double4  : 5312.50
      double8  : 5288.60
      double16 : 5236.51

      Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz
      Compute units   : 40
      Clock frequency : 1442 MHz
      Double-precision compute (GFLOPS)
      double   : 31.77
      double2  : 63.73
      double4  : 126.43
      double8  : 245.86
      double16 : 354.48

      R9 280X
      Compute units   : 32
      Clock frequency : 1100 MHz
      Double-precision compute (GFLOPS)
      double   : 1078.46
      double2  : 1075.55
      double4  : 1053.28
      double8  : 1039.24
      double16 : 1021.07
