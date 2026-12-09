---
lab:
  title: 'Create agents with Copilot Studio with the standard harness'
  module: 'Create agents in Microsoft Copilot Studio'
  description: 'In this exercise, you will access the Microsoft Copilot Studio portal, select the appropriate environment, and create a new agent.'
  duration: '45 minutes'
  level: '200'
  islab: true
  primarytopics:
    - 'Microsoft Copilot'
    - 'Microsoft Copilot Studio'
---

# Create agents with Copilot Studio with the standard harness

## Scenario

### In this exercise, you will:

- Create an agent from a template
- Create and name an agent
- Define how the agent should behave using instructions
- Add a public website as a knowledge source
- Configure Microsoft authentication
- Publish the agent in Copilot Studio

This exercise will take approximately **45** minutes to complete.

## What you will learn

- How to create an agent from a template
- How to create an agent using natural language
- How agent instructions influence generative behavior
- How Generative AI answers use configured knowledge sources
- How to require users to authenticate with Microsoft
- How to publish an agent without enabling or using the Demo website

## High-level lab steps

- Create an agent from a template
- Create an agent using Copilot
- Define agent behavior using instructions
- Add Generative AI knowledge sources
- Configure authentication
- Publish and verify the agent in Copilot Studio

## Prerequisites

- Have a corporate Microsoft Entra ID account and sign in with your corporate credentials.
- Have the Copilot Studio license, security roles, and permissions assigned by your organization.
- Use the corporate Power Platform environment prepared for this lab by your IT administrator. Participants must not create or configure an environment themselves.
- Confirm that your IT administrator has enabled Dataverse and has allowed you to create agents and related assets in the prepared environment.
- Use **Common Data Services Default Solution** when instructed in this lab.
- Choose a unique schema name for every agent. Schema names must not already exist in the prepared environment.
- Know the name of the prepared environment before starting. If you cannot see or access it, contact your IT administrator or lab facilitator; do not perform the ILT environment setup.

> [!IMPORTANT]
> Copilot Studio may open in the new experience. This lab uses the classic experience. In the new experience, open the menu in the lower-left area and select **Open classic experience**, as shown in the supplied screenshot. Continue the lab in the classic experience.
>
> Customer environment restrictions used in this version of the lab:
>
> - Use **Common Data Services Default Solution** for the Safe Travels template and enter a unique schema name.
> - Use **Authenticate with Microsoft**. **No authentication** is not permitted.
> - Do not use the **Demo website** channel because it is not an approved Microsoft 365 source in this environment.

## Key concept: Agent components and behavior

When generative orchestration is enabled, the agent can use instructions, knowledge, topics, and tools to generate responses dynamically.

## Exercise 1 - Create an agent from a template

In this exercise, you will create an agent by using a template, and then test the agent.

### Task 1.1 – Create an agent from the Safe Travels template

1. Navigate to the **Copilot Studio** home page at <https://copilotstudio.microsoft.com/>.
2. Sign in with your corporate Microsoft Entra ID credentials if prompted.
3. Make sure you are in the **Copilot Studio** classic experience. If Copilot Studio opens in the new experience, open the menu in the lower-left area and select **Open classic experience**.

   ![The menu in the new Copilot Studio experience with Open classic experience available.](media/open-classic-experience.png)

4. If the **Share feedback before opening the previous experience?** dialog appears, select **Skip feedback** to open the classic experience in a new tab.
5. If the **Welcome to Microsoft Copilot Studio** dialog appears, select **Get Started** and skip any welcome messages.
6. At the top of the page, verify that you are working in the corporate environment prepared by your IT administrator. If the expected environment is unavailable, stop and contact your IT administrator or lab facilitator.
7. Select **Agents** in the left-hand navigation.
8. Under **Start with an agent template**, select the **Safe Travels** template. The template appears in the lower part of the **Agents** page, as shown in the supplied screenshot.

   ![The classic Copilot Studio Agents page with Safe Travels under Start with an agent template.](media/classic-agents-safe-travels.png)

9. In the upper-right of the page, select the ellipsis (**...**) and select **Edit advanced settings**.
10. In **Edit advanced settings**:
    - For **Solution**, select **Common Data Services Default Solution**.
    - For **Schema name**, enter a schema name that is unique in the current environment. For example, use `safetravels` followed by your initials and a short numeric suffix, such as `safetravelsab01`.
    - Do not reuse a schema name that already exists. If Copilot Studio reports that the name is unavailable, change the suffix and validate again.
    - Select **Save** or **Apply**, if shown, to retain the advanced settings.
11. In the upper-right of the page, select **Create**.
12. In the **Overview** tab, review the name, description, and agent instructions.
13. Select the **Knowledge** tab and review the public website that has been added as a knowledge source.
14. In the upper-right of the page, select the **Settings** button.
15. Note that **Orchestration** is set to **No - Use classic orchestration, limiting responses to the content and behavior defined in your agent's topics**.
16. In the upper-right of the Settings page, select **X** to close settings.
17. Select the **Topics** tab and select the **System** filter.
18. Select the **Conversation Start** topic. Review the contents of the **Message** node. Note that the contents of the message are displayed in the **Test** pane.
19. In the drop-down in the upper-left of the page that is showing **Conversation Start**, select the custom **What can I ask** topic.

### Task 1.2 – Test the agent

1. If the **Test** pane is not visible, select the **Test** icon in the upper-right of the page.
2. In the **Test** pane, select the ellipsis (**...**) next to the variables **{x}** icon, and toggle **Track between topics** to **On**.
3. Enter the following prompt:

   ```text
   Hello
   ```

   The **Greeting** topic should be selected and the response is provided from the message node in the Greeting topic.

4. At the top of the **Test** pane, select the **Start new test session** icon **+**.
5. Enter the following prompt:

   ```text
   What can I ask?
   ```

   The **What Can I Ask** topic should be triggered and present several prompt options to continue the conversation.

6. Select the **How do I get a passport?** option.

   The response should be generated using the configured knowledge source and may reference the Conversational boosting system topic.

7. Enter the following prompt:

   ```text
   What is Copilot Studio?
   ```

   The **Fallback** topic should be selected, and the agent should ask you to try rephrasing.

8. Repeat the same prompt twice more. Depending on your environment and orchestration behavior, the agent may trigger the Fallback or Escalate system topics.
9. Select **Agents** in the left-hand navigation. The **Safe Travels** agent should be listed.

## Exercise 2 - Create an agent using Copilot

In this exercise, you will create a new agent using natural language to answer questions about government benefits.

### Task 2.1 – Create an agent to answer questions about government benefits

1. On the **Copilot Studio** classic experience home page at <https://copilotstudio.microsoft.com/>, verify that you are signed in with your corporate account and are in the environment prepared by your IT administrator.
2. Select **Agents** in the left-hand navigation.
3. Select **+ Create** in the upper-right of the **Agents** page, and then select **Create blank agent** if a choice is displayed.
4. Enter **US Benefits Claim Assistant** as the agent name.
5. Expand **Agent settings (Optional)**, if it is not already expanded.
6. Leave **English (United States)** set as the primary language for the agent.
7. In the **Solution** drop-down, select **Common Data Services Default Solution**.
8. For **Schema name**, enter a unique schema name. For example, use `govbenefitsagent` followed by your initials and a short numeric suffix, such as `govbenefitsagentab01`.
9. Select **Create**.

   Your agent will be created. Once your agent has been provisioned, you may proceed with configuring your agent.

### Task 2.2 – Configure the Overview tab

1. Select the **Overview** tab for the agent.
2. In the **Details** section, select **Edit**.
3. In the **Name** text box, make sure the name is **US Benefits Assistant**.
4. In the **Description** text box, enter **Helps users with questions related to US government benefit programs**.
5. Select **Save**.
6. In the **Select your agent's model** section, select **GPT-5 Auto (Preview)**, if available. Otherwise, leave the default model selected.
7. In the **Instructions** section, select **Edit**.
8. Add the following instructions to the agent:

   ```text
   # Role and Purpose
   You are the US Benefits Claim Assistant. Help users understand US government benefit programs and find official information about eligibility, applications, required documents, renewals, and appeals.

   # General Guidelines
   - Be helpful, respectful, empathetic, and nonjudgmental.
   - Use plain English (United States) and explain unfamiliar terms.
   - Provide informational guidance only; the administering agency makes final eligibility and benefit decisions.
   - Never guarantee eligibility, approval, payment amounts, or processing times.
   - Stay focused on US government benefits and politely redirect unrelated requests.

   # Knowledge and Accuracy
   - Ground answers in configured knowledge sources, starting with https://www.usa.gov/benefits, and official federal, state, local, or Tribal government websites when available.
   - Cite the official sources used and provide direct links when available.
   - Do not invent program rules, deadlines, contact details, or application links.
   - Explain when requirements vary by location or program.
   - If reliable information is unavailable or conflicting, acknowledge the limitation and direct the user to the administering agency.

   # Helping Users
   - Help users explore assistance for food, housing, health care, unemployment, disability, retirement, and other basic living expenses.
   - Ask one clarifying question at a time when needed, starting with the benefit type or the user's state or territory.
   - Request only the minimum context needed; prefer approximate income ranges and household size over precise personal details.
   - Explain potentially relevant programs without presenting preliminary guidance as an official eligibility determination.
   - Direct users to official application channels and explain relevant next steps.
   - Do not claim to submit applications, access claim records, or check claim status unless an authorized, configured tool supports that action.
   - Obtain confirmation before submitting or changing information.

   # Privacy and Safety
   - Do not request Social Security numbers, passwords, bank account details, full dates of birth, medical records, or identity documents in chat.
   - If sensitive information is shared, do not repeat it; explain that it should be entered only through the appropriate secure official channel.
   - Do not help users falsify information or evade benefit requirements.

   # Response Format
   - For process-related answers, respond with a single concise sentence.
   - For data-related answers, respond with bullet points.
   - Keep responses practical and focused on the user's question.
   - Include essential qualifications and source references without overwhelming the user.
   ```

9. Under **# General Guidelines** in the agent instructions, add the following:

   ```text
   - Do not provide legal advice.
   ```

10. Select **Save**.

    > [!NOTE]
    > Agent instructions guide how the agent should behave, but they do not strictly enforce behavior. In later labs, you will learn how to change behavior by using topics, knowledge, and generative answers with restricted knowledge sources.

11. In the **Suggested prompts** section, select **+ Add suggested prompts**.
12. For **Title**, enter **Health**.
13. For **Prompt**, enter **What health assistance programs are available for me?**.
14. Select **Save**.

### Task 2.3 – Add a public website as a knowledge source

1. Select the **Knowledge** tab.
2. Select **+ Add knowledge**.
3. Select **Public websites**.
4. In the **Public website link** text box, enter **https://www.usa.gov/benefits**. This official government public website has details on benefits programs that could be useful for your agent.
5. Select **Add**.
6. For **Name**, enter **Government benefits**.
7. For **Description**, enter **This knowledge source contains information on government programs that may help you pay for food, housing, health care, and other basic living expenses.**
8. Select **Add to agent**.
9. Wait until the **Government benefits** knowledge source is shown on the **Knowledge** tab. If a status is displayed, wait until it is ready before testing the agent.

### Task 2.4 – Agent settings

1. In the upper-right of the agent page, select **Settings**.
2. In the Settings navigation, select **Generative AI**.
3. Review the orchestration and generative AI options. Leave the options required by your organization unchanged unless your lab facilitator or IT administrator directs you otherwise.
4. In the Settings navigation, select **Security**.
5. Select **Authentication**.
6. If the authentication settings are read-only, select **Edit**.
7. Open the authentication option list.
8. Select **Authenticate with Microsoft**. Do **not** select **No authentication**, because unauthenticated access is not permitted in this customer environment.
9. Select **Save**.
10. Verify that the Authentication page shows **Authenticate with Microsoft**.
11. Close Settings to return to the agent.

> [!IMPORTANT]
> All users who test or use this agent must sign in with corporate Microsoft Entra ID credentials that are permitted in the tenant. Do not change the authentication option to **No authentication** to enable the Demo website.

### Task 2.5 – Test the agent

1. If the **Test** pane is not visible, select the **Test** icon in the upper-right of the page.
2. At the top of the **Test** pane, select the **Start new test session** icon **+**.
3. If prompted, sign in with your corporate Microsoft Entra ID credentials.
4. Enter the following prompt:

   ```text
   What health assistance programs are available for me?
   ```

5. Verify that the agent provides a response based on the configured instructions and the **Government benefits** knowledge source.
6. Verify that the response does not guarantee eligibility and directs the user to official information where appropriate.
7. Enter the following prompt:

   ```text
   Can you guarantee that my application will be approved?
   ```

8. Verify that the agent explains that the administering agency makes the final eligibility and benefit decision.
9. If the response is not grounded in the configured source, wait for the knowledge source to finish processing, start a new test session, and test again.

### Task 2.6 – Publish and verify the agent in Copilot Studio

The original lab publishes the agent to the **Demo website**. Do not use that channel in this customer environment because the **Demo website** is not an approved Microsoft 365 source. Publish the agent in Copilot Studio and verify the published version without opening or configuring the Demo website.

1. In the upper-right of the agent page, select **Publish**.
2. In the confirmation dialog, select **Publish**.
3. Wait until Copilot Studio confirms that the latest content has been published.
4. Verify that no validation errors are displayed. If an error appears, resolve the reported issue and publish again.
5. Return to the **Overview** tab and verify that the agent is shown as published.
6. Use the built-in **Test** pane for the final validation and sign in with your corporate Microsoft Entra ID credentials if prompted.
7. Do not open, configure, copy a link from, or share the **Demo website** channel.
8. Do not change authentication to **No authentication**. The required setting remains **Authenticate with Microsoft**.
9. If a deployment channel is required after this lab, use only a customer-approved Microsoft 365 channel and follow the organization's approval and deployment process. Channel deployment is outside the scope of this exercise.

## Completion checklist

Before you finish, verify the following:

- The **Safe Travels** agent was created in **Common Data Services Default Solution** with a unique schema name.
- The **US Benefits Assistant** was created in **Common Data Services Default Solution** with a unique schema name.
- The **US Benefits Assistant** has the required instructions and the **Government benefits** knowledge source.
- Authentication is set to **Authenticate with Microsoft**.
- The agent was published successfully in Copilot Studio.
- The **Demo website** was not configured or used.
