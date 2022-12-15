## What is HTTP 

Hypertext Transfer Protocol (HTTP) is an application-layer protocol for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers, but it can also be used for other purposes. HTTP follows a classical client-server model, with a client opening a connection to make a request, then waiting until it receives a response. HTTP is a stateless protocol, meaning that the server does not keep any data (state) between two requests. 

### HTTP 0.9

#### Limitations of HTTP 0.9

1. Error messages are returned as documents - cannot implement handling  
2. No [lexical](https://www.merriam-webster.com/dictionary/lexical) distinction between what constitutes HTTP information, document contents.
3. No Date information
4. Unable to post data 
5. Unable to ask for information

### HTTP 1.0

1. Mime Compatible
2. Headers