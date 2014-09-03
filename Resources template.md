## Example

```ruby
# template.erb
Hello, <%= @message %>
```

```ruby
# recipe
template "/path/to/dest" do
  action :create
  source "template.erb"
  variables(message: "World")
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
- `variables` (Hash)
  - Pass variables to a template.
  - The variables can be fetched as instance variables in a template.