Writing alternatives to C code in Rust is permitted.  However we don't want to have slower code being injected in as replacements to the faster code.  Because of this we'll be adding an environment flag on the monkey-patch & refinement definitions.  The methods will monkey-patch existing implementations only if the `WITH_REGRESSION` environment flag exists.

```ruby
# monkey patch example method definition
def slow_method
  # code
end if ENV['WITH_REGRESSION']
```