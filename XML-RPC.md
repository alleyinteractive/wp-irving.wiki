> The WordPress XML-RPC is a specification that aims to standardize communications between different systems. It uses HTTP as the transport mechanism and XML as encoding mechanism which allows for a wide range of data to be transmitted.

> For us WordPress peeps, the most important part of this is “different systems”. WordPress needs to communicate with other systems from time to time and until recently XML-RPC was the best candidate for the job. When communicating with other blogging systems like Blogger or Movable Type, or when posting from desktop clients or the official mobile apps, XML-RPC was, and still is, there to help.
[Source - Kinsta](https://kinsta.com/blog/wordpress-xml-rpc/)

To ensure XML-RPC is setup and working correctly, you'll need to proxy all requests.

Add a route to your Irving proxy for `/xmlrpc.php`. This is especially important for Jetpack's connection to go through.

`app.use('/xmlrpc.php', passthrough);`