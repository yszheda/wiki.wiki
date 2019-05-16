# substring
```
sed 's/[^"]*"\([^"]*\).*/\1/'
```

* [How to use sed to extract substring](https://stackoverflow.com/questions/16675179/how-to-use-sed-to-extract-substring)

# remove
* [Delete lines in a text file that contain a specific string](https://stackoverflow.com/questions/5410757/delete-lines-in-a-text-file-that-contain-a-specific-string)

```
# remove std::cout log
find -type f -exec sed -i '/cout/d' {} \;
```

# delimiter `#`
* [Vim tip: Stop escaping slashes](https://monoinfinito.wordpress.com/2015/05/07/vim-tip-stop-escaping-slashes/)