To refer to these instructions while editing the flow, open [the GitHub page](https://github.com/ot4i/app-connect-templates/blob/main/resources/markdown/Run%20a%20Microsoft%20Azure%20Data%20Factory%20pipeline%20and%20send%20a%20Slack%20message%20when%20a%20Zoho%20CRM%20deal%20is%20closed%20and%20won_instructions.md) (opens in a new window).

1. Click **Use this template** to start using the template.
2. Connect to the following accounts by using your credentials:
   - [Zoho CRM](https://ibm.biz/aczohocrm)
   - [Microsoft Azure Data Factory](https://ibm.biz//acazuredatafactory)
   - [Slack](https://ibm.biz/acslack)
3. In the Microsoft Azure Data Factory "Run pipeline" action, select the pipeline that you want to run. The template passes the `dealId` and `dealName` of the deal as pipeline parameters, so make sure that the pipeline defines these parameters.
4. In the Slack "Send message" action, select the channel to which you want to post your message.
5. To start the flow, click **Start flow**.

To test the flow, in your Zoho CRM account set the stage of a deal to Closed Won; you should see the pipeline run in Microsoft Azure Data Factory and a message in your Slack channel that shows the status of the run.
