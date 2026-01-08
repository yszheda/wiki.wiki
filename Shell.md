# Nushell
* https://www.nushell.sh/

---

* [The case for Nushell](https://www.sophiajt.com/case-for-nushell/)

## Why Nushell matters
### Nushell is designed to be a language

```nu
match $list {
  [$one] => { print "one element list" }
  [$one, $two] => { print "two element list" }
  [$head, ..$tail] => { print $"the tail of the list is ($tail)" }
}
```

### Nushell is typechecked
### Nushell has IDE support
### Nushell has nice errors
### Nushell has a SQL-like style

<img width="1984" height="556" alt="image" src="https://github.com/user-attachments/assets/3a43dbfd-60de-4814-9754-16e8bdc677e8" />

### Nushell is, and has always been, crossplatform

---