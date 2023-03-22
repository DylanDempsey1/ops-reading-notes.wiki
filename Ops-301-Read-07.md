### What are some common use cases for NGINX?
Web server: NGINX is widely used as a web server to serve static files, such as HTML, CSS, JavaScript, and images, to clients. It is known for its high performance, especially when serving many concurrent users.

Reverse proxy: NGINX can be used as a reverse proxy, which means it sits between clients and one or more backend servers, forwarding client requests to the appropriate server. This can help with load balancing, SSL termination, and improving the performance and security of web applications.

Load balancer: NGINX can distribute incoming traffic across multiple backend servers to balance the load and ensure high availability. This helps prevent any single server from being overwhelmed with too much traffic, improving your web application's overall performance and stability.

Caching: NGINX can cache the content of web pages or API responses, reducing the load on backend servers and speeding up content delivery to clients.

Security: NGINX can be used to implement security features, such as rate limiting, IP-based access control, and HTTP authentication, protecting your web application from malicious traffic and potential attacks.

### How does NGINX handle tasks that could slow down the web server?
NGINX uses an event-driven, asynchronous architecture to handle tasks efficiently. This means that instead of spawning a new thread or process for each incoming request, NGINX handles multiple requests concurrently within a single thread. This approach minimizes the resources required and avoids performance issues associated with thread or process management.

When a task, such as reading a file or establishing a connection to a backend server, could block the execution, NGINX uses non-blocking I/O operations. This allows the web server to continue processing other requests while waiting for the slow task to complete.

This architecture enables NGINX to handle many concurrent connections with minimal resource usage, making it highly efficient and scalable.


### Describe, as if to a non-technical friend how to actually pronounce “NGINX” and why an org might choose to use it.
To pronounce "NGINX," you simply say "engine-x." It sounds like the word "engine" followed by the letter "x."

An organization might choose to use NGINX because it's a versatile and high-performance tool for serving web content. It can help make websites load faster, handle many users simultaneously, and improve the overall user experience. NGINX can also protect websites from security threats and distribute traffic evenly across multiple servers, ensuring the website stays up and running even when there's a lot of demand.


Source: [nginx.com](https://www.nginx.com/resources/glossary/nginx/)