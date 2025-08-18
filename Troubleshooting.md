## Q: Why is SophieBot not responding and showing an error? 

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
