## 1. Create a new Web App
Log into the [Azure Portal](https://portal.azure.com).

Click on "+ NEW" in the bottom left corner. Then click in "Web + Mobile" -> "Web App" and fill out the form.

**NOTE:** In the following I will assume you are using the "Free" plan and therefore have to use the 32 bit version of Journey. You may try to change to 64 bit if you are using a paid plan.

Your web app is now being created. After that's done, click on it in your portal "Home" page.

## 2. Downloading and extracting Journey

**NOTE:** To make the following steps easier, you should log into the Kudu console for your Web App which let's you paste into the console, edit files, use tab completion, and much more. Do that by visiting `https://<yoursite>.scm.azurewebsites.net` and logging in with your Azure credentials. Then go to "Debug Console"->"CMD" and change into `D:\home\site\wwwroot` with `cd site\wwwroot`.

If you can't or won't use the Kudu console, you may stay on the Azure Portal. On your newly created Web App page, scroll down to the "Operations" section and click on "Console".

You will be presented with console access to your web app. In the following, we will assume the console is in the `D:\home\site\wwwroot` directory.

Go to the Journey releases page and look up the link to the latest "journey-windows-386.zip". Let's assume the link goes to `https://github.com/kabukky/journey/releases/download/v0.1.9/journey-windows-386.zip`. In the web app console, run

    curl -L -O https://github.com/kabukky/journey/releases/download/v0.1.9/journey-windows-386.zip

to download the zipped Journey release. Then run

    unzip journey-windows-386.zip

to extract the zip file. Finally, rename the extracted folder to "journey" by running:

    rename journey-windows-386 journey

## 3. Configuring Journey


## 4. Configuring the Web App
You have to create a `Web.Config` file in `D:\home\site\wwwroot` that will tell our Web App to use Journey. It has to have this content:
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <handlers>
            <add name="httpplatformhandler" path="*" verb="*" modules="httpPlatformHandler" resourceType="Unspecified" />
        </handlers>
        <httpPlatform processPath="d:\home\site\wwwroot\journey\journey.exe"
        arguments="-log=d:\home\site\wwwroot\journey\log.txt -http-port=%HTTP_PLATFORM_PORT%"
        startupTimeLimit="60">
        </httpPlatform>
    </system.webServer>
</configuration>
```
You could use Kudu (see above) to create and edit the file or simply download the [Gist](https://gist.github.com/kabukky/679fe447e5114d94f6de) that I provided as a convenience. Simply run

    curl -L http://bit.ly/1bMqG0X --output Web.Config

in `D:\home\site\wwwroot` to save the content of that Gist to `Web.Config`.

And that's it! You can now browse to your Azure URL and see Journey in action.