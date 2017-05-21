rewrite array of structure as array of structured of fixed size array e.g.
```c
#define PSIZE 64
struct Particle {
double x[PSIZE];
double px[PSIZE];
...
```
and use work-group and work-items to dispatch the work.