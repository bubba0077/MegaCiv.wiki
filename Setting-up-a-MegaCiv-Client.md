# Running the Client
There are two methods to run the client, depending on how the server is set up.

## Running the Client without a Web Server
If the server has not established a web server, each client will need to download [MegaCiv-Client.jar](https://github.com/bubba0077/MegaCiv/releases). The jar can then be run one of two ways.

First, you can run it from a command line/console directly (the java executable needs to be in your PATH):
> java -jar MegaCiv-Client.jar ws://<hostname>:<port>

Alternatively, if jar files are registered to Java, you can simply double-click MegaCiv-Client.jar to run the jar. If you use this method (or fail to provide them on the command line), a dialog will open to set the hostname and port number.

## Running the Client with a Web Server
If the server has established a web server and WebStart (jnlp) file, each client can download and run the WebStart file hosted on the server. This will automatically download (if necessary) and run the client with the necessary settings.

Because the application is self-signed, you will need to add the server to your Java whitelist. Also, when you start the program, there will be a security warning. You need to check "I accept the risk and want to run this application."<br/>
![Java Security Dialog](images/Java_Security_Warning.png)