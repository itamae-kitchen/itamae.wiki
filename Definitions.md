Itamae has Chef-like definitions feature.

You can define a resource with multiple resources:

```ruby
define :install_and_enable_package, version: nil do
  package params[:name] do
    version params[:version] if params[:version]
    action :install
  end

  service params[:name] do
    action :enable
  end
end
```

Then, you can use it:

```ruby
install_and_enable_package 'nginx' do
  version '1.6.1'
end
```

Note that the definition should be before using it.