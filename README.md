> [!WARNING]
> **Deprecated:** This repository is archived and no longer maintained.
> Please see **[geisha-lang/geisha.gsa](https://github.com/geisha-lang/geisha.gsa)** for the current Geisha programming language and self-hosted compiler.

# Geisha

<del> Just a toy </del> A strict language with ML-like HM type system.

## Hello World

```
def helloWorld = () -> {
  let hello = "hello world!"
    in printLn(hello)
}

def main = () -> helloWorld()
```

## References

- [Write You a Haskell](http://dev.stephendiehl.com/fun/)

- [Implementing a JIT Compiled Language with Haskell and LLVM](http://www.stephendiehl.com/llvm/)

- [Essentials of Compilation](https://github.com/jsiek/Essentials-of-Compilation)

## Schedule

- <del>Parser</del>

- <del>Type inference</del>

- LLVM IR generation

## LICENSE

WTFPL
