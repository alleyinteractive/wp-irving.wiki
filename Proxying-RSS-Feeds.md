To leverage WordPress' built-in RSS feeds (or custom feeds you have developed in WordPress), we can easily proxy them to Irving.

## [Proxy Requests in Irving Core](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests)
Add this line to your proxy setup as per the Irving Core docs.
```
// Proxy feeds
app.use(''*/feed/', passthrough);
```