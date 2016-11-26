# Types
## list, data.frame, vector
- `vector` is created using `c(1,2,3,...)`
- `list` is created using `list(a='', b=c(1,2,3), ...)`
- `data.frame` is a list conforming to some restrictions, e.g. the components must be vectors, factors, matrices, lists, or other data.frames

## factor
- A `factor` is a vector object used to specify the discrete classifications of components of another vector object with the same length.

## what is the _class_ concept
- Every object has `class` attribute
- Use `plot()` or `summary()` methods to display the object, according to which class it is

# Utils
## string operations
- 'gsub(pattern, replacement, x, ignore.case = FALSE, perl = FALSE, fixed = FALSE, useBytes = FALSE)' this function replaces the pattern with replacement in string x