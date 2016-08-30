Application doesn't offer graphical interface and requires terminal for operations. On each platform there is a terminal that can be used:

 - **Windows**: batch (cmd.exe) or PowerShell
 - **macOS**: Terminal (bash)
 - **Linux**: sh compatible terminal (bash)

Package with application contains bin directory where the main application is stored. Just navigate in terminal into extracted package (`cd` command) and try to execute application with following command which prints application help:

- **Windows**: `bin\cece-cli.exe --help`
- **macOS**: `./bin/cece-cli --help`
- **Linux**: `./bin/cece-cli --help`

When you have a simulation file (you can obtain one from [examples](https://github.com/GeorgievLab/CeCe-examples)), just pass path to the simulation file as application argument:

- **Windows**: `bin\cece-cli.exe ..\demo.cece`
- **macOS**: `./bin/cece-cli ../demo.cece`
- **Linux**: `./bin/cece-cli ../demo.cece`

Plugins that are available to you for using in simulations can be obtained by calling:

- **Windows**: `bin\cece-cli.exe --plugins`
- **macOS**: `./bin/cece-cli --plugins`
- **Linux**: `./bin/cece-cli --plugins`

More detailed information about plugin (which modules, objects offers) can be obtained by:

- **Windows**: `bin\cece-cli.exe --plugin cell`
- **macOS**: `./bin/cece-cli --plugin cell`
- **Linux**: `./bin/cece-cli --plugin cell`
