## Resource Type

- [execute Resource](https://github.com/ryotarai/itamae/wiki/Resources-execute)

## General Attributes

All resources have general attributes.

- `action`
  - Symbol or Array
  - If you would like to execute multiple actions, the action can be an array of symbols.
- `only_if`
  - String
  - If `only_if` command exits with non-zero status, the resource will not be executed.
- `not_if`
  - String
  - If `not_if` command exits with zero status, the resource will not be executed.
- `user`
  - String
  - If you specified this, commands related with the resource will be executed as the user.