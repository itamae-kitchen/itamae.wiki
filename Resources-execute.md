This resource executes a command.

## Example

```ruby
execute "create a empty file" do
  command "touch /path/to/file"
  not_if "test -e /path/to/file"
end
```

## Attributes

- `command`
  - String
  - A command will be executed. (If this is not specified, the resource name will be used.)