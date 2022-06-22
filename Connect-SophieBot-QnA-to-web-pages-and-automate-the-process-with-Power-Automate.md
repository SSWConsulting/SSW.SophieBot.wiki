## How to intergrate SophieBot to existing WebPage

SophieBot is able to transfer your web page into question and answer(QnA), so people do not need to go to multiple page for answers. Note this is just for concept illustration rather than production.

**Don't manually sync web page to SophieBot!**

### Simple intergration

Some of the web pages are very AI-friendly, which means you can easily intergrate your page to SophieBot by simply providing an URL, in this instruction, we will take [SSW email rules](https://www.ssw.com.au/rules/rules-to-better-email) as an example.

1. Go to SophieBot QnA maker

Find the product champion of SophieBot and ask for access to QnA maker.

2. Set up QnA maker for the web page you want to intergrate

After you have access to QnA maker you can now add a web page to SophieBot. First Clike the setting button inside the green area.
![image](https://user-images.githubusercontent.com/48227836/174930660-abdfd279-3c6e-4cf9-a250-c061fc9dbc53.png)
**Figure: Navigate to setting page**

Then click the Add Url button first and put in SSW Email rules URL: https://www.ssw.com.au/rules/rules-to-better-email. After giving the SSW email rule URL, we can click the 'Save and train' button on the top to sync the website into SophieBot QnA

![image](https://user-images.githubusercontent.com/48227836/174932077-139b4c6f-7ff1-4250-9729-7099a86ecf45.png)
**Figure: Sync SSW email rule into SophieBot**

3. Test SophieBot QnA with your questions!

### Complex intergration
In order to boost user experience, some of the web pages from progressive web appilcation is not easy to be parsed by the SophieBot QnA maker. In this scenario, we need to transfer the web page to a machine readable page or a CSV. In this tutorial we will transfer the SSW intranet to a machine readable page using Power Automate flow.

1. Create Power Automate and set up a HTTP trigger for 

Go to [Power Automate](https://australia.flow.microsoft.com/manage/environments/Default-ac2f7c34-b935-48e9-abdc-11e5d4fcb2b0/flows) and click the button 'My flows' to navigate the Power Automate Flow portal.

Click the 'New Flow' button on the top and then click the 'Instant cloud flow button' on the pop up to create a Power Automate Flow instance.

![image](https://user-images.githubusercontent.com/48227836/174949914-6a659e3b-9de9-4473-bf14-84e1fa52db15.png)
***Figure: Create new Power Automate flow-1***

In the 'Build an instant cloud flow' pop up window, find the trigger 'When an HTTP request is recueved' and then click create.

![image](https://user-images.githubusercontent.com/48227836/174951667-e0b853f1-32f4-4cba-a114-bf365b65d986.png)

***Figure: Create new Power Automate flow-2***