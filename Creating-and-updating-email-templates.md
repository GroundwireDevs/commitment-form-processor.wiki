The email templates are managed manually. Check out [the English recommitment response template](https://github.com/GroundwireDevs/commitment-form-processor/blob/prod/responses/EnRecommitmentResponse.json) for an example of an email template in JSON. All values correspond to the AWS CLI ses create-template and ses update-template commands.

* TemplateName: The name of the email template to be created or updated. Note that the email template name is not affected by the name of the template file.
* SubjectPart: The subject of the email.
* HtmlPart: The body of the email in HTML. Both HtmlPart and TextPart should be included to maximize compatibility.
* TextPart: The body of the email in plaintext. Both HtmlPart and TextPart should be included to maximize compatibility.

Text surrounded by two curly braces, such as {{fromname}} are variables which are filled in with data from the API call, in this case, determined by the TemplateData key in the params variable, on the sendTemplatedEmail function in [reply.js](https://github.com/GroundwireDevs/commitment-form-processor/blob/prod/src/reply.js). Currently, only the {{fromname}} variable can be used, and is set in template-map.json

When you need to change the text, be sure to change both HtmlPart and TextPart accordingly.

### Create an email template

1. [Install AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)
2. [Configure AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html), setting the region to to the same region that the CloudFormation stack has or will be deployed to.
3. Clone the commitment-form-processor repository.
4. From the responses directory, run `aws ses create-template --cli-input-json file://EnRecommitmentResponse.json`, replacing the filename for the template file that you wish to create.

### Update an email template

1. [Install AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)
2. [Configure AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html), setting the region to to the same region that the CloudFormation stack has or will be deployed to.
3. Clone the commitment-form-processor repository.
4. From the responses directory, run `aws ses update-template --cli-input-json file://EnRecommitmentResponse.json`, replacing the filename for the template file that you wish to update.