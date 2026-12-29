## 0.17.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.2.
- Depends on time@3.0.0.
- time_ex_test.fix: Workaround for Emscripten environment.
### Added
- Added WebAssembly support. (`--target wasm32-unknown-emscripten`)
- Minilib.Common.IOEx: Added `get_platform_type`. (Experimental)

## 0.16.2
### Added
- fixproj.toml: Added cleanup_commands.
- Added some (doc)tests.
### Changed
- Incorporated `TEST[...]` syntax for some tests.

## 0.16.1
### Added
- Minilib.Common.TimeEx: Added `seconds_to_readable_string`, `consumed_realtime_while_lazy`,
  `consumed_realtime_while_iofail`, `trace_realtime_while_lazy`, `trace_realtime_while_io`,
  `trace_realtime_while_iofail`.

## 0.16.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0.
- Added some doctests.

## 0.15.2
### Changed
- Minilib.Testing.UnitTest: Changed `println` to `eprintln` to avoid misarrangement of the test output.
- Upgraded to time@2.0.1.

## 0.15.1
### Changed
- Merged PR#4 (thanks to tttmmmyyyy san).
  - Added `-s` option to the `make` command that builds `lib.o`.

## 0.15.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0.
- Updated ioref_test.fix to reflect the specification changes in Fix v1.6.0.
  - A constant array in a function is now not necessarily unique.
- Minilib.Text.StringEx: Changed `StringEx::to_array` so that it won't use a private API (_unsafe_from_c_str).

## 0.14.2
### Changed
- Updated documentation of `StringEx::Format`.

## 0.14.1
### Changed
- Updated string_ex_test.fix to reflect the specification changes in Fix v1.5.0.
  - The result of `2.1_F32.to_string` is now "2.1" instead of "2.100000".  See https://github.com/tttmmmyyyy/fixlang/pull/670

## 0.14.0
### Changed
- Merged PR#3 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
  - Upgraded to time@2.0.0.

## 0.13.3
### Changed
- Upgraded to time@1.1.0.
- Minilib.Common.TimeEx, Minilib.Testing.UnitTest: Changed `Time::to_F64` to `ToF64::f64`.
- Run `fix edit explicit-import`.
- Delete trailing spaces.

## 0.13.2
### Changed
- Added a `DEPRECATED` pragma to `StringEx::_unsafe_to_string`.
- Modified some code to remove the deprecation warnings.

## 0.13.1
### ** BREAKING CHANGES **
- Minilib.Common.IteratorEx: `TransposeIterator` now use `DynIterator` as `Item`.
- Minilib.Trait.Traversable: `impl ArrayIterator: Traversable` is now obsolete.

## 0.13.0
### ** BREAKING CHANGES **
- The following functions now return an Iterator of opaque types.
  - `IteratorEx::repeat`
  - `IteratorEx::scan`
  - `IteratorEx::scan_ex`
  - `IteratorEx::tails`
  - `IteratorEx::transpose`
  - `StringEx::to_iter`
  - `StringEx::split_by`
- These deprecated functions are now removed.
  - `StringEx::byte_to_string`
  - `StringEx::split_ex`
  - `StringEx::substring`
  - `StringEx::subarray`
- These obsolete functions are now removed from the source code.
  - `IteratorEx::get_last`
  - `StringEx::starts_with`
  - `StringEx::ends_with`
  - `StringEx::formatv`

## 0.12.4
### Removed
- Minilib.Common.IteratorEx: `get_last` is now obsolete: Please use `Std::Iterator::get_last` instead.

## 0.12.3
### Added
- Minilib.Text.StringEx: Added `from_iter`, `to_iter`.

## 0.12.2
### Added
- Minilib.Text.StringEx: Added `from_array`, `to_array`, `left`, `right`.
### Changed
- Minilib.Text.StringEx: `_unsafe_to_string` is now deprecated.

## 0.12.1
### Added
- Minilib.Common.IOEx: Added `getenv`.

## 0.12.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0.
- Minilib.Common.Common: Updated document comments.
### Added
- Minilib.Common.Common: Added `ifelse`, `mod_if`, `mod_unless`.

## 0.11.4
### Changed
- fixproj.toml: Changed versions of dependencies to be fixed

## 0.11.2
### Added
- Minilib.Testing.UnitTest: Added `assert_false`.
### Changed
- Minilib.Testing.UnitTest: Renamed `_TEST_VERBOSE` to `is_test_verbose` and changed to an `IO` monad.

## 0.11.1
### Added
- Minilib.Text.StringEx: Added `fill`, `get_prefix`, `get_suffix`, `pad_left`, `pad_right`.

## 0.11.0
### Added
- Minilib.Common.IORef: Added `from_ptr`, `borrow_ptr_io`, `ref`, `unref`, `act`.
- Minilib.Common.IteratorEx: Added `get_last`.
### Changed
- Minilib.Common.IORef: Major implementation changes.

## 0.10.1
### Added
- Minilib.Monad.Error: Added `finally`.

## 0.10.0
### Added
- Moved Minilib.Monad.Error, Minilib.Monad.IO from minilib-monad.
- Minilib.Monad.IO: Added `mprintln`, `emprintln`.
### Changed
- Some functions that return IO/IOFail monads now use MonadIO/MonadIOFail/MonadError.

## 0.9.1
### Added
- Minilib.Common.IteratorEx: Added `drop_while`, `scan`, `scan_ex`, `tails`, `transpose`.

## 0.9.0
## Changed
- Minilib.Text.StringEx: `starts_with` and `ends_with` are now obsolete. Use `Std::String::starts_with`, `Std::String::ends_with`.

## 0.8.0
### Added
- Added Minilib.Common.IORef. `IORef` is a mutable reference whose value can be changed using the IO monad.
- Added Minilib.Common.IteratorEx. It is an extension module for `Std::Iterator`.
- Minilib.Common.TimeEx: Added `sleep`.
### Changed
- Minilib.Text.StringEx: `format` is now a method of the new `Format` trait. `formatv` is now obsolete and has been removed.
- Minilib.Common.TimeEx: `measure_time`, `measure_time_io`: The order of the return value is now swapped.

## 0.7.1
### Added
- Minilib.Trait.Traversable: `Identity` and `Const` are now `Traversable`.

## 0.7.0
### Changed
- Minilib.Trait.Traversable: Now `foreach_m` is not a method of `Traversable` but of `Iterator`.
