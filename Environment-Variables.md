**The following environment variables should be present on all deployments.** Below is an example:

```bash
SECRET_KEY_BASE="<randomly generated string>"
DEVISE_SECRET_KEY="<randomly generated string>"
HM_DOMAIN_NAME="apply.example.com"
AWS_BUCKET="my-example-bucket"
AWS_ACCESS_KEY_ID="<AWS access key ID>"
AWS_SECRET_ACCESS_KEY="<AWS secret key>"
AWS_REGION="us-east-1"
ROLLBAR_ACCESS_TOKEN="<server-side rollbar token>"
SPARKPOST_API_KEY="<sparkpost api key>"
SPARKPOST_CAMPAIGN_ID="my-hackathon"
```

_Also see [app.json](https://github.com/codeRIT/hackathon_manager/blob/master/app.json)_