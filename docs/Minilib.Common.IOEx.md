# Minilib.Common.IOEx

Defined in minilib-common@0.17.0

Extensions for `Std::IO`.

## Values

### namespace Minilib.Common.IOEx

#### fflush

Type: `[m : Minilib.Monad.IO::MonadIOFail] Std::IO::IOHandle -> m ()`

Flushes a file stream.
For details, see Linux manual page for [fflush()](https://man7.org/linux/man-pages/man3/fflush.3.html).

NOTE: `Std::IO::flush` may be a better choice.

#### get_platform_type

Type: `[m : Minilib.Monad.IO::MonadIO] m Minilib.Common.IOEx::PlatformType`

(Experimental)
Gets the platform type.

#### getenv

Type: `[m : Minilib.Monad.IO::MonadIO] Std::String -> m Std::String`

Gets the value of an environment variable.
If the specified variable is not found, this function returns an empty string.

##### Parameters

- `name`: a variable name

#### set_unbuffered_mode

Type: `[m : Minilib.Monad.IO::MonadIO] Std::IO::IOHandle -> m ()`

Sets IOHandle to unbuffered mode.
For detials, see Linux manual page for [setbuf()](https://man7.org/linux/man-pages/man3/setbuf.3.html).

NOTE: When a fix program is invoked by `run_with_stream()`,
      then the stdout and stderr becomes not a TTY but a file stream.
      So the stdout becomes block-buffered. The stderr also seems to be block-buffered.

## Types and aliases

### namespace Minilib.Common.IOEx

#### PlatformType

Defined as: `type PlatformType = unbox union { ...variants... }`

##### variant `linux`

Type: `()`

##### variant `macos`

Type: `()`

##### variant `emscripten`

Type: `()`

## Traits and aliases

## Trait implementations

### impl `Minilib.Common.IOEx::PlatformType : Std::ToString`