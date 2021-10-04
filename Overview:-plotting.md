**matstanlib** includes a wide variety of functions for plotting Bayesian model output, including the latest diagnostic plots, in the `plotting` folder.  

The most recent and exhaustive documentation for **matstanlib** is **matstanlib**'s [internal documentation](https://github.com/baribault/matstanlib/wiki/Help!#internal-documentation), which may be accessed via MATLAB's `help` command.  For example, 
```
help plotdensity
```

Here in the wiki, we offer a brief version of the internal documentation that includes example output/figures and is more easily perused.  


# Visualizing marginal densities

### plotdensity.m

### overlaydensity.m

### jointdensity.m

### multidenisty.m


# Visualizing parameter estimates

### violindensity.m

### horzdensity.m

### plotintervals.m


# Diagnostic visualizations

### tracedensity.m

### rankplots.m

### plotess.m

### plotdivergences.m

### parallelsamples.m

### plotenergy.m

### plotlp.m

### plotmcse.m

### plotautocorr.m


# Visual model assessment

### plotrecovery.m

### postpredhist.m

### hyperpriortester.m


# Plotting helpers
There are also a few functions that just facilitate other plotting functions.  
### colorlibrary.m
A repository of all named colors known to **matstanlib**.  as a matrix of RGB-01 values and a cell of color names.  

### getcolors.m
Returns the RGB-01 values for a named **matstanlib** color or **matstanlib** style (i.e., collection of colors).  Add `'display'` to the inputs to generate a figure with bars of each color.  For example:
```
getcolors('blues','display')
```

could be helpful in choosing a blue color.

### makecolormap.m
Returns a colormap for a gradient between two colors, which are specified by name or as RGB-01 values.  One can specify the number of points to include in the color map.  