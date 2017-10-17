Key Points
---
* Improving the performance is the major objective.
* Fewer TCP connections can be used in comparison to HTTP/1.x.
* The primary goals for HTTP/2 are to reduce latency by enabling full request and response multiplexing, minimize protocol overhead via efficient compression of HTTP header fields, and add support for request prioritization and server push.
* Most of the HTTP/1.1 high level standards/concept and semantics such as methods, status codes, header fields and URIs are kept same. What's really new is **how the data is framed and transported between the client and the server**.
* HTTP2 requires support both on the browser and server level.
* Multiplexing and concurrency: Several requests can be sent in rapid succession on the same TCP connection, and responses can be received out of order - eliminating the need for multiple connections between the client and the server
Stream dependencies: the client can indicate to the server which of the resources are more important
than the others
Header compression: HTTP header size is drastically reduced
Server push: The server can send resources the client has not yet requested

**How to make http2 compliance web applications?**
Existing application that is working over http/1.1 will continue to work without any issue. I suppose it would be seamless. However to take some advantages of http2, application needs to be aware of following:
  - Make sure your server and the browser your client will be using are http2 compatible.

  - Make sure your site runs on https no on http.

  - Encrypting: Applications running over HTTP/2 are likely to experience improvements in performance over secure connections. This is an important consideration for companies contemplating the move to TLS.

  - Optimizing the TCP layer: Applications should be designed with a TCP layer implemented to account for the switch from multiple TCP connections to a single long-lived one, especially when adjusting the congestion window in response to packet loss.
  - Undoing HTTP/1.1 best practices: Many "best practices" associated with applications delivered over HTTP/1.1 (such as domain sharding, image spriting, resource in-lining and concatenation) are not only unnecessary when delivering over HTTP/2, and in some cases may actually cause sub-optimizations.

  - Deciding what and when to push: Applications designed to take advantage of the new server push capabilities in HTTP/2 must be carefully designed to balance performance and utility.
  - Make http2 supporting build process. 


**Resources**  
[1]: https://developers.google.com/web/fundamentals/performance/http2/  
[2]: https://http2.akamai.com/  
[3]: https://developers.google.com/web/fundamentals/performance/http2/  
[4]: https://bagder.gitbooks.io/http2-explained/content/en/    
[5]: https://yoast.com/moving-your-website-to-https-ssl-tips-tricks/
