
# Trouble-shooting
## `boost::math::erfc_inv<long double>(long double, long double)`: Overflow Error
* [valgrind fails with boost::math::erfc_inv<long double>(long double, long double): Overflow Error](https://jira.mongodb.org/browse/SERVER-25771)
* [Valgrind leading to numeric issues with long doubles](https://stackoverflow.com/questions/44102050/valgrind-leading-to-numeric-issues-with-long-doubles)
* [erf_inv_initializer crashes under valgrind](https://svn.boost.org/trac10/ticket/10005)
* [Valgrind导致长双打的数字问题](https://xbuba.com/questions/44102050)
* https://github.com/ompl/ompl/commit/f3ea81992cc8804419047963653ce852e2e77b6d

## 'still reachable' for STL
* https://www.valgrind.org/docs/manual/faq.html#faq.reports
* https://gcc.gnu.org/onlinedocs/libstdc++/faq.html#faq.memory_leaks
* [Valgrind memory leak with std::string in std::map](https://stackoverflow.com/questions/24457098/valgrind-memory-leak-with-stdstring-in-stdmap)

Use `GLIBCXX_FORCE_NEW`