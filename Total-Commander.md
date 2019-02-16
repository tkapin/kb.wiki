# User-specific button bar

TC's configuration file locations are described on the [Finding the TC main config file](http://www.ghisler.ch/wiki/index.php/Finding_the_paths_of_Total_Commander_files#Finding_the_TC_main_config_file).

The user-specific configuration file is installed into `%APPDATA%\Ghiser\wincmd.ini`, but the default button bar is located at `C:\totalcmd\default.bar` an shared for all users.

To make the button bar user-specific, copy the original `default.bar` to user's `%APPDATA%\Ghisler` directory and add the following line to the [Buttonbar] section of the user's `wincmd.ini` file:

```txt
[Buttonbar]
Buttonbar=%APPDATA%\Ghisler\default.bar
```

The user's ini file will get written when you close the TC. 