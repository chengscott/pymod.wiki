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
  - `__keywords`: provide short alias(es) of a package, could be a string or a list of string.
  - `__prefix` (string): use for `{PREFIX}` string interpolation.
  - `__cmd` (string): direct command execution.
  - `__meta` (string): apply a meta template from `meta.json`.
- string interpolation
  - `{HOME}`: defined by the environment variable `$HOME`.
  - `{PREFIX}`: defined by `__prefix` value.

Notes:
- Duplicated names in different config files will lead to an undefined behavior.

# `meta.json`

