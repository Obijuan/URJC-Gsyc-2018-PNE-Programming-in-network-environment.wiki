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

# HTTP python library

# Exercises

