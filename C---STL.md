# `ostream_iterator`
```cpp
// ostream_iterator example
#include <iostream>     // std::cout
#include <iterator>     // std::ostream_iterator
#include <vector>       // std::vector
#include <algorithm>    // std::copy

int main () {
  std::vector<int> myvector;
  for (int i=1; i<10; ++i) myvector.push_back(i*10);

  std::ostream_iterator<int> out_it (std::cout,", ");
  std::copy ( myvector.begin(), myvector.end(), out_it );
  return 0;
}
```

* http://www.cplusplus.com/reference/iterator/ostream_iterator/

# `std::array`
## Pass reference to `std::array`
* https://stackoverflow.com/questions/17156282/passing-a-stdarray-of-unknown-size-to-a-function

# `std::iota`
* http://en.cppreference.com/w/cpp/algorithm/iota
* https://stackoverflow.com/questions/39923968/in-c-how-to-initialize-a-vector-with-values-1-2-n-without-a-loop?noredirect=1&lq=1

# `std::next_permutation`
* http://www.cplusplus.com/reference/algorithm/next_permutation/