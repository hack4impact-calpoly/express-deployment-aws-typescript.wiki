Deploying from Github Actions requires AWS IAM credentials with programmatic access and a few permissions.

## Creating an IAM user
[Add a new user](https://us-east-1.console.aws.amazon.com/iam/home#/users$new?step=details) with Programmatic access.

Attach the following polices:
* `IAMFullAccess`
* `AmazonS3FullAccess`
* `AmazonAPIGatewayAdministrator`
* `AWSCloudFormationFullAccess`
* `AWSLambda_FullAccess`

> 💡 If this role is assigned across multiple projects, consider creating a group with these permissions!

**Save the Access key ID and Secret access key!**