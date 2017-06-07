## [Tiger讲面试题](https://www.bittiger.io/videos/XbaNSxpi3bm3C7m24/TTbQCvqEyQsMJ9wjb)
### Logic expression flip
- Question: Given a tree representation of logic expression. Find the smallest number of flips, needed to flip the value of the expression?
- Answer: Use recursion + DP
  - Set g(t, b) is the number of flips, need to make `t` value as `b`
  - Set f(t) as the number of flips, need to flip `t` value
  - `f(t) = max(g(t, true), g(t, false))`
  - g(t,b) = depends on the type of t, i.e., either `OR` or `AND`, conquer with g(tl, b), g(tr, b).
  - `O(n)` space and `O(n)` time

### String scraping
- Question: given a list of sensitive words, and an original string, scrape the sensitive words in the string
- Answer: User Trie graph
  - Firstly, construct a trie.
  - Then, build a trie graph.
  - `O(len(S) + time to construct trie graph`

### Smallest square
- Question: given a list of points in a 2D plane. Find the smallest square formulated by the points. The edges are parallel to the axes.
- Answer: use diagonal coordinates to determine a rectangle. Use hashmap to decide whether a rectangle can be formed with two points.
  - `O(n^2)`

