# Welcome to the delphi-jose-jwt wiki!

# TOC
1. Concepts  
    1.1 What is JOSE  
    1.2 What is JWT  
    1.3 What is JWS  
2. Code samples  
    2.1 [[Create and sign a JWT|wiki/Creating-a-JWT]]  
    2.2 Verifying a JWT  
    2.3 Consuming a JWT  
    2.4 Claim validation  
    2.5 Custom claim validation  
3. 


https://github.com/paolo-rossi/delphi-jose-jwt/wiki/Creating-a-JWT

<a href="http://jwt.io/">![JWT on jwt.io](http://jwt.io/assets/badge-compatible.svg)</a>

[Delphi](http://www.embarcadero.com/products/delphi) implementation of JWT (JSON Web Token) and the JOSE (JSON Object Signing and Encryption) specification suite. This library supports the JWS (JWE is support planned) compact serializations with several JOSE algorithms.

## Important!
The HMAC algorithm uses OpenSSL through the Indy library, so in order to generate the token you should have the OpenSSL DLLs in your server system.
The client doesn't have to generate or verify the token (using HMAC) so on the client-side there's no need for the OpenSSL DLLs.
You can download the OpenSSL package at the [fulgan website](https://indy.fulgan.com/SSL/) (keep in mind to always download the latest version)

## General Features

- Token serialization
- Token deserialization
- Claims validation
    - `exp`, `iat`, `nbf` claims validatation - supported
    - `aud`, `iss`, `sub` claims validatation - planned
- Sign algorithms
    - `NONE`, `HS256`, `HS384`, `HS512` algorithms - supported
- Encryption algorithms
    - `RS256`, `RS384`, `RS512` algorithms - planned
    - `ES256`, `ES384`, `ES512`, `PS256`, `PS384`, `PS512` algorithms - not (yet) planned
	- Not affected by the`None`algorithm vulnerability

This library is not susceptible to the [recently discussed encryption vulnerability](https://auth0.com/blog/2015/03/31/critical-vulnerabilities-in-json-web-token-libraries/).

