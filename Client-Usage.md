## Authentication request
In addition to all mandatory OIDC parameters, authentication request must also include audience.
For better security also PKCE (Proof Key for Code Exchance) is highly recommended and applied
using code_challenge, code_challenge_method and code_verifier parameters according to examples
below.

The following examples demonstrates OIDC Authentication – and ID Token requests utilizing
credentials received from hightrust.id registration.

**Example Authentication request**:
```
https://auth-dev.megical.com/oauth2/auth?client_id=’client id'
&scope=openid
&response_type=code
&redirect_uri=’redirect_url’
&state=84k5Wxg39qrVbD9Jpbgqg5z-euCAa978qQ04s0mXNFM
&nonce=1xL9JZMevfUevGEHsaWUw_uvLZrxWwFcv2wBLl1goE0
&code_challenge=JbSgj6yOFu_o3YwSyPXV-OOI_U8dmotS_oueYUCRwVc
&code_challenge_method=S256
&audience=’audience’
```

**Code example to generate OIDC flow**:
```javascript 
const { Issuer, generators } = require('openid-client')
const { fromKeyLike } = require('jose/jwk/from_key_like')
const issuer = await Issuer.discover(base)
const webAppClient = new issuer.Client(
{
client_id: ‘client_id’
token_endpoint_auth_method: 'private_key_jwt',
token_endpoint_auth_signing_alg: 'RS256',
redirect_uris: ‘redirect_url’
},
{
keys: [
{
...(await fromKeyLike(‘rsa_private_key’)),
kid: ‘client_id’,
use: 'sig'
}
]
}
// OIDC authentication request
const loginStart = async () => {
const code_verifier = generators.codeVerifier()
const code_challenge = generators.codeChallenge(code_verifier)
const state = generators.state()
const nonce = generators.nonce()
const redirect = webAppClient.authorizationUrl({
scope: 'openid',
state,
nonce,
code_challenge,
code_challenge_method: 'S256',
audience: 'audience'
})

const loginData = {
code_verifier,
state,
nonce
}
}
return { loginData, redirect }
}
```

## Token request
Token endpoint request is authenticated using private_key_jwt method using RS256 algorithm.
Authentication JWT token (client_assertion) must include following parameters:
    - iss: client_id
    - exp: 5m
    - aud: AUTH_ENV_URL/oauth2/token
    - sub: client_id
    - jti: uuid

where AUTH_ENV_URL is either test or production url ( https://auth-dev.megical.com or
https://auth-prod.megical.com ). The client assertion must be signed using RSA key created in the
registration phase according to this document.

Response to a token request is a signed ID Token, where algorithm is RS256 using 4K RSA key.

**OIDC ID token request**:
```javascript
const loginFinish = async (url, loginData) => {
const params = webAppClient.callbackParams(url)
const { state, nonce, code_verifier } = loginData
const tokenSet = await webAppClient.callback(‘redirect_url’, params, {
state,
nonce,
code_verifier
})
return tokenSet
}
```
