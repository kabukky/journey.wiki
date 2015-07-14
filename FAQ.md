## General
### 1. What are the command-line arguments for Journey?
1. `-log=path/to/log.txt`
    - Lets Journey output its log to the specified file instead of the console.
2. `-dev`
    - Puts Journey in development mode. Features of development mode are:
        - The theme directory is watched for changes to the .hbs files. Upon change, Journey will reload the theme.
        - The plugins directory is watched for changes to the .lua files. Upon change, Journey will reload the plugins.
3. `-custom-path=/absolute/path/to/custom/folder`
    - After specifying a custom path, the following files/folders will be read from the custom path: `config.json`, `log.txt`, `content/`
    - Note that you need to copy the theme folder from the journey directory to the custom path for this to work. So for the default theme (Promenade) you'd have to copy your-journey-folder/content/themes/promenade to /your/custom/path/content/themes/promenade.
4. `-http-port=portnumber`
    - Will override the port used for the HTTP server as set in the `config.json`. Example: `-http-port=8080`
5. `-https-port=portnumber`
    - Will override the port used for the HTTPS server as set in the `config.json`. Example: `-https-port=8081`

### 2. Can I use Journey as a Windows Azure Web App?
Yes! Refer to [Hosting Journey as a Windows Azure Web App](Hosting-Journey-as-a-Windows-Azure-Web-App) for more information.

### 3. Are there any Docker images for Journey?
[aneshas](https://github.com/aneshas) is working on one. It's called [journey-docker](https://github.com/aneshas/journey-docker).

### 4. What are plugins?
Journey uses .lua files placed in your-journey-folder/content/plugins or any of its sub folders to execute custom helpers in theme templates.
Refer to [Creating a Journey Plugin](Creating-a-Journey-Plugin) for more information.

### 5. Can I use my existing Ghost data with Journey?
Yes! You can migrate your Ghost blog to Journey easily. Refer to [Migrating from Ghost to Journey](Migrating-from-Ghost-to-Journey) for more information.

### 6. Can I host static files with Journey?
Yes! Files placed in `your-journey-folder/content/pages` will be served under `http://yourblog.url/pages/`.

### 7. I lost my password, how do I reset it?
You will find the database in your-journey-folder/content/data/journey.db. Start the sqlite3 shell. 

    $ sqlite3 content/data/journey.db
    sqlite> update users set password='$2a...' where name='your-username';

Replacing your-username with the username you want to reset the password for, and $2a... with the encrypted form of the password. To generate an encrypted password you can use [this program](https://gist.github.com/stemid/929ccd93bac3c5420f4d). 

## Errors
### 1. Starting Journey gives me this error: "/lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by journey)"
Your Linux distribution ships with an older version of libc6. Try updating libc6.

This may be tricky or not possible on Debian Wheezy stable. That's why there is a Journey [release package](https://github.com/kabukky/journey/releases) for Debian Wheezy 64 bit. You can also try that package on other 64 bit distributions.

If all of this doesn't help, you can always compile Journey from source to link against your own version of libc6 (see [Building Journey from source](Building-Journey-from-source)).

### 2. Starting Journey generates this error, but Journey seems to work fine: "UUID.State.init: address error: <nil>"
This error stems from the [uuid package](https://github.com/twinj/uuid) Journey is using. In most cases, it can be safely ignored. Please open a new issue if Journey behaves strangely after showing you this error.

### 3. Starting Journey gives me this error: "Couldn't compile template 'index'. Is index.hbs missing?"
Check if your theme folder is present. The default theme is Promenade, so there should be files in your-journey-path/content/themes/promenade.

If not, download [Promenade](https://github.com/kabukky/promenade) and place the "promenade" folder into your-journey-path/content/themes/.

### 4. Clicking on the "About" or "Projects" links shows me "sql: no rows in result set" or a 404 page.
You need to set up yourblog.url/about and yourblog.url/projects by yourself (if you'd like to use the links in the default theme).

Do that by creating a new post in the admin area, give it the title "Projects" (or "About", both without the quotation marks) and make it a static page in the options.