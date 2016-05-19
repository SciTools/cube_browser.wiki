## Open Design Questions

1. How do I relate the cube to the plot-type?
1. How do I relate the plot-type to the axes and the figure?
1. For a cube, how do I specify the dimensions to slider over?
   * we must support invariant plots
1. How do we handle anonymous dimensions?
1. How do we support the various argument signatures to a 1d plot?
   * specifically, `iris.plot.plot`, and `iris.plot.scatter`
1. Is the plot-type given the specific data to plot OR is it told how to slice its whole cube in order to generate a plot?
1. How do we lock a coordinate to a fixed value for a specific plot, where we don't want that dimension to slide?
1. How do we add coastlines?
   * How we allow general usage of cartopy features?
1. How do I change/decorate/style the figure and/or plot at each slider refresh? e.g. 
   * I want the plot title to update on sliding.
   * I want to add a legend to a plot
1. How do we support custom user plot-types?
1. How do we deal with colorbars that cover the whole data range?
1. How do we support plotting of wind barbs and quiver plots i.e. where two cubes will be required?
1. What level of caching is required? We want to avoid loading the same data more than once.
1. How do we perform efficient redraws?
1. How do we control the figure as a widget?
   * See [mpl PR #5754](https://github.com/matplotlib/matplotlib/pull/5754)
1. How do we allow/expose mpl event handling and picking?
1. How do we allow customisation of a slider? e.g.
   * For a `time` slider the user wants a different date format