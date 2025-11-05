# Immutable and Mutable strings

---

* [[Ruby] Frozen String Literals: Past, Present, Future?](https://byroot.github.io/ruby/performance/2025/10/28/string-literals.html)

immutable strings:
* Pros:
  * easily share.
  * allow for [interning](https://en.wikipedia.org/wiki/String_interning).
  * not having to worry about mutation in multi-threaded code, as well as dictionary keys.
* Cons:
  * need [mutual exclusion](https://en.wikipedia.org/wiki/Mutual_exclusion) when modifying the intern pool in multi-threaded code.
  * waste resources if not reclaiming unused interned strings.

mutable strings:
* Pros:
  * for some algorithms, being able to modify the string in place saves a lot of memory allocations and copying.

---