Please contribute input to this section that you learn on type safety.

# Rust

### strings
When passing a Ruby string to a Rust method via FFI it will be of the type `*const c_char`.  One slightly costly type check we need to do is to null check it `is_null()`.  If we can guarantee that the input would never be nil we could save on performance with `assert!(!input.is_null());`.  But with this being Ruby _and adding type checking in Ruby being far slower_ we shouldn't do this as it will panic out of the code when this happens.  For a more expedient result we simply return a value if it is null.

# Ruby

At the moment we're not raising type issues.

A current idea is to have the Pathname object handle type errors and have FasterPath methods all implemented on top of them.  A migration issue from `File` to `Pathname` is [open #69](https://github.com/danielpclark/faster_path/issues/69)

### Boolean methods

Except for the case of `FasterPath.blank?` the other boolean methods return `false` when given `nil`.  If you would like to `nil` check you could do `path && path.pathname_method?` or simply `path.nil?`

Implementing type errors from Rust in Ruby is being discussed in [#74](https://github.com/danielpclark/faster_path/issues/74)