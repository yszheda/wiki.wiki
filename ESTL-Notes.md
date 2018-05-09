## Item 7. When using containers of newed pointers, remember to delete the pointers before the container is destroyed. ##

## Item 8. Never create containers of auto_ptrs.


# Iterators

## Item 26. Prefer `iterator` to `const_iterator`, `reverse_iterator`, and `const_reverse_iterator`.

some container member functions that take `iterator`s as parameters insist on `iterator`s: `const_iterator`s won't do.

## Item 27. Use distance and advance to convert a container's `const_iterator`s to `iterator`s.


## Item 29. Consider `istreambuf_iterator`s for character-by-character input.

> The `operator<<` functions on which `istream_iterato`rs depend perform formatted input, and that means they must undertake a fair amount of work on your behalf each time you call one. They have to create and destroy sentry objects (special `iostream` objects that perform setup and cleanup activities for each call to `operator<<`), they have to check stream flags that might affect their behavior (e.g.. skipws), they have to perform comprehensive checking for read errors, and. if they encounter a problem, they have to check the stream's exception mask to determine whether an exception should be thrown. Those are all important activities if you're performing formatted input, but if all you want to do is grab the next character from the input stream, it's overkill.

```c++
ifstream inputFile("interestingData.txt");
inputFile.unset(ios::skipws); //disable the skipping of whitespace in inputFile
string fileData((istream_iterator<char>(inputFile)), istream_iterator<char>()};
```

```c++
ifstream inputFile("interestingData.txt");
string fileData((istreambuf_iterator<char>(inputFile)), istreambuf_iterator<char>());
```