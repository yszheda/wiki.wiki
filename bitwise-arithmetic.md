* [位运算有什么奇技淫巧？](https://www.zhihu.com/question/38206659)

```
int abs2(int a) {
  int i = a >> 31;
  return ((a^i) - i);
}
```



# Right shift negative number
* [Right shifting negative numbers in C](https://stackoverflow.com/questions/1857928/right-shifting-negative-numbers-in-c)
* [How to implement arithmetic right shift in C](https://stackoverflow.com/questions/53746160/how-to-implement-arithmetic-right-shift-in-c)
* [Why do k arithmetic right/left bit shifts divide by 2k /multiply by 2k in two's complement, rigorously?](https://math.stackexchange.com/questions/4877552/why-do-k-arithmetic-right-left-bit-shifts-divide-by-2k-multiply-by-2k-in-t)