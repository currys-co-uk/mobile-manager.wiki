# Basic update procedure from github sources
1. Backup MobileManager/ConfigFiles/*.json
2. Download new sources from GitHub (git pull)
    * if needed, update the configuration from backup json files
3. Go to root MobileManager folder in terminal
4. Run commands
    * `dotnet clean`
    * `dotnet restore`
    * `dotnet build`
5. Go to MobileManager/MobileManager
6. Start application with command: 
    * `dotnet run`