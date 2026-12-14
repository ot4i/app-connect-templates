To refer to these instructions while editing the flow, open [the GitHub page](https://github.com/ot4i/app-connect-templates/blob/main/resources/markdown/Create%20a%20ServiceNow%20incident%20and%20send%20an%20email%20when%20a%20Microsoft%20Azure%20Data%20Factory%20pipeline%20fails%20or%20breaches%20its%20SLA_instructions.md) (opens in a new window).

1. Click **Use this template** to start using the template.
2. Connect to the following accounts by using your credentials:
   - Microsoft Azure Data Factory
   - [Slack](https://ibm.biz/acslack)
   - [ServiceNow](https://ibm.biz/acservicenow)
   - [Microsoft Exchange](https://ibm.biz/acmsexchange)
3. In the Slack "Send message" action, select the channel to which you want to post your message.
4. In the "Set variable" node, set the SLA threshold in milliseconds in the `breachesSLA` expression (the template uses 5000).
5. In the Microsoft Exchange "Send email" actions, set the recipient email address and check the subject and body of the email.
6. To start the flow, click **Start flow**.
7. Copy the webhook URL of the flow and configure your Microsoft Azure Data Factory pipeline to send a notification to it when the pipeline run ends. The notification must include the `pipelineName` and `pipelineRunId` fields.

To test the flow, run a pipeline that fails, or that runs for longer than the SLA threshold; you should see a message in your Slack channel, a new incident in ServiceNow, and an email in the recipient's mailbox.
