This page will show you how to set up Journey. Please read all steps before using Journey in production.

### 1. Start Journey for the first time
In your Terminal, navigate to your Journey folder (e.g. /home/your-user/journey/) and start Journey by typing

    ./journey

when using Linux, Mac OS X, or another Unix

or

    journey.exe

when using Windows. Alternatively, you can just double-click on journey.exe

Journey is now running.

To visit your Journey blog, open

    http://127.0.0.1:8084

in your browser. You probably haven't written any blog posts to display yet. Let's change that.

Open

    http://127.0.0.1:8084/admin

in your browser. Fill out the information to create your Journey admin account. In the next step, log in using the user name and password you just provided.

From the admin area you can:
- create, edit, and delete blog posts
- edit your blog settings
- edit your user settings

### 2. Configure Journey
NOTE: Journey needs to be restarted for the config.json to take effect. Stop Journey by using Ctrl+C in your terminal or closing the terminal window, then start it again. Journey will load its configuration from the config.json.

By editing the "config.json" file in your Journey root directory, you'll change the following settings:

**"HttpHostAndPort"**

This will change the port the Journey *http* server is listening on. If you don't want to bind to a particular ip address, writing just ":port number" as the value is fine (e.g. ":8084")

NOTE: If you want to change the port to 80 (HTTP default) Journey will probably need root privileges. There are at least three possibilities to run Journey and bind to a lower port: 1) run Journey as root (bad idea!), 2) use something like setcap (sudo setcap 'cap_net_bind_service=+ep' /path/to/journey/executable) to grant Journey root privileges only for binding (good idea!), or 3) set your firewall to redirect from port 80 to your higher Journey port (good idea!).

**"HttpsHostAndPort"**

This will change the port the Journey *https* server is listening on. If you don't want to bind to a particular ip address, writing just ":port number" as the value is fine (e.g. ":8085")

NOTE: If you want to change the port to 443 (HTTPS default) Journey will probably need root privileges. There are at least three possibilities to run Journey and bind to a lower port: 1) run Journey as root (bad idea!), 2) use something like setcap (sudo setcap 'cap_net_bind_service=+ep' /path/to/journey/executable) to grant Journey root privileges only for binding (good idea!), or 3) set your firewall to redirect from port 443 to your higher Journey port (good idea!).

**"HttpsUsage"**

This will change the https setting of your Journey blog. There are three possible values:
- "None"
  - Your Journey blog and admin area will only be accessible by http, NO https support is available.
- "AdminOnly"
  - Your admin area will ONLY be accessible by https (http connections will be redirected to https), your Journey blog will be accessible by both http and https.
- "All"
  - Your Journey blog and admin area will ONLY be accessible by https (http connections will be redirected to https).

NOTE: For a minimum of security, "HttpsUsage" should always be set to at least "AdminOnly" to ensure your login credentials and cookies are being sent using an encrypted connection.

When https is enabled ("HttpsUsage" is not set to "None"), you have to provide files containing a certificate and matching private key for the server.

Those files have to be placed in the content/https folder (e.g. /home/your-user/journey/content/https) as cert.pem and key.pem.

If Https is enabled and the cert.pem and cert.key files are not present in this directory, the application will generate new cert.pem and cert.key files upon startup.

Replace those files with your own as soon as possible and don't use them in production.

**"Url"**

This will change the url of your Journey blog. You have to change this to the host name the blog is supposed to be reachable under.

The "Url" setting is used to generate links to the blog (rss feeds and @blog.url helper) and to redirect incoming http connections to https.

### 3. Choose a theme
The Promenade theme is included by default to make Journey work out of the box. However, it is only intended to be used on a one author, personal website.

For a fully fledged, multiple author blog experience try the [Casper](https://github.com/TryGhost/Casper) theme from the makers of Ghost.

[Download it](https://github.com/TryGhost/Casper/releases) and place the Casper directory in content/themes folder (e.g. /home/your-user/journey/content/themes). Then select Casper from your admin panel under Settings/Blog.

After that, try some other themes! There's a whole world of Ghost themes out there. Find the one you like best.

### 4. Write your own theme
Finally, you can always write your own theme and use it with Journey. Start by visiting [http://themes.ghost.org](http://themes.ghost.org) and by reading one of the many tutorials that show you how to create a Ghost theme!
