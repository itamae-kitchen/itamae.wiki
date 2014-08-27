## Example

```ruby
# template.erb
Hello, <%= @message %>
```

```ruby
# recipe
template "/path/to/dest" do
  @message = "World"

  action :create
  source "template.erb"
end
```

`/path/to/dest` will be:

```
Hello, World
```

## Actions

- `create` (default)

## Attributes

- `path`
  - Destination file path (If this is not specified, the resource name will be used.)
- `source` (required)
  - Template ERB file.
  - It can be relative path from the directory that the recipe exists.