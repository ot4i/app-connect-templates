To refer to these instructions while editing the flow, open [the GitHub page](https://github.com/ot4i/app-connect-templates/blob/main/resources/markdown/Create%20a%20ServiceNow%20incident%20and%20send%20an%20email%20when%20a%20Microsoft%20Azure%20Data%20Factory%20pipeline%20row%20count%20is%20out%20of%20range_instructions.md) (opens in a new window).

1. Click **Use this template** to start using the template.
2. Connect to the following accounts by using your credentials:
   - Microsoft Azure Data Factory
   - [ServiceNow](https://ibm.biz/acservicenow)
   - [Microsoft Exchange](https://ibm.biz/acmsexchange)
3. In the "Set variable" node, set `alertEmailTo` to the email address that is to receive the alerts. If needed, change the minimum and maximum row counts (10 and 1000) in the `volumeTooLow` and `volumeTooHigh` expressions.
4. In the Microsoft Exchange "Send email" actions, check the subject and body of the email.
5. To start the flow, click **Start flow**.
6. Copy the webhook URL of the flow and configure your Microsoft Azure Data Factory pipeline to send a notification to it when the pipeline run ends. The notification must include the `pipelineRunId` field. The pipeline must contain an activity named `CheckRowVolume` that returns the row count as its first result value.

To test the flow, run a pipeline for which `CheckRowVolume` returns fewer than 10 rows or more than 1000 rows; you should see a new incident in ServiceNow and an email in the recipient's mailbox.
