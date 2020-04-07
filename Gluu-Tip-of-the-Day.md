Tip suggestions

need mo'
Used tips
* Turn up the logging: use the oxAuth JSON property loggingLevel and wait 2-5 min for a automatic property file reload.
* Need oxAuth API docs: check the swagger: https://gluu.co/swagger-oxauth
* oxAuth is built on the Weld Framework. For more info, check out: https://weld.cdi-spec.org/
* The name of a script corresponds to the acr in OpenID Connect. An OpenID Connect client request a specific authentication script by specifying the acr_values parameter in the authentication request.
* UMA is a profile of OAuth that is useful when you need to interact with a person post-authentication
* FIDO USB or Bluetooth keys and X.509 client authentication are the only technologies that are "phishing-resistent", because they insure a "man-in-the-middle" can't trick a person to authenticate at the wrong website.
* Multi-step authentication is different from multi-factor authentication. It's possible to have a two-factor, one-step authentication. Use multi-step authentication workflows to mitigate contextual risk!
* The OpenID id_token is not a token! It's an identity assertion, having more in common with a SAML assertion, then an OAuth token.
* Lock yourself out? Don't worry https://gluu.org/docs/ce/4.1/authn-guide/intro/#revert-authentication