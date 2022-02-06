# Summary
DigitalOcean is used for some "active" processes. You will need to setup a DigitalOcean account to use this part of brevityrecon.

## DigitalOcean API
brevityrecon > lambdas > 
[lambda_function_brevity-droplet.py](https://github.com/JonHInfoSec/brevityrecon/blob/main/lambdas/lambda_function_brevity-droplet.py)

You will need to create a secret in AWS Secrets Manager for:

`digitalocean` (SecureString)
* This is for a DigitalOcean API key

`brevity-aws-recon` (json)
* This is to be able to setup AWS resources, so you need to create an AWS Access Key/Secret.

json body should include:
`AWS_ACCESS_KEY_ID`
`AWS_SECRET_ACCESS_KEY`