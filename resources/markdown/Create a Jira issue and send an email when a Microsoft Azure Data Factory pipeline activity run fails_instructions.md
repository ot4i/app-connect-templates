To refer to these instructions while editing the flow, open [the GitHub page](https://github.com/ot4i/app-connect-templates/blob/main/resources/markdown/Create%20a%20Jira%20issue%20and%20send%20an%20email%20when%20a%20Microsoft%20Azure%20Data%20Factory%20pipeline%20activity%20run%20fails_instructions.md) (opens in a new window).

1. Click **Use this template** to start using the template.
2. Connect to the following accounts by using your credentials:
   - [Microsoft Azure Data Factory](https://ibm.biz//acazuredatafactory)
   - [Jira](https://ibm.biz/acjira)
   - [Microsoft Exchange](https://ibm.biz/acmsexchange)
3. In the Jira "Create issue" action, select the project, the issue type, and the reporter for the issues that you want to create.
4. In the Jira "Retrieve issue" action and in the Microsoft Exchange "Send email" action, check that the Jira site URL and the recipient email address are correct for your environment.
5. To start the flow, click **Start flow**.
6. Copy the webhook URL of the flow and configure your Microsoft Azure Data Factory pipeline to send a notification to it when the pipeline run ends. The notification must include the `pipelineName`, `pipelineRunId`, and `errorMessage` fields.

To test the flow, run a pipeline that has an activity that fails; you should see a new issue in Jira for each failed activity and an email in the recipient's mailbox with a link to the issue.
