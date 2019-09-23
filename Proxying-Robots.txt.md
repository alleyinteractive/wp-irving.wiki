By default, Irving Core does not have any concept of robots.txt, however WordPress does. As such, it may make sense to proxy WordPress' robots.txt directly to Irving.

This is extremely easy when referencing how to [Proxy Requests in Irving Core](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests).

In your Irving Core proxy list,
```
// Proxy robots.txt
app.use('/robots.txt', passthrough);
```