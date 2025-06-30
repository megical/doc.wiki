# Client Registration

Registering a client with HighTrust.ID is a one-time process per client. Follow these steps to set up your client for OIDC integration.

## Key Generation
Generate key pairs for secure API authentication:

1. **Create ECC 256 Key Pair** (for private API keys):
   ```bash
   openssl ecparam -name prime256v1 -genkey -noout -out ec.privkey.pem
   openssl ec -in ec.privkey.pem -pubout -out ec.publickey.pem

2. **Create 4096 RSA Key Pair** (for OIDC token endpoint authentication):
   ```bash
   openssl genrsa -out key.pem 4096
   openssl rsa -in key.pem -outform PEM -pubout -out public.pem

3. **Publish Public Keys**:

    Publish both public keys as JWKS on verifiable endpoint or send them to hightrust
team using trusted and mutually agreed channel.


## Fetch clientToken
Use the ECC private key to sign a JWT and fetch a `clientToken`, which is required for client registration.

```javascript
const base = 'https://auth-dev-megical.com'; // or 'https://auth-prod-megical.com' for production
const pem = process.env.PEM; // Your ECC private key
const secret = JWK.asKey(pem.replace(/\n/g, '\n'));
const token = JWT.sign({}, secret, { algorithm: 'ES256', audience: base });

const createBody = {
  redirectUrls: ['{redirectUrl}'], // Your client backend redirect URL
  appId: '{app-id}', // Descriptive name of your client backend service
  clientType: '{client-type}', // 'easyaccessdev' for dev, 'easyaccess' for prod
  cardtype: 'cwW',
  audience: '{audience}' // Your client's audience
};

const createRes = await fetch(`${base}/api/v1/private/client`, {
  method: 'POST',
  body: JSON.stringify(createBody),
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${token}`
  }
});

const createBodyResponse = await createRes.json();
const { clientToken } = createBodyResponse;


## Register Client
Use the `clientToken` from the previous step to register your client.

```javascript
const registerBody = {
  devoid: '{appId}', // Same as appId from previous step
  key: {
    raKey: '{raKey}', // Your RSA public key in PEM format
    use: 'sig',
    toWKM: false
  }
};

const registerRes = await fetch(`${base}/api/v1/client`, {
  method: 'POST',
  body: JSON.stringify({ ...registerBody, clientToken }),
  headers: {
    'Content-Type': 'application/json'
  }
});

const registerBodyResponse = await registerRes.json();
```

Important: Store the Open ID Connect credentials from `registerBodyResponse` permanently in your backend.


