# Setting up a Server
There are three paradigms for running a MegaCiv server:
* [Server with a local client](Setting-up-and-Running-a-MegaCiv-Server#Server-with-a-local-client)
* [Server with multiple clients without web server](Setting-up-and-Running-a-MegaCiv-Server#Server-with-multiple-clients-without-web-server)
* [Server with multiple clients with web server](Setting-up-and-Running-a-MegaCiv-Server#Server-with-multiple-clients-with-web-server)

Before you proceed, you should decide which 'port number' to use to run the client. I use 1100, but any number not already used by another service is fine (most four- or five-digit numbers are fine). You will also need a hostname, which depends on the method you are using.

## Server with a local client
This method does not take any additional setup, since you are not accepting connections from other computers. To start the server, use 'localhost' as the hostname.

## Server with multiple clients without web server
The steps you need to set this up depend on whether you are accepting clients from a local network or the world wide web.

If you are only accepting local connections, you will need to use your local IP as the hostname. If your computer has a firewall, you will need to also make sure it accepts connections on the chosen port.

If you are accepting connections from the WWW, you will need to use your external IP or domain name (e.g. www.example.com) as your hostname. You can obtain your external IP by searching google for "What is my IP address?". If you are using network address translation (where you have multiple devices sharing one external IP, which is most residential service), you will also need to make sure your modem or router forwards the specified port to the computer running the server.

You will also need to distribute the MegaCiv_Client.jar file to all computers that will be used as clients.

## Server with multiple clients with web server
This method takes a the most setup up front, but is most flexible and easiest for clients.

First you will need to install and run (or already be running) a web server (e.g., Apache). I will not provide instructions here, but the internet has plenty of guides for setting up a personal web server.

Second, place the MegaCiv_Client.jar and MegaCiv_Client.jnlp in a directory named megaciv in your web server html directory.

Third, determine your hostname and forward ports in the same manner as [Server with multiple clients without web server](#server-with-multiple-clients-without-web-server)

Fourth, edit the MegaCiv_Client.jnlp, replacing 'www.example.com' with your hostname and '1100' with your port number (if different).

# Running the MegaCiv Server
There are two methods to run the server. First, you can run it from a command line/console directly:
> java -jar MegaCiv_Server.jar <hostname> <port>

(java needs to be in your PATH)

Alternatively, if jar files are registered to java, you can simply double-click MegaCiv_Server.jar to run the jar. If you use this method (or fail to provide them on the command line), a dialog will open to set the hostname and port number. Also, if you do not use a command line, a window will appear to display output and the server will quit when you close the window.