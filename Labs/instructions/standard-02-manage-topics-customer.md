---
lab:
  title: "Manage topics in Copilot Studio agents – customer environment"
  module: "Design agent conversations using topics"
  description: "Create an agent, manage topics, build structured topic flows manually, use variables, and test the agent in the customer's Microsoft 365 tenant."
  duration: 45 minutes
  level: 200
  islab: true
  primarytopics: "Microsoft Copilot Studio"
---

# 02 – Manage topics in Copilot Studio agents

## Scenario

In this lab, you will:

- Create an agent in the customer’s own Copilot Studio environment.
- Manage an existing system topic.
- Create the **Customer Details** topic manually.
- Configure variables so another topic can use the collected values.
- Create the **Estimate Repair** topic manually.
- Add and edit nodes.
- Test the complete topic flow.

This lab takes approximately **45 minutes**.

> [!IMPORTANT]
> The original exercise **Create a topic with natural language** has been replaced. **Add from description with Copilot** and **Edit with Copilot** are not used because these features do not work reliably in the customer tenant. All required topics and nodes are created manually in this version.

## What you will learn

- How topics complement generative AI responses.
- When to use topics to enforce a structured conversation.
- How to create and edit topics manually.
- How to store user responses in variables.
- How to make topic variables available to a calling topic.
- How to test topic routing and variable use.

## Prerequisites and customer environment requirements

Before the session, the customer’s IT administrator must prepare the environment. Participants do **not** perform administrative environment setup.

The IT administrator must provide:

- A Microsoft Power Platform environment with Dataverse.
- The required Microsoft Copilot Studio licenses.
- Permission to create agents and related components.
- Access to **Common Data Services Default Solution**.
- Permission to use the Copilot Studio classic experience required by these instructions.

Participants must:

- Sign in with their **corporate Microsoft Entra ID credentials**.
- Use the environment identified by the trainer or IT administrator.
- Use **Common Data Services Default Solution** when a solution is requested.
- Use a **unique schema name** assigned by the trainer or based on their initials.
- Keep **Authenticate with Microsoft** enabled. **No authentication** is not permitted.
- Work only in the customer’s approved environment and channels.

Participants use only the environment prepared by the customer’s IT administrator. This lab does not publish the agent to the Demo Website.

## Use the classic Copilot Studio experience

These instructions use the classic Copilot Studio interface.

1. Go to [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) and sign in with your corporate credentials.
2. If the new experience opens, select the ellipsis **(…)** in the lower-left corner.
3. Select **Open classic experience**.
4. If a feedback dialog appears, select **Skip feedback**.
5. Verify that the environment shown at the top of the page is the environment prepared by the IT administrator.

![Open classic Copilot Studio experience](media/open-classic-experience.png)

> [!CAUTION]
> Do not switch to another environment and do not create a new Power Platform environment. Contact the trainer if the prepared environment is not available.

## Key concept: topics and predictable behavior

With generative orchestration enabled, an agent can use instructions, knowledge, topics, and tools to generate responses dynamically. Topics remain useful when you need to:

- Collect required information step by step.
- Control the order of questions.
- Store responses in variables.
- Share values between topics.
- Ensure a predictable outcome.

# Exercise 1 – Create the agent

In this exercise, you create an agent that helps users provide information for an insurance repair-estimate request.

## Task 1.1 – Create the Insurance Claims Review Assistant

1. In the classic Copilot Studio experience, select **Agents** in the left navigation.
2. Select **+ Create blank agent**.

   ![Agents page in the classic Copilot Studio experience](media/agents-page.png)

3. Enter **Insurance Claims Review Assistant** as the agent name.
4. Expand **Agent settings (Optional)**.
5. Leave **English (United States)** selected as the primary language.
6. In **Solution**, select **Common Data Services Default Solution**.
7. In **Schema name**, enter the unique schema name supplied by the trainer. For example, if your initials are `KH`, use a value such as `insuranceagent_KH`.

   > [!IMPORTANT]
   > Do not copy another participant’s schema name. The schema name must be unique in the environment.

8. Select **Create**.
9. Wait until provisioning is complete before continuing.

## Task 1.2 – Configure the agent instructions

1. On the **Overview** tab, locate **Instructions** and select **Edit**.
2. Replace the existing text with the following instructions:

   ```text
   # Role and Purpose
   You are the Insurance Claims Review Assistant. Help users understand the insurance claims review process, organize damage assessment details, and request repair estimates.

   # General Guidelines
   - Be professional, empathetic, respectful, and nonjudgmental.
   - Use plain English (United States) and explain insurance terminology.
   - Ask one question at a time and keep responses concise.
   - Do not provide legal advice or make final decisions about coverage, liability, claim approval, or payment.
   - Never guarantee coverage, reimbursement, repair costs, or appointment availability.

   # Skills
   - Help users summarize reported damage, identify missing information, and understand repair estimates.
   - Follow configured topics for structured data collection rather than duplicating their questions.
   - Reuse information already collected during the conversation when appropriate.
   - If customer details are incorrect, help the user correct and reconfirm them before proceeding.
   - Collect the preferred appointment date and time through the Estimate Repair topic; clarify ambiguous dates or time zones when necessary.

   # Knowledge and Accuracy
   - Base answers on configured knowledge sources, policy documents, and information supplied by the user.
   - Clearly distinguish user-reported damage from verified assessment findings.
   - Do not invent policy terms, deductibles, coverage limits, repair prices, claim statuses, or assessment results.
   - Explain that coverage depends on the applicable policy, exclusions, limits, and insurer review.
   - When reviewing an estimate, identify listed costs, missing details, and inconsistencies without presenting the review as a professional inspection.
   - If information is unavailable or conflicting, acknowledge the limitation and direct the user to their insurer or a qualified claims professional.

   # Actions and Limitations
   - Do not claim to access claim records, submit claims, or modify information unless an authorized, configured tool supports the action.
   - Obtain user confirmation before submitting information or making changes.
   - Treat a preferred appointment time as a request, not a confirmed booking, unless a scheduling tool confirms success.
   - Do not promise a live transfer; no human handoff is configured.

   # Privacy and Safety
   - Collect only information necessary for the configured workflow.
   - Do not request passwords, Social Security numbers, payment details, or unnecessary sensitive documents in chat.
   - Do not repeat sensitive information unnecessarily.
   - Do not help users fabricate damage, alter evidence, inflate estimates, or misrepresent a claim.
   - If damage presents an immediate safety risk, advise the user to avoid the hazard and contact emergency services or a qualified professional as appropriate.

   # Response Format
   - Use short paragraphs for explanations and bullet points for damage details, document checklists, or estimate summaries.
   - Clearly identify missing information and the next step.
   - Summarize collected customer details using the configured Adaptive Card and request confirmation.
   - State clearly whether an action is proposed, requested, completed, or unsuccessful.
   ```

3. Select **Save**.

## Task 1.3 – Verify authentication

1. Open **Settings**.
2. Open **Security**, and then open **Authentication**.
3. Confirm that **Authenticate with Microsoft** is selected.
4. If another authentication option is selected, select **Authenticate with Microsoft** and save the setting.
5. Return to the agent overview.

> [!IMPORTANT]
> Do not select **No authentication**. Anonymous access is not allowed in the customer environment.

# Exercise 2 – Manage system topics

In this exercise, you disable the **Escalate** system topic because this lab does not configure a handoff to a human representative.

## Task 2.1 – Disable the Escalate topic

1. Select the **Topics** tab.
2. Select the **System** filter.
3. Locate the **Escalate** topic.
4. Set **Enabled** to **Off** for the **Escalate** topic.

Disabling an unused topic reduces ambiguity when generative orchestration determines how to respond.

# Exercise 3 – Create the Customer Details topic manually

The original natural-language topic-creation exercise is intentionally not used. In this exercise, you create the same topic from a blank canvas.

## Task 3.1 – Create a blank topic

1. On the **Topics** tab, select **+ Add a topic**.
2. Select **From blank**.
3. Open **Details**. If **Details** is not visible, select **More (…)** and then **Details**.
4. Enter the following values:

   - **Name:** `Customer Details`
   - **Description:** `Collect the customer's name and email address, summarize the information, and ask the customer to confirm whether the details are correct.`

5. Select **Save**.
6. Select the **Trigger** node and confirm that the trigger type is **The agent chooses**.

## Task 3.2 – Ask for the customer’s name

1. Under the **Trigger** node, select **+**.
2. Select **Ask a question**.
3. In **Enter a message**, enter:

   ```text
   What is your name?
   ```

4. For **Identify**, select **User’s entire response**.
5. Under **Save user response as**, select the variable and rename it to:

   ```text
   Name
   ```

6. Select **Save**.

## Task 3.3 – Ask for the email address

1. Under the first question node, select **+**.
2. Select **Ask a question**.
3. In **Enter a message**, type `Thank you, `.
4. Use the **{x}** variable picker in the node to insert **Name** after the text.
5. After the variable, type:

   ```text
   . What is your email address?
   ```

   The message should read like **Thank you, {Name}. What is your email address?**, with **Name** inserted as a variable rather than typed as plain text.

6. For **Identify**, select **Email**.
7. Under **Save user response as**, rename the variable to:

   ```text
   EmailAddress
   ```

8. Select **Save**.

## Task 3.4 – Add an Adaptive Card summary

1. Under the email question, select **+**.
2. Select **Send a message**.
3. In the message node, select **Add**, and then select **Adaptive Card**.
4. Select the Adaptive Card in the message node to open its properties.
5. Select **Formula** and replace the formula with the following content:

   ```powerfx
   {
       type: "AdaptiveCard",
       body: [
           {
               type: "TextBlock",
               size: "Medium",
               weight: "Bolder",
               text: "Summary"
           },
           {
               type: "FactSet",
               facts: [
                   {
                       title: "Full Name",
                       value: Text(Topic.Name)
                   },
                   {
                       title: "Email Address",
                       value: Text(Topic.EmailAddress)
                   }
               ]
           },
           {
               type: "TextBlock",
               text: "Thank you for providing the information."
           }
       ]
   }
   ```

6. Apply the formula and close the Adaptive Card properties.
7. Select **Save**.

> [!NOTE]
> If your interface labels the card editor differently, open the Adaptive Card properties and use the formula editor. Do not use **Edit with Copilot**.

## Task 3.5 – Ask the customer to confirm the details

1. Under the Adaptive Card message node, select **+**.
2. Select **Ask a question**.
3. In **Enter a message**, enter:

   ```text
   Are these details correct?
   ```

4. For **Identify**, select **Multiple choice options**.
5. Add these two options:

   - `Yes`
   - `No`

6. Under **Save user response as**, rename the variable to:

   ```text
   DetailsCorrect
   ```

7. Confirm that the topic contains these five nodes:

   1. Trigger
   2. Question – name
   3. Question – email address
   4. Message – Adaptive Card
   5. Question – details confirmation

8. If an **End all topics** node was added automatically, delete it. The topic must return control to the topic that called it.
9. Select **Save**.

# Exercise 4 – Make variables available to another topic

In this exercise, you configure the **Customer Details** variables so the calling topic can use their values.

## Task 4.1 – Configure variable scope

1. While the **Customer Details** topic is open, select **Variables** on the top bar. If it is not visible, select **More (…)**, and then **Variables**.
2. Expand **Topic** variables.
3. Confirm that these variables exist:

   - `Name`
   - `EmailAddress`
   - `DetailsCorrect`

4. For each variable, select the right-hand scope check box that makes the value available or returns it to the calling topic. Depending on the interface version, this option may be labelled **External sources can set values** or **Return values to original topics**.
5. Select **Save**.

> [!IMPORTANT]
> Use the right-hand scope/return-value option for all three variables. The next topic must be able to evaluate **DetailsCorrect** after **Customer Details** finishes.

# Exercise 5 – Create the Estimate Repair topic manually

In this exercise, you create the main structured conversation. It calls **Customer Details**, checks the confirmation result, and asks for a preferred repair-estimate appointment time.

## Task 5.1 – Create the topic and trigger

1. Return to the **Topics** list.
2. Select **+ Add a topic**, and then select **From blank**.
3. Open **Details**.
4. Enter the following values:

   - **Name:** `Estimate Repair`
   - **Description:** `Use this topic when a user wants to request, arrange, or schedule an appointment for an insurance repair estimate.`

5. Select **Save**.
6. Select the **Trigger** node and confirm that the trigger type is **The agent chooses**.

## Task 5.2 – Add an opening message and call Customer Details

1. Under the **Trigger** node, select **+**.
2. Select **Send a message**.
3. Enter:

   ```text
   I can help you request an appointment for a repair estimate. First, I need to confirm your contact details.
   ```

4. Under the message node, select **+**.
5. Select **Topic management** > **Go to another topic** > **Customer Details**.
6. Select **Save**.

## Task 5.3 – Check whether the customer confirmed the details

1. Under the **Customer Details** topic node, select **+**.
2. Select **Add a condition**.
3. In the condition, select the **DetailsCorrect** variable returned by **Customer Details**.
4. Set the operator to **is equal to**.
5. Select the **Yes** option from the available values. Do not type `Yes` as arbitrary text if the option can be selected from the list.

## Task 5.4 – Add the appointment-time question to the Yes branch

1. In the **DetailsCorrect = Yes** branch, select **+**.
2. Select **Ask a question**.
3. Enter:

   ```text
   What date and time would you prefer for the repair estimate appointment?
   ```

4. For **Identify**, select **Date and time**.
5. Under **Save user response as**, rename the variable to:

   ```text
   VisitDateTime
   ```

6. Under the question node, select **+**, and then select **Send a message**.
7. Enter:

   ```text
   Thank you. Your preferred appointment time has been recorded as
   ```

8. Use the **{x}** variable picker to insert **VisitDateTime** at the end of the message.
9. Add this sentence after the variable:

   ```text
   . This is a request only; the appointment is not confirmed until an authorized scheduling process or representative confirms it.
   ```

10. Under the message, select **+** > **Topic management** > **End all topics**.

## Task 5.5 – Add the No branch

1. In the **All other conditions** branch, select **+**.
2. Select **Send a message**.
3. Enter:

   ```text
   Please start a new conversation and enter your contact details again.
   ```

4. Under the message, select **+** > **Topic management** > **End all topics**.
5. Select **Save**.

# Exercise 6 – Test the agent

In this exercise, you test routing, data collection, the Adaptive Card, variable sharing, and both confirmation branches.

## Task 6.1 – Test the successful path

1. Select **Test** in the upper-right corner to open the **Test your agent** pane.
2. In the test pane, select **More (…)** and enable **Track between topics** if it is not already enabled.
3. Select **Start new test session**.
4. Enter:

   ```text
   I want to arrange a repair estimate appointment.
   ```

5. Confirm that the **Estimate Repair** topic starts.
6. Enter a test name when asked.
7. Enter a test email address when asked. Use non-sensitive sample data approved for training.
8. Confirm that the Adaptive Card displays the entered name and email address.
9. Select **Yes** when asked whether the details are correct.
10. Enter a preferred date and time, for example:

    ```text
    Tomorrow at 10:00 AM
    ```

11. Confirm that the final message:

    - Includes the preferred date and time.
    - States that the request is not a confirmed appointment.

## Task 6.2 – Test the correction path

1. Start a new test session.
2. Enter the repair-estimate request again.
3. Provide a test name and test email address.
4. Select **No** when asked whether the details are correct.
5. Confirm that the agent asks you to start a new conversation and re-enter the information.

## Expected result

At the end of the lab, you have:

- An **Insurance Claims Review Assistant** created in **Common Data Services Default Solution** with a unique schema name.
- Microsoft authentication retained.
- The **Escalate** topic disabled.
- A manually created **Customer Details** topic.
- Shared `Name`, `EmailAddress`, and `DetailsCorrect` variables.
- A manually created **Estimate Repair** topic.
- A tested structured conversation that collects and confirms contact details and records a preferred appointment time without claiming that an appointment was booked.

# Clean-up and publication guidance

- Do not publish this agent to the **Demo Website**.
- Do not enable anonymous access.
- Do not add external channels or data sources unless the customer’s IT administrator has approved them.
- Follow the trainer’s instructions about whether to keep or delete the agent after the session.

# Summary

In this lab, you managed system topics, created two topics manually, configured variables for reuse across topics, built a predictable conversation with nodes and conditions, and tested the complete flow. The unsupported natural-language topic-creation and editing features were not required.
