## Authentication request
In addition to all mandatory OIDC parameters, authentication request must also include audience.
For better security also PKCE (Proof Key for Code Exchance) is highly recommended and applied
using code_challenge, code_challenge_method and code_verifier parameters according to examples
below.
The following examples demonstrates OIDC Authentication – and ID Token requests utilizing
credentials received from hightrust.id registration.