Irving Core does not have any concept of robots.txt, but WordPress does - using a proxy in Irving we can still use the WP generated robots.txt (along with preserving any customizations done by WP).

[Proxy Requests in Irving Core](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests).

In your Irving Core proxy list,
```
// Proxy robots.txt
app.use('/robots.txt', passthrough);
```