## DLL loading

Dependent DLLs can be loaded by using the `add_dll_directory` function, like [in the pg gem](https://github.com/ged/ruby-pg/compare/bc5c6d9adf25305dda8b1acf3c1b8e12dbee8f7c...f27b6b3396eaae32e4982e1e5f153af4449aa1c5) .
It is not sufficient to add the DLL directory to the PATH environment variable.
RubyInstaller2 ignores the PATH variable for DLL searches.
