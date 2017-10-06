Key Points
---
* Improving the performance is the major objective.
* Fewer TCP connections can be used in comparison to HTTP/1.x.
* The primary goals for HTTP/2 are to reduce latency by enabling full request and response multiplexing, minimize protocol overhead via efficient compression of HTTP header fields, and add support for request prioritization and server push.
* Several requests can be sent in rapid succession on the same TCP connection, and responses can be received out of order  eliminating the need for multiple connections between the client and the server
* Most of the HTTP/1.1 high level standards/concept and semantics such as methods, status codes, header fields and URIs are kept same. What's really new is **how the data is framed and transported between the client and the server**.
* HTTP2 requires support both on the browser and server level.

* 





How to make http2 compliance web applications?



resources
[1]:https://developers.google.com/web/fundamentals/performance/http2/
