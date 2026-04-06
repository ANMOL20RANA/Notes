# Client Server Model

What is client server model ?

A computing model where clients request services and servers provide them

Foundation of modern web database and application architecture

whay is it important ?
Enable efficient resource management
Used in web browsing , email, Api , database and cloud service

Real world example
Browsing a website (Browser =Client , Web Server= Server)
Sending an email (Email App = Client , Mail Server= Server)

# Key Component of The Client Server Model

Client
-->The user-facing application that sends request
---> Example:Web browser, mobile app, APi consumer

Server
-->A System that processes request and returns responses
-->Example : Web server ,database server,mail server

Network
--> The medium that facilitate communication between client and servers
--> Example internet ,LAN, Wi-fi 5G

This 3 components form the model client server model

How Clients and Server Communicate

Basic Steps
--> Client send a request (HTTP,SQL,query etc)
--> Request is transmitted over the network
--> Server receives and process the request
--> server send a response
--> client receives and process the response

Type of communication
--->Request/response Model (eg. WebSockets ,REST API) most common api cals
--->Persistent Connection (eg.. WebSockets, FTP sessions) its websockit communication real time communication chat communication like whatsep

# The Request-Response Cycle (Http Example)

-->Browser request https://example.com
-->DNS resolve domian to IP
-->Browser sends an HTTP GET request to the web server
-->Web server processes request fetch HTML queries the database if needed
-->Server sends an HTTP response with a status code (200ok) and the webpage content
-->Browser renders the webpage

# Synchronous and asyncronous model

synchronous communication (like a phone call you spea and immedately get response)
===> Client wait for response before proceeding
====> Example a user submit a form and wait for conformation
====> used in rest apis tradition web apps

# Asynchronus communication (like a whatsapp chat you speak and replie whenever recieve you get a pop up)

Client don't wait for a response and can perform task
Example WebSockets for a real-time chat
Ajax for background request
Used in messaging apps live update iot applications

# State full vs StateLess Server

Stateless server
No money of past interactions: each request in independent
Example : REST APIs HTTP servers
Benefits : Scalability, easy caching , load balancing

Stateful Servers:
Maintain session information across requests
Example :WebSockets, multiplyer games, banking applications
Benefits : Personalization, seamless user experiences

![alt text](<Screenshot from 2026-03-16 10-39-09.png>)

Summarize

Stateless server are greate for scalabilty and efficiency
they make it idea choice for web api and distributed system

statefull server on other hand enhances user experience and personalization
by maintaining session information

choice btween two will depend on requirement of application

Real world example of cliet server model
Web application
Api and Microservice
Database
Messaging System

Interview On Client server model
![alt text](<Screenshot from 2026-03-16 10-46-30.png>)

wrap up
Key take away
client server model underpins most morden computing
Diffrent communication patterns(sync vs async, stateless vs statefull)
optimize performance for different use cases
Understand this model helps in system design and scalability planning

Next step forward proxy vs Reverse proxy

# Forwar Proxy vs Reverse Proxy

What is proxy ?

A proxy is an intermediary server between a client and another server
Proxy help with security caching , traffic cotrol, and anonymity

![alt text](<Screenshot from 2026-03-16 10-54-34.png>)

Two main type
forward proxy
Reverse proxy

forward proxy actualy use to protect and manage the client request it is always in front of the client

Reverse proxy it is used to manage and optimize server responses

what is forward Proxy ?
Sits between a client and the internet(used by clients)
Client connect to the forward proxy insted of direct accessing websites
Can filter content, provide anonymity and cache request

common use cases
1 Privacy & Anonymity (Hides user Ip)
2 Content Filtering (Restrict certain website)
3 Bypass Geo-restriction (Access regional block content)
4 caching (Reduce redundant requests speed up browsing)

![alt text](<Screenshot from 2026-03-16 11-01-04.png>)

what is Reverse Proxy ?

Sits between user and backend servers (used by servers)
Clients don't directly communicate with backend
servers-requests go through the reverse proxy

used for load balancing,caching,security, and SSL termination

Common use case
Lod Balancing :(Distribute traffic to multiple servers)
Security and DDos Protection (Hide backend servers, block attacks)
SSL Termination (Offloads SSL processing to proxy)
Caching & Compression (Reduce load on backend server)

# Key Differences Forward vs Reverse Proxy

             forward                                                    Reverse

position | Btw cliet ad internet | btw user and backend
who use it | Client (users, browser, app) | webservers , application servers
purpose | Anonymity , filter access control | Load balancing,caching,security  
Example | VPN, web proxy | Nginx,Cloudflare,AWS ALB

![alt text](<Screenshot from 2026-03-16 11-24-46.png>)
