# How to start Mobile Manager
The following manual should work for every supported environment (Mac, Linux, and Windows).

1. Go to downloaded repository

2. Go to ConfigFiles folder:
`cd MobileManager/ConfigFiles/`

3. Copy *.json.dist files to remove the ".dist" - these are the default configuration files. Check the configuration section to make any changes (https://github.com/xfoggi/MobileManager/wiki/Manager-Configuration).

4. Go back to the main MobileManager folder and execute the following commands:

        dotnet restore

        dotnet build

x. **Don't forget to have installed Database according to your dbconfig.json** otherwise it won't start.

5. Go to MobileManager/MobileManager folder and run the application via the command:

        dotnet run

6. Verify that application is running and there are no exceptions thrown. Also, check the backend is running by going to swagger api documentation. If you didn't change the configuration, it should be running on localhost.

        localhost:9876/doc