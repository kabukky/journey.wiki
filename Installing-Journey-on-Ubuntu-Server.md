### 1. Download and extract Journey
Go to <https://github.com/kabukky/journey/releases> and copy the link to the latest Journey release package for your platform (linux-amd64 or linux-386 for Ubuntu Server). We will be using the linux-amd64 package in this tutorial.

On the server, log in as your standard user (not root).

In your home directory, run:

    wget https://link/to/latest/release/journey-linux-amd64.zip

This will download the zip file to your home directory. Then run:

    unzip journey-linux-amd64.zip

Now remove the zip file:

    rm journey-linux-amd64.zip

Then rename the extracted folder from "journey-linux-amd64" to "journey":

    mv journey-linux-amd64/ journey

After that, change into the journey folder:

    cd journey

### 2. Configure Journey
Use your favorite text editor to edit the "config.json" file. We will be using nano in this example. Run:

    nano config.json

 Then change the values to reflect the following settings:

    "HttpHostAndPort":":80"
    "HttpsHostAndPort":":443"
    "HttpsUsage":"AdminOnly"
    "Url":"www.kaihag.com"
    "HttpsUrl":"www.kaihag.com"

A short explanation:
- The "HttpHostAndPort" and "HttpHostAndPort" settings will set the ports Journey is listening on. We changed that to the HTTP and HTTPS default ports.
- "HttpsUsage" tells Journey how redirection to HTTPS should be handled. "AdminOnly" forces the admin area to be transmitted via HTTPS for security. Other settings are "None" (no HTTPS support) and "All" (all connections both to the admin area and to the blog are forced to HTTPS).
- The "Url" setting will be used when Journey needs to generate links to your blog (e.g. in the rss feed).
- The "HttpsUrl" setting will be used to redirect incoming HTTP connections to HTTPS. This is almost always the same value as "Url" unless you are using a non-standard port for HTTPS.

### 3. Configure Journey
We will be using setcap to grant special privileges to the Journey executable. This will allow us to run Journey using our default user while still be able to bind to low ports (80 and 443, which only root can bind to).

Install setcap by running:

    sudo apt-get install libcap2-bin

