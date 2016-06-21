## Welcome to the FasterPath gem wiki!

Getting started contributing with Rust.

After cloning the repo you have these options.

```sh
rake build_src
rake clean_src
rake bench
rake test
cargo build --release
cargo test
cargo bench
```

This projects tests and benchmarks are run with `rake`.  The Rust commands for benchmarks and testing are an area where you're free to experiment with implementations.

## Rust

There is some example helper code available to quickly get your code working and it looks like this:

```rust
#[no_mangle]
pub extern fn one_and_two() -> RubyArray {
  let mut words = vec![];
  words.push(RubyString::to_ruby(&"one".to_string()));
  words.push(RubyString::to_ruby(&"two".to_string()));
  RubyArray::from_vec(words)
}
```

But this is only here for demonstration and to help you get something working quickly.  This isn't efficient enough use of code for this project.  We want to avoid higher types when possible for better performance.  This is what the code will look more like once done.

```rust
use std::path::MAIN_SEPARATOR;
use libc::c_char;
use std::ffi::{CStr,CString};
use std::str;

//                            \/ input from Ruby String  \/ output to Ruby String
#[no_mangle]
pub extern fn your_method_name(string: *const c_char) -> *const c_char {

  //  Change the value from a raw type to work with
  let c_str = unsafe {
    if string.is_null() {
      return string
    }   
    CStr::from_ptr(string)
  };  

  let r_str = str::from_utf8(c_str.to_bytes()).unwrap();
  
  //
  //  Your method code here
  //

  //  Change the return value back to a raw type to give back to Ruby
  let output = CString::new(return_string_value).unwrap();
  output.into_raw()
}
```

Optimizations and better compatibility is a learning and experimenting process.  Some of the design principles we use here may change over time.

## Performance

Performance is what we're aiming to achieve here.  You can experiment in the Rust benchmarks folder called `/benches` .  

When using Vectors it is best to create one of a fixed size with `Vec::with_capacity(usize)` .  Otherwise a vector will create new memory places each time you add to it and that will be slower.

## Rust & FFI

For advanced techniques please see the [FFI spec](https://github.com/ffi/ffi/tree/master/spec/ffi) (source code test suite)

## Compatibility

For Windows compatibility all Rust methods _(that are to be used by Ruby)_ must have this `#[no_mangle]` the line before the method definition.