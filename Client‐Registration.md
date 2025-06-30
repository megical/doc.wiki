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

3. **Publish Public Keys** (for OIDC token endpoint authentication):
  Share both public keys (ECC and RSA) as a JSON Web Key Set (JWKS) on a verifiable endpoint, or send them to the HighTrust.ID team via a trusted, mutually agreed channel.

