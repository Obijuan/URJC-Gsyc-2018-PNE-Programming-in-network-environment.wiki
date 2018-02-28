# Notes

* **Lecture:** Week 7/14
* **Professor**: Juan González-Gómez
* **Date**: Feb-27th-2018

# Review of concepts

Let's **review the concepts** we have learned so far

* **Network programming**: From isolated computers to the cloud
* **IP Address**
* **PORT**
* **Sockets**
* **Client-server model**
* **Protocols**: The spoken language between computers
* **Web and HTTP**

# The HTTP Protocol

* The **HTTP protocol** is the language spoken between a **browser** (client) and a **web server**
* This is our **general scenario**, in which there is a communication between one client and one server. There are two kinds of sockets: one just for listening new connection on the server (Red dot), and others for interchanging data between the client and the server (blue dots)

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets.svg?sanitize=true)

## Requesting a web page

Let's understand what is happening when a browser connects to a web server for viewing a web page. This is the **initial scenario**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-0.svg?sanitize=true)

### Step 1: Connection establishment

When we write an **URL** in the browser, we are requesting a web page from the server. The client creates a socket and **establish a connection** with the server. The server creates a new **socket** (clientsocket) for **interchanging data** with the **client** (in both directions). The original sockets continues listening for new connections

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-1.svg?sanitize=true)

Now the client and server can **communicate** by means of the "blue" sockets. When they **write** to the sockets, the data is **sent**. When they **read** from them, the data is **received**. There is a **bidirectional communication** channel established

### Step 2: The client sends a request message for a web page

The client take the initiatie (always) and sends a **request message**, for obtaining the web page that the user wants to see

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-2.svg?sanitize=true)

### Step 3: The server reads the page from the disk

The server receives the **request message** and reads the **html file** from the **hard disk**

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-3.svg?sanitize=true)

### Step 4: The server sends a response message

The server builds a **response message**, composed of different fields. The HTML contets are located in the end of the message

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-4.svg?sanitize=true)

### Step 5: The browser renders the page on the screen

The client receive the **html content** and shows it on the screen

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/client-server-sockets-web-5.svg?sanitize=true)

## HTTP messages

There are two types of messages in HTTP: **Request** and **response**. They both have the **same format**: They consist of **Lines in plain text** (strings) separated by the **special characters** '\n' and '\r'

The lines are divided into two parts: the **heather** and the **body**. There is a **blank line** for separating both elements

### Request messages

This is the **format** of the Request messages

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/http-request-message.svg?sanitize=true)

And this is an **example** of a real message:

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/http-request-message-example.svg?sanitize=true)

In this exampe, there is no body (it is empty)

### Response messages

This is the **format** of the response message. It is the same than for the request message

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/http-response-message.svg?sanitize=true)

This is an **example** of a response message:

![](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/src/http-request-response-example.svg?sanitize=true)

# Example of a web server in python

This is an example of a **web server**, written in python, that is implemented using **sockets**. It can process two requested resources:  "/" and "/new". The delivered html files are **index.html** and **new.html** respectively. If another resource is requested, the **error.html** pages is sent

This is the complete code:

```python
# A simple web server using sockets
import socket

# Server configuration
IP = "127.0.0.1"
PORT = 9006
MAX_OPEN_REQUESTS = 5


def process_client(clientsocket):
    """Function for attending the client. It reads their request message and
       sends the response message back, with the requested html content"""

    # Read the request message. It comes from the socket
    # What are received are bytes. We will decode them into an UTF-8 string
    request_msg = clientsocket.recv(1024).decode("utf-8")

    # Split the message into lines and remove the \r character
    request_msg = request_msg.replace("\r", "").split("\n")

    # Get the request line
    request_line = request_msg[0]

    # Break the request line into its components
    request = request_line.split(" ")

    # Get the two component we need: request cmd and path
    req_cmd = request[0]
    path = request[1]

    print("")
    print("REQUEST: ")
    print("Command: {}".format(req_cmd))
    print("Path: {}".format(path))
    print("")

    # Read the html page to send, depending on the path
    if path == "/":
        filename = "index.html"
    else:
        if path == "/new":
            filename = "new.html"
        else:
            filename = "error.html"

    print("File to send: {}".format(filename))

    with open(filename, "r") as f:
        content = f.read()

    # Build the HTTP response message. It has the following lines
    # Status line
    # header
    # blank line
    # Body (content to send)

    # -- Everything is OK
    status_line = "HTTP/1.1 200 OK\n"

    # -- Build the header
    header = "Content-Type: text/html\n"
    header += "Content-Length: {}\n".format(len(str.encode(content)))

    # -- Busild the message by joining together all the parts
    response_msg = str.encode(status_line + header + "\n" + content)
    clientsocket.send(response_msg)


# -----------------------------------------------
# ------ The server start its executiong here
# -----------------------------------------------

# Create the server cocket, for receiving the connections
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)


try:
    # Give the socket an IP address and a Port
    serversocket.bind((IP, PORT))

    # This is a server socket. It should be configured for listening
    serversocket.listen(MAX_OPEN_REQUESTS)

    # Server main loop. The server is doing nothing but listening for the
    # incoming connections from the clientes. When there is a new connection,
    # the systems gives the server the new client socket for communicating
    # with the client
    while True:
        # Wait for connections
        # When there is an incoming client, their IP address and socket
        # are returned
        print("Waiting for clients at IP: {}, Puerto: {}".format(IP, PORT))
        (clientsocket, address) = serversocket.accept()

        # Process the client request
        print("  Client request recgeived. IP: {}".format(address))
        print("Server socket: {}".format(serversocket))
        print("Client socket: {}".format(clientsocket))
        process_client(clientsocket)
        clientsocket.close()

except socket.error:
    print("Socket error. Problem with the PORT {}".format(PORT))
    print("Launch it again in another port (and check the IP)")

```

The **example file** can be downloaded from here: [server_web_file.py](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/server_web_file.py). The html files are located here: ([index.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/index.html)) ([new.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/new.html)) ([error.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/error.html))

## Exercise 1: 
* Understand the code. Download the file and test it

### Instructions 

Follow these steps:

* Download the Server and the html file: [server_web_file.py](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/server_web_file.py), [index.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/index.html), [new.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/new.html), [error.html](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/error.html)
* Create a working directorio in R drive. Let's call it work
* Copy all the files to that folder (The server and the html files)
* Open the Windows command line and execute the following comands
* Change to the R drive
```
R:
```
* Enter to the working folder we've already created before
```
cd work
```
* Launch the server
```
c:\Python36-32\python.exe server_web_file.py
```
* Open the web browser and enter the following URL:  localhost:9006

# HTTP python library

Python includes the **http library** that makes the live easier for us when implementing a **web server**. Here is an example code of a basic web server:

```python
import http.server
import socketserver

# -- IP and the port of the server
IP = "localhost"  # Localhost means "I": your local machine
PORT = 8002


# HTTPRequestHandler class
class testHTTPRequestHandler(http.server.BaseHTTPRequestHandler):
    # GET
    def do_GET(self):
        # Send response status code
        self.send_response(200)

        # Send headers
        self.send_header('Content-type', 'text/html')
        self.end_headers()

        # Send message back to client
        message = "Hello world! " + self.path
        # Write content as utf-8 data
        self.wfile.write(bytes(message, "utf8"))
        print("File served!")
        return

Handler = testHTTPRequestHandler

httpd = socketserver.TCPServer((IP, PORT), Handler)
print("serving at port", PORT)
try:
    httpd.serve_forever()
except KeyboardInterrupt:
        pass

httpd.server_close()
print("")
print("Server stopped!")

# https://github.com/joshmaker/simple-python-webserver/blob/master/server.py
```

## Exercise 2

* Launch this server and test that it is working. You can download it from here: [server-http.py](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/server-http.py)

## Exercise 3
* Modify this server to behave like the previous example: When accessing the resources "/" and "/new", it will deliver the index.html and new.html pages respectively. If another resource is requested, the error.html page will be sent

## Exercise 4

* Study how the client works. Launch the server and test the client. Test that the client received the request files for the "/" and "/new" resources. You can download the client from here: [client-http.py](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/raw/master/wiki/L6/Download/client-http.py)



