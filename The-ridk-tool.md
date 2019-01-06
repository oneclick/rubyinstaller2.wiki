## The `ridk` tool

`ridk` is a helper tool to manage the runtime environment of RubyInstaller-2.4 and up.
It can be used in cmd and powershell.

See `ridk help` for available sub-commands:

  Usage:
      C:/Ruby24-x64/bin/ridk.cmd [option]

  Option:
      install                   Install MSYS2 and MINGW dev tools
      exec <command>            Execute a command within MSYS2 context
      enable                    Set environment variables for MSYS2
      disable                   Unset environment variables for MSYS2
      version                   Print RubyInstaller and MSYS2 versions
      use                       Switch to a different ruby version
      help | --help | -? | /?   Display this help and exit

### ridk install

### ridk enable / disable

This sets a bunch of environment variables required to execute MSYS2 commands.
It makes `sh`, `make`, `gcc`, etc. available to the running console.

### ridk exec <command>

Execute the given `<command>` with MSYS2 environment variables set properly.
```sh
  ridk exec pacman -Ss hello-world
```

Please note, that a maximum of 9 parameters is accepted only.
That is due to restrictions of the cmd shell.

### ridk version

This prints a series of ruby related version information to the console.
Please use this output to [submit issues](https://github.com/oneclick/rubyinstaller2/issues).

### ridk use

