# Introduction to load balancing

Why load balancing is Needed

High Availability : Ensure system uptime even under high traffic
Traffic Distribution: Spread requests evenly across servers
Prevents Overload: Avoids overburdening a single server
Improves performance: Reduce latency and enhance response time
Handle faliures Gracefully: Redirectstraffic in case of server faliure
Support Scalability: Helps scale systems efficiently
Example: A high-traffic e-commerce site uses load balancing to handle peak hour request

Type of load balancer

Based on layer
--> Layer 4 (Tranport Layer): Operates at TCP/UDP level distributing request
based on network layer data
--->Layer 7 (Application Layer): Operates at FTTP/HTTPS level making routing decisions
based on request content

Based on Deployment
Hardware load balncer : Specialized devices (eg: Citrix NetScaler)
Software Load Balancer :Nginx, HAProxy,Envoy
Cloud Base Load Balancers: AWS Elastic Lod Balancer, Google Cloud Load Balancer

![alt text](<Screenshot from 2026-03-17 09-26-32.png>)

Load Balancing strategy

Static load balancing strategy
Round Robin : Distributed request sequentialy to each server
Least connections : Directs traffic to the server with the fewest connections
IP hashing:Routes request based on client ip (same client get same server, this usefull session base system)

Dynamic Load Balancing:
Least Response time : Sends request to the server with the fastest response
Adaptive Load Balancing:Uses real-time monitoring to make intelligent decision
weight Load Balancing : Assigns different weights to servers based on capacity

Load Balancing in Action

Example Scenario
--> A Web application with multiple servers
--->User send requests and the load balancer distributes
them efficiently

![alt text](<Screenshot from 2026-03-17 09-44-05.png>)

Choosing the Right Load Balancing

Layer4 vs Layer7 when to use each
Scalability Needs :Matching the right load balancer to traffic volume
Security Concerns : SSL termination and DDOS protection
Use cases
--> Nginx/H A Proxy for web application
---> AWS ELB for cloud native application
---> Hardware load balancers for enterprice data-center

![alt text](<Screenshot from 2026-03-17 09-50-57.png>)

# Summary and key Takeaway

Load Balancer enhance scalability reliabilty and performance
Different types exist based on layers and deployment models
Choosing the right strategy depend on traffic patterns and system needs
Essential for highly available and resilient architectures
