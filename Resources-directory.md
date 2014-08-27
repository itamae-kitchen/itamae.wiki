This creates a directory.

## Example

```ruby
directory "/path/to/directory" do
  action :create
end
```

## Actions

- `create` (default)

## Attributes

- `path`
  - Directory's path (If this is not specified, the resource name will be used.)