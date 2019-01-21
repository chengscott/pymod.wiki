# `pkg.json`

Define all available packages.

ex:
```json
{
  "intel-compiler": {
    "__keywords": "intel",
    "__prefix": "/opt/intel/2018",
    "__cmd": "source {PREFIX}/bin/compilervars.sh intel64"
  },
  "cuda-9.2": {
    "__keywords": ["cuda", "cuda9"],
    "__prefix": "{HOME}/.local/cuda/9.2",
    "__meta": "standard-64",
    "CUDA_HOME": "{PREFIX}"
  }
}
```

- `intel-compiler` is the _unique_ name of a package.
- keys start with `__` are reserved; while others (usually capitalized) are directly used for environment variables.
  - `__keywords` (list of string): provide short alias(es) of a package.
  - `__prefix` (string): use for `{PREFIX}` string interpolation.
  - `__cmd` (string): direct command execution.
  - `__meta` (string): apply a meta template from `meta.json`.
- the value of an environment variable could be a string or a list of string
- string interpolation
  - `{HOME}`: defined by the environment variable `$HOME`.
  - `{PREFIX}`: defined by `__prefix` value.

# `meta.json`

Define meta package templates.

ex:
```json

{
  "intel": {
    "__cmd": "source {PREFIX}/bin/compilervars.sh intel64"
  },
  "gcc": {
    "LD_LIBRARY_PATH": ["{PREFIX}/lib", "{PREFIX}/lib64", "{PREFIX}/libexec"],
    "PATH": "{PREFIX}/bin"
  }
}
```

- `intel` is the unique name of a meta package.
- keys start with `__` are reserved; while others (usually capitalized) are directly used for environment variables.
  - `__keywords` (list of string): provide short alias(es) of a meta package.
  - `__cmd` (string): direct command execution.
- the value of an environment variable could be a string or a list of string
- strings can be prepared for further string interpolations.
