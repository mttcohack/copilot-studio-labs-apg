---
lab:
  title: Manage knowledge in Copilot Studio agents in a corporate environment
  module: Ground agents with knowledge sources
  description: Create an expense-claims agent, connect administrator-prepared Dataverse data and approved knowledge sources, configure generative AI, and publish the agent for authenticated corporate use.
  duration: 60 minutes
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
    - Microsoft Dataverse
    - Knowledge
---

# Manage knowledge in Copilot Studio agents in a corporate environment

## Scenario

In this lab, you create an **Expense Claims Assistant** in the customer's own Power Platform environment. The agent uses an expense-policy document, an optional approved public website, and an administrator-prepared Dataverse table as knowledge sources.

The original table-generation exercise is replaced with a validation exercise. The customer's IT administrator creates and seeds the Dataverse table before the session; participants verify that they can read the prepared data and then use it as an agent knowledge source.

In this lab, you will:

- Verify the corporate environment and the administrator-prepared **Expenses** table.
- Create an agent in **Common Data Services Default Solution**.
- Configure the agent to require Microsoft authentication.
- Upload an expense-policy document as a knowledge source.
- Optionally add an IT-approved public website as a knowledge source.
- Add the prepared Dataverse table as a knowledge source.
- Configure and test generative AI behavior.
- Publish the agent for authenticated corporate use in Microsoft Teams, subject to company policy.

This lab takes approximately **60 minutes** to complete.

## What you will learn

- How to add document, website, and Dataverse knowledge sources to an agent.
- How to use an administrator-prepared Dataverse table when participant table creation is unavailable.
- How to configure generative orchestration and generative-answer behavior.
- How to test source grounding and authenticated access.

## High-level lab steps

1. Verify the prepared corporate environment and Dataverse data.
2. Create and secure an agent.
3. Add and configure knowledge sources.
4. Configure generative AI.
5. Test and publish the agent.

## Corporate environment requirements

### Participant requirements

Each participant must have:

- A corporate Microsoft Entra ID work account.
- Access to Microsoft Copilot Studio in the customer tenant.
- Access to the Power Platform environment identified by the instructor or IT administrator.
- Permission to create an agent in **Common Data Services Default Solution**.
- Read access to the administrator-prepared **Expenses** Dataverse table and its sample rows.
- Permission to upload the supplied lab document as a knowledge source.
- Permission to publish the agent and use Microsoft Teams if publication is included in the session.

> [!IMPORTANT]
> Sign in only with your corporate account. Do not create a separate account, environment, or tenant for this lab.

### IT administrator preparation

Before the session, the customer's IT administrator must:

1. Select or create a corporate Power Platform environment with Dataverse enabled.
2. Ensure that **Common Data Services Default Solution** is available.
3. Assign the required Copilot Studio license and environment security roles to each participant.
4. Create the **Expenses** Dataverse table described in [Appendix A](#appendix-a---it-administrator-preparation).
5. Load the synthetic sample rows from [Appendix A](#appendix-a---it-administrator-preparation).
6. Grant participants read access to the table and its rows.
7. Confirm that Dataverse knowledge sources are permitted in Copilot Studio.
8. Confirm which external websites, if any, are approved as knowledge sources.
9. Confirm whether participants may publish or add agents to Microsoft Teams.

> [!IMPORTANT]
> Participants do not create the Dataverse table during the lab. If the prepared table or sample rows are unavailable, stop and contact the instructor or IT administrator. Do not substitute production or personal expense data.

## Naming convention

To prevent conflicts in the shared environment, replace `<unique-id>` with your initials plus a short number supplied by the instructor. For example, if your identifier is `CS07`, use:

- Agent name: `Expense Claims Assistant CS07`
- Schema name: `expenseagentCS07`

Do not reuse another participant's name or schema name.

## Exercise 1 - Verify the prepared Dataverse table

In this exercise, you confirm that you are in the correct corporate environment and can read the table prepared by the IT administrator.

### Task 1.1 - Sign in and select the corporate environment

1. In a web browser, go to the **Power Apps maker portal** at <https://make.powerapps.com/>.
2. Sign in with your corporate Microsoft Entra ID credentials.
3. In the environment selector, choose the environment identified by the instructor or IT administrator.
4. Confirm the environment name with the instructor before continuing.

> [!CAUTION]
> Do not work in the default personal environment or another production environment unless the IT administrator explicitly selected it for this lab.

### Task 1.2 - Verify the Expenses table

1. In the left navigation, select **Tables**.
2. Search for and open the **Expenses** table prepared by the IT administrator.
3. Confirm that the table contains these columns:

   | Display name | Expected data type |
   |---|---|
   | Expense Title | Text; primary name column |
   | Expense Type | Choice |
   | Expense Date | Date only |
   | Submission Date | Date only |
   | Approved Date | Date only; optional |
   | Amount Requested | Currency |
   | Amount Approved | Currency; optional |
   | Expense Status | Choice |

4. Open the table's **Data** area.
5. Confirm that the synthetic sample rows from Appendix A are visible.
6. Verify at least one row from each expense type: **Accommodation**, **Meals**, **Entertainment**, and **Travel**.
7. Do not add, modify, or delete rows unless the instructor explicitly asks you to do so.

> [!NOTE]
> The table's publisher prefix or internal schema names can differ from the display names. Use the **Expenses** display name in later steps.

### Task 1.3 - Record the prepared resource names

Record the following values for use later in the lab:

| Item | Value |
|---|---|
| Corporate environment | |
| Dataverse table display name | Expenses |
| Solution for the agent | Common Data Services Default Solution |
| Your unique identifier | |

## Exercise 2 - Create and secure an agent

In this exercise, you create the Expense Claims Assistant in the prepared corporate environment and require Microsoft authentication.

### Task 2.1 - Create the agent

1. Go to <https://copilotstudio.microsoft.com/>.
2. Sign in with the same corporate Microsoft Entra ID account used in Exercise 1.
3. Confirm that the corporate environment from Task 1.3 is selected.
4. Select **Agents** in the left navigation.
5. Select **New agent** or **Create blank agent**, depending on the interface shown in your tenant.
6. For **Name**, enter:

   ```text
   Expense Claims Assistant <unique-id>
   ```

7. Open **Agent settings** or **Advanced settings** during creation.
8. Keep **English (United States)** as the primary language unless the instructor specifies another language.
9. For **Solution**, select **Common Data Services Default Solution**.
10. For **Schema name**, enter:

    ```text
    expenseagent<unique-id>
    ```

11. Verify that the schema name is unique and contains no spaces.
12. Select **Create**.
13. Wait until the agent is provisioned before continuing.

### Task 2.2 - Configure agent instructions

1. On the agent's **Overview** page, locate **Instructions** and select **Edit**.
2. Replace the existing content with the following instructions:

   ```text
   # Role and purpose
   You are the Expense Claims Assistant. Help employees understand expense policies, prepare expense claims, and interpret the available synthetic expense-claim data.

   # General guidelines
   - Be professional, helpful, and respectful.
   - Use plain English and explain unfamiliar terms.
   - Ask one clarifying question at a time when necessary.
   - Do not provide legal or tax advice.
   - Do not guarantee claim approval, reimbursement amounts, or payment dates.

   # Knowledge and accuracy
   - Use the configured expense-policy document for company-policy questions.
   - Use the Expense Claims data knowledge source for questions about recorded claims, amounts, dates, categories, and statuses.
   - Recognize "expense label" and "expense category" as synonyms for Expense Type.
   - Explain incidental expenses as minor, necessary business costs in addition to a primary expense, such as tips or fees.
   - If a public tax-guidance source is enabled, distinguish tax guidance from company reimbursement policy.
   - Cite supporting knowledge sources when citations are available.
   - Do not invent policy limits, deadlines, receipt requirements, claim records, or exchange rates.
   - If information is unavailable, sources conflict, or a source is not ready, explain the limitation rather than guessing.

   # Working with expense data
   - Distinguish Amount Requested from Amount Approved.
   - If a request for totals does not identify an amount field, ask which field the user wants.
   - State the amount field, currency, date range, and status filters used when those values are available.
   - Do not combine different currencies without a supported conversion rate and date.
   - Do not present totals from partially retrieved records as complete totals.
   - Distinguish Submitted, Evaluating, Approved, and Rejected statuses without inferring an unrecorded decision or payment.

   # Actions and limitations
   - Treat knowledge sources as read-only information sources.
   - Do not claim to submit, approve, reject, update, or pay a claim unless an authorized tool supports that action.
   - If a request cannot be completed, explain the limitation and the appropriate next step.

   # Privacy and integrity
   - Request only the information needed to answer the question.
   - Do not request passwords, full payment-card numbers, or bank-account details in chat.
   - Share claim information only within the authenticated user's authorized access.
   - Do not help fabricate receipts, conceal duplicate claims, inflate expenses, or bypass approval requirements.

   # Response format
   - Give a direct answer followed by essential supporting details.
   - Use numbered steps for procedures, bullets for requirements, and tables for comparisons or category totals.
   - Clearly separate policy guidance, recorded claim facts, and calculations.
   ```

3. Select **Save**.

### Task 2.3 - Require Microsoft authentication

1. Open **Settings** for the agent.
2. Open **Security**, and then select **Authentication**.
3. Select **Authenticate with Microsoft**.
4. Do not select an anonymous or unauthenticated option.
5. Save the authentication setting.
6. If Copilot Studio asks you to publish the agent for the change to take effect, acknowledge the message; publication is completed in Exercise 5.

> [!IMPORTANT]
> Corporate authentication is mandatory for this lab. If **Authenticate with Microsoft** is unavailable, stop and contact the IT administrator.

## Exercise 3 - Ground the agent with knowledge

In this exercise, you add the approved knowledge sources to the agent.

### Task 3.1 - Add the expense-policy document

1. In a new browser tab, download the fictional expense-policy document from:

   <https://raw.githubusercontent.com/MicrosoftLearning/mslearn-copilotstudio/main/expenses/Expenses_Policy.docx>

2. Return to the Copilot Studio tab and open your agent.
3. Select the **Knowledge** tab.
4. Select **+ Add knowledge**.
5. In **Upload file**, select or browse for `Expenses_Policy.docx`.
6. Select **Add to agent**.
7. Wait for the upload to be accepted.

> [!NOTE]
> File indexing can take 10 minutes or longer. Continue with the next tasks and return to the status later.

### Task 3.2 - Add an approved public website, if permitted

Complete this task only if the instructor confirms that the website is approved in the customer tenant.

1. In the agent, select **Knowledge**.
2. Select **+ Add knowledge**.
3. Select **Public websites**.
4. Enter:

   ```text
   https://www.irs.gov/publications/p463
   ```

5. Select **Add**.
6. For **Name**, enter:

   ```text
   Travel, Gift, and Car Expenses | Internal Revenue Service
   ```

7. For **Description**, enter:

   ```text
   Public tax guidance about travel, gift, and car expenses. This source does not replace the company's expense policy.
   ```

8. Select **Add to agent**.

> [!NOTE]
> If public websites are not approved, skip this task. The remaining lab steps work with the uploaded document and Dataverse table. In the test tasks, omit the prompt that specifically targets the public website.

### Task 3.3 - Add the prepared Dataverse table

1. In the agent, select **Knowledge**.
2. Select **+ Add knowledge**.
3. Select **Dataverse**.
4. Search for **Expenses**.
5. Select the administrator-prepared **Expenses** table in the corporate environment.
6. Verify the table name and environment before continuing.
7. Select **Add to agent**.

> [!CAUTION]
> Do not select a production expense table with real employee data. Use only the synthetic training table identified by the IT administrator.

### Task 3.4 - Configure the Dataverse knowledge source

1. In the agent, select the **Knowledge** tab.
2. On the **Expenses** Dataverse knowledge source, select the ellipsis (**⋮**), and then select **Edit**.
3. On the **Details** tab, set **Name** to:

   ```text
   Expense Claims data
   ```

4. If the **Synonyms** tab is available, open it.
5. In the **Expense Type** row, add these synonyms:

   - `Expense label`
   - `Expense category`

6. If the **Glossary** tab is available, add this entry:

   | Field | Value |
   |---|---|
   | Term | Incidental expenses |
   | Description | Minor, necessary business costs that arise in addition to a primary expense, such as tips or fees. |

7. Select **Save**.

> [!NOTE]
> Synonym and glossary controls can vary by tenant and release. If a control is unavailable, keep the equivalent wording in the agent instructions from Task 2.2 and continue.

### Task 3.5 - Check knowledge-source status

1. Select the **Knowledge** tab.
2. Verify that **Expense Claims data** is available and does not show an error.
3. Check the status of `Expenses_Policy.docx`.
4. If the file status is **In progress**, wait a few minutes and refresh the page.
5. Continue when the file status is **Ready**.
6. If the approved website was added, confirm that it is also ready before testing it.

### Task 3.6 - Test grounding

1. Open the **Test** pane.
2. If available, turn on **Show activity map when testing**.
3. Start a new test session.
4. Enter:

   ```text
   What can I claim for expenses?
   ```

5. Confirm that the response uses the expense-policy document and includes source grounding or citations.
6. Start a new test session.
7. Enter:

   ```text
   Using only the Expense Claims data, what is the total Amount Requested for each Expense Type? Use all available sample rows and show the result as a table.
   ```

8. Compare the result with the expected values:

   | Expense Type | Expected Amount Requested total |
   |---|---:|
   | Accommodation | 600.00 |
   | Meals | 210.00 |
   | Entertainment | 360.00 |
   | Travel | 495.00 |

9. Confirm that the response identifies **Amount Requested** and uses the environment's configured currency.
10. Start a new test session.
11. Enter:

    ```text
    Using only the Expense Claims data, list the rejected claims and show Expense Title, Expense Type, Amount Requested, and Expense Status.
    ```

12. Confirm that the response identifies `Client dinner` as rejected and does not treat the claim as approved or paid.
13. If the approved public website was added, start a new test session and enter:

    ```text
    According to IRS Publication 463, what guidance is available about incidental expenses? Keep tax guidance separate from company reimbursement policy.
    ```

14. Confirm that the response distinguishes the public tax source from the corporate policy document.

> [!TIP]
> If the totals do not match, first verify that all eight sample rows are visible to your account. Then start a new test session and repeat the prompt with **Amount Requested** explicitly stated.

## Exercise 4 - Configure generative AI settings

### Task 4.1 - Configure agent knowledge settings

1. Open **Settings** for the agent.
2. Confirm that generative or dynamic orchestration is enabled.
3. In **Knowledge** settings, set **Allow ungrounded responses** to **Off**.
4. Set **Use information from the Web** or the equivalent general web-search setting to **Off**.
5. Select **Save**.
6. Close settings.
7. Repeat the first three prompts from Task 3.6.
8. Confirm that the agent uses only the knowledge sources configured for the agent.

> [!NOTE]
> Disabling general web search does not remove a specific website that was intentionally added as an approved knowledge source. The IT administrator's data and responsible-AI policies remain authoritative.

### Task 4.2 - Configure the Conversational boosting topic

1. Select the **Topics** tab.
2. Filter the list to show **System** topics.
3. Open **Conversational boosting**.
4. If a setup dialog appears, review it and select **Done**.
5. Select the **Create generative answers** node.
6. Under **Data sources**, select **Edit**.
7. Enable **Search only selected sources**, if this setting is available.
8. Select the approved sources for this lab:

   - `Expenses_Policy.docx`
   - **Expense Claims data**
   - The approved public website, only if Task 3.2 was completed

9. Ensure that unrestricted public web search is not selected.
10. Save the topic.
11. Run the grounding tests from Task 3.6 again.

## Exercise 5 - Publish for authenticated corporate use

### Task 5.1 - Final security and resource check

Before publishing, confirm each item:

- The agent is in the correct corporate environment.
- The agent is stored in **Common Data Services Default Solution**.
- The agent name and schema name contain your unique identifier.
- Authentication is set to **Authenticate with Microsoft**.
- The configured Dataverse source is the synthetic **Expenses** training table.
- The file knowledge source is ready.
- Only IT-approved external knowledge sources are enabled.
- General web search and ungrounded responses are disabled.

### Task 5.2 - Publish the agent

1. Select **Publish**.
2. Confirm the publication when prompted.
3. Wait for Copilot Studio to report that publication completed successfully.
4. Test the published agent with this prompt:

   ```text
   What documents do I need for an expense claim?
   ```

5. Confirm that the response is grounded in the configured expense-policy document.

### Task 5.3 - Make the agent available in Microsoft Teams, if approved

Complete this task only if the instructor or IT administrator confirms that participants may add or submit agents to Microsoft Teams.

1. In Copilot Studio, open **Channels**.
2. Select **Microsoft Teams and Microsoft 365 Copilot** or the equivalent Microsoft Teams channel shown in your tenant.
3. Select **Add channel** or **Open agent**.
4. Follow the tenant's approved process:

   - Add the agent directly if your account has permission, or
   - Submit the agent for administrator approval if required.

5. In Microsoft Teams, sign in with your corporate account.
6. Open the agent and confirm that Microsoft authentication is required.
7. Test the agent with:

   ```text
   Using the Expense Claims data, show the Amount Requested for all Travel claims.
   ```

8. Confirm that only the synthetic training records are returned.

> [!IMPORTANT]
> Do not configure or use a demo website or anonymous channel. If Microsoft Teams publication is not approved, stop after Task 5.2.

## Exercise 6 - Review and clean up

### Task 6.1 - Review the completed configuration

Confirm that you completed the following:

- Verified the IT-admin-prepared **Expenses** table instead of creating a table.
- Created a uniquely named agent in **Common Data Services Default Solution**.
- Required **Authenticate with Microsoft**.
- Added the expense-policy document.
- Added only approved external knowledge sources.
- Added and configured the prepared Dataverse table.
- Tested document and Dataverse grounding.
- Disabled ungrounded responses and unrestricted web search.
- Published the agent only through an approved corporate channel.

### Task 6.2 - Clean up participant-created resources

Follow the instructor's direction. Depending on the customer's retention policy, you may be asked to:

1. Unpublish or remove the agent from Microsoft Teams.
2. Delete your uniquely named agent.
3. Remove locally downloaded copies of `Expenses_Policy.docx`.

Do not delete the shared **Expenses** table, its rows, the corporate environment, or other participants' agents.

# Appendix A - IT administrator preparation

This appendix is for the customer's IT administrator. Complete it before participants begin the lab.

## A.1 - Create the Expenses table manually

1. Go to <https://make.powerapps.com/> and sign in with an authorized corporate administrator or maker account.
2. Select the corporate environment for the lab.
3. Open **Common Data Services Default Solution**.
4. Create a new table with these settings:

   | Setting | Value |
   |---|---|
   | Display name | Expenses |
   | Plural name | Expenses |
   | Primary column display name | Expense Title |
   | Ownership | Organization, if consistent with the customer's governance policy |

5. Add the following columns:

   | Display name | Data type | Configuration |
   |---|---|---|
   | Expense Type | Choice | Accommodation; Meals; Entertainment; Travel |
   | Expense Date | Date and time | Date only |
   | Submission Date | Date and time | Date only |
   | Approved Date | Date and time | Date only; optional |
   | Amount Requested | Currency | Required |
   | Amount Approved | Currency | Optional |
   | Expense Status | Choice | Submitted; Evaluating; Approved; Rejected |

6. Save and publish the table.
7. Confirm that the table is searchable and available for Dataverse knowledge in Copilot Studio.

> [!NOTE]
> Publisher prefixes and internal schema names are determined by the corporate environment. The participant instructions rely on display names.

## A.2 - Load synthetic sample data

Add the following eight synthetic rows. Use the environment's base currency for both currency columns.

| Expense Title | Expense Type | Expense Date | Submission Date | Approved Date | Amount Requested | Amount Approved | Expense Status |
|---|---|---|---|---|---:|---:|---|
| Hotel conference stay | Accommodation | 2026-01-12 | 2026-01-14 | 2026-01-16 | 420.00 | 400.00 | Approved |
| Regional office hotel | Accommodation | 2026-02-03 | 2026-02-04 | 2026-02-06 | 180.00 | 180.00 | Approved |
| Team workshop meals | Meals | 2026-01-20 | 2026-01-21 | 2026-01-23 | 85.00 | 75.00 | Approved |
| Customer-site meals | Meals | 2026-02-10 | 2026-02-11 | | 125.00 | | Evaluating |
| Partner event tickets | Entertainment | 2026-01-25 | 2026-01-26 | 2026-01-30 | 200.00 | 150.00 | Approved |
| Client dinner | Entertainment | 2026-02-14 | 2026-02-15 | 2026-02-18 | 160.00 | 0.00 | Rejected |
| Rail travel to conference | Travel | 2026-01-11 | 2026-01-14 | 2026-01-16 | 350.00 | 340.00 | Approved |
| Local transport | Travel | 2026-02-09 | 2026-02-10 | | 145.00 | | Submitted |

Expected **Amount Requested** totals:

| Expense Type | Total |
|---|---:|
| Accommodation | 600.00 |
| Meals | 210.00 |
| Entertainment | 360.00 |
| Travel | 495.00 |

## A.3 - Configure access

1. Assign each participant a security role that permits:

   - Use of Copilot Studio in the lab environment.
   - Creation of agent components in **Common Data Services Default Solution**.
   - Read access to the **Expenses** table and its sample rows.
   - Read access to metadata required to add the table as a knowledge source.

2. Do not grant delete or customization privileges beyond what the lab requires.
3. Verify access with a participant-equivalent test account.
4. Confirm that the test account can:

   - See all eight sample rows.
   - Create a uniquely named agent.
   - Select the **Expenses** table as a Dataverse knowledge source.
   - Use **Authenticate with Microsoft**.
   - Publish to the approved corporate channel or submit for approval.

## A.4 - Pre-session validation checklist

- [ ] Corporate Power Platform environment selected
- [ ] Dataverse enabled
- [ ] **Common Data Services Default Solution** available
- [ ] **Expenses** table created and published
- [ ] Eight synthetic sample rows loaded
- [ ] Participant read access validated
- [ ] Copilot Studio access validated
- [ ] Dataverse knowledge-source capability validated
- [ ] Approved external knowledge sources confirmed
- [ ] Microsoft authentication available
- [ ] Microsoft Teams publication policy confirmed
