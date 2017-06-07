# Containers

## vector
- `reference back()` or `const_reference back()` (when vector is const qualified.)
  - `auto& r=v.back()`. If r is changed,  v is also changed.
- `void push_back(int n)` and `void pop_back()`.
- `const vector<int> v`. `v` can't be changed and its elements can't be changed as either.
- `iterator insert(const_iterator pos, const value_type& val)` insert to end is (amortised complexity) `O(1)`. insert to other position is `O(N)`, due to moving the elements.

## priority_queue
- Defined in header <queue>. Constant time get smallest/largest. Log(n) insertion/extraction.
- `void push(int n)` and `void pop()` and `const_reference top()`

## `explicit`
- A good explanation in [stackoverflow](http://stackoverflow.com/questions/121162/what-does-the-explicit-keyword-in-c-mean)
- It is to prevent implicit conversion at compile time.

# Misc
# `include<cctype>`
- `int toupper(int)`

# `include<algorithm>`
- `int count(begin(v),end(v), 123)` returns the number of 123s. If v is a set, it will return 1. The signature is `template <class InputIterator, class T> typename iterator_traits<InputIterator>::difference_type count(InputIterator i1, InputIterator i2, const T& val)`. *What does `typename ...` mean?*

# bit operators
- `<<` shift left, and pad with 0
- `>>` shift right, and pad 0 if it is unsigned type, and extend the first bit to preserve the sign if signed. 

# `include<math.h>`
- `double sqrt(T x)`.