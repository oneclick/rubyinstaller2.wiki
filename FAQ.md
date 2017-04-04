## FAQs

* [Are there recommendations for working with rails?](#user-content-rails)
* [How do I perform a silent install with the RubyInstaller?](#user-content-silent_install)
* [What is recommended way to update a Ruby installation?](#user-content-update-install)

***
#### <a name="rails">Q:</a> Are there recommendations for working with rails?

*A:* Until more binary gems are updated to ruby-2.4, it is often best to use `gem install <mygem> --platform ruby` to force installation of the source gem. Otherwise the gem installation often works, but fails later on with a `LoadError: cannot load such file -- 2.4/<mygem>` at runtime. For bundler-1.14+ use:
```sh
bundler config force_ruby_platform true
```

For nokogiri and sqlite use:
```sh
ridk exec pacman -S mingw-w64-x86_64-sqlite3 mingw-w64-x86_64-libxslt     # or mingw-w64-i686-* for 32 bit ruby
bundle config build.nokogiri --use-system-libraries
```

The Javascript to produce asset files currently doesn't work with the default JScript (Microsoft Windows Script Host). However a alternative Javascript interpreter can be used by adding this line to your Gemfile:
```sh
gem "duktape"
```


#### <a name="silent_install">Q:</a> How do I perform a silent install with the RubyInstaller?

*A:* The RubyInstaller currently uses [Inno Setup](http://www.jrsoftware.org/isinfo.php) which allows two levels of silent installation (__silent__ with just an install progress window, or __very silent__ without even an install progress window) to be selected using either the `/silent` or `/verysilent` command line options.

When performing silent installations, you often want to specify where to install the Ruby environment and which operations should be done. The [Inno Setup Help](http://www.jrsoftware.org/ishelp/index.php?topic=setupcmdline) provides the details of the possible command line options. The `/tasks` parameter can control additional actions of the installer:

* `modpath` : Update your PATH environment variable to use the newly installed ruby. [default]
* `nomodpath` : Don't update the PATH environment variable.
* `assocfiles` : Associate .RB/.RBW files to the newly installed ruby. [default]
* `noassocfiles` : Don't associate .RB/.RBW files.
* `ridkinstall` : Run `ridk install` for MSYS2 installation subsequent to the installer. [default]
* `noridkinstall` : Don't run `ridk install`.

An example shows how easy it is:
```sh
# silent install to custom dir with default options
c:\>rubyinstaller.exe /silent /dir="e:/my_test_ruby"

# very silent install to default dir with file associations but no PATH update
c:\>rubyinstaller.exe /verysilent /tasks=assocfiles,nomodpath

# very silent install to custom dir without file associations, PATH update and ridk install
c:\>rubyinstaller.exe /verysilent /dir="d:/rubyABC" /tasks="noassocfiles,nomodpath,noridkinstall"
```


#### <a name="update_install">Q:</a> What is recommended way to update a Ruby installation?

You can usually update your Ruby installation by installing into the same directory, as long as the major and minor part of the Ruby version keeps the same. If the major and minor part of the Ruby version is different (2.4 vs. 2.5), then ruby needs to be installed into a separate directory and all gems needs to be reinstalled. You can use [uru](https://bitbucket.org/jonforums/uru) to switch between different ruby versions.
