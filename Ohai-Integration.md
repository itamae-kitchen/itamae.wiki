You can load node attributes from Ohai.
To load attributes from Ohai, pass `--ohai` to command.

```
$ itamae --ohai local recipe.rb
```

Note that if ohai is not found on the target host, Itamae will install ohai to the host.