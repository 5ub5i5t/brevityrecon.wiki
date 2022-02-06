# Summary
The current version of brevityrecon requires some manual setup to get AWS Lambdas to work properly.

## AWS Lambda Layers
[Using layers with your Lambda function](https://docs.aws.amazon.com/lambda/latest/dg/invocation-layers.html)

### brevityrecon > scripts > ###
`layer-brevity-all.sh`

[layer-brevity-all.sh](https://github.com/JonHInfoSec/brevityrecon/blob/main/scripts/layer-brevity-all.sh)
* pip install requests
* pip install requests
* pip install pandas
* pip install python-digitalocean
* pip install numpy
* pip install tldextract
* pip install fsspec
* pip install s3fs