**matstanlib** includes a number of internal functions in the `+msl` folder.   

These functions have been placed in a package folder to signal that they are _not intended to be used directly by the majority of users_.  (Most of the functions in `+msl` perform computations related to convergence diagnostics.)

Of course, if you wished to access any of these functions directly, you certainly could do so (by prefixing the package name):
```
msl.options
```

## options.m
The only function in the `+msl` folder that does not perform diagnostic computations is `options.m`, which sets plot formatting options for the entire **matstanlib** library. 
See ... for details. 