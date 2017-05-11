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

### Use of vector data type double2, double4, etc:

It looks like P100 card shows peak FP64 performance only on double2 data types (as computed by  https://github.com/krrishnarraj/clpeak):

      Double-precision compute (GFLOPS)
      double   : 3883.69
      double2  : 5323.60
      double4  : 5312.50
      double8  : 5288.60
      double16 : 5236.51
