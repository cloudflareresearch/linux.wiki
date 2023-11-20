
## Guidelines

[F.1]: https://www.kernel.org/doc/html/latest/process/coding-style.html
[F.2]: https://www.kernel.org/doc/html/latest/process/clang-format.html
[F.asytle]: https://astyle.sourceforge.net/
[F.clangf]: https://clang.llvm.org/docs/ClangFormat.html
[F.c99]: https://en.cppreference.com/w/c/types/integer

The following are (non-exhuastive) guidelines for code style taken from
the [Kernel coding style][F.1] and the [Clang kernel documentation][F.2].

- 8chars identation and 80 columns.
- Pointer is attached to name, so `int *x`.
- Use [C99][F.c99] fixed-size types.
- Avoid the use of typedef on structs and standard types.
- Comment Style
```c
/*
 * lorem ipsum dolor sit amet
 * lorem ipsum dolor sit amet
 * lorem ipsum dolor sit amet
 */
```

- Defines are ALLCAPS and consecutive defines are aligned:
```c
#define CONSTANT_LARGE_NAME_SIZE 2
#define CONSTANT_MEDIUM_SIZE     3
#define CONSTANT_SMALL           4
```

## Formatting

To format files. run

```sh
$ make -C zeta format FILES="/crypto/sha256_generic.c /crypto/sha512_generic.c"
```

Pass in `FILES` the files to be formatted. Note the leading `/` (slash), which
indicates the position of the files with respect to the kernel source code.

This will invoke [astyle][F.asytle] followed by [clang-format][F.clangf] commands.
AStyle is used to prepare the files for clang-format, as the latter does
not catch issues that astyle does.

## Linting

[L.cpplint]: https://github.com/cpplint/cpplint

Zeta contains a linter script to be used as a reference to spot coding errors.
The [cpplinter][L.cpplint] could be verbose as it targets C++, however it helps
to remove minor issues.

```sh
$ make -C zeta lint FILES="/crypto/sha256_generic.c /crypto/sha512_generic.c"
```

Pass in `FILES` the files to be linted. Note the leading `/` (slash), which
indicates the position of the files with respect to the kernel source code.

## License Identifiers

Include SPDX identifiers in code. See [full reference](https://docs.kernel.org/process/license-rules.html) for more details. For example, for code under dual license GPL *_OR_* MIT, it should be included the following lines:

For header (.h) files: `/* SPDX-License-Identifier: GPL-2.0 OR MIT */`

For source (.c) files: `// SPDX-License-Identifier: GPL-2.0 OR MIT`

For module files: `MODULE_LICENSE("Dual MIT/GPL");`

