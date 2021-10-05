While most **matstanlib** users should be fine with the default figure formatting options, some may find that **matstanlib**'s figures look extremely strange, or might simply wish to tweak the formatting.  

# How figure formatting is set
To change **matstanlib**'s default figure formatting, go to the `+msl` folder and open the `options.m` script.  

In the first half of the file, the script sets a meta option, `figureFormattingMode`, and four formatting variables, `figScaling`, `fontSz`, `markSz`, and `linePt`.  By default, `figureFormattingMode` is set to `'default'`, which triggers the formatting variables to be set to their default values, which should be suitable for any monitor resolution. 

**Do not edit anything other than the meta option value and the formatting variable values at the top of `options.m`!  Editing or deleting anything else in the file will break matstanlib!**

## HiDPI formatting
If MATLAB generally looks tiny, and all of your figures look tiny and strange, you may be using a HiDPI and/or pixel-doubling monitor that is not being recognized by MATLAB.  If you are experiencing this, go to line 23, and try changing the value for `figureFormattingMode` from `'default'` to `'hiDPI'`, and a different set of formatting variable values will be used.  

This should make the figures look normal on your monitor, but if you find the new settings lacking, you should test out some custom settings.  

## Custom formatting
If you would like to define some custom figure formatting settings, go to line 23, and change the value for `figureFormattingMode` to `'custom'`.  Then, on lines 27-30, specify a different set of values for the formatting variables.  The values will be used for all **matstanlib** plotting functions. 

* `figScaling` proportionally resizes the entire figure.  The default value is 1.
* `fontSz` is the base font size used throughout the figure (where axis labels, etc., are proportionally resized as per usual, etc.).  The default value is 10. 
* `markSz` is the base marker size used (as in the `plot` command's `MarkerSize` option).  The default value is 8. 
* `linePt` is the base line width used.  The default value is 1. 
