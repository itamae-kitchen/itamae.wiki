## Resource Type

- [directory resource](https://github.com/itamae-kitchen/itamae/wiki/directory-resource)
- [execute resource](https://github.com/itamae-kitchen/itamae/wiki/execute-resource)
- [file resource](https://github.com/itamae-kitchen/itamae/wiki/file-resource)
- [gem_package resource](https://github.com/itamae-kitchen/itamae/wiki/gem_package-resource)
- [git resource](https://github.com/itamae-kitchen/itamae/wiki/git-resource)
- [group resource](https://github.com/itamae-kitchen/itamae/wiki/group-resource)
- [http_request resource](https://github.com/itamae-kitchen/itamae/wiki/http_request-resource)
- [link resource](https://github.com/itamae-kitchen/itamae/wiki/link-resource)
- [local_ruby_block resource](https://github.com/itamae-kitchen/itamae/wiki/local_ruby_block-resource)
- [package resource](https://github.com/itamae-kitchen/itamae/wiki/package-resource)
- [remote_directory resource](https://github.com/itamae-kitchen/itamae/wiki/remote_directory-resource)
- [remote_file resource](https://github.com/itamae-kitchen/itamae/wiki/remote_file-resource)
- [service resource](https://github.com/itamae-kitchen/itamae/wiki/service-resource)
- [template resource](https://github.com/itamae-kitchen/itamae/wiki/template-resource)
- [user resource](https://github.com/itamae-kitchen/itamae/wiki/user-resource)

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
- `notifies`
  - `notifies :action, resource_type[resource_name]", timing: :delayed` (`timing: :delayed` is a default value)
  - `notifies :action, resource_type[resource_name]", timing: :immediately`
- `subscribes`
  - `subscribes :action, resource_type[resource_name]", timing: :delayed` (`timing: :delayed` is a default value)
  - `subscribes :action, resource_type[resource_name]", timing: :immediately`
- `user`
  - String
  - If you specified this, commands related with the resource will be executed as the user.

***

_Do not edit this page because this is generated automatically with Itamae v1.9.0_
