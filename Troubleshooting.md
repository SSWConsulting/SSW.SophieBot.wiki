## Q1: Why is SophieBot not responding and showing an error? 

This issue occurs when the underlying QnA Maker App Service becomes unhealthy. It is a known intermittent problem that can occur for several months at a time. The only reliable solution is to restart the QnA App Service.

### Solution - Restart the QnA service

1. Reqeust access to [SSW.SophieBot-Prod-Contributor](https://myaccess.microsoft.com/@sswcom.onmicrosoft.com#/access-packages)
2. Go to [SSWSophieBot-qna](https://portal.azure.com/#@sswcom.onmicrosoft.com/resource/subscriptions/b8b18dcf-d83b-47e2-9886-00c2e983629e/resourceGroups/SSW.SophieBot/providers/Microsoft.Web/sites/SSWSophieBot-qna/appServices)
3. Click **Restart**.
4. Wait 1–2 minutes before testing again.

### References
- https://learn.microsoft.com/en-us/answers/questions/736816/testing-an-utterance-in-qna-maker-is-returning-a-h
- https://learn.microsoft.com/en-us/answers/questions/1137910/qna-maker-runtime-error

<img width="1013" height="199" alt="Microsoft Teams (work or school) 2025-08-18 11 05 12" src="https://github.com/user-attachments/assets/f3f987dd-43a7-4afa-bd88-9d7848d159fb" />

**Figure: Error**

## Q2: Missing 'View Prompts' Button in SophieBot? 

Since Microsoft Copilot Studio has its own independent Suggested prompts section, we need to use it to configure prompts.

### Solution - Restart the QnA service

1. Go to the [Overview page](https://copilotstudio.microsoft.com/environments/Default-ac2f7c34-b935-48e9-abdc-11e5d4fcb2b0/bots/4bf14137-535f-ef11-bfe4-00224893af22/overview) for your agent in Microsoft Copilot Studio.
2. Select the **Edit** icon <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/5dd423fb-1c0e-4e87-98ce-7829ccb09078" /> at the top of the Suggested prompts section.
3. Revise or add titles and prompts, as desired, and select **Save** when you're done.
4. Publish your agent.

### References
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-starter-prompts