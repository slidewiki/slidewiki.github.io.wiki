Via social logins you can login yourself without an e-mail address and password. Instead, you login through one (or more) of the available OAuth providers, like Google, Facebook, Github, LinkedIn, ....

## Slidewiki Scenario

As part of the frontend service, a site will exist on which you can choose your favored login provider and login through it using OAuth2 and/or OpenID. As of the first working version of Slidewiki, **login via e-mail and password will not be supported**, because it's complicated to store these information secure and implement the needed workflows.

### The Login Workflow

Regardless of the login provider you chose, the user-management service will obtain an identity string from the OAuth provider and start looking for an existing user inside slidewikis user database. Hence no user has been found, a new user will be created, containing the OAuth tokens from the login provider. The new user will be enriched with some general information (name, e-mail, ...) that are gathered from the login provider and than stored inside slidewikis user database. As a next step, a slidewiki OAuth token will be generated and issued to the browser of the user, so the browser can issue requests to our API gateway that is secured by OAuth (so we'll become a OAuth provider). In case that a user with the specific identity string already exists, user creation will be skipped.

![Social Login Workflow](https://raw.githubusercontent.com/slidewiki/slidewiki.github.io/master/assets/images/Social%20Logins.png)


### Needed information

What information will be saved to the user database:
* User identity tokens (from all the providers a user chose to login)
* OAuth tokens of the provides a user chose to login
* Some general user information (name, e-mail, ...)
* Slidewiki specific content

What information is needed (unencrypted, but maybe hashed) to search for existing users:
* User identity tokens

Can the user information entries be encrypted?
* Not in per user encryption, because we cannot store the encryption key on server side. The key has to be stored on client side and so a user could not login from another device (or even clear his/her current device), because the key wouldn't be available any more and we cannot reissue a new key (because it's already encrypted).
* Yes, if all users are encrypted by one key that is only available on server side (less secure). A hazard exists when the key, as well as the user information are stolen together. So that's no real security benefit.

### How to secure user information on server side?

We could hash some information. But I have no idea on how to encrypt them secure :'(