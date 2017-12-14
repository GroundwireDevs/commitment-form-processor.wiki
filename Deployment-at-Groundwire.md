1. Builds and deployments are automated by CodePipeline. Changes to the prod branch will run the build and deploy to dev CloudFormation stack automatically. Approve in order to deploy to prod.

2. Changes to responses templates should be done manually using awscli.

3. Changes to CloudFormation parameters should be done in config.json on S3, see CodePipeline for URI.