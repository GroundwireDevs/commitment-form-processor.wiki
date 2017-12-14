1. Builds and deployments are automated by [CodePipeline](https://github.com/GroundwireDevs/commitment-form-processor/wiki/CodePipeline-example). Changes to the prod branch will run the fetch the sources, run the build and deploy to the dev CloudFormation stack automatically. Approve in order to deploy to prod.

2. Changes to responses templates should be done manually using awscli, see [Creating and updating email tempaltes](https://github.com/GroundwireDevs/commitment-form-processor/wiki/Creating-and-updating-email-templates).

3. TODO: Add information about editing configuration files.