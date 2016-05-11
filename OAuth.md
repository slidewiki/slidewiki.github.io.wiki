OAuth has become the quasi standard to secure APIs that are exposed on the web. Because it has so much benefits (in contrast to API-key or even username/password) we will use OAuth to handle authentication and maybe simple authorization.

# General OAuth information

By using OAuth, your service gets credentials issued. Through different [authorization flows](https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2), you can obtain a token that authorizes you to access some APIs of a Provider (like Google, Github or Slidewiki). The token can also be used to access the private data of some user, when the respective authorization flow was used. So through OAuth you can also control authorization.
# Frontend Perspective

This part describes the OAuth flow for the enduser of slidewiki that runs an application at a browser on some end user device.

## Don't know yet

When a user's logging in a token will be issued to the browser of the user that can be used in further requests to authenticate the user at the slidewiki API. This token is an OAuth token issued by our own OAuth provider (we are an OAuth provider). So when you login from another device, a new token will be issued to your browser that is unique and only known and saved in the end users browser (like by a cookie).

# Service Perspective

This part describes the OAuth flow for the server services of slidewiki that are deployed on the internet.

## Grant Type: Client Credentials

Your service will have some credentials that consist of two tokens: a client id and a secret. By issuing these to the Slidewiki OAuth Provider, you will receive an OAuth token that can be used by further requests to authenticate yourself as a member of the slidewiki services. By including this token in all issued requests, your allowed to access parts of the slidewiki API.
After some time you will have to refresh the token or even get a complete new one to further access the slidewiki API.