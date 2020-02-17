There are several plugins that can generate XML sitemaps for your site. One in particular that we recommend due to its scalability is [MSM Sitemap](https://github.com/Automattic/msm-sitemap).

We can then use a proxy in Irving to leverage the sitemaps generated.

## [Proxy Requests in Irving Core](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests)
Add this line to your proxy setup as per the Irving Core docs.
```
// Proxy sitemaps
app.use('*.xml', passthrough);
app.use('*.xsl', passthrough);
```