# `pkg.ini`

Define all available packages.

ex:
```ini
[gcc]
    [gcc-8.2.0]
    alias: gcc8
    prefix: /opt/gcc/8.2.0

    [gcc-7.3.0]
    alias: gcc7, gcc
    prefix: /opt/gcc/7.3.0

[cuda]
    [cuda-10.0]
    alias: cuda10, cuda
    prefix: /usr/local/cuda-10.0
```

- `gcc-8.2.0` is the _unique_ name of a package.
- keys start with `__` are reserved; while others (usually capitalized) are directly used for environment variables.
  - `__keywords` (list of string): provide short alias(es) of a package.
  - `__prefix` (string): use for `{PREFIX}` string interpolation.
  - `__cmd` (string): direct command execution.
  - `__meta` (string): apply a meta template from `meta.json`.
- the value of an environment variable could be a string or a list of string
- string interpolation
  - `{HOME}`: defined by the environment variable `$HOME`.
  - `{PREFIX}`: defined by `__prefix` value.

# `meta.ini`

Define meta package templates.

ex:
```ini
[gcc]
    LD_LIBRARY_PATH={PREFIX}/lib, {PREFIX}/lib64, {PREFIX}/libexec
    PATH={PREFIX}/bin

[intel]
    cmd: source {PREFIX}/bin/compilervars.sh intel64

[standard]
    alias: nccl, openmpi
    PATH={PREFIX}/bin
    LD_LIBRARY_PATH={PREFIX}/lib
    CPATH={PREFIX}/include
    LIBRARY_PATH={PREFIX}/lib
```

- `intel` is the unique name of a meta package.
- keys start with `__` are reserved; while others (usually capitalized) are directly used for environment variables.
  - `__keywords` (list of string): provide short alias(es) of a meta package.
  - `__cmd` (string): direct command execution.
- the value of an environment variable could be a string or a list of string
- strings can be prepared for further string interpolations.
