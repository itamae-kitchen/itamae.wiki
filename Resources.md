## Resource Type

- [directory Resource](https://github.com/ryotarai/itamae/wiki/Resources-directory)
- [execute Resource](https://github.com/ryotarai/itamae/wiki/Resources-execute)
- [file Resource](https://github.com/ryotarai/itamae/wiki/Resources-file)
- [git Resource](https://github.com/ryotarai/itamae/wiki/Resources-git)
- [local_ruby_block Resource](https://github.com/ryotarai/itamae/wiki/Resources-local_ruby_block)
- [mail_alias Resource](https://github.com/ryotarai/itamae/wiki/Resources-mail_alias)
- [package Resource](https://github.com/ryotarai/itamae/wiki/Resources-package)
- [remote_file Resource](https://github.com/ryotarai/itamae/wiki/Resources-remote_file)
- [service Resource](https://github.com/ryotarai/itamae/wiki/Resources-service)
- [template Resource](https://github.com/ryotarai/itamae/wiki/Resources-template)
- [user Resource](https://github.com/ryotarai/itamae/wiki/Resources-user)

## Common Attributes

All resource types have the following common attributes.

- `action`
  - Symbol or Array
  - If you would like to execute multiple actions, the action can be an Array of Symbols.
- `only_if`
  - String
  - If `only_if` command exits with non-zero status, the resource will not be executed.
- `not_if`
  - String
  - If `not_if` command exits with zero status, the resource will not be executed.
- `user`
  - String
  - If you specified this, commands related with the resource will be executed as the user.