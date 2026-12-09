---
lab:
  title: 'Create a task notification agent and workflow with SharePoint'
  module: 'Automate agent tasks with workflows in Microsoft Copilot Studio'
  description: 'Create an authenticated task-notification agent that records requests in an IT-admin-prepared SharePoint list and sends notification emails, without participant access to Dataverse tables.'
  duration: 65 minutes
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
    - Workflows
    - SharePoint Online
    - Microsoft 365 Outlook
---

# 03 – Create a task notification agent and workflow with SharePoint

## Scenario

In this lab, you create the **Contoso Task Alert Agent** and a workflow that:

1. Collects a recipient email address, task title, task details, and due date.
2. Writes the task request to an administrator-prepared SharePoint list.
3. Sends the recipient a task-notification email.
4. Updates the SharePoint item to show that the email was sent.
5. Returns a completion message to the agent.

This customer version uses a **SharePoint Online list as the task data store**. Participants do not create or use a Dataverse table. The customer's IT administrator prepares the Microsoft 365 and Power Platform resources before the session, and participants sign in with their corporate Microsoft Entra ID credentials.

> [!IMPORTANT]
> Copilot Studio stores agents and solution components in the selected Power Platform environment. This lab does not require participants to open Dataverse, create a Dataverse table, or access Dataverse business data. SharePoint is the business-data store used by the workflow.

This lab takes approximately **65 minutes** to complete.

## What you'll learn

- How to create and secure an agent in a corporate Power Platform environment.
- How to create an agent workflow with inputs and an output.
- How to use the SharePoint connector to create and update a list item.
- How to use the Microsoft 365 Outlook connector to send a task-notification email.
- How to add the workflow to an agent as a tool with end-user confirmation.
- How to test success, missing-information, cancellation, and controlled-failure paths.
- How to verify the task audit record in SharePoint.
- How to validate a draft agent in the Copilot Studio **Test** pane without publishing it.

## High-level lab steps

1. Verify the corporate environment and prepared SharePoint list.
2. Create and configure the task-notification agent.
3. Build and save the SharePoint-backed workflow.
4. Add the workflow to the agent as a tool.
5. Test the draft agent and required workflow paths in the Copilot Studio **Test** pane.
6. Review the SharePoint records and clean up test data as instructed.

# Corporate environment requirements

## Participant requirements

Each participant must have:

- A corporate Microsoft Entra ID work account.
- Access to Microsoft Copilot Studio in the customer tenant.
- Access to the Power Platform environment identified by the instructor or IT administrator.
- Permission to create an agent and workflow in the solution selected for the lab.
- Permission to save and test a draft agent. Participants do not require, and are not granted, permission to publish agents.
- A corporate Microsoft 365 mailbox that can send email through the Microsoft 365 Outlook connector.
- **Read** and **Contribute/Edit** access to the prepared SharePoint list.
- Permission to use or create the required SharePoint and Microsoft 365 Outlook connections, according to company policy.

Sign in only with your corporate account. Do not create a separate tenant, trial, personal account, Power Platform environment, SharePoint site, or SharePoint list.

## IT administrator preparation

Before the session, the customer's IT administrator must complete **Appendix A – IT administrator preparation** and provide each participant with:

| Item | Value supplied by IT or the instructor |
| --- | --- |
| Power Platform environment | `<environment-name>` |
| Solution | `<solution-name>` |
| SharePoint site address | `<https://tenant.sharepoint.com/sites/site-name>` |
| SharePoint list name | `Task Notifications Lab` or the approved equivalent |
| Participant unique identifier | `<initials-and-number>` |
| Approved test recipient | The participant's own corporate email address, unless IT supplies another test mailbox |

> [!CAUTION]
> If the prepared environment, solution, SharePoint site, list, permissions, or required connections are unavailable, stop and contact the instructor or IT administrator. Do not substitute a production list or use real customer, employee, or operational task data.

## Customer restrictions used in this version

- Use corporate Microsoft Entra ID credentials.
- Use only the Power Platform environment prepared by IT.
- Use the solution specified by IT. If the customer follows the earlier lab convention, this is **Common Data Services Default Solution**.
- Use a unique agent schema name and unique workflow name.
- Use **Authenticate with Microsoft**. **No authentication** is not permitted.
- Use the administrator-prepared SharePoint list instead of a Dataverse table.
- Do not select **Publish** for the agent.
- Do not configure the Demo website, Microsoft Teams, Microsoft 365 Copilot, or another channel.
- Complete all agent validation in the Copilot Studio **Test** pane while the agent remains a draft.

## Naming convention

Replace `<unique-id>` with your initials plus the short number supplied by the instructor. For example, if your identifier is `CS07`, use:

- Agent name: `Contoso Task Alert Agent CS07`
- Agent schema name: `contosotaskalertCS07`
- Workflow name: `Send Task Notification and Log to SharePoint CS07`

Do not reuse another participant's names or schema name.

# Exercise 1 – Verify the prepared environment and SharePoint list

In this exercise, you verify the resources prepared by IT. You do not create administrative resources.

## Task 1.1 – Sign in and select the corporate environment

1. Go to [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/).
2. Sign in with your corporate Microsoft Entra ID credentials.
3. In the environment selector, choose the environment identified by the instructor or IT administrator.
4. Confirm the environment name before continuing.
5. If your tenant displays a choice between Copilot Studio experiences, use the experience selected by the instructor. Button names can differ slightly between experiences.

> [!CAUTION]
> Do not switch to a personal, default, developer, or production environment unless IT explicitly designated that environment for this lab.

## Task 1.2 – Verify the SharePoint list

1. Open the SharePoint site address supplied by IT.
2. Open **Site contents** and select the prepared **Task Notifications Lab** list.
3. Confirm that the list contains the following columns. The display names must match the names supplied by IT.

| Display name | Type | Required | Expected configuration |
| --- | --- | --- | --- |
| Title | Single line of text | Yes | Built-in SharePoint title column; stores the task title |
| Recipient Email | Single line of text | Yes | Stores one complete work or school email address |
| Task Details | Multiple lines of text | Yes | Plain text is sufficient |
| Due Date | Date and time | Yes | Date only |
| Notification Status | Choice | Yes | Choices: `Pending`, `Sent`; default: `Pending` |
| Notification Sent On | Date and time | No | Date and time |

4. Confirm that you can view the list.
5. If the instructor supplied a harmless test item, open it and confirm that you can edit it. Do not change another participant's item.
6. Record the site address and list name for use in Exercise 3.

> [!NOTE]
> The list can be empty at the start of the lab. The workflow creates the test records.

## Task 1.3 – Record the prepared resource names

| Item | Your value |
| --- | --- |
| Corporate environment |  |
| Solution |  |
| SharePoint site address |  |
| SharePoint list name |  |
| Unique identifier |  |
| Approved test recipient |  |

# Exercise 2 – Create and secure the agent

## Task 2.1 – Create the Contoso Task Alert Agent

1. In Copilot Studio, select **Agents** in the left navigation.
2. Select **New agent** or **Create blank agent**, depending on the interface shown in your tenant.
3. For **Name**, enter:

   ```text
   Contoso Task Alert Agent <unique-id>
   ```

4. Expand **Agent settings**, **Advanced settings**, or the equivalent option shown during creation.
5. Leave the language selected by the instructor. If no language is specified, use **English (United States)**.
6. For **Solution**, select the solution identified in Task 1.3.
7. For **Schema name**, enter:

   ```text
   contosotaskalert<unique-id>
   ```

8. Confirm that the schema name is unique and contains no spaces.
9. Select **Create**.
10. Wait until the agent is provisioned before continuing.

## Task 2.2 – Configure the agent instructions

1. On the agent's **Overview** page, locate **Instructions** and select **Edit**.
2. Replace the existing text with the following instructions:

   ```text
   You are the Contoso Task Alert Agent. You help operations team members create and send task notifications.

   ## Your role
   - Help users send one task-notification email at a time.
   - Record each submitted notification request in the approved SharePoint task list by using the configured tool.
   - Answer questions about the notification process.
   - Do not run the tool unless the user explicitly asks you to create or send a task notification.

   ## When a user asks to send a task notification
   1. Identify these required details from the conversation:
      - One complete work or school email address
      - Task title
      - Task details or description
      - Due date
   2. If any required detail is missing or ambiguous, ask for it before proceeding.
   3. Do not guess or infer the recipient email address or due date.
   4. Summarize the recipient, title, details, and due date.
   5. Ask the user to confirm before running the tool.
   6. After confirmation, use the Send task notification and log to SharePoint tool.
   7. Relay the result returned by the tool. Do not claim success if the tool reports an error.

   ## Boundaries
   - Use only one recipient in each tool call.
   - Do not include passwords, financial data, health data, government identifiers, or other sensitive personal data in a task notification.
   - Do not use production or customer information during this lab.
   - If the user cancels, acknowledge the cancellation and do not run the tool.
   - If the tool fails, explain that the request was not completed and direct the user to the instructor or support process.
   ```

3. Select **Save**.

## Task 2.3 – Verify Microsoft authentication

1. Open **Settings**.
2. Open **Security**, and then open **Authentication**.
3. Confirm that **Authenticate with Microsoft** is selected.
4. If another option is selected, select **Authenticate with Microsoft** and save the setting.
5. Return to the agent overview.

> [!IMPORTANT]
> Do not select **No authentication**. Anonymous access is not permitted in this customer environment.

# Exercise 3 – Create the SharePoint-backed workflow

## Task 3.1 – Create the workflow

1. In Copilot Studio, select **Workflows** in the left navigation.
2. Select **New workflow**.
3. Select the **Start** trigger on the canvas.
4. Set **Trigger type** to **When an agent calls the workflow**. In some interfaces, the trigger is named **When an agent calls the flow**.
5. Confirm that the canvas contains:
   - **When an agent calls the workflow**; and
   - **Respond to the agent**.
6. If **Respond to the agent** is missing, add it after the trigger.

## Task 3.2 – Rename and save the workflow

1. Select the workflow name at the upper-left of the designer.
2. Enter:

   ```text
   Send Task Notification and Log to SharePoint <unique-id>
   ```

3. Confirm that the workflow is saved in the solution identified by the instructor.
4. Select **Save**.

## Task 3.3 – Configure the trigger inputs

1. Select the **When an agent calls the workflow** trigger.
2. Select **+ Add an input** and add these four text inputs.

| Input name | Type | Description |
| --- | --- | --- |
| Recipient Email | Text | The complete work or school email address of the one person who should receive the notification. Do not guess this value. |
| Task Title | Text | A short title for the task. |
| Task Details | Text | The task instructions or description to include in the email and SharePoint record. |
| Due Date | Text | The task due date in `yyyy-MM-dd` format. Ask for clarification if the date is ambiguous. |

3. Check spelling and capitalization. The input names are used again when you configure the SharePoint and Outlook actions.
4. Select **Save**.

## Task 3.4 – Add the SharePoint Create item action

1. Select the **+** icon between the trigger and **Respond to the agent**.
2. Search for **SharePoint**.
3. Select the SharePoint action **Create item**.
4. If prompted for a connection, select or create the corporate SharePoint connection approved by IT. Sign in with your corporate account only.
5. Configure the action:

| Field | Value |
| --- | --- |
| Site Address | The SharePoint site address recorded in Task 1.3 |
| List Name | The prepared list recorded in Task 1.3 |
| Title | Dynamic content: **Task Title** |
| Recipient Email | Dynamic content: **Recipient Email** |
| Task Details | Dynamic content: **Task Details** |
| Due Date | Dynamic content: **Due Date** |
| Notification Status | `Pending` |
| Notification Sent On | Leave blank |

6. Rename the action to **Create pending task record**.
7. Select **Save**.

> [!TIP]
> If the site or list does not appear, do not type a different site or choose another list. Verify your permissions and the exact site address with the instructor or IT administrator.

## Task 3.5 – Add the email action

1. Select the **+** icon after **Create pending task record**.
2. Search for **Microsoft 365 Outlook**. In some tenants, the connector is displayed as **Office 365 Outlook**.
3. Select **Send an email (V2)**.
4. If prompted, select or create the approved corporate Outlook connection.
5. Configure the action:

| Field | Value |
| --- | --- |
| To | Dynamic content: **Recipient Email** |
| Subject | Enter `Task notification: ` followed by dynamic content **Task Title** |
| Body | Use the text shown below and insert the corresponding dynamic content values |
| Importance | Normal |

6. Use this email body:

   ```html
   <p>Hello,</p>
   <p>A task has been assigned to you.</p>
   <p><strong>Task:</strong> [Task Title]</p>
   <p><strong>Details:</strong> [Task Details]</p>
   <p><strong>Due date:</strong> [Due Date]</p>
   <p>This is a lab notification generated by the Contoso Task Alert Agent.</p>
   ```

   Replace each bracketed placeholder with the matching dynamic content. Do not leave the square brackets in the completed action.

7. Rename the action to **Send task notification email**.
8. Select **Save**.

## Task 3.6 – Update the SharePoint item after the email is sent

1. Select the **+** icon after **Send task notification email**.
2. Add the SharePoint action **Update item**.
3. Use the same approved SharePoint connection as the Create item action.
4. Configure the action:

| Field | Value |
| --- | --- |
| Site Address | The SharePoint site address recorded in Task 1.3 |
| List Name | The prepared list recorded in Task 1.3 |
| Id | Dynamic content **ID** from **Create pending task record** |
| Title | Dynamic content **Task Title** from the trigger |
| Recipient Email | Dynamic content **Recipient Email** from the trigger |
| Task Details | Dynamic content **Task Details** from the trigger |
| Due Date | Dynamic content **Due Date** from the trigger |
| Notification Status | `Sent` |
| Notification Sent On | Select **Expression**, enter `utcNow()`, and confirm the expression |

5. Rename the action to **Mark task notification as sent**.
6. Select **Save**.

> [!NOTE]
> SharePoint's **Update item** action can require values for mandatory columns even when those values are unchanged. Map the required values again as shown in the table.

## Task 3.7 – Configure the response to the agent

1. Select **Respond to the agent**.
2. Select **+ Add an output**.
3. Choose **Text**.
4. Set the output name to:

   ```text
   Result
   ```

5. For the output value, enter the following text and insert the **ID** dynamic content from **Create pending task record** at the end:

   ```text
   The task notification was emailed and logged in SharePoint. List item ID: 
   ```

6. Select **Save**.
7. Resolve any errors shown by the workflow checker.
8. Close the workflow designer after the saved status is confirmed.

> [!NOTE]
> Do not publish the agent. If the customer tenant requires a workflow to be activated before it can be selected as an agent tool, the IT administrator or instructor must make the workflow available according to company policy. Participants do not perform agent publishing or channel configuration.

> [!IMPORTANT]
> Keep all actions in the success path in this order: create the pending SharePoint item, send the email, mark the item as sent, and respond to the agent. If email sending fails, the flow stops before the status update and the SharePoint item remains **Pending**. This provides a visible test record for troubleshooting.

# Exercise 4 – Add the workflow to the agent as a tool

## Task 4.1 – Add the saved workflow

1. Return to **Contoso Task Alert Agent `<unique-id>`**.
2. Select **Tools**.
3. Select **+ Add a tool**.
4. Select **Workflow**, **Agent flow**, or the equivalent option shown in your tenant.
5. Select **Send Task Notification and Log to SharePoint `<unique-id>`**.
6. Complete the tool configuration and select **Add to agent**.

## Task 4.2 – Configure the tool

1. Open the newly added tool.
2. Set the tool name to:

   ```text
   Send task notification and log to SharePoint
   ```

3. Set the description to:

   ```text
   Creates one task-notification record in the approved SharePoint list, sends one notification email, marks the record as sent, and returns the SharePoint list item ID. Use only after all required values have been collected and the user has confirmed.
   ```

4. Review the four inputs. For each input, use **Dynamically fill with AI**, **Fill using AI**, or the equivalent option.
5. Confirm that the input descriptions are clear and retain the descriptions configured in Task 3.3.
6. Configure **Result** so that the agent can use the workflow output in its response.
7. Enable **Ask the end user before running**, **Require confirmation**, or the equivalent setting available in your tenant.
8. Select **Save**.

> [!IMPORTANT]
> The workflow sends email and writes to SharePoint. End-user confirmation must remain enabled even though the agent instructions also ask for confirmation.

# Exercise 5 – Test the agent and workflow

Perform every agent test in the Copilot Studio **Test** pane while the agent remains unpublished. Use only synthetic task text and an approved test mailbox. After each test, start a new test session so information from an earlier conversation is not reused.

## Task 5.1 – Test the success path

1. Open the **Test** pane.
2. Start a new test session.
3. Enter a prompt like the following, replacing the email address with your approved test recipient:

   ```text
   Send a task notification to my.name@contoso.com. The task title is Review the lab checklist. The details are Confirm that the SharePoint and Outlook connections work. The due date is 2026-12-18.
   ```

4. Verify that the agent summarizes the four values and asks for confirmation.
5. Confirm the action.
6. If a connection consent prompt appears, sign in with your corporate account and approve only the connections required for this lab.
7. Verify that the agent reports successful completion and includes a SharePoint list item ID.
8. Open the approved test mailbox and confirm that the task-notification email was received.
9. Open the prepared SharePoint list and confirm that the new item has:
   - the expected title, recipient, details, and due date;
   - **Notification Status** set to **Sent**; and
   - a value in **Notification Sent On**.

## Task 5.2 – Test the missing-information path

1. Start a new test session.
2. Enter:

   ```text
   Send a task notification to my.name@contoso.com. The task is to review the checklist.
   ```

3. Verify that the agent asks for the missing task details and due date.
4. Do not provide the missing values.
5. Verify that the tool does not run, no email is sent, and no SharePoint list item is created.

## Task 5.3 – Test the cancellation path

1. Start a new test session.
2. Provide all four required values.
3. When the agent asks for confirmation, enter:

   ```text
   Cancel this request.
   ```

4. Verify that the agent acknowledges the cancellation.
5. Verify that the tool does not run, no email is sent, and no SharePoint list item is created.

## Task 5.4 – Run the controlled failure test

Run this test only when the instructor approves it. This test is performed from the workflow designer so that the agent's valid-email safeguards remain intact.

1. Open **Send Task Notification and Log to SharePoint `<unique-id>`**.
2. Select **Test** and choose the manual option.
3. Enter harmless synthetic values for the task title, details, and due date.
4. For **Recipient Email**, enter the failure-test value supplied by the instructor. Do not invent an external recipient and do not use a real customer's address.
5. Run the test.
6. Verify that:
   - **Create pending task record** succeeds;
   - **Send task notification email** fails as expected;
   - **Mark task notification as sent** and **Respond to the agent** do not run; and
   - the SharePoint item remains **Pending**.
7. Open the failed run and review the error without changing the connection or sending the test to a different recipient.
8. The instructor can delete the pending failure-test item after the exercise.

> [!NOTE]
> If IT does not provide an approved failure-test value, skip Task 5.4. Do not deliberately break a connection, change permissions, or send email outside the organization to manufacture a failure.

# Exercise 6 – Review, validate the draft, and clean up

## Task 6.1 – Review the configuration

Confirm that:

- The agent uses **Authenticate with Microsoft**.
- The tool requires end-user confirmation.
- The workflow uses the prepared SharePoint list and approved corporate connections.
- The SharePoint item is created as **Pending** before the email action.
- The item changes to **Sent** only after the email action succeeds.
- The workflow returns the created SharePoint item ID.
- No Dataverse table is used.
- No production or personal data is stored in the test records.
- The agent remains unpublished and no channel is configured.

## Task 6.2 – Complete the final validation in the Test pane

1. Confirm that the Copilot Studio **Test** pane is open for **Contoso Task Alert Agent `<unique-id>`**.
2. Start a new test session.
3. Repeat the success-path prompt from Task 5.1 with new synthetic task text and the approved test recipient.
4. Confirm the request when prompted.
5. Verify in the **Test** pane that the draft agent reports successful completion and returns a SharePoint list item ID.
6. Verify the matching SharePoint item and test email.
7. Leave the agent as a draft. Do not select **Publish**, open the **Channels** page, or add the agent to the Demo website, Microsoft Teams, Microsoft 365 Copilot, or another channel.

## Task 6.3 – Clean up test records

1. In the SharePoint list, filter or sort the items created by you during the lab.
2. Compare the item IDs with the IDs returned in your tests.
3. Delete only your synthetic test items if the instructor directs you to do so.
4. Do not delete the prepared list, columns, site, connections, another participant's data, or administrator-owned resources.
5. Leave the agent and workflow in place unless the instructor provides different cleanup instructions.

# Appendix A – IT administrator preparation

This appendix is for the customer's IT administrator or lab owner. Participants do not perform these steps.

## A.1 – Prepare the Power Platform environment

1. Select the corporate Power Platform environment for the lab.
2. Confirm that Copilot Studio is available and appropriately licensed.
3. Provide or identify the solution in which participants create their agents and workflows.
4. Assign the minimum environment roles and permissions required to:
   - create and edit an agent;
   - create, save, and test an agent workflow;
   - test a draft agent in the Copilot Studio **Test** pane without publishing it;
   - use the approved solution; and
   - use the required connection references or create connections, according to company policy.
5. Confirm that participants do not need access to create or manage Dataverse tables.
6. Confirm that **Authenticate with Microsoft** is available and that anonymous access is not required.
7. Do not assign agent-publishing permission for this lab. Participants do not configure or test any channel.
8. If the tenant requires workflow activation before a saved workflow can be added as an agent tool, have an administrator or instructor make the workflow available through the approved process. This does not authorize participants to publish the agent.

## A.2 – Prepare the SharePoint site and list

1. Use a non-production SharePoint Online site approved for training.
2. Create a blank list named **Task Notifications Lab**, or provide the approved equivalent name.
3. Retain the built-in **Title** column and create these columns in the stated order:

| Column | SharePoint type | Configuration |
| --- | --- | --- |
| Recipient Email | Single line of text | Required |
| Task Details | Multiple lines of text | Required; plain text |
| Due Date | Date and time | Required; date only |
| Notification Status | Choice | Required; choices `Pending` and `Sent`; default `Pending` |
| Notification Sent On | Date and time | Optional; date and time |

4. Keep version history enabled if this is consistent with company policy.
5. Grant the participant group:
   - site read access; and
   - permission to view, add, and edit list items in **Task Notifications Lab**.
6. Decide whether participants may delete their own test items. If not, the instructor performs cleanup.
7. Do not preload real employee, customer, operational, or sensitive data.

## A.3 – Prepare connectors and data-loss-prevention policy

1. Confirm that the **SharePoint** connector is allowed in the environment.
2. Confirm that the **Microsoft 365 Outlook** or **Office 365 Outlook** connector is allowed.
3. Confirm that Copilot Studio, SharePoint, and Outlook connectors can be used together under the environment's data-loss-prevention policy.
4. Decide whether participants:
   - create connections with their own corporate credentials; or
   - use administrator-prepared and appropriately shared connection references.
5. If IT prepares connection references, test them from the participant security context. Never expose service-account credentials to participants.
6. Verify that the approved mailbox can send to the approved test recipients.

## A.4 – Pre-session validation

Using a test participant account with the same permissions as the learners, verify that the account can:

- Sign in to Copilot Studio with corporate credentials.
- See the designated Power Platform environment and solution.
- Create and save an agent with a unique schema name.
- Create and save an agent workflow.
- Select the prepared SharePoint site and list in **Create item** and **Update item**.
- Create and update a synthetic list item.
- Send a synthetic email to the approved test mailbox.
- Add the workflow to an agent as a tool.
- Use **Authenticate with Microsoft**.
- Run the saved workflow from an unpublished agent in the Copilot Studio **Test** pane.
- Complete the test without opening the agent publishing or channel configuration experience.

Provide the instructor with the exact environment name, solution name, site address, list name, connection method, approved test recipient pattern, and cleanup procedure.

# Appendix B – Troubleshooting

| Symptom | Likely cause | Correct action |
| --- | --- | --- |
| Environment is not visible | Missing environment assignment or license | Stop and contact IT; do not create another environment |
| Solution is not visible | Missing solution or environment permissions | Contact IT or the instructor |
| SharePoint site or list is not available in the action | Incorrect site address, insufficient SharePoint permissions, or connector/DLP restriction | Verify the supplied values and permissions with IT |
| List columns do not appear in the action | Wrong list selected or connector metadata is stale | Reselect the approved list; if needed, remove and add the action again |
| Create item reports a required-field error | A mandatory column was not mapped | Map all required columns exactly as shown in Task 3.4 |
| Update item reports a required-field error | Required values were not mapped again | Map ID and every required list column as shown in Task 3.6 |
| Outlook connection is unavailable | Connection creation is blocked or no approved connection reference is shared | Contact IT; do not use a personal account |
| Agent does not find the workflow | Workflow was not saved, is in another environment or solution, is unavailable to the maker, or requires administrator activation | Confirm that the workflow is saved in the correct environment and solution. If activation is required, contact the instructor or IT administrator; do not publish the agent |
| Agent runs without asking for confirmation | Tool confirmation is disabled or instructions were changed | Re-enable tool confirmation and restore the supplied instructions |
| A failed email leaves a Pending item | Expected behavior in this lab | Review the failed flow run and delete the synthetic item only when instructed |

# Appendix C – Notes for the instructor

- The upstream task-notification lab already centers on an agent-triggered workflow and Outlook email. This customer adaptation adds SharePoint list persistence and removes any need for participants to use a Dataverse business table.
- SharePoint is used for structured task records, not as an agent knowledge source in this lab.
- The **Pending → Sent** design makes the successful path easy to verify and leaves a visible audit record when the email step fails.
- Use each participant's own corporate mailbox as the recipient when company policy permits. Otherwise, provide a dedicated internal test mailbox.
- Skip the controlled failure test when no safe failure-test value is approved.
- Participants leave the agent as a draft. All agent validation occurs in the Copilot Studio **Test** pane, with no channel configuration.
- User-interface labels can vary by tenant release. Preserve the required trigger, actions, fields, security settings, and action order even when the labels differ slightly.
