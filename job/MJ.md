# MJ

## Amazon
* [亚麻社招新oa](http://www.1point3acres.com/bbs/forum.php?mod=viewthread&tid=280797&ctid=481)
  * Given an integer, determine whether it's binary form is palindrome 
    * `INT_MIN` is `1000...000`, `-1` is`111...1111`
    * Cast a negative integer to `unsigned` will keep the same binary shape. This is useful when want to do bit shifting for negative numbers (shifting a negative signed integer is undefined). Refer to this: ["if E1 has a signed type and non-negative value, and `E1 × 2^E2` is representable in the result type, then that is the resulting value; otherwise, the behavior is undefined."](https://stackoverflow.com/questions/8415895/is-left-and-right-shifting-negative-integers-defined-behavior)
    * `delete[]` is an operator that deletes a pointer created with `new char[4]`
  * Find largest connected group
    * Union find?
  * Get preferred dish list for each employee. 
* [OA judge question pool -- seven questions](http://www.1point3acres.com/bbs/forum.php?mod=viewthread&tid=272309&ctid=481)

## Apple
* [Apple onsite](http://www.1point3acres.com/bbs/thread-281971-1-1.html)
  * query(i,j) returns the production inclusive between [ i, j ]. What if there is zero inbetween?
  * two questions
    * "design data structure 来支持以下操作：update(i, j, d) : 对所有在[i,j]之间的数字进行 ak += d，包括ai, aj. get(i) : 返回数字i的值。0<=i<=j。j可以很大，所以你的数据结构要支持resize或者用其他办法来有效处理这个情况。这个题有点难，感觉是LC hard level。以前没见过，各种猜想，在面试官的hint下有了基本思路。幸好没有写代码，要不时间根本不够."
    * "给定一个链表，每个节点可以是一个数或者head of another linkedlist。要求把这个链表摊平了。"
  * LC original
    * 238 product of array except self
    * 279 perfect squres
      * Lagrange's four square thereom
      * BFS?