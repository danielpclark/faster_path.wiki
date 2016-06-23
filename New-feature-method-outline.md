* Write Rust implementation of `Pathname` to `FasterPath`
* Write refinements and monkey-patches for `Pathname` and map implementation to `FasterPath`
* Write tests from [existing sources](https://github.com/ruby/ruby/blob/32674b167bddc0d737c38f84722986b0f228b44b/test/pathname/test_pathname.rb) proving `FasterPath` operates the same as `Pathname` 
* Write benchmarks in `test/benches` and compare the performance.  And make a copy of the tests for `test/pbench` in the `suite.rb` file (the outline is in the file).
* Run `rake pbench` on your pinch-bench benchmark from `test/pbench/suite.rb` and see if it's faster or slower.  If your new method is slower follow the [Regression Policy](https://github.com/danielpclark/faster_path/wiki/Policies-on-Reimplementing-C-Code)
* Also compare both the original to the new method in your tests to verify compatibility.  _(See chop_basename A,B,C tests)_