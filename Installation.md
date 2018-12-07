# MAC OS X

## XCODE
For automation we need to have XCODE installed.
Go to AppStore and install it from there.
Next launch it and install "Development commandline tools".

_TIP: Xcode will be installing for some time (6GB download), during that time you can continue installing other tools._

After installing cmdline tools, we have to setup Developer account with certificate.
1. Open Xcode preferences
2. Select Accounts and create new account
3. Click on Manage certificates and add new `iOS Development` certificate.
4. Close preferences

To setup and load certificate, we have to create a new Xcode project.
1. Create new project - Single view app
2. Name it, select Team (your account), set identifiers to something unique
3. Set project location and create it. 
4. Connect iPhone or iTab, or select virtual device (its the icon in the top bar next to test name).
5. Click on play icon and build the project. 

...If all went well, certificates are setup and you are good to go :)

Download and install latest commandline tools from Apple development portal - https://developer.apple.com/download/more/?=for%20Xcode

## BREW
For installation and updates of packages/apps use Homebrew (https://brew.sh/).

## Appium
The best installation guide for installing Appium is here: http://appium.io/

The easiest way is installation via `npm`:
1. `brew install npm`
2. `npm install -g appium`

You might be prompted to install Java JDK - install it.

Try running `appium` in terminal. You should see following output:
```
Users-Mac-mini:~ user$ appium
[Appium] Welcome to Appium v1.10.0
[Appium] Appium REST http interface listener started on 0.0.0.0:4723

```

### ios-webkit-debug-proxy

`brew install ios-webkit-debug-proxy`

### ios-deploy
https://github.com/ios-control/ios-deploy

_For this XCODE with command line tools is required._

`npm install -g ios-deploy`

If the command fails with following message:
 `stderr: xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance`

Use this command to fix it and run install again: 
`sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`

### Carthage
https://github.com/Carthage/Carthage

`npm install -g carthage`

### Enable Appium on Mac

https://github.com/appium/appium-xcuitest-driver/blob/master/docs/real-device-config.md

## Adb
The easiest way is to use homebrew - this will also provide automatic updates.

1. `brew cask install android-platform-tools`
2. `adb devices`
```
Users-Mac-mini:~ user$ adb devices
List of devices attached
* daemon not running; starting now at tcp:5037
* daemon started successfully
HJA4N5ZW	unauthorized
```

## Libimobiledevice

https://github.com/libimobiledevice/libimobiledevice

1. `brew install libimobiledevice`
2. `idevice_id -l`
```
Users-Mac-mini:~ user$ idevice_id -l
qwertyuiopasdfghjklzxcvbnm
```
If you have connected iPhone or iTab device, you will get its serial number.

## Terminal settings
As we are using Terminal application to run Appium process, we need following configuration options to ensure, that the Terminal is properly closed after finishing the appium. If this settings are ommited, you will endup with alot of opened terminals.

Open Terminal -> Open terminal menu (top toolbar) -> Preferences -> Profiles -> Shell

![](https://user-images.githubusercontent.com/958677/49374327-48033d80-f701-11e8-93f5-dd98a7d6930e.png)

## .NET Core
Download `pkg` installation file here: https://www.microsoft.com/net/download?initial-os=macos and install it.
You can verify correct installation by command `dotnet --info` in the terminal.

## Database options
You can currently select any database from the following list:
1. SQLite
2. PostgreSQL
3. MSSQL

To select one, you need to change the database connection string and set appropriate DbProvider in
`ConfigFiles/dbconfig.json`.

Configuration example:
```json
{
  "ConnectionStrings": {
    "MsSql": "",
    "Sqlite": "",
    "PostgreSql": "Server=127.0.0.1;Port=5432;Database=mobile_manager;User Id=postgres;Password=735915;"
  },
  "DbProvider": "PostgreSql",
  "DefaultDbSchema": "mobile_manager",
  "DbMappingFilesPath": "DbMappingFiles"
}
```

### SQLite
No need to install anything, database files will be automatically created in the solutions directory.

### PostgreSQL

1. `brew install postgresql`
2. `brew services start postgresql`
3. `psql postgres`
4. `CREATE USER postgres SUPERUSER;`
5. `ALTER USER postgres PASSWORD '735915';`

The connection string might look something like this:

`"Server=127.0.0.1;Port=5432;Database=mobile_manager;User Id=postgres;Password=735915;"`

Run Mobile Manager and check if there are no errors in the console output.

### MSSQL

1. Follow the installation guide to install MSSQL server in Docker:

https://medium.com/@reverentgeek/sql-server-running-on-a-mac-3efafda48861

2. After the server is running, install the mssql command line tool to access the database

`npm install -g sql-cli`

3. Create a new user (eg. user = sa, password = P@55w0rd)

`mssql -u sa -p P@55w0rd`

4. Try connecting to the database

`mssql -u sa -p P@55w0rd`

The connection string might look something like this:

`"Server=127.0.0.1,1433;Database=mobile_manager;User Id=sa;Password=P@55w0rd;"`

# Windows


# Linux (Ubuntu)

## ADB
1. `sudo apt update`
2. `sudo apt install android-tools-adb android-tools-fastboot`
Check ADB is installed correctly
3. `adb version`
Should return something like this:
```
Android Debug Bridge version 1.0.36
Revision 1:7.0.0+r33-2
```

## PostgreSQL
1. `sudo apt install postgresql postgresql-contrib`
2. `sudo -i -u postgres`
3. `psql postgres`
4. `CREATE USER postgres SUPERUSER;`
5. `ALTER USER postgres PASSWORD '735915';`

## dotnet CORE
Install dotnet core by following this guide:
https://www.microsoft.com/net/download/linux-package-manager/ubuntu18-04/sdk-current

NOTE: current Ubuntu 18.0.4 is bugged - this guide helped us to get it working: https://dev.to/carlos487/installing-dotnet-core-in-ubuntu-1804-7lp