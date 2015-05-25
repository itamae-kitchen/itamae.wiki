## Resource Type

- [directory resource](https://github.com/ryotarai/itamae/wiki/directory-resource)
- [execute resource](https://github.com/ryotarai/itamae/wiki/execute-resource)
- [file resource](https://github.com/ryotarai/itamae/wiki/file-resource)
- [gem_package resource](https://github.com/ryotarai/itamae/wiki/gem_package-resource)
- [git resource](https://github.com/ryotarai/itamae/wiki/git-resource)
- [group resource](https://github.com/ryotarai/itamae/wiki/group-resource)
- [link resource](https://github.com/ryotarai/itamae/wiki/link-resource)
- [local_ruby_block resource](https://github.com/ryotarai/itamae/wiki/local_ruby_block-resource)
- [package resource](https://github.com/ryotarai/itamae/wiki/package-resource)
- [remote_directory resource](https://github.com/ryotarai/itamae/wiki/remote_directory-resource)
- [remote_file resource](https://github.com/ryotarai/itamae/wiki/remote_file-resource)
- [service resource](https://github.com/ryotarai/itamae/wiki/service-resource)
- [template resource](https://github.com/ryotarai/itamae/wiki/template-resource)
- [user resource](https://github.com/ryotarai/itamae/wiki/user-resource)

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

***

_Do not edit this page because this is generated automatically with Itamae v1.2.19_
