# RubyInstaller2 for Windows porting guide for gem developers

* [DLL loading](#user-content-dll-loading)
* [Debug DLL loading](#user-content-debug-dll-loading)
* [MSYS2 library dependency](#user-content-msys2-library-dependency)
* [Path separator](#user-content-path-separator)
* [Shell escaping](#user-content-shell-escaping)
* [How to use Ruby (-head) on Appveyor for CI?](#user-content-appveyor)
* [How to use Ruby (-head) on Github Actions?](#user-content-github-actions)

## <a name="dll-loading"/> DLL loading

RubyInstaller2 (aka RubyInstaller-2.4 and newer) distinguishs between search paths for executables and for libraries (DLLs).
While the `PATH` environment variable defines the paths to be searched for executables, it is ignored for all DLL searches within the Ruby process.
Dependent DLLs can instead be loaded by setting the Windows DLL search path using the environment variable `RUBY_DLL_PATH` or by the function `RubyInstaller::Runtime.add_dll_directory`.

#### Environment variable `RUBY_DLL_PATH`
This environment variable can be used to add DLL paths for Ruby sub-processes.
It can contain multiple semicolon separated unquoted absolute paths.
The variable is interpreted at the ruby startup - later changes doesn't affect the running process.
Please use the Ruby function `add_dll_directory` to do runtime changes to DLL search paths.

#### Ruby function [`add_dll_directory`](http://www.rubydoc.info/github/larskanis/rubyinstaller2/RubyInstaller/Build#add_dll_directory-class_method)
This function immediately activates additional DLL paths.
It can be used with a block, so that the path is deactivated after the block operation, like [in the pg gem](https://github.com/ged/ruby-pg/compare/bc5c6d9adf25305dda8b1acf3c1b8e12dbee8f7c...f27b6b3396eaae32e4982e1e5f153af4449aa1c5) .
Note, that sub-processes are not affected by this setting.
They use the [standard Windows DLL search order](https://msdn.microsoft.com/en-us/library/windows/desktop/ms682586(v=vs.85).aspx) or whatever the executable requests to use.

## <a name="debug-dll-loading"/> Debug DLL loading

Windows DLL loading is [very complicated](https://docs.microsoft.com/en-us/windows/desktop/dlls/dynamic-link-library-search-order) and depends on so many settings, that it's often not obviously, why it fails and what exactly fails.
Windows is also often not very verbose about failures in DLL loading.

Fortunately it's possible to enable additional debugging information which helps to track down such issues.
This [registry setting file](https://gist.githubusercontent.com/larskanis/7b923e3c4abed5cd39b23597afb220d2/raw/debug-loader.reg) enables DLL loader debug flags.
Now `ruby.exe` can be started per `gdb`, which (after typing `r` and Enter) prints useful debug information to the console window like so:
```
  regedit debug-loader.reg
  pacman -S mingw-w64-x86_64-gdb
  gdb --args ruby -S rails s
```


## <a name="msys2-library-dependency"/> MSYS2 library dependency

RubyInstaller2 allows to define dependent MSYS2 packages in the gemspec which are required for installation of the gem.
The gem can then link to libraries of this package or make use of commands provided by the package.
Both MINGW and MSYS2 packages can be specified, although only MINGW packages are usable as library to link to.

MSYS2 packages can be specified per `gemspec.metadata['msys2_dependencies']`.
MINGW packages can be specified per `gemspec.metadata['msys2_mingw_dependencies']`. The MINGW architecture is set at install time according to the architecture of the running ruby process.
Therefore only the architecture independent part of the package name is expected - the prefix `mingw-w64-i686-` and `mingw-w64-x86_64-` must be omitted.

Examples:
```
gemspec.metadata['msys2_mingw_dependencies'] = 'libusb sqlite'
```

Optionally the name can be followed by a version restriction as described in [the pacman man page](https://www.archlinux.org/pacman/pacman.8.html):
```
gemspec.metadata['msys2_mingw_dependencies'] = 'libusb>=1.0.21'
```
However keep in mind that MSYS2 usually provides only one version at the same time for each package.

MSYS2 package dependencies are installed per `pacman` command, when a gem is about to be installed. The `extconf.rb` within a gem can access the newly installed MSYS2-MINGW libraries.
If the package installation fails, the output of `pacman` is printed to the console, but the gem installation continues nevertheless.
Insofar setting a MSYS2 dependency can make the installation easier, but will not brake the gem installation in case of somehow changed MSYS2 packages.

Installation of MSYS2/MINGW packages can be disabled per `gem install gemname.gem --ignore-dependencies` .

Examples for dependency definition: [sqlite3](https://github.com/sparklemotion/sqlite3-ruby/pull/214/commits/ea4077023ff68987cc33dd1f449e35746edf1a3a), [glut](https://github.com/larskanis/glut/commit/32c7591458fda44b8a4141f77867ced9de8e8920), [fxruby](https://github.com/larskanis/fxruby/commit/233f61f51fdc9b60b08d9636017450c209b1c195), [openssl](https://github.com/ruby/openssl/commit/061549b23758ebcce71c503cd6b75899b1196cae), [mysql2](https://github.com/brianmario/mysql2/commit/a2fadb667cc0a05660c18a7a3e10baa675205af9)

## <a name="path-separator"/> Path separator

Simple rule: Use backslashs for escaping and forward slashs as filesystem path separator.

Although the "official" path separator on Windows is the backslash, almost all Windows APIs calls accept forward slashs as well, regardless of the Windows version.
Since Ruby on Windows returns forward slashs for `Dir.glob` and others, it is best to completely avoid backslashs in paths written in ruby code.
This makes the code portable and more readable.

Note: In contrast - registry access (per stdlib `win32/registry`) requires the use of backslashs and doesn't work with forward slashs.

## <a name="shell-escaping"/> Shell escaping

Shell escaping is a very difficult thing on Windows, since there are so many different shells (cmd, powershell, bash, msvcrt) with very different and partly [obscure escaping rules](https://blogs.msdn.microsoft.com/twistylittlepassagesallalike/2011/04/23/everyone-quotes-command-line-arguments-the-wrong-way/).
The Ruby stdlib `shellwords` supports bash escaping only (although there is an [implementation on github](https://github.com/larskanis/shellwords) for Windows shells).
So using shellwords often makes things even worse.

It is therefore best to avoid shell escaping at all by using Array argument methods where possible:
```ruby
system('program', 'with arguments')                     # instead of system("program 'with arguments'")
out = IO.popen(['program', 'with arguments'], &:read)   # instead of out = `program 'with arguments'`
sh "ruby", "program.rb", somearg                        # in a Rakefile
```

## <a name="appveyor"/> How to use Ruby (-head) on Appveyor for CI

Appveyor is a popular cloud based CI provider for the Windows OS.
They provide pre-installed RubyInstaller versions from 1.9 to 3.0 as both 32-bit and 64-bit flavours installed into [these directories](https://www.appveyor.com/docs/build-environment/#ruby).
They can be selected through the test matrix by setting the PATH environment variable like in [this example](https://github.com/larskanis/libusb/blob/master/.appveyor.yml).

In addition it's possible to run tests on the [latest ruby-head version](https://github.com/oneclick/rubyinstaller2/releases/tag/rubyinstaller-head).
It is not pre-installed by Appveyor, but can be downloaded and installed easily.
See the above example or [this commit](https://github.com/sparklemotion/nokogiri/commit/cc80904c9770e83df97548e02f5c829fe24a25bc) for one way to do this.

## <a name="github-actions"/> How to use Ruby (-head) on Github Actions?

All released RubyInstaller versions are provided by the official [setup-ruby action](https://github.com/ruby/setup-ruby) of the ruby community.
In addition it's possible to run tests on the [latest ruby-head version](https://github.com/oneclick/rubyinstaller2/releases/tag/rubyinstaller-head) by setting `ruby-version: ruby-head`.
See for instance [this commit](https://github.com/ffi/ffi/commit/6cc11cf137e6dcce00b5740e465f6ff3ccb69662) how to enable Windows tests in Github Actions.
