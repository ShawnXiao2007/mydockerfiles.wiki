# Containers

## vector
- `reference back()` or `const_reference back()` (when vector is const qualified.)
  - `auto& r=v.back()`. If r is changed,  v is also changed.
- `void push_back(int n)` and `void pop_back()`.
- `const vector<int> v`. `v` can't be changed and its elements can't be changed as either.