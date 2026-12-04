# Salesforce Service Agent – Documentation

Salesforce Service Agent is a Snowflake Native App by **Let's Create LLC**.
It lets you ask questions about your Salesforce Service Cloud data in plain English.
The agent writes the SQL, runs it on your own tables in your Snowflake account, and explains the answer.

- Your data stays in your Snowflake account. Nothing is copied or sent outside.
- The app can only read the tables you select. It cannot change any data.
- No SQL or GRANT commands are needed.

---

## How to set it up (about 2 minutes)

1. On the Snowflake Marketplace listing, click **Get**. Snowflake gives the app the **CORTEX_USER** role during install.
2. Open the app and go to **Setup**.
3. Click **Select your Salesforce tables**. In the Snowflake window, choose your database and tick your Service Cloud tables. **ACCOUNT** and **CASE** are required, the others are optional. Click **Save**.
4. Wait a few seconds and click **Refresh**. The app matches your tables and columns automatically. You can check or change the matching under **Verify your data**.
5. Choose a warehouse and click **Finish setup**.
6. Open **Agent Workspace** and start asking questions.

---

## Tables it can use

Your Salesforce Service Cloud objects, loaded as tables in Snowflake.

**Required:** Account, Case

**Optional:** Case Comment, Contact, User, Asset, Product, Work Order, Service Contract, Entitlement,
Case History, Email Message, Task, Case Milestone, Milestone Type, Voice Call, Service Appointment,
Assigned Resource, Service Resource, Knowledge Article, Case Article

If an optional table is missing, the agent says that data is not available.

---

## Example questions

- How many open cases do we have by priority?
- Which accounts have the most open cases?
- How many cases is each support agent handling?
- What is our escalation rate by priority?
- What is the average time to close a case?
- How many work orders are still open?

Each answer shows the data table and the SQL the agent used.

---

## Permissions

You can review or change what the app can access at any time in Snowsight:
**Apps → Salesforce Service Agent → Permissions**.

| Permission | Why |
|---|---|
| SELECT on the tables you selected | To read your Service Cloud data |
| USAGE on the warehouse you chose | To run the agent's queries |
| CORTEX_USER database role | To run the AI agent (Snowflake Cortex) |

---

## After an upgrade

If the app asks for it, open **Setup**, check your tables and click **Finish setup** once.

---

## Notes

- The agent is read-only.
- Personal data (names, emails, phone numbers) is shown only as counts and summaries.
- If Cortex AI is not available in your region, turn on Cortex cross-region inference in your account.

---

## Support

Let's Create LLC – contact us through the Snowflake Marketplace listing.
