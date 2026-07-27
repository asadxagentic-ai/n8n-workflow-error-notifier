## Overview
This n8n workflow automatically detects when any workflow in your n8n instance fails and sends a detailed error notification email via Gmail. It uses n8n's built-in Error Trigger to capture execution failures in real-time, providing immediate visibility into issues without manual monitoring.

## How It Works
1. **Error Detection**: The Error Trigger node listens for any workflow execution that ends with an error status across the entire n8n instance.
2. **Data Capture**: When an error occurs, the trigger captures the workflow name, error message, and execution URL from the error event payload.
3. **Email Composition**: The Gmail node dynamically constructs an email with the workflow name in the subject line and detailed error information in the body.
4. **Notification Delivery**: The email is sent to the configured recipient (default: m.asadullah95e@gmail.com) with all relevant debugging details.

## Nodes & Tools Used
| Node | Type | Purpose |
|------|------|---------|
| Error Trigger | n8n-nodes-base.errorTrigger | Listens for workflow execution errors globally |
| Send Error Email | n8n-nodes-base.gmail | Sends formatted error notification via Gmail OAuth2 |

## Prerequisites
- n8n instance (self-hosted or n8n Cloud) with version supporting Error Trigger
- Gmail account with OAuth2 credentials configured in n8n
- Active internet connection for Gmail API access
- Appropriate permissions to create and activate workflows in n8n

## Setup & Usage
1. **Import the Workflow**: In n8n, go to Workflows → Import and select the workflow JSON file.
2. **Configure Gmail Credentials**: Open the "Send Error Email" node, click on the Gmail credential field, and either select an existing Gmail OAuth2 credential or create a new one following n8n's Gmail OAuth2 setup guide.
3. **Update Recipient (Optional)**: Modify the "sendTo" field in the Gmail node parameters to your preferred email address.
4. **Activate the Workflow**: Toggle the workflow to "Active" status. The Error Trigger will immediately begin monitoring all workflow executions.
5. **Test**: Intentionally cause a workflow error (e.g., add a failing node to another workflow) to verify email delivery.

## Use Cases
- **DevOps Engineers**: Immediate alerts for production workflow failures without setting up external monitoring.
- **Automation Teams**: Centralized error visibility across multiple workflows and team members.
- **Business Users**: Non-technical stakeholders receive clear failure notifications with direct links to execution logs.
- **CI/CD Pipelines**: Integrate as a safety net for automated n8n workflow deployments.