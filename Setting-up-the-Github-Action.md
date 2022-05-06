## Adding the Action

Commit the following to `.github/workflows/deploy.yaml` to deploy or re-deploy an API on new commits to the **main** branch.

```yaml
on:
  push:
    branches:
    - main

jobs:
  deploy:
    name: Deployment
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-west-2

    - id: backend-deployment
      uses: hack4impact-calpoly/express-deployment-aws-typescript@v0.10.0
      with:
        s3-bucket: 'project-name-api-build'
        stack-name: 'project-name-api-stack'
      env:
        DATABASE_URL: ${{ secrets.DATABASE_URL }}

    - run: echo API is at ${{ steps.backend-deployment.outputs.api-url }}
      shell: bash
```

Replace `project-name-api-build` and `project-name-api-stack` with names you want. See the [README.md](../blob/main/README.md#action-specific-information) for more information.

### Configuring AWS and setting environment variables
On the repository's Github repo, go to **Settings > Secrets > Actions > New repository secret**.

To configure AWS, create secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` with credentials found [collecting AWS credentials](./Collecting-AWS-credentials).

Add backend environment variables by first creating secrets, then adding the secrets to the `env` section of `deploy.yaml` (ex: `DATABASE_URL` when using `process.env.DATABASE_URL`, as shown above).

> 🎆 Pushing a new commit to **main** will now build, bundle, and deploy your app!