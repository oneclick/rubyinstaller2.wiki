h2. FAQs

Q: How do I perform a silent install with the RubyInstaller?

A: The RubyInstaller currently uses Inno Setup which allows two levels of silent installation (silent with just an install progress window, or very silent without even an install progress window) to be selected using either the /silent or /verysilent command line options.

When performing silent installations, you often want to specify where to install the Ruby environment and which operations should be done.

`modpath` : Update your PATH environment variable to use the newly installed ruby. [default]
`nomodpath` : Don't update the PATH environment variable.
`assocfiles` : Associate .RB/.RBW files to the newly installed ruby. [default]
`noassocfiles` : Don't associate .RB/.RBW files.
`ridkinstall` : Run `ridk install` subsequent to the installer. [default]
`noridkinstall` : Don't run `ridk install`.

While the Inno Setup Help provides the details, an example shows how easy it is:

# silent install to custom dir with default options
c:\>rubyinstaller.exe /silent /dir="e:/my_test_ruby"

# very silent install to default dir with file associations but no PATH update
c:\>rubyinstaller.exe /verysilent /tasks=assocfiles,nomodpath

# very silent install to custom dir without file associations, PATH update and ridk install
c:\>rubyinstaller.exe /verysilent /dir="d:/rubyABC" /tasks="noassocfiles,nomodpath,noridkinstall"

