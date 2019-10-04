# Challenges with Authentication
Authentication in WordPress uses cookies out of the box. While Irving Core does pass your cookies through the Components API, the WordPress REST API also requires a nonce to fully authenticate (this is ignoring the issue of cross-domain cookies).

# Coming Soon
In light of the discussions around JSON Web Token authentication in the REST API, WP-Irving will soon support basic authentication.

This is on the roadmap for Q4 2019. The current thinking is,
* User submits their user+pass in Irving
* WP-Irving receives the request, and via with the JWT plugin, issues a JSON web token for the authenticated user.
* The token is stored on the Irving app's domain using either a cookie or local storage approach.
* (optional) The user is redirected to the WordPress backend where a normal auth cookie is issued, and then redirected back to the Irving application.

This ensures that the user is can execute authenticated requests through Irving, and also navigate to the WordPress CMS without having to login again.